<p align="center">
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/cover/cover-mobile.svg">
    <img src="assets/cover/cover.svg" width="1280" alt="도마도 월드 표지. 짙은 차콜 바탕에 ‘걸으며 발견하는 픽셀 마을 포트폴리오’라고 적혀 있고, 저택과 풍차, 텃밭, 폭포가 놓인 픽셀 마을이 정면에서 잠시 멈췄다가 두 바퀴 도는 것을 되풀이합니다.">
  </picture>
</p>

# DOMADO WORLD

> **픽셀 마을을 걸으며 주민을 만나고, 건물마다 들러 한 개발자의 소개와 프로젝트를 발견할 수 있습니다.**

<br>

도마도 월드는 걸으며 읽는 웹 포트폴리오입니다.<br>
컴퓨터와 휴대폰 브라우저에서 바로 열리고, 게임을 하지 않고 내용만 볼 수도 있습니다.<br>
기획부터 설계, 개발, 배포까지 담당하였습니다.

<br>

[마을 들어가기 ↗](https://domado.me) · [포트폴리오만 보기 ↗](https://domado.me/portfolio)

<br>

**▎[마을에 오면 이렇게 둘러봐요](#--마을에-오면-이렇게-둘러봐요)**

- [마을에 들어설 때](#마을에-들어설-때) · 여덟 가지 흔적을 찾아 걷기
- [주민에게 말을 걸 때](#주민에게-말을-걸-때) · 귀띔을 따라가고 AI에게 물어보기
- [건물 앞에 섰을 때](#건물-앞에-섰을-때) · 소개와 기술, 프로젝트 펼쳐 보기
- [검을 받았을 때](#검을-받았을-때) · 전초기지에서 해골과 겨루기
- [해가 질 때](#해가-질-때) · 3분 만에 저무는 하루 보기
- [휴대폰으로 들렀을 때](#휴대폰으로-들렀을-때) · 가로는 마을, 세로는 카드로 보기
- [시간이 없을 때](#시간이-없을-때) · 게임 없이 포트폴리오만 보기

<br>

**▎[설계와 성능 개선](#-설계와-성능-개선-)**

- [메뉴를 마을로 바꾸기](#메뉴를-마을로-바꾸기) · 아이콘을 누르는 대신 그곳으로 걸어가기
- [게임 엔진 없이 만들기](#게임-엔진-없이-만들기) · 앞뒤 가리기와 부딪힘, 하루의 시간까지 직접 만들기
- [게임을 고르기 전에는 게임을 띄우지 않기](#게임을-고르기-전에는-게임을-띄우지-않기) · 첫 화면에서 받는 파일 **129개 → 11개**
- [휴대폰 첫 화면 가볍게 하기](#휴대폰-첫-화면-가볍게-하기) · 받는 양 **1.60MB → 439KB**
- [가려진 마을은 다시 그리지 않기](#가려진-마을은-다시-그리지-않기) · 화면 한 번에 그리는 그림 **180장 → 1장**
- [화면 주사율이 달라도 고르게 걷기](#화면-주사율이-달라도-고르게-걷기) · 마을을 그리는 간격을 일정하게
- [게임과 화면이 할 일 나누기](#게임과-화면이-할-일-나누기) · 걸을 때마다 메뉴까지 다시 계산하지 않기
- [주소창이 펼쳐져도 메뉴가 잘리지 않게 하기](#주소창이-펼쳐져도-메뉴가-잘리지-않게-하기) · 화면 높이가 **390px → 290px**로 낮아져도 다 보이기

<br>

**▎[만든 사람과 사용한 기술](#만든-사람과-사용한-기술)**

<br>

<h1 align="center"> 🍅 마을에 오면 이렇게 둘러봐요.</h1>

<p align="center">길드에서 풍차까지, 영상으로 먼저 둘러보세요.</p>

https://github.com/user-attachments/assets/77175571-7395-488a-91dc-3592e427e378

<br>

<p align="center">처음 온 방문자가 되어, 마을에 흩어진 기록을 하나씩 찾아보세요.</p>

<br>

## ▎마을에 들어설 때

<a href="https://domado.me"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/arrive.webp" width="100%"><img align="right" src="assets/scenes/arrive.webp" width="340" alt="마을에 처음 들어가면 펼쳐지는 두루마리. 메인 퀘스트 ‘낯선 개발자의 마을’ 아래에 탐험 목표 ‘개발의 흔적 살펴보기 0 / 8’과 탐험 시작 버튼이 있습니다."></picture></a>

첫 화면에서 **마을 탐험하기**를 누르면 두루마리가 펼쳐집니다.

**“한 개발자의 기록이 깃든 작은 마을에 도착했습니다.”**

여기서 할 일은 하나입니다.<br>
마을에 남은 개발의 흔적 여덟 가지를 찾아보세요.<br>
처음 왔다면 걷는 방법부터 짧게 알려 줍니다.

방향키나 `WASD`로 걷고, 궁금한 곳 앞에서 `SPACE`를 누르면 됩니다.<br>
하나를 볼 때마다 퀘스트 카드의 숫자가 **0 / 8**에서 하나씩 올라갑니다.

[마을 들어가기 ↗](https://domado.me)

<br clear="all">

## ▎주민에게 말을 걸 때

<a href="https://domado.me"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/talk.webp" width="100%"><img align="right" src="assets/scenes/talk.webp" width="340" alt="주민과 나눈 대화 세 장면. 위에서는 분수 앞의 칸이 ‘마을 텃밭 가는 길에 해골 장교가 있다던데···’라고 귀띔하고, 가운데에서는 기술 텃밭 옆 돌계단의 스켈레톤 장교가 ‘끊임없이 휘둘러야 실력이 늘더군. 같이 휘두를 텐가?’라고 묻습니다. 아래는 관리자 토마토와 나눈 대화로, ‘도마도는 어떤 프로젝트를 만들었나요?’라고 묻자 도마도 월드와 teum, 피싱 신호등, NIHON을 소개합니다."></picture></a>

마을 길을 오가는 **칸**에게 말을 걸면 이렇게 귀띔합니다.

**“마을 텃밭 가는 길에 해골 장교가 있다던데···”**

텃밭 옆 돌계단으로 가 보세요.<br>
정말로 투구를 쓴 해골이 혼자 칼을 휘두르고 있습니다.

**“끊임없이 휘둘러야 실력이 늘더군. 같이 휘두를 텐가?”**

마을 관리자는 길을 어슬렁거리는 말, **토마토**입니다.<br>
궁금한 것을 적으면 AI가 답합니다.

**“도마도는 어떤 프로젝트를 만들었나요?”**

이렇게 물으면 teum과 피싱 신호등, NIHON 같은 프로젝트를 소개합니다.

길 위의 **생쥐**는 다녀간 사람들이 한 줄씩 남기는 방명록을 맡고 있습니다.<br>
방명록은 지금 무료 데이터베이스 한도 때문에 막혀 있습니다.

[칸 만나러 가기 ↗](https://domado.me) · [어디에 누가 있는지 보기](docs/DETAILS.md#마을에서-만나는-곳과-주민)

<br clear="all">

## ▎건물 앞에 섰을 때

<a href="https://domado.me"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/building.webp" width="100%"><img align="right" src="assets/scenes/building.webp" width="340" alt="풍차 앞에 서자 뜬 말풍선 ‘SPACE 조사하기’와, 누르면 열리는 프로젝트 창. 창에는 ‘문제에서 결과까지, 프로젝트의 흐름을 소개합니다.’라는 제목 아래 첫 번째 프로젝트가 보입니다."></picture></a>

풍차 앞에 서면 머리 위로 말풍선이 뜹니다.<br>
**SPACE 조사하기**

누르면 창이 열리고 지금까지 만든 프로젝트 열 개가 나옵니다.<br>
무엇을 만들고 어떤 기술을 썼는지 읽어 보세요.<br>
더 궁금하면 카드를 누르세요.<br>
만든 과정을 적은 글이 새 탭으로 열립니다.

다른 건물에도 저마다 보여 줄 것이 있습니다.

- **개발자 길드** · 어떤 개발자인지
- **기술 텃밭** · 그동안 익힌 기술
- **코드 대장간** · GitHub에 공개한 기록
- **저택** · 위에서 아래로 읽는 포트폴리오

걷기가 번거로우면 화면 위 메뉴에서 바로 열어도 됩니다.

[풍차로 걸어가기 ↗](https://domado.me)

<br clear="all">

## ▎검을 받았을 때

<a href="https://domado.me"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/sword.webp" width="100%"><img align="right" src="assets/scenes/sword.webp" width="340" alt="위에서는 시장의 대장장이 망치가 ‘좋은 칼은 말보다 손끝으로 증명하는 법이지. 한번 들어보겠나?’라고 묻고 좋아요와 아니요가 나옵니다. 아래에서는 주인공이 전초기지에서 해골들 사이로 검을 휘두릅니다."></picture></a>

시장에서 대장장이 **망치**가 칼을 내밉니다.

**“좋은 칼은 말보다 손끝으로 증명하는 법이지. 한번 들어보겠나?”**

**좋아요**를 고르면 검을 받습니다.<br>
그대로 동쪽 사다리를 내려가면 전초기지입니다.

해골 넷과 슬라임, 폭탄버섯이 기다리고 있습니다.<br>
`SPACE`로 검을 휘둘러 세 번 맞히면 쓰러지고 10초 뒤에 다시 나타납니다.

싸우고 싶지 않다면 빈손으로 내려가세요.<br>
검이 없으면 아무도 덤비지 않습니다.

[검 받으러 가기 ↗](https://domado.me)

<br clear="all">

## ▎해가 질 때

<a href="https://domado.me"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/evening.webp" width="100%"><img align="right" src="assets/scenes/evening.webp" width="340" alt="같은 텃밭의 하루. 아침에는 싹만 있던 밭이 노을 질 때는 옥수수와 고추로 가득하고, 밤에는 어두워집니다. 오른쪽 위 작은 창에는 해, 지는 해, 달이 차례로 보입니다."></picture></a>

이 마을의 하루는 3분입니다.<br>
아침 8시에 출발해 1분 남짓 걸으면 노을이 집니다.<br>
20초 남짓 더 지나면 밤이 됩니다.

그사이 텃밭도 자랍니다.<br>
옥수수와 고추가 싹에서 줄기, 꽃, 열매로 바뀝니다.<br>
해가 다시 뜨면 새싹부터 시작합니다.

화면 위 작은 창에서는 해와 달이 지나갑니다.<br>
농부 옆에 서서 하루를 지켜봐도 좋습니다.

[텃밭으로 걸어가기 ↗](https://domado.me)

<br clear="all">

## ▎휴대폰으로 들렀을 때

<a href="https://domado.me"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/phone.webp" width="100%"><img align="right" src="assets/scenes/phone.webp" width="340" alt="휴대폰으로 본 도마도 월드. 위는 가로 화면의 마을로, 왼쪽에 조이스틱과 오른쪽에 돋보기 버튼이 있습니다. 아래는 세로 화면으로, 카드 여덟 장이 놓인 홈과 그 카드로 연 프로젝트 창입니다."></picture></a>

휴대폰을 가로로 들면 같은 마을이 열립니다.<br>
왼쪽 조이스틱으로 걷습니다.<br>
오른쪽 버튼 하나로 말을 걸고 검을 휘두릅니다.

한 손으로 보고 있다면 세로로 두세요.<br>
**세로 모드로 보기**를 누르면 기록이 카드 여덟 장으로 모입니다.<br>
카드를 누르면 걷지 않고도 같은 내용이 열립니다.

[휴대폰에서 열기 ↗](https://domado.me)

<br clear="all">

## ▎시간이 없을 때

<a href="https://domado.me/portfolio"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/portfolio.webp" width="100%"><img align="right" src="assets/scenes/portfolio.webp" width="340" alt="게임 없이 보는 포트폴리오. 검은 바탕에 은빛 물결이 흐르는 첫 화면과, 소개·기준과 역량·프로젝트 세 개·연락으로 이어지는 목차, 두 번째 프로젝트 ‘Edge 데이터 스트림을 실시간 관제로 연결했습니다.’가 보입니다."></picture></a>

봐야 할 이력서가 쌓여 있다면 게임은 건너뛰어도 됩니다.

첫 화면에서 **포트폴리오 보기**를 누르세요.<br>
위에서 아래로 읽는 포트폴리오가 열립니다.<br>
소개와 일하는 기준, 대표 프로젝트 세 개, 연락할 곳이 차례로 이어집니다.

이 화면에는 따로 주소가 있어서 동료에게 링크만 보내도 바로 열립니다.

[포트폴리오만 보기 ↗](https://domado.me/portfolio)

<br clear="all">

## ▎들어가기 전에 알아 둘 것

<table>
  <tr><th align="left" nowrap>필요한 것</th><td>컴퓨터나 휴대폰의 최신 브라우저만 있으면 됩니다.<br>설치와 로그인이 필요 없고 무료입니다.</td></tr>
  <tr><th align="left" nowrap>걷는 방법</th><td>컴퓨터는 방향키나 <code>WASD</code>로 걷고 <code>SPACE</code>로 살펴봅니다.<br>휴대폰은 가로로 들고 조이스틱과 버튼을 씁니다.</td></tr>
  <tr><th align="left" nowrap>소리</th><td>장소마다 음악이 나옵니다.<br>음악을 끄는 버튼은 없으니 조용한 곳에서는 기기의 소리를 줄여 주세요.</td></tr>
  <tr><th align="left" nowrap>찾은 기록</th><td>저장하지 않습니다.<br>새로 고치면 퀘스트가 처음부터 시작됩니다.</td></tr>
  <tr><th align="left" nowrap>AI와 나눈 말</th><td>답을 만들려고 적은 내용을 Google의 Gemini로 보냅니다.<br>개인정보는 적지 마세요.</td></tr>
  <tr><th align="left" nowrap>개인정보</th><td>우편함에 적은 편지는 EmailJS를 거쳐 전해집니다.<br>방문 통계는 Vercel로 모읍니다.</td></tr>
  <tr><th align="left" nowrap>방명록</th><td>다녀간 사람들이 한 줄씩 남기는 곳입니다.<br>지금은 무료 데이터베이스 한도 때문에 글을 읽거나 남길 수 없습니다.</td></tr>
</table>

<br>

## ▎마을 한눈에 보기

지도에서 가고 싶은 곳을 먼저 골라도 좋습니다.<br>
칸과 말, 생쥐는 길을 따라 돌아다니니, 표시한 곳에 없다면 둘레를 살펴보세요.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/village-map-mobile.svg">
    <img src="assets/diagrams/village-map.svg" width="1280" alt="도마도 마을 전체 지도. 왼쪽 위 저택에서 포트폴리오, 가운데 개발자 길드에서 소개, 풍차에서 프로젝트, 오른쪽 위 기술 텃밭에서 기술 스택, 오른쪽 코드 대장간에서 GitHub, 분수 왼쪽 우편함에서 연락하기를 만나고, 관리자 말과는 AI로 대화합니다. 분수 앞 길의 생쥐는 방명록을 맡고 있습니다. 마을 길의 칸은 해골 장교를 귀띔하고, 해골 장교는 텃밭 옆 돌계단에 서 있습니다. 왼쪽 시장의 대장장이 망치는 검을 건네고, 오른쪽 아래 전초기지에서는 전투가 벌어집니다.">
  </picture>
</p>

<details>
<summary>실제 화면 여섯 장 펼쳐 보기</summary>

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/screens-mobile.svg">
    <img src="assets/diagrams/screens.svg" width="1280" alt="도마도 월드의 실제 화면 여섯 장. 첫 화면: 마을을 걸을지, 포트폴리오만 볼지 고릅니다. 마을: 위쪽 메뉴에서 바로 골라 볼 수도 있습니다. 기술 스택: 요청이 들어와 응답이 나가는 순서로 정리했습니다. GitHub: 직접 만든 것과 공개한 기록을 모았습니다. 휴대폰의 전체 지도: 왼쪽 위 지도 버튼으로 내 위치를 찾습니다. 밤의 마을: 3분이면 하루가 지나 다시 아침이 됩니다.">
  </picture>
</p>

</details>

[마을에서 만나는 곳과 주민](docs/DETAILS.md#마을에서-만나는-곳과-주민) · [컴퓨터와 휴대폰 조작법](docs/DETAILS.md#컴퓨터와-휴대폰-조작법)

<br>

<h1 align="center">〔 설계와 성능 개선 〕</h1>

<p align="center">프로젝트와 기술만 정리해서는 제가 어떤 사람인지 보여 주기 어려웠습니다.<br>그래서 좋아하는 레트로 게임처럼, 걸어 다니며 저를 알아 가는 공간을 만들었습니다.<br>숫자를 잰 방법은 <a href="docs/VALIDATION.md">측정·검증 기록</a>에 있습니다.</p>

<br>

## ▎메뉴를 마을로 바꾸기

첫 버전은 옛날 컴퓨터 화면처럼 꾸민 웹사이트였습니다.<br>
부팅 화면이 나오고, 아이콘을 누르면 끌어서 옮길 수 있는 창이 열렸습니다.<br>
겉모습은 달라도 아이콘을 눌러 목록을 읽는 방식은 여느 포트폴리오와 같았습니다.<br>
제가 바란 것은 돌아다니며 하나씩 발견하는 포트폴리오였습니다.

그래서 메뉴에 있던 항목을 마을의 장소로 옮겼습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/menu-to-village-mobile.svg">
    <img src="assets/diagrams/menu-to-village.svg" width="1280" alt="첫 버전의 바탕 화면 아이콘과 지금 마을의 장소를 짝지은 그림. About Me는 개발자 길드가 되어 소개를, Projects는 풍차가 되어 프로젝트를, Skills는 기술 텃밭이 되어 기술 스택을, Github는 코드 대장간이 되어 GitHub를 보여 줍니다. Contact는 우편함이 되고, AI Chat은 마을 길에서 만나는 말이 되어 AI와 대화합니다.">
  </picture>
</p>

장소는 하는 일이 떠오르도록 골랐습니다.<br>
기술은 심고 가꾸는 텃밭에, 코드는 두드려 만드는 대장간에, 연락은 우편함에 두었습니다.<br>
풍차처럼 이름만으로 알기 어려운 곳에는 ‘프로젝트’라는 이름표를 달았습니다.

대신 원하는 내용까지 가는 데 시간이 더 걸립니다.<br>
그래서 화면 위 메뉴와 게임 없이 보는 길을 함께 두었습니다.

[첫 버전에서 달라진 것](docs/DETAILS.md#첫-버전에서-마을로)

<br>

## ▎게임 엔진 없이 만들기

이 마을에 필요한 것은 화면 한 장과 걷기, 대화, 가벼운 전투입니다.<br>
게임 엔진을 들이면 쓰지 않는 기능까지 배우고 관리해야 합니다.<br>
그래서 필요한 만큼만 브라우저의 캔버스 위에 직접 만들었습니다.

| 게임 엔진이 해 주는 일 | 도마도 월드에서 한 방법 |
| --- | --- |
| 앞뒤 가리기 | 발이 놓인 높이로 순서를 정해, 나무 뒤로 가면 나무에 가려집니다. |
| 부딪힘 | 건물과 울타리를 네모로 나눠 두고, 겹치면 멈춥니다. |
| 시간 | 3분짜리 하루 하나로 하늘과 빛, 작물을 함께 바꿉니다. |
| 화면 따라가기 | 가로로 든 휴대폰에서는 마을이 화면보다 커서, 보이는 곳이 주인공을 따라 위아래로 옮겨 갑니다. |

직접 만들다 보니 엉뚱한 일도 생겼습니다.<br>
어느 날 주민 **칸**이 대장간 문 앞에서 좌우로만 왔다 갔다 하고 있었습니다.<br>
막히면 곧장 뒤로 돌아서게 해 둔 탓에, 좁은 문 앞에서 나오는 길을 찾지 못한 것입니다.<br>
이제 주민은 막히면 옆길부터 살핍니다.

첫 화면에서 받는 코드는 압축해서 124KB입니다.<br>
화면을 그리는 React와 게임 코드가 모두 들어 있습니다.

그래서 포트폴리오만 보는 사람도 게임 코드까지 함께 받습니다.<br>
다음 할 일은 둘을 나누어, 마을을 고른 사람만 게임 코드를 받게 하는 것입니다.

[그리는 순서와 부딪힘](docs/DETAILS.md#마을-한-장을-그리는-순서) · [문 앞에 낀 주민 풀어 주기](docs/DETAILS.md#문-앞에-낀-주민-풀어-주기) · [코드 크기](docs/VALIDATION.md#받는-코드의-크기)

<br>

## ▎게임을 고르기 전에는 게임을 띄우지 않기

마을에 들어가지 않고 포트폴리오만 읽고 나가는 방문자도 있습니다.<br>
그런데 첫 화면 뒤에서는 아직 고르지도 않은 게임이 미리 켜지고 있었습니다.<br>
그동안 컴퓨터 화면이 잠깐 멈췄습니다.

이제 첫 화면에는 마을을 담은 그림 한 장만 깔아 둡니다.<br>
게임은 **마을 탐험하기**를 누른 뒤에 켭니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/first-files-mobile.svg">
    <img src="assets/diagrams/first-files.svg" width="1280" alt="컴퓨터에서 첫 화면만 열었을 때 받는 파일은 129개에서 11개로 줄었습니다. 기존에는 마을에서 쓸 게임 그림 118개까지 함께 받았고, 지금은 마을을 고른 뒤에 받습니다. 지금 받는 11개는 문서와 스타일, 코드가 하나씩, 그림 4개, 글꼴 3개, 음악 하나입니다. 로컬 Chrome의 1350×940 화면에서 다섯 번 재었고, 다섯 번 모두 같았습니다.">
  </picture>
</p>

첫 화면에서 받는 파일은 **129개에서 11개로** 줄었습니다.<br>
빠진 118개는 모두 마을에서 쓰는 게임 그림입니다.

화면이 멈춰 있던 시간도 860ms에서 0ms가 됐습니다.<br>
운영 사이트를 Google PageSpeed Insights로 고치기 전에 한 번, 고친 뒤에 두 번 잰 값입니다.

마을을 고르면 ‘마을의 지도를 펼치는 중’으로 시작하는 준비 화면이 2.8초 동안 나옵니다.<br>
기존에도 같은 시간 동안 나오던 화면이고, 이제는 그 뒤에서 게임을 준비합니다.

[파일을 센 방법과 멈춘 시간](docs/VALIDATION.md#게임을-고르기-전의-첫-화면)

<br>

## ▎휴대폰 첫 화면 가볍게 하기

휴대폰에서 첫 화면을 열면 큰 제목 **DOMADO**가 한참 뒤에야 떴습니다.<br>
제목에 쓸 글꼴을 모두 받을 때까지 기다렸기 때문입니다.<br>
첫 화면에는 글이 몇 줄뿐인데, 한글 11,172자가 든 글꼴을 세 개나 받고 있었습니다.

그래서 첫 화면에 나오는 178자만 담은 글꼴을 따로 만들었습니다.<br>
바깥 서버에서 받던 첫 화면 글꼴도 이제 이 사이트에서 바로 받습니다.<br>
마을 그림도 픽셀 하나 바꾸지 않고 다시 압축했습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/first-screen-mobile.svg">
    <img src="assets/diagrams/first-screen.svg" width="1280" alt="휴대폰에서 첫 화면을 열 때 받는 양은 1.60MB에서 439KB로 줄었습니다. 글꼴은 1,103KB에서 81KB로, 마을 그림은 333KB에서 183KB로 줄었고 나머지는 168KB와 174KB로 비슷합니다. 첫 화면에 쓰는 178자를 늘어놓은 글자판에서 ‘도마도 마을에서 귀하를 기다리고 있습니다.’에 나오는 글자가 켜집니다. 큰 제목이 뜨기까지는 6.3초에서 3.3초로 줄었고, 첫 글자가 뜨기까지는 2.1초와 2.2초로 비슷합니다.">
  </picture>
</p>

첫 화면을 열 때 받는 양은 **1.60MB에서 439KB로** 줄었습니다.<br>
큰 제목이 뜨기까지 걸린 시간은 6.3초에서 3.3초가 됐습니다.<br>
로컬 Chrome에서 휴대폰 화면과 느린 통신을 흉내 내 다섯 번씩 잰 중앙값입니다.

제목보다 먼저 뜨는 작은 글자는 2.1초와 2.2초로 거의 그대로입니다.<br>
첫 화면의 문구를 바꿀 때는 글꼴도 다시 만들어야 합니다.

[측정 조건과 항목별 크기](docs/VALIDATION.md#휴대폰-첫-화면)

<br>

## ▎가려진 마을은 다시 그리지 않기

건물 앞에서 창을 열면 마을은 창 뒤에서 멈춥니다.<br>
그런데 멈춘 마을도 1초에 수십 번씩 처음부터 다시 그리고 있었습니다.<br>
한 번 그릴 때마다 나무와 지붕, 주민까지 그림 180장을 겹쳤습니다.

이제는 창이 열리는 순간의 마을을 사진처럼 한 장 남겨 둡니다.<br>
컴퓨터에서는 그 장면을 그대로 두고, 휴대폰에서는 남겨 둔 한 장만 다시 붙입니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/hidden-village-mobile.svg">
    <img src="assets/diagrams/hidden-village.svg" width="1280" alt="창 뒤에 멈춰 있는 마을을 그리는 방법. 기존에는 마을을 이루는 그림 180장을 매번 다시 그렸고, 지금은 창이 열릴 때 찍어 둔 한 장만 붙입니다. 휴대폰 화면에서 2초 동안 그린 횟수는 21,780번에서 121번으로, 컴퓨터에서는 16,920번에서 0번으로 줄었습니다. 휴대폰 화면에서 스크립트가 일한 시간은 34.2ms에서 5.0ms로 줄었습니다. 로컬 Chrome에서 기술 스택 창을 열고 다섯 번 잰 중앙값입니다.">
  </picture>
</p>

휴대폰 화면에서 한 번에 그리는 그림은 **180장에서 1장으로** 줄었습니다.<br>
창을 열어 둔 2초 동안 세면 21,780번이 121번이 됩니다.<br>
로컬 Chrome에서 고치기 전과 지금을 다섯 번씩 잰 중앙값입니다.

휴대폰도 0번으로 줄일 수 있지만 한 장은 계속 붙입니다.<br>
그리는 횟수를 줄여 봤을 때, 창을 닫고 돌아온 마을에 검은 네모가 생긴 적이 있기 때문입니다.

[화면 크기별 결과](docs/VALIDATION.md#창-뒤에-가려진-마을)

<br>

## ▎화면 주사율이 달라도 고르게 걷기

요즘 휴대폰은 화면이 1초에 90번, 120번씩 바뀝니다.<br>
그런 휴대폰에서 마을을 걸으면 걸음이 조금씩 떨렸습니다.<br>
흘러간 시간만 보고 그릴 때를 정하다 보니, 1초에 120번 바뀌는 화면에서도 가끔 간격이 25ms로 벌어졌습니다.

그래서 화면이 바뀐 횟수를 셉니다.<br>
1초에 120번 바뀌는 화면이라면 두 번마다 한 번씩, 늘 같은 간격으로 그립니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/steady-steps-mobile.svg">
    <img src="assets/diagrams/steady-steps.svg" width="1280" alt="화면이 1초에 120번 바뀌는 휴대폰에서 돌다리를 걷는 주인공을 그리는 순간. 기존에는 16.7ms 간격 사이에 가끔 25ms가 끼어 걸음이 떨렸고, 지금은 늘 16.7ms 간격이라 걸음이 고릅니다. 1초에 그리는 횟수는 60Hz에서 60번, 90Hz에서 45번, 120Hz에서 60번, 144Hz에서 48번입니다.">
  </picture>
</p>

120Hz 모바일 화면에서 10초 동안 걸었을 때, 간격이 20ms를 넘은 일은 22번에서 0번이 됐습니다.

1초에 그리는 횟수가 늘어난 것은 아닙니다.<br>
더 자주 그리기보다 고르게 그리는 쪽을 골랐습니다.<br>
컴퓨터에서는 브라우저가 정한 간격을 그대로 따릅니다.

[주사율마다 그리는 횟수](docs/VALIDATION.md#고르게-걷기)

<br>

## ▎게임과 화면이 할 일 나누기

주인공이 한 걸음 옮길 때마다 메뉴와 퀘스트까지 다시 계산하면 휴대폰이 할 일이 그만큼 늘어납니다.<br>
그래서 화면을 두 층으로 나눴습니다.

- **마을** · 주인공과 주민, 적을 움직이고 캔버스에 그리기
- **화면 요소** · 메뉴와 창, 퀘스트를 보여 주고 무엇을 발견했는지 기억하기

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/two-layers-mobile.svg">
    <img src="assets/diagrams/two-layers.svg" width="1280" alt="도마도 월드의 화면을 두 층으로 떼어 놓은 그림. 위층은 React가 그리는 메뉴와 창, 퀘스트, 이름표이고, 아래층은 캔버스에 그린 마을입니다. 게임은 주인공이 건물 앞에 서거나 떠날 때만 위층에 알리고, 위층은 창이 열리면 게임에 멈추라고 알립니다.">
  </picture>
</p>

마을은 1초에 수십 번 다시 그려집니다.<br>
하지만 화면 요소에는 주인공이 건물이나 주민 앞에 서거나 떠날 때만 알립니다.<br>
말풍선도 그때만 나타났다 사라집니다.<br>
창이 열리면 화면 요소가 마을을 멈추고, 창을 닫으면 서 있던 자리에서 이어집니다.

대신 두 층의 자리가 어긋나지 않게 맞춰야 합니다.<br>
이름표와 말풍선은 화면 크기가 바뀔 때마다 마을의 배율에 맞춰 다시 놓습니다.

[두 층이 주고받는 것](docs/DETAILS.md#마을과-화면-요소가-주고받는-것)

<br>

## ▎주소창이 펼쳐져도 메뉴가 잘리지 않게 하기

아이폰을 가로로 들고 Safari로 열면, 주소창이 펼쳐질 때 화면이 그만큼 낮아집니다.<br>
첫 화면의 제목은 위로 밀리고 아래쪽 버튼은 바닥에 걸렸습니다.<br>
컴퓨터에서 휴대폰 크기로 줄여 볼 때는 주소창이 없어 놓쳤던 문제입니다.

그래서 기기의 화면 높이 대신 지금 보이는 높이에 맞춥니다.<br>
그 높이가 340px 이하로 낮아지면 버튼은 52px에서 44px로, 버튼 사이는 10px에서 6px로 줄입니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/safari-bar-mobile.svg">
    <img src="assets/diagrams/safari-bar.svg" width="1280" alt="아이폰을 가로로 들고 Safari로 연 첫 화면을 Chrome에서 재현한 모습. 주소창이 펼쳐진 만큼 화면 높이를 390px에서 290px로 낮췄습니다. 따로 맞추지 않으면 위쪽 글이 잘리고 두 번째 버튼이 바닥에 걸립니다. 지금은 버튼 높이를 52px에서 44px로, 버튼 사이를 10px에서 6px로 줄여 위로 31px, 아래로 35px이 남습니다.">
  </picture>
</p>

화면 높이가 **390px에서 290px로** 낮아져도 제목과 두 버튼이 모두 들어옵니다.<br>
화면이 충분히 높을 때는 원래 크기를 그대로 씁니다.<br>
문제는 iPhone 17 Pro에서 찾았고, 고친 모습은 Chrome에서 화면 높이를 290px로 낮춰 확인했습니다.

[높이마다 남는 자리](docs/VALIDATION.md#아이폰-주소창과-첫-화면)

<br>

## ▎만든 사람과 사용한 기술

<table>
  <tr><th align="left" nowrap>만든 사람</th><td>박건호 · <a href="https://domado-project.site/">DOMADO PROJECT ↗</a> · <a href="https://github.com/DO-MADO">GitHub ↗</a></td></tr>
  <tr><th align="left" nowrap>맡은 일</th><td>기획, 마을 설계, 화면과 게임 개발, 배포(1인 제작, 2025년 11월 시작)</td></tr>
  <tr><th align="left" nowrap>화면</th><td>React 19, TypeScript, Vite 6</td></tr>
  <tr><th align="left" nowrap>게임</th><td>Canvas 2D, Web Audio API</td></tr>
  <tr><th align="left" nowrap>서버</th><td>Vercel, Google Gemini API, Supabase, EmailJS</td></tr>
  <tr><th align="left" nowrap>그림과 음악</th><td>픽셀 그림은 구매한 Cute Fantasy by Kenmi를 라이선스 범위에서 썼습니다.<br>음악과 글꼴까지 모든 출처는 <a href="NOTICE.md">NOTICE</a>에 있습니다.</td></tr>
</table>

이 저장소에는 서비스 소개와 설계 결정, 측정 기록을 공개합니다.<br>
소스 코드는 비공개 저장소에서 관리합니다.

[기능과 설계 자세히 보기](docs/DETAILS.md) · [측정·검증 기록](docs/VALIDATION.md)

<br>

**[마을 들어가기 ↗](https://domado.me)** · [포트폴리오만 보기 ↗](https://domado.me/portfolio) · [맨 위로](#domado-world)
