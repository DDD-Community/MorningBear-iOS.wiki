# 파일 컨벤션(초안)
파일을 만들고 저장하는데 있어 혼란을 미연에 방지하고자 컨벤션을 정리하고자 함. 

## 개요 

### 모듈 생성 기준
네트워크, 스토리지 등이 모두 Kit 하나에 들어가 있던 것이 심히 무거워보이고 보기 불편해 이를 분리하기로 결심.
- 굵직한 기능을 하나 만들 때마다 폴더를 분리하는 것은 어떨지

### 모듈 내부 폴더 구조
각 모듈은 최대 3개 폴더를 갖습니다. 가질 수 있는 폴더명은 다음과 같습니다.

![image](https://user-images.githubusercontent.com/46271447/210072708-59c909d1-2389-4ef5-9bc9-bdc5c31ed110.png)

![image](https://user-images.githubusercontent.com/46271447/210072974-1081280a-5a9b-4ffc-93b5-4b6dace75b65.png)

1. Resources: 코드와 무관한 파일 및 데이터
    - Asset
    - Image
    - Storyboard, xib
    - etc.
2. Sources: 실질적인 코드
3. Tests: 테스트 코드
