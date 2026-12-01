# PrintMate

3D 프린팅 사용자를 위한 웹 앱 프로토타입입니다. 커뮤니티, 출력 문제 해결, 원가 계산, 출력 준비 화면으로 구성되어 있습니다.

## 실행

빌드 과정 없이 `printmate-app.html`을 브라우저로 열면 됩니다. 사진은 `printmate-assets/` 폴더에서 불러옵니다.

## 이미지

커뮤니티 게시글과 문제 해결 증상 카드에 쓰는 사진은 `printmate-assets/` 폴더에 있습니다.

- `spaghetti.jpg`, `underext.jpg`, `extruder.jpg`: 실제 출력물 사진
- 그 밖의 12장(`stringing-clips.jpg`, `gear-cube.jpg`, `brackets.jpg`, `abs-warp.jpg`, `first-layer.jpg`, `spiral-vase.jpg`, `layer-shift.jpg`, `asa-housing.jpg`, `tpu-tangle.jpg`, `thin-wall-gaps.jpg`, `heat-creep.jpg`, `tugboat.jpg`): ChatGPT로 생성한 이미지

로고(`printmate-logo.png`, `printmate-icon.png`)도 ChatGPT로 생성했습니다. 좌측 상단 로고를 누르면 대시보드로 이동합니다.

앱의 증상 카드에는 실제 사진은 "실제 사진", 생성 이미지는 "AI 생성 이미지"로 표시됩니다.

## 디자인

화면 스타일은 [DESIGN-nintendo-2001.md](DESIGN-nintendo-2001.md)(2001년 Nintendo.com 디자인 분석, [getdesign.md](https://getdesign.md/) 제공)를 기준으로 적용했습니다. 이전 버전은 [DESIGN-discord.md](DESIGN-discord.md)를 썼습니다.

## 폰트

모든 글자는 [나눔스퀘어 네오](https://hangeul.naver.com/font)(가변 폰트, 굵기 100–900)를 씁니다. `printmate-assets/fonts/NanumSquareNeo-Variable.woff2`는 원본 TTF를 웹용 woff2로 변환하면서 KS X 1001 한글 2,350자와 영문·기호만 남긴 파일입니다. 이 범위 밖의 글자는 시스템 한글 폰트로 표시됩니다. 나눔스퀘어 네오는 SIL 오픈 폰트 라이선스로 배포됩니다.
