## `ISSUE TEMPLATE - 기능 추가(Feature_Request)`
```js
---
name: Feature request
about: Suggest an idea for this project
title: ""
labels: 기능 요청
assignees: ""
---

# 어떤 기능을 제안하시나요?

- 제안하시는 기능에 대해 간결하게 설명해 주세요.

## 기능 상세 내용

- [ ] TODO1
- [ ] TODO2
- [ ] TODO3

## 기능의 예상 결과

- 이 기능이 구현된다면 어떤 결과를 기대하시나요?

## 추가적인 정보

- 이 기능과 관련된 추가적인 정보나 스크린샷 등을 첨부해 주세요.

## 참고할만한 자료(선택)

- 이 기능을 이해하는데 도움이 될 만한 자료가 있다면 링크나 파일을 첨부해 주세요.

# 어떤 환경에서 이 기능이 필요하신가요?

## 디바이스 환경

<!-- https://www.whatismybrowser.com/ 참고 -->
<!-- e.g. Chrome 119, Safari 15.6, Samsung Internet 18.0 -->

- 브라우저 및 버전: Chrome 119
  <!--MAC: https://support.apple.com/ko-kr/HT201260 참고-->
  <!-- Window: 실행창 실행(Window + R)후 winver 입력 -->
  <!-- e.g. macOS Monterey, Windows 11, iPhone 13 iOS 16, Galaxy S22 Android 13 -->
- 기기 및 OS: MacOS Sonoma

```

## `ISSUE TEMPLATE - 버그 보고(Bug_Report)`

```js
---
name: Bug report
about: Create a report to help us improve
title: ""
labels: 버그
assignees: ""
---

# 어떤 버그인가요?

-

## 예상 결과

-

## 실제 결과

-

## 스크린샷

![]()

# 버그를 재현하는 방법

1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

# 어떤 환경에서 발생했나요?

## 디바이스 환경

<!-- https://www.whatismybrowser.com/ 참고 -->
<!-- e.g. Chrome 119, Safari 15.6, Samsung Internet 18.0 -->

- 브라우저 및 버전: Chrome 119
  <!--MAC: https://support.apple.com/ko-kr/HT201260 참고-->
  <!-- Window: 실행창 실행(Window + R)후 winver 입력 -->
  <!-- e.g. macOS Monterey, Windows 11, iPhone 13 iOS 16, Galaxy S22 Android 13 -->
- 기기 및 OS: MacOS Sonoma


```
## `PULL REQUEST TEMPLATE`

```js
## 🔍️ 이 PR을 통해 해결하려는 문제가 무엇인가요?

> 어떤 기능을 구현한건지, 이슈 대응이라면 어떤 이슈인지 PR이 열리게 된 계기와 목적을 Reviewer 들이 쉽게 이해할 수 있도록 적어 주세요
> 일감 백로그 링크나 다이어그램, 피그마를 첨부해도 좋아요

-

## ✨ 이 PR에서 핵심적으로 변경된 사항은 무엇일까요?

> 문제를 해결하면서 주요하게 변경된 사항들을 적어 주세요

-

## 🔖 핵심 변경 사항 외에 추가적으로 변경된 부분이 있나요?

> 없으면 "없음" 이라고 기재해 주세요

-

## 🙏 Reviewer 분들이 이런 부분을 신경써서 봐 주시면 좋겠어요

> 개발 과정에서 다른 분들의 의견은 어떠한지 궁금했거나 크로스 체크가 필요하다고 느껴진 코드가 있다면 남겨주세요

-

## 🩺 이 PR에서 테스트 혹은 검증이 필요한 부분이 있을까요?

> 테스트가 필요한 항목이나 테스트 코드가 추가되었다면 함께 적어주세요

-

### 📌 PR 진행 시 이러한 점들을 참고해 주세요

- Reviewer 분들은 코드 리뷰 시 좋은 코드의 방향을 제시하되, 코드 수정을 강제하지 말아 주세요.
- Reviewer 분들은 좋은 코드를 발견한 경우, 칭찬과 격려를 아끼지 말아 주세요.
- Review는 특수한 케이스가 아니면 Reviewer로 지정된 시점 기준으로 3일 이내에 진행해 주세요.
- Comment 작성 시 Prefix로 P1, P2, P3 를 적어 주시면 Assignee가 보다 명확하게 Comment에 대해 대응할 수 있어요
  - P1 : 꼭 반영해 주세요 (Request Changes) - 이슈가 발생하거나 취약점이 발견되는 케이스 등
  - P2 : 반영을 적극적으로 고려해 주시면 좋을 것 같아요 (Comment)
  - P3 : 이런 방법도 있을 것 같아요~ 등의 사소한 의견입니다 (Chore)

#

---

## 📝 Assignee를 위한 CheckList

- [ ] To-Do Item

```
## ISSUE LABEL LIST
```json
[
  {
    "name": "⚙ Setting",
    "color": "e3dede",
    "description": "개발 환경 세팅"
  },
  {
    "name": "🎨 Html&css",
    "color": "fef2c0",
    "description": "마크업 & 스타일링"
  },
  {
    "name": "✨ Feature",
    "color": "a2eeef",
    "description": "기능 구현·개선 사항 관련 내용"
  },
  {
    "name": "📬 API",
    "color": "d4c5f9",
    "description": "서버 API 통신"
  },
  {
    "name": "🔨 Refactor",
    "color": "f29a4e",
    "description": "코드 리팩토링"
  },
  {
    "name": "🌏 Deploy",
    "color": "c2e0c6",
    "description": "배포 관련"
  },

  {
    "name": "🐞 Bug",
    "color": "d73a4a",
    "description": "버그 발생 시"
  },
  {
    "name": "🔧 fix",
    "color": "d73a4a",
    "description": "버그 수정 시"
  },
  {
    "name": "📃 Docs",
    "color": "1d76db",
    "description": "문서 작성 및 수정 (README.md 등)"
  },
  {
    "name": "🙋‍♂️ Help",
    "color": "9ed447",
    "description": "도움이 필요할 시"
  },
  {
    "name": "🥰 Accessibility",
    "color": "facfcf",
    "description": "웹접근성 관련"
  },
  {
    "name": "➕ Add",
    "color": "fbca04",
    "description": "파일, 폴더, 코드 추가 시"
  },
  {
    "name": "🗑️ Delete",
    "color": "d4c5f9",
    "description": "파일, 폴더, 코드 삭제 시"
  },
  {
    "name": "✍️ Update",
    "color": "c5def5",
    "description": "파일, 폴더, 코드 수정 시"
  },

  {
    "name": "✅ Test",
    "color": "ccffc4",
    "description": "test 관련(storybook, jest 등)"
  },
  {
    "name": "D-0",
    "color": "c63d2f",
    "description": "코드 리뷰 요망 D-0 (작성자 직접 Merge 가능)"
  },
  {
    "name": "D-1",
    "color": "e25e3e",
    "description": "코드 리뷰 요망 D-1"
  },
  {
    "name": "D-2",
    "color": "ff9b50",
    "description": "코드 리뷰 요망 D-2"
  },
  {
    "name": "D-3",
    "color": "ffbb5c",
    "description": "코드 리뷰 요망 D-3"
  }
]


```