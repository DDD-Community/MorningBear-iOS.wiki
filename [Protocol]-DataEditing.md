# DataEditing - 저장소 수정 로직과 뷰모델 분리하기

**#SOLID princlples #SRP #OCP #ISP #DIP**

## 목표
### 서문

`DataEditor`는 같은 Command 패턴을 사용함에도 불구하고 `DataProvider`를 구성하는 방식과 다소 차이가 있어 혼동의 여지가 있었습니다. 이를 해결하기 위해 `DataProvider`의 방식과 동일한 패턴을 적용하게끔 `DataEditor` 리팩토링을 진행합니다.

### 목표
`DataEditor`이 데이터를 직접 처리하는 방식에서 `DataProvider`와 같은 데이터 처리 로직을 가진 `Mutation`을 조합하는 방식을 사용합니다.

이유는 다음과 같습니다:
1. `DataProvider`와 패턴을 통일해 혼선을 줄입니다.
2. `Mutation`의 의존을 완전 분리해 재사용성을 향상합니다.

## 아이디어
### 동기
- 프로젝트 컨벤션이 기능별 모듈화를 통한 의존성 분리였기 때문에 `Firebase`와 `FileManager`를 사용하는 부분은 App 타겟과 분리해 관리하고자 했습니다.
- 다루는 모델과 저장소가 많지 않았던 개발 초기에는 저장소 프레임워크를 `ViewModel`에서 직접 호출해도 큰 문제가 없었지만 시간이 지나고 인스턴스들 사이의 관계가 복잡해지면서  `ViewModel`과 저장소 가운데서 교통정리를 할 레이어가 필요했습니다.

### 문제
리팩토링 이전의 데이터 흐름은 다음과 같았습니다.

```mermaid
graph LR
  StorageService --> StorageManager --> DataEditor --> 	ViewModel_A
	Network --> DataEditor
	ViewModel_A --> ViewController_A
	DataEditor --> ViewModel_B  --> ViewController_B
```

- 이전의 리팩토링에선 뷰 모델에 포함되어 복잡성을 증가시키던 데이터 수정 로직을 별도의 모듈로 분리하는 작업을 진행했습니다.
- 책임을 분리한다는 소기의 목적은 달성했으나 비슷한 구조임에도 불구하고 `DataEditing`은  `DataProviding`의 패턴과 다소간의 차이가 있었습니다. 그 이유는 다음과 같습니다:
    - `DataEditing`은 Type-specific하게 동작합니다
        
        ```swift
        **public protocol DataEditing** {
        ****    associatedtype InputType 
            associatedtype ReturnType
        		
        		// Can receive 'specific' command
            func request(_ data: InputType) -> Single<ReturnType>
        }
        ```
        
        ```swift
        **public protocol DataProviding** {
        		// Can receive 'any' command conforming Queryable
            func fetch<Query: Queryable>(_ model: Query) -> Single<Query.ResultType>
        }
        ```
        
        - generic이 메소드에 적용되는 **`DataProviding`**과 달리 **`DataEditing`**은 protocol에서 generic type이 추론되므로 한 가지의 `InputType`만 사용할 수 밖에 없습니다.
        - 이 경우 Editor의 입출력을 type-specific하게 관리할 수 있다는 장점이 있었으나 모든 데이터가 각각에 해당하는 Editor를 만들어야 하는 번거로움이 있었습니다.
- **`DataProviding`**의 장점인 확장성과 현 구조의 장점인 타입 안정성(type-safety)을 비교한 결과 **데이터 요청 중복도가 높은 현 프로젝트에는 전자가 더 적합하다고 판단**해 전자의 방식으로 구조를 개편했습니다.

### 개선

개선된 데이터 흐름은 다음과 같습니다

```mermaid
graph LR
	Storage[Storage]

  A(SavePhotoMutation)
  B(SaveRecordMutation)

	C[DataEditor]

	subgraph DataEditing
		
		N1[Network] --> A
		N2[Network] --> B
	
		Storage --> A

		A --> C
		B --> C
	end

	ViewModelA -- request --> C
	C -- response --> ViewModelA
```

- 데이터 처리 로직이 `DataEditor`에서 `Mutation`으로 이전되었습니다.
- 그 결과 외부 의존성의 관리 책임이 `DataEditor`로부터 분리되었습니다. 이를테면 기존의 경우 Storage, Network 등 외부 의존성(프레임워크)을 통한 요청은 `Editor`에서 주입되고 실행되었습니다. 하지만 `Mutation`으로 의존성 관리 책임이 이전되면서 데이터 요청에 관한 부분이 캡슐화되었습니다.
- 이를 통해 **단일 책임 원칙과 인터페이스 분리 원칙을 준수**하게 되었으며 조합 가능한 `Mutation`, `MockMutation` 생성을 통한 테스트 등이 가능해지는 이점이 생겼습니다.

