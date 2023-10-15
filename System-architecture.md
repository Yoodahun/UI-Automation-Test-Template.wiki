# System architecture

템플릿의 구성에 대해 다이어그램을 이용하여 기재합니다.

## Directory Structure
```
.
├── README.md
├── conftest.py
├── requirements.txt
├── resources
│   └── desired_capabilities.ini
├── src
│   ├── android
│   │   ├── locators
│   │   └── pages
│   │       └── android_page_factory.py
│   ├── mobile_web
│   │   ├── locators
│   │   │   ├── home
│   │   │   │   └── naver_home_page_locator.py
│   │   │   └── search_result
│   │   │       └── naver_search_result_page_locator.py
│   │   └── pages
│   │       ├── home
│   │       │   └── naver_home_page.py
│   │       ├── mobile_page_factory.py
│   │       └── search_result
│   │           └── naver_search_result_page.py
│   ├── page_factory.py
│   └── web
│       ├── locators
│       │   ├── home
│       │   │   └── naver_home_page_locator.py
│       │   └── search_result
│       │       └── naver_search_result_page_locator.py
│       └── pages
│           ├── home
│           │   └── naver_home_page.py
│           ├── search_result
│           │   └── naver_search_result_page.py
│           └── web_page_factory.py
├── tests
│   ├── android
│   ├── mobile_web
│   │   └── test_naver.py
│   └── web
│       ├── test_google.py
│       └── test_naver.py
└── utilities.py

```
디렉토리는 크게 `src`와 `tests` 로 구분되어있고, 그 외 최상단에 `utilities.py`와 `conftest.py` 가 위치하고 있습니다.

`src` 디렉토리 하위에는 자동테스트를 수행할 플랫폼별로 폴더링을 구성하였고, 다시 하위에 `pages`, `locators` 폴더로 구성하고 있습니다.

즉, `src/{PLATFORM}` 하위에는 실제 테스트 대상 페이지들에 대한 코드들이 위치하고 있습니다.

`tests` 하위는 플랫폼별로 실행할 테스트케이스 파일들이 위치하고 있습니다. 각각의 테스트의 단위는 `class` 이며, 해당 클래스 하위의 메소드는 해당 테스트의 수행을 위한 `step` 수준의 구현입니다.



## Driver injection

## Inheritance structure

페이지 클래스들은 `PageFactory`로부터의 상속관계를 가지고 있습니다.