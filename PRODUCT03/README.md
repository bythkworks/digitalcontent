# WAYVE 제품 페이지

손목 착용형 기기 "WAYVE"의 제품 소개 페이지입니다. 기존 축제 사이트의 `dist/PRODUCT03/`에 이 폴더의 `index.html` 및 `assets/`, `js/`, `vendor/`를 복사합니다. 축제 지도는 기존 `PRODUCT03/index.html` 링크를 그대로 사용합니다. 모든 이미지, 영상, 스크립트 및 3D 모델은 이 폴더 기준 상대 경로를 사용합니다.

이 폴더는 이전의 FLOWAY 버전(3구역 다이얼, 14컷 중 9개 시나리오 구성)을 전면 교체한 WAYVE R7 빌드입니다.

## 실행

`index.html`을 더블클릭해 바로 열어도 동작합니다. 스크립트는 `js/app.bundle.js` 한 파일(일반 스크립트)로 묶여 있고, `file://`에서는 3D 모델을 `assets/models/wayve-web.glb.js`에서 불러옵니다. 로컬 서버(`python -m http.server 8000`)나 GitHub Pages에서는 `wayve-web.glb`를 그대로 불러옵니다.

스크립트를 고친 뒤에는 번들을 다시 만들어야 합니다: `npx esbuild js/main.js --bundle --format=iife --minify --target=es2020 --outfile=js/app.bundle.js`

## 모바일 모드 (폭 800px 이하)

휴대폰에서는 처음 열 때 `html.m` 클래스가 붙고 `css/mobile.css`가 적용됩니다(이 파일은 `media="(max-width:800px)"`로만 불러오며, 모든 규칙이 `html.m` 범위라 데스크톱에는 영향이 없습니다).

- 고정 화면(스크롤로 장면을 바꾸는 구조)을 쓰지 않고, 영상·그림 아래에 글을 두는 카드형 배치입니다. 글은 사라지지 않습니다.
- 관람석 인포그래픽 4개와 방향 안내는 화면에 들어오면 자동 재생됩니다(진행 막대 + 다시 보기 버튼). 재생 시간은 `js/main.js`의 `AUTO` 값으로 조절합니다.
- 스토리 영상은 화면에 절반 이상 보이면 재생되고, 모바일용 720p 파일(`*-m.mp4`)을 씁니다.

## 폴더 구조

- `index.html` — 페이지 전체(섹션 마크업 + 인라인 스타일)
- `assets/` — 이미지(`product/`, `crowd/`, `posters/`), 영상(`video/`), 3D 모델(`models/`)
- `css/mobile.css` — 휴대폰 전용 배치
- `js/` — 페이지 전용 스크립트 원본(`main.js`, `isometric.js`)과 실제로 불러오는 번들(`app.bundle.js`)
- `vendor/` — Three.js 및 관련 라이브러리(GLTFLoader, OrbitControls 등)

이전 빌드(단일 HTML에 모든 에셋을 base64로 내장한 프리뷰본)와 달리, 실제 배포본은 에셋을 실제 파일로 분리해 git diff와 브라우저 캐싱에 유리하도록 구성했습니다. 동작 방식(지연 로딩, 자동재생/일시정지, 3D 뷰어 등)은 동일합니다.

## 핵심 기능

- 이탈 경로 확보 — 다이얼을 돌려 이탈을 요청
- 방향 안내
- 안전거리 유지(혼잡 대응)
- 경로 재조정 및 주변 관객 협조 요청 흐름

## 주의

- `assets/models/wayve-web.glb` 외 다른 GLB를 추가하지 마세요(두 개가 섞이면 로드 경로가 꼬입니다).
- 영상/이미지는 모두 `preload="none"` + 지연 로딩이 적용되어 있어 스크롤 전까지 네트워크 요청이 발생하지 않습니다.
