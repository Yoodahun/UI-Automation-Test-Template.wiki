# UI-Automation-Test-Template

UI 자동 테스트를 구축할 때에 제 기준에서의 구성을 템플릿화해보는 프로젝트입니다.

본 템플릿은 selenium, appium을 이용하고 있으며, 하나의 레포지토리 내에서 web과 app을 동시에 구현할 수 있도록 고안하였습니다.
이것은 각각의 플랫폼에 대해, 각각의 패키지로 소스를 나누고, 실행폴더를 명령어를 이용해 전달함으로써 가능합니다.

현재 작성되어있는 코드에 대해, 실제 구동되는 플랫폼은 `PC_WEB`, `Android Chrome` 입니다.

---

## How to execute

### install dependencies
일단 프로젝트를 로컬기기로 clone받으신 후, 의존성라이브러리를 설치해주세요.

`pip3 install -r requirements.txt`



### install appium server for mobile app testing
그 다음으로는, 모바일앱 실행을 위해 로컬기기에 `appium` 을 설치해주세요. `appium` 설치는 `npm` 을 미리 설치해주셔야합니다.

`npm install -g appium`

appium의 자세한 설치방법은 [링크](https://appium.io/docs/en/2.1/quickstart/install/)를 참고해주세요.


### execute

실행은 Pytest 키워드로 실행합니다.

`pytest {WANT_TO_EXECUTE_PLATFORM_FOLDER} --platform={PLATFORM}`

commandLine option으로는 기본적으로 아래의 값을 설정해줄 수 있습니다.

|key|value|description|
|---|---|---|
|`--platform`|`pc_web`, `android`, `ios`, `android_chrome`, `ios_safari`|입력값에 맞는 드라이버를 생성하므로 **필수적** 으로 입력되어야합니다.|
|`--alluredir`|리포트 생성을 위한 파일경로 | allure report 파일을 생성하기 위한 디렉토리 경로를 전달합니다.|



