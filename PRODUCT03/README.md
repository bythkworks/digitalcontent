# WAYVE 제품 페이지

손목 착용형 기기 "WAYVE"의 제품 소개 페이지입니다. 기존 축제 사이트의 `dist/PRODUCT03/`에 이 폴더의 `index.html` 및 `assets/`, `js/`, `vendor/`를 복사합니다. 축제 지도는 기존 `PRODUCT03/index.html` 링크를 그대로 사용합니다. 모든 이미지, 영상, 스크립트 및 3D 모델은 이 폴더 기준 상대 경로를 사용합니다.

이 폴더는 이전의 FLOWAY 버전(3구역 다이얼, 14컷 중 9개 시나리오 구성)을 전면 교체한 WAYVE R7 빌드입니다.

## 실행

`index.html`을 더블클릭해 바로 열어도 동작합니다. 스크립트는 `js/app.bundle.js` 한 파일(일반 스크립트)로 묶여 있고, `file://`에서는 3D 모델을 `assets/models/wayve-web.glb.js`에서 불러옵니다. 로컬 서버(`python -m http.server 8000`)나 GitHub Pages에서는 `wayve-web.glb`를 그대로 불러옵니다.

스크립트를 고친 뒤에는 번들을 다시 만들어야 합니다: `npx esbuild js/main.js --bundle --format=iife --minify --target=es2020 --outfile=js/app.bundle.js`

## 폴더 구조

- `index.html` — 페이지 전체(섹션 마크업 + 인라인 스타일)
- `assets/` — 이미지(`product/`, `crowd/`, `posters/`), 영상(`video/`), 3D 모델(`models/`)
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
