# UI-Automation-Test-Template

UI 자동 테스트를 구축할 때에 제 기준에서의 구성을 템플릿화해보는 프로젝트입니다.

본 템플릿은 selenium, appium을 이용하고 있으며, 하나의 레포지토리 내에서 web과 app을 동시에 구현할 수 있도록 고안하였습니다.
이것은 각각의 플랫폼에 대해, 각각의 패키지로 소스를 나누고, 실행폴더를 명령어를 이용해 전달함으로써 가능합니다.

현재 작성되어있는 코드에 대해, 실제 구동되는 플랫폼은 `PC_WEB`, `Android Chrome` 입니다.

---

## How to execute

### install dependencies
일단 프로젝트를 로컬기기로 클론받으신 후, 의존성라이브러리를 설치해주세요.

`pip3 install -r requirements.txt`

현재 사용하고 있는 라이브러리는 아래와 같습니다.

```
pytest~=7.4.2
selenium~=4.13.0
Appium-Python-Client~=3.0.0

```

### install appium server for mobile app testing
그 다음으로는, 모바일앱 실행을 위해 로컬기기에 `appium` 을 설치해주세요. `appium` 설치는 `npm` 을 미리 설치해주셔야합니다.

`npm install -g appium`



