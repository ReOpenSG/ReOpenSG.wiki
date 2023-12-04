# 👨‍👩‍👧‍👦 Project Management (PM)
▶️ 본 컨벤션은 프로젝트 매니지먼트 (PM)의 가이드를 제공합니다.
## WHY?
`PM 컨벤션을 따르는게 중요한 이유로는 기한 내에 납품해야하는 프로젝트의 관리를 위해 스크럼 마스터에게 현 상황을 보고하고 스크럼 마스터는 놓칠 수 있는 부분을 빠르게 캐치해주어 프로젝트 퀄리티를 높이는 데에 일조하는 데에 있습니다.`

## Caution 
- 이슈 생성은 `작업 도입 전`에 생성해줍니다. (VSCode를 통해 작업이 마무리되고 푸쉬한 후 이슈 생성시 이슈 해결에 든 시간을 계산하기 어렵고 스크럼 마스터가 관리하기 어려워집니다.)
- 한번에 여러 내용의 이슈를 `동시에 발행`할 수 있습니다.
- `제목`은 영문을 사용하지 않아도 좋으나 통일성을 위해 `말머리는 필수적으로 영문`을 이용해 줍니다. (외국계 취업할지 모르니까요.)
- 이슈를 잘 못 생성시 `삭제가 불가`하나 삭제 비슷하게 이슈를 `shut down` 시켜주는 방법을 글 마지막 부분에서 소개합니다.
- 이슈에 대한 내용은 최대한 상세히 적어야합니다. 제공되는 템플릿 중 이슈내용에는 제목을 설명하는 역할이 큽니다. 기대 결과에서 기능 수행 및 원하는 구현 방향을 명확히 제시해주세요.
- 사진은 필수적으로 넣으실 필요는 없으나 본문 내용에서 '이슈 내용' 과 '기대 결과'에서 쓸 말이 없거나 `설명이 어렵다면 꼭 첨부`해주세요. 추후 `구현이 불가한 부분`의 경우 협업 중인 다른 팀원에게서 도움 받을 수 있습니다.

## Procedure

### 1. New Issue
<img width="900" alt="Screenshot 2023-11-14 at 2 19 26 PM" src="https://github.com/ReOpenSG/OpenSG_Renewal/assets/101504272/d91429e2-8b19-4b94-830f-7d309a0b37b7">

### 1-1. Get started
<img width="900" alt="Screenshot 2023-11-14 at 2 20 31 PM" src="https://github.com/ReOpenSG/OpenSG_Renewal/assets/101504272/76b544f2-c7fc-4af2-b13b-8491c297cc8e">

### 1-2. 제목 과 내용 적기
<p style="color:red"> 기능요청 / 버그보고 유형을 확인하고 적어주세요.</p>

**제목의 말머리는 [Issue 유형] - 작업한 단위으로 통일합니다.** (ex: [Feat] - 캐러셀 컴포넌트 생성 / [Bug] - Solution 페이지 데이터 렌더링 오류)

<img width="900" alt="Screenshot 2023-11-23 at 5 07 00 PM" src="https://github.com/ReOpenSG/OpenSG_Renewal/assets/101504272/4af81e76-03f3-4782-86c9-3c513b1a6425">

### 1-3. 하위이슈 생성

작업할 issue의 단위가 크다면, 아래 사진과 같이 convert issue를 눌러 하위이슈를 생성합니다.

![Screenshot 2023-12-04 at 9 26 21 AM](https://github.com/ReOpenSG/ReOpenSG/assets/101504272/6cb6f9a4-abc1-4227-9d60-e9ffd33ed06c)

생성된 하위 issue는 issue 템플릿이 적용되지 않으므로, 아래와 같은 부분을 수정해야합니다.

<img width="1276" alt="Screenshot 2023-12-04 at 10 07 24 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/5edd3560-d9f0-422c-bc0e-aa4101e82802">


### 2. 마일스톤

<img width="1261" alt="Screenshot 2023-11-23 at 5 10 00 PM" src="https://github.com/ReOpenSG/OpenSG_Renewal/assets/101504272/1e4fc566-5ec0-48f7-88c0-f48311f02e9d">

### 2-1. 4가지 마일스톤 섹션

- 오른 쪽 창에서 총 4가지를 관리합니다. 
- 설정은 톱니바퀴는 눌러서 설정 가능합니다.

<img width="308" alt="스크린샷 2023-07-29 오후 7 20 27" src="https://github.com/enterEuid-project-4/js_enterEuid/assets/73214037/af5ae698-1a4c-45eb-bea2-eae64d638aba">


### 2-2. 이슈의 주인

- 이슈의 주인이 되는 (본 프로젝트에서는 본인) 사람을 체크해줍니다. 
- 기본적으로 스크럼 마스터가 되어 있으나 체크 해제해주세요. (본인 파트의 이슈일 경우)

<img width="333" alt="Screenshot 2023-12-04 at 9 38 49 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/e5db8337-0cc9-4176-96c3-d5f6081c228d">

### 2-3. Label

- 라벨을 달아줍니다. 해당하는 모든 항목에 체크해줍니다 . ex) css , html -> html에 tailwind css 수정 중일때

