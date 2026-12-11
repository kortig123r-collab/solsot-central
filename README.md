# 솔솥 센트럴 공식 원페이지 — 배포 기록 (2026-12-11)

## 라이브 주소

**https://kortig123r-collab.github.io/solsot-central/**

- GitHub 계정 `kortig123r-collab` / 공개 저장소 `solsot-central` (main 브랜치, GitHub Pages root)
- 저장소: https://github.com/kortig123r-collab/solsot-central
- HTTPS 강제, 커스텀 도메인 없음

## 디자인 (2026-12-11 저녁, 한옥 다이닝 리뉴얼)

사진이 주인공인 미니멀 에디토리얼 구성. 장식용 SVG 도형·배지·박스 중첩을 걷어내고
넉넉한 여백, 명조 계열 타이포(Cormorant Garamond + Noto Serif KR), 헤어라인 규칙선만 사용한다.

- 팔레트: 페이퍼 `#FAF7F0` · 먹 `#1C1713` · 월넛 `#241811` · 놋쇠 `#A2834F`
- 섹션 번호는 `01`~`07`, 목록 번호는 `01`~`07` (CJK 숫자는 작은 크기에서 획으로 보여 교체)
- 흐름: 히어로(한옥 대문/처마) → 01 About(실제 매장 홀) → 02 Menu(소반 위 한 상) → 03 Good to know(창호지 문) → 04 How to eat → 05 Reviews(손님이 남긴 후기) → 06 Visit(돌담·대문 밖) → 07 FAQ → 푸터
- 히어로에 솔솥 공식 워드마크(크림), About 섹션 상단에 솔솥 공식 워드마크(먹색)를 크게 배치
- 헤더 가운데 섹션 내비게이션(소개·메뉴·후기·오시는 길). 980px 이하에서는 브랜드/언어 아래 두 번째 줄로 내려가고 넘치면 가로 스크롤된다. 앵커 이동은 `scroll-margin-top`으로 고정 헤더를 피한다.
- 첫 진입 시 한옥 창살문 인트로(`.doorway`): 나무 두 짝이 좌우로 2.3초에 열리며 히어로가 드러난다. `pointer-events:none`, 종료 후 DOM에서 제거(안전장치 타임아웃 3.0초), `prefers-reduced-motion`에서는 아예 표시하지 않는다.

## 손님 후기 섹션 (2026-12-11)

- `build_site.py`의 `REVIEWS` 목록이 원본이다. 구글 지도 `Sol-Sot Central (솔솥)`(place_id `ChIJJYoNQyMBBDQR7Ej3PWn66mg`)의 **별점 5점 후기만** 골라 작성자명·별점·작성 시점·본문을 그대로 싣는다.
- 번역하지 않고 손님이 쓴 언어 그대로 표시하며, 카드마다 EN/한국어/中文/粵語 표기를 붙인다.
- 평점 요약(4.5 · 262)은 2026-12-11 Google Maps에서 확인한 값이다. 후기가 늘면 숫자를 함께 갱신한다.
- 후기 문구를 고치거나 새로 지어내지 말 것. 새 후기를 넣을 때는 구글 지도에서 원문을 다시 확인한다.

## 폴더 구조 (소스)

| 파일 | 설명 |
|---|---|
| `build_site.py` | 4개 언어 콘텐츠를 dict로 들고 index.html과 preview.html을 생성하는 빌드 스크립트 |
| `style.css` | 디자인 CSS (사진 중심 미니멀 레이아웃, 다국어 전환 규칙 포함) |
| `index.html` | 배포본 (생성물 — 직접 고치지 말고 build_site.py를 고칠 것) |
| `preview.html` | 미니앱용 자체 완결본 (모든 사진·로고를 data URI로 인라인, 외부 요청 0건) |
| `assets/` | 생성한 한옥 건축/공간 사진 + 실제 매장 스테이크 솥밥 사진 (웹 최적화본) |
| `assets/src/` | 생성 원본(고해상도) — 배포하지 않음 |
| `img/` | 워드마크 SVG, 실제 매장 사진(storefront 등), 로고 PNG |
| `images/` | 메뉴판에서 크롭한 메뉴별 사진 18장 (`menu-01.jpg`~`menu-18.jpg`) |
| `dist/` | 배포용 git 작업 사본 (여기서 commit/push) — `dist/assets/` 포함 |
| `evidence/` | 검증 스크린샷 |

