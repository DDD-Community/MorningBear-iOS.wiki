## 개요 
네트워크, 스토리지 등이 모두 Kit 하나에 들어가 있던 것이 심히 무거워보이고 보기 불편해 이를 분리하기로 결심. 파일을 만들고 저장하는데 있어 생기는 혼란을 미연에 방지하고자 컨벤션을 정리하고자 함.

## 폴더 생성
> 폴더를 생성하고 소스를 위치시키는 데 있어 지켜야 할 규칙입니다

### 폴더 네이밍
![image](https://user-images.githubusercontent.com/46271447/210072708-59c909d1-2389-4ef5-9bc9-bdc5c31ed110.png)

#### 설명
각 모듈은 최대 3개 폴더를 갖습니다. 가질 수 있는 폴더명은 다음과 같습니다.
- Resources, Source, Tests

### 각 폴더의 역할

![image](https://user-images.githubusercontent.com/46271447/210072974-1081280a-5a9b-4ffc-93b5-4b6dace75b65.png)

#### 설명 
각 폴더가 책임지는 역할은 다음과 같습니다.

1. Resources: 코드와 무관한 파일 및 데이터
    - Asset, Image, storyboard, xib, etc.
2. Sources: 프로젝트를 구성하는 실질적인 코드
    - view, view controller, view model, manager, provider, etc.
3. Tests: 테스트 코드

### 하위 폴더 생성 
<img width="333" alt="image" src="https://user-images.githubusercontent.com/46271447/210123578-a1de5f16-d196-4c91-a261-cb3cd8966732.png">

#### 설명
- 묶일 수 있는 기능의 단위 별로 소스코드를 묶어냅니다.
    - 📁 Sources - 📁 Home - (HomeViewController, HomeViewModel)
    - 📁 Resources - 📁 Storyboard <- (Home.storyboard, Onboarding.storyboard) 
    - 📁 Tests - 📁 HomeTests - (HomeViewControllerTests, HomeViewModelTests)
- 한 폴더에 들어있는 소스코드의 역할들이 여러개로 나누어진다면 다시 하위 폴더로 분리합니다.
```
     ex. 📁 Sources - 📁 Home - (HomeViewController, HomeViewModel HomeDataProvider, HomeDataSender)

      ♻️  📁 Sources - 📁 Home - 📁 View - (HomeViewController, HomeViewModel) 
                             ㄴ 📁 Data - (HomeDataProvider, HomeDataSender)
```
## 모듈 생성
> 소스코드를 모듈로 분리, 생성하는 데 있어 지켜야 할 규칙입니다

### 모듈 생성 기준
#### 설명
- 한 모듈에 기능이 너무 많다 싶으면 알아서 잘라 냅니다. 
- (내 기준) 모듈이 한 문장으로 설명이 안되면 둘 이상으로 잘라낸다 
    - ex. MorningBearKit에 Network와 Storage가 둘 다 들어있으면? 
    - 한 마디로 설명이 안됨(모닝베어킷은 네트워크 통신을 한다. 그리고 저장소도 관리한다. 그리고 이것도 한다. 그리고...)
    - 이럴 때 기능 별로 분리(모닝베어 네트워크는 통신을 한다. 모닝베어 스토리지는 저장소를 관리한다...)
- 사실 만드는 사람 마음대로 자유롭게 하면 될 것도 같습니다 🤷 

### 모듈 네이밍
<img width="268" alt="image" src="https://user-images.githubusercontent.com/46271447/210123394-ce87ba23-839a-47ec-ac07-ac22b11a434b.png">

#### 설명 
- 각 모듈의 이름은 접두사로 `MorningBear`를 사용합니다
    - ex. `MorningBear\(moduleName)`
- 각 모듈의 이름은 기능을 나타내는 키워드를 포함합니다.
    - ex. `MorningBearNetwork`, `MorningBearStorage` ...