<img width="333" alt="Screenshot 2023-12-04 at 9 39 04 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/90b659dd-2b69-45ae-b0b6-9855add6b315">

### 2-4. 프로젝트 선택

- 본 이슈에 해당하는 프로젝트를 선택해줍니다.

<img width="347" alt="Screenshot 2023-12-04 at 9 39 11 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/6057448c-9e40-4e08-a5c3-e36811edd797">

### 2-5. 마일스톤 프로젝트 상세 일정 선택

- 몇 일 차에 진행할 프로젝트인지 선택해줍니다.
- 지나간 날짜의 프로젝트 선택지는 표시에 뜹니다.

<img width="338" alt="image" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/eb3c6a1d-8216-4a98-9cd1-b9a9460c85b5">


### 2-6. Submit New Issue (스크린 하단 버튼을 눌러주세요.)


### 3. 이슈 생성 후 관리

### 3-1. 이슈 확인

- 내가 생성한 이슈가 이슈탭에 뜹니다.
- 눌러 들어가 주세요

<img width="1244" alt="Screenshot 2023-12-04 at 9 55 21 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/a478fc2c-e806-46b3-89a6-f81b0bd52174">

### 3-2. 프로젝트 관리하기

<img width="1262" alt="Screenshot 2023-12-04 at 9 55 56 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/a05bb6de-7b3e-4c42-b48e-ef8490d82b84">

- 이슈 스크린의 오른쪽에 project에 섹션에 있는 아래 화살표를 눌러주세요.
- 3가지 모두 설정 할 필요는 없지만 빨간 색 표시는 모두 해주세요.

<img width="337" alt="Screenshot 2023-12-04 at 9 57 30 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/9f64c4cd-463f-4e78-bbb9-26d16252f60c">

#### Projects 내 Roadmap에서 해당 이슈의 `시작일`을 지정해주세요.
<img width="1084" alt="Screenshot 2023-12-04 at 10 13 03 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/e2954fdd-a42b-4a64-b834-65e3f57af778">

<img width="1265" alt="Screenshot 2023-12-04 at 10 13 17 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/7e59c8ce-9c4a-4893-ada8-8b2073025e9d">


#### + Staus 를 누르시면 현재 진행 상황을 넣어주실 수 있습니다. Todo(할 일), In Process(진행 중), Done(이슈 종료)

<img width="477" alt="Screenshot 2023-12-04 at 9 57 24 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/3183b97e-a0e5-4b7e-bda5-8c7c1b284a46">

#### 생성된 내 이슈 프로젝트 마일스톤 내에서의 모습 

<img width="1435" alt="Screenshot 2023-12-04 at 9 58 38 AM" src="https://github.com/ReOpenSG/ReOpenSG/assets/101504272/2ca3b834-8694-4d99-a512-b0c0e956a00a">





## 4.Issue Closed

- 생성한 이슈가 끝나면 이슈를 마감해 주어야합니다.
- 다시 내가 생성한 이슈에 들어와서
- 하단의 close를 눌러주세요 

<img width="912" alt="스크린샷 2023-07-29 오후 7 24 59" src="https://github.com/enterEuid-project-4/js_enterEuid/assets/73214037/be8e1e19-b656-4718-8b7d-a1549b3ff6b1">

## 5. 이슈 생성 실수

- 생성된 이슈는 삭제가 불가합니다.
- 이럴때는 이슈를 Shut down 해주세요
- 이슈 마감때와 마찬가지로 이슈 스크린의 하단에서 `Closed` 옆의 화살표를 눌러서 `Closed as not planned` 를 누르면 끝

<img width="912" alt="스크린샷 2023-07-29 오후 8 27 42" src="https://github.com/enterEuid-project-4/js_enterEuid/assets/73214037/b2bbc805-2f52-4524-87e1-c7eede65d180">