```mermaid
graph LR
	Storage[StorageManager]

  A(SavePhotoMutation)
  B(SaveRecordMutation)
	C(RemoveRecordMutation)
  AB(RegisterRecordMutation)
	BC(ChangeRecordMutation)

	C1[NewRecordDataEditor]
	C2[ChangeRecordDataEditor]

	subgraph DataEditing
		N1[Network] --> A
		N2[Network] --> B
		N3[Network] --> C
	
		Storage --> A

		A --> AB
		B --> AB
		AB --> C1
		BC --> C2

		B --> BC
		C --> BC
	end

	C2 --> 1[...]
	C1 --> ...
```

- 앞서 언급한 바와 같이 `Mutation`은 서로 독립적인 로직을 갖고 있기 때문에 이들을 조합해 새로운 `Mutation`을 만드는 것 역시 가능합니다.
- 이러한 특징을 이용하면 **개방폐쇄 원칙과 의존성 역전 원칙을 준수**하며 코드를 구성할 수 있습니다.

## 예시
다음은 `protocol` 구현 예시입니다

### Editor protocol

```swift
public protocol DataEditing {
    func perform<Mutation: Mutable>(_ model: Mutation) -> Single<Mutation.ResultType>
}

extension DataEditing {
    public func perform<Mutation: Mutable>(_ model: Mutation) -> Single<Mutation.ResultType> {
        return model.singleTrait
    }
}

public protocol Mutable {
    associatedtype ResultType
    
    var singleTrait: Single<ResultType> { get }
}
```

- 모든 `DataEditor`들은 `DataEditing` 프로토콜을 따라야 합니다.
- `DataEditing`는 데이터 요청에 대한 기본적인 동작을 정의합니다.
- 본 프로젝트에서는 모든 비동기 요청이 `RxSwift.Single` 단위로 정의되므로 프로토콜의 return type 역시 `RxSwift.Single`을 강제합니다.

### Editor Subprotocol

```swift
// MARK: - Define sub protocol
public protocol MyMorningDataEditing: DataEditing {
    func perform<Mutation: MyMorningMutable>(_ mutation: Mutation) -> Single<Mutation.ResultType>
    
    // Wrapper func for convenience
    func request(info: MorningRegistrationInfo) -> Single<(photoLink: String, updateBadges: [Badge])>
}

public protocol MyMorningMutable: Mutable {}

extension SaveMorningMutation: MyMorningMutable
```

- Type-specific한 동작을 구현하기 위해서 `DataEditing` 프로토콜을 채택한 subprotocol을 이용할 수 있습니다.
- `MyMorningDataEditing`은 `MorningRegistrationInfo`를 입력으로, `(photoLink: String, updateBadges: [Badge])`를 출력으로 반환하는 서브프로토콜의 예시입니다.

### View model

```swift
class RegisterMorningViewModel<Editor: MyMorningDataEditing> {
    private let dataEditor: Editor
    private(set) var myMornings: [MyMorning]
    
    init(_ dataEditor: Editor) {
        self.dataEditor = dataEditor
    }
}

private extension RegisterMorningViewModel {
    func handleRegisterRequest(info: MorningRegistrationInfo) -> Single<Void> {
        return myMorningDataEditor.perform(RegisterMorningMutation(with: info))
            .do {
                // handle side effects
            }
            .map { _ in } // map to Void
    }
}
```

- `ViewModel`은 필요한 `Editor`를 선언하여 사용합니다. 이후 필요한 곳에서 `Editor`의 메소드를 호출해 사용합니다.
- `Editor`의 타입을 `MyMorningDataEditing`을 준수하는 객체의 `generic` 타입으로 두면 추후 테스트 진행 시 mock editor를 주입하는 것도 가능합니다.
- `Editor`는 반드시 `RxSwift.Single` 타입을 반환하므로 이에 따른 핸들링 로직을 염두에 두어야 합니다.

## 정리
- 저장소 수정 로직과 뷰 모델, 데이터 요청 로직을 분리 및 캡슐화함에 따라 **단일 책임 원칙과 인터페이스 분리 원칙, 개방폐쇄 원칙, 의존성 역전 원칙을 준수**하게 되었습니다.
- 다만 현재 저장소를 사용하는 Mutation, 네트워크를 사용하는 Mutation 등이 외부에서 구분할 수 없는 상태로 과도하게 캡슐화가 적용될 경우 사용하는 입장에서 버그에 대비하기 힘들 수 있습니다. 이를 대비하기 위해 새로운 프로토콜 혹은 컨벤션을 고안하는 것이 필요할 것 같습니다.