`dist/`를 갱신하는 순서: `python3 build_site.py` → `cp index.html style.css dist/` → `cp assets/*.jpg dist/assets/` → `cd dist && git add -A && git commit && git push`.

## 사진 출처

| 파일 | 내용 | 출처 |
|---|---|---|
| `assets/hanok-gate.jpg` | 기와 처마·원목 기둥·창호지 문이 빛나는 한옥 대문 (히어로) | `images` 생성 |
| `assets/sol-sot-hall.jpg` | **실제 매장 내부 홀** — 월넛 벽면의 Pot Rice House SOLSOT 간판, 바 좌석과 원목 테이블 (About) | `downloads/tripadvisor-photos/google_food_06.jpg` |
| `assets/hanok-changho.jpg` | 창호지 문 너머 등불 빛과 대나무 그림자 (Good to know) | `images` 생성 |
| `assets/hanok-gate-wall.jpg` | 돌담과 기와 대문 (Visit 밴드) | `images` 생성 |
| `assets/steak-sotbap.jpg` | **실제 매장 스테이크 솥밥** (Menu) | `downloads/tripadvisor-photos/google_food_07.jpg` |
| `img/storefront.jpg` | 실제 매장 외관 (Visit) | 기존 수집본 |

## 공유 미리보기 이미지 (OG)

- `assets/og-solsot-central.jpg` — 1200×630, 히어로 한옥 대문 위에 솔솥 공식 워드마크(크림) + `SOL-SOT CENTRAL` + `KOREAN POT RICE · HONG KONG`을 중앙 정렬한 전용 공유 이미지.
- `index.html`의 `og:image`·`og:image:width/height/type/alt`·`twitter:card`·`twitter:image`가 모두 이 파일의 절대 URL(`https://kortig123r-collab.github.io/solsot-central/assets/og-solsot-central.jpg`)을 가리킨다.
- 로고·글자는 사이트와 같은 서체(Cormorant Garamond + Noto Serif KR)로 렌더링했고, 크림 요소는 1200×630 안에서 x 321–879 / y 185–440에만 있어 1:1·2:1 크롭에서도 잘리지 않는다.
- 카카오톡은 링크별 OG를 캐시한다. 교체 후에도 예전 이미지가 보이면 Kakao Developers의 OG 캐시 초기화 도구로 갱신한다.

## 현재 사이트 구성

- 언어 4개: English / 廣東話(번체·구어) / 简体中文 / 한국어 — 오른쪽 위 버튼, 선택은 기기에 저장
- 메뉴 18종·가격·설명·크롭 사진 그대로 유지, 한상 2종은 "저녁 한정 17:00–22:00" 배지
- 구조화 데이터: `Restaurant`(18 메뉴·좌표·영업시간·결제수단·sameAs) + `FAQPage`
- 지도 링크는 유니버설 길찾기(`maps/dir/?api=1&destination=...&destination_place_id=...`) 유지

## 배포 절차에서 알아둘 것

- 푸시는 `gh auth setup-git` 후 `git push`로 동작한다(저장소 생성·Pages 설정 권한은 앱 토큰에 없음).
- GitHub Pages 빌드는 푸시 후 30~60초. 확인은 `gh api repos/kortig123r-collab/solsot-central/pages/builds/latest --jq .status`.

## 미니앱

- 미리보기 미니앱 `69d5e559-4b06-498d-892d-d13e6f21a27a` (🍚) — `work/solsot-preview/index.html`(preview.html 복사본)로 업데이트.
  네트워크가 막혀 있으므로 사진·로고·폰트를 모두 인라인한다(외부 요청 0건 확인).
