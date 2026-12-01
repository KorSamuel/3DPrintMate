# PrintMate

**내 출력을 기억하는 3D 프린팅 코치.** 사진 한 장으로 한 번 진단하고 끝나는 대신, 내 프린터·출력 기록·코칭 결과를 기억해 두고 문제가 생기면 **내 성공 기록과 같은 기종 해결 사례**를 근거로 원인을 찾아 줍니다. 웹 앱 프로토타입입니다.

**데모: https://korsamuel.github.io/3DPrintMate/**

| 문제 해결: 내 기록에서 찾은 근거 | 내 출력 기록 |
|---|---|
| ![문제 해결](printmate-assets/screenshots/diagnosis.webp) | ![출력 기록](printmate-assets/screenshots/print-log.webp) |

| PrintMate가 기억하는 나 | 관심사 맞춤 아이디어 |
|---|---|
| ![기억하는 나](printmate-assets/screenshots/memory.webp) | ![아이디어](printmate-assets/screenshots/ideas.webp) |

## PrintMate가 기억하는 것

모델을 다시 학습시키는 것이 아니라, 사용자의 맥락을 쌓아 두고 진단할 때 근거로 꺼내 씁니다. 모든 정보는 브라우저(localStorage)에만 저장됩니다.

| 무엇을 | 어떻게 모으나 | 어디에 쓰나 |
|---|---|---|
| 프린터·소재 | 온보딩에서 선택 | 진단 기준, 같은 기종 사례 |
| 출력 기록 (성공도 포함) | 출력할 때마다 사진·소재·노즐/베드/속도·성공/실패를 30초 기록 | 실패 시 같은 소재 **성공 평균과 설정 비교** |
| 관심사 ① 출력 목적 | 온보딩에서 직접 선택 (취미·시제품·판매·교육) | 아이디어·견적 기능 노출 |
| 관심사 ② 주로 만드는 것 | **출력 기록에서 자동 추정** | 자주 생기는 증상, 아이디어 추천 |
| 관심사 ③ 행동 신호 | 저장한 글·견적 저장 등 자동 감지 | 판매 관심 감지 → 예상 원가 표시 |
| 코칭 결과 | 수정 후 피드백 (해결/나아짐/그대로/악화) | 원인 순위 가중치 |

**관심사 맞춤 아이디어**는 "기발함" 대신 측정할 수 있는 조건으로 고릅니다: 재현 가능(파일·설정 공개) · 저장률 25% 이상 · 최근 2주 내 글 중 2가지 이상, 그리고 내 관심사와 맞는 순서.

> AI 진단은 규칙 기반 시연이며, 출력 기록 6건과 코칭 기록 2건은 예시 데이터로 채워져 있습니다.

## 실행

빌드 과정 없이 `printmate-app.html`을 브라우저로 열면 됩니다. 사진·로고·폰트는 `printmate-assets/` 폴더에서 불러옵니다.

## 이미지

커뮤니티 게시글과 문제 해결 증상 카드에 쓰는 사진은 `printmate-assets/` 폴더에 WebP(최대 720px)로 들어 있습니다.

- `spaghetti`, `underext`, `extruder`: 실제 출력물 사진
- 그 밖의 12장(`stringing-clips`, `gear-cube`, `brackets`, `abs-warp`, `first-layer`, `spiral-vase`, `layer-shift`, `asa-housing`, `tpu-tangle`, `thin-wall-gaps`, `heat-creep`, `tugboat`): ChatGPT로 생성한 이미지

로고(`printmate-logo.png`, `printmate-icon.png`)도 ChatGPT로 생성했습니다. 좌측 상단 로고를 누르면 대시보드로 이동합니다.

앱의 증상 카드에는 실제 사진은 "실제 사진", 생성 이미지는 "AI 생성 이미지"로 표시됩니다.

## 디자인

화면 스타일은 [DESIGN-nintendo-2001.md](DESIGN-nintendo-2001.md)(2001년 Nintendo.com 디자인 분석, [getdesign.md](https://getdesign.md/) 제공)를 기준으로 적용했습니다. 이전 버전은 [DESIGN-discord.md](DESIGN-discord.md)를 썼습니다.

## 폰트

모든 글자는 [나눔스퀘어 네오](https://hangeul.naver.com/font)(가변 폰트, 굵기 100–900)를 씁니다. `printmate-assets/fonts/NanumSquareNeo-Variable.woff2`는 원본 TTF를 웹용 woff2로 변환하면서 KS X 1001 한글 2,350자와 영문·기호만 남긴 파일입니다. 이 범위 밖의 글자는 시스템 한글 폰트로 표시됩니다. 나눔스퀘어 네오는 SIL 오픈 폰트 라이선스로 배포됩니다.
