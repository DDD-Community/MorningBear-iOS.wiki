# How to run Tuist?
안 쓰면 내가 까먹을 것 같아서 쓰는 Tuist 시작하기 가이드.

**세팅은 이미 끝나있는 것을 가정합니다** (프로젝트 새로 만들면 안 돼요!!!)

### Install
1. 터미널에 다음 명령어를 입력

``` bash
curl -Ls https://install.tuist.io | bash
```
2. 터미널에 tuist 입력해서 정상설치 확인 및 추가 설치 실행
```
tuist 
````


### Run
1. 프로젝트 폴더로 이동
2. 프레임워크 추가 등 수정사항이 있다면 다음 명령어 실행
```
tuist edit
```
3. 수정에 대한 자세한 내용은 **Edit**에서 설명
4. 수정 끝나면 다음 명령어 실행
```
tuist fetch
```
5. 다음 명령어 실행해서 프로젝트 생성
```
tuist generate
```


### 한 줄 요약
웬만하면 xcworkspace 바로 누르지 말고 `tuist generate`로 엽시다


