git-flow 전략을 기본적으로 사용합니다. 

main - 웹 완성 시 배포를 위한 브랜치

develope - 기능 개발 완성 후 merge하는 브랜치

feature - 각 기능을 개발하는 브랜치

hotfix - 긴급수정

feature 브랜치에서 기능을 개발한 후 develope 브랜치에 merge한다.

merge 후 feature 브랜치는 삭제한다.

**브랜치 네이밍 컨벤션**

feature/페이지-컴포넌트 이름-기능 이름

*기능 이름은 필요할 때만 작성

페이지 타입

- all: 공통
- main, category, upload, auth(로그인, 회원가입 페이지)

`feature/all-ButtonToggle-add_click_event`

`feature/main-ButtonToggle-add_click_event`