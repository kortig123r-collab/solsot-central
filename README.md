# 솔솥 센트럴 공식 원페이지 — 배포 기록 (2026-12-11)

## 라이브 주소

**https://solsot.hk/** (이전 `https://kortig123r-collab.github.io/solsot-central/`은 301)

- GitHub 계정 `kortig123r-collab` / 공개 저장소 `solsot-central` (main 브랜치, GitHub Pages root)
- 저장소: https://github.com/kortig123r-collab/solsot-central
- HTTPS 강제, 커스텀 도메인 `solsot.hk`(`CNAME`)

## 고화질 메뉴 사진 교체 · 라이트박스 (2026-12-21)

점장님 지시(“Solsot.hk에 있는 도메인 사진들도 여기에 있는 고화질로 다 변경하고 메뉴 클릭하면 고화질로 큰 화면으로 볼 수 있게”)에 따라 2026-12-21 메뉴판 리뉴얼 PDF(`attachments/2026-12-21/261030 솔솥 메뉴판 리뉴얼_센트럴-2_261221_104743-13e3f1db7be1486d87cf37e11211469a.pdf`)의 사진으로 사이트 메뉴 사진을 전부 교체했다.

- `images/menu-01.jpg`~`menu-18.jpg`(640×640): PDF에 임베디드된 18종 메뉴 컷아웃(배경 `#F6F1E1`, 그림자 포함)으로 교체. PDF에 같은 사진의 800×800 원본이 있는 8종(스테이크·도미관자·전복·장어·연어·치즈닭갈비·우삼겹·꼬막)은 한국 본사 `pot_*.webp`(800×800, `work/menu-hires/src/`)의 검은 배경을 떼어내 사용했다.
- `images/large/menu-01.jpg`~`menu-18.jpg`(1200×1200): 라이트박스용 고해상도본. 나머지 10종(세트 2종 포함)은 PDF 컷아웃(178~394px)을 Lanczos 업스케일 + 약한 언샤프로 1200×1200 제작(제작 스크립트 `work/menu-renewal-20261221/build_menu_images.py`).
- `assets/steak-sotbap.jpg`: 메뉴 섹션 상단 사진을 PDF 4페이지 메인 밴드 사진(917×1375)의 정사각 크롭(1200×1200)으로 교체.
- 그 밖의 사진(히어로 `hanok-gate.jpg`, `sol-sot-hall.jpg`, `hanok-changho.jpg`, `hanok-gate-wall.jpg`, `storefront.jpg`, OG 이미지, 먹는 법 영상·포스터)은 PDF에 대응 사진이 없어 그대로 유지.
- 18종 메뉴명·가격·순서를 PDF 4~7페이지와 대조 확인(가격 변동 없음, HK$78~228). 영문·번체중문 설명을 PDF 최신 문구로 교체하고 광둥어·간체·한국어도 같은 뜻으로 다듬었다.
- PDF에 빨간 고추 아이콘이 붙은 7종(치즈닭갈비·우삼겹김치·쭈꾸미볶음·유린기솥밥·꼬막·쭈꾸미한상·유린기 사이드)에 고추 아이콘(`.hot`, 인라인 SVG)을 추가하고 메뉴 하단에 `고추 표시 = 매운맛` 범례를 넣었다. 대표 배지(Steak, Sea Bream & Scallop)는 기존 지시대로 유지.

### 라이트박스 (`.lb` / `#lightbox`)

- 메뉴 탭의 18개 메뉴 행(`.dish`, `role=button`, `data-large="images/large/menu-XX.jpg"`)을 클릭·Enter·Space로 열면 모달이 뜨고 1200px 고해상도 사진을 크게 보여준다. 메뉴명(대표/매운맛 표시 포함)·가격·한글/중문명·설명이 현재 언어로 표시된다(메뉴 행 안의 `.lang` 스팬을 복제하므로 언어 전환과 자동 연동).
- 이전/다음 버튼(‹ ›), 키보드 ←/→, 모바일 스와이프로 18종을 순환. 우상단 닫기 버튼·배경 클릭·ESC로 닫는다. 열려 있는 동안 배경 스크롤 잠금, Tab 포커스 트랩, 닫으면 원래 메뉴 행으로 포커스 복귀.
- 미리보기(`preview.html`, `preview-app.html`)에는 큰 사진도 data URI(720px)로 인라인되어 오프라인·미니앱에서도 라이트박스가 동작한다.

## 매장 전화번호 제거 (2026-12-16)

점장님 지시("모든 곳에 매장 전화번호 빼!!!", "전화 문의·예약 안 받고 문의는 인스타그램으로")에 따라 사이트에서 `+852 9436 1184`를 전부 걷어냈다. `build_site.py` 기준 3곳:

| 위치 | 이전 | 이후 |
|---|---|---|
| JSON-LD `Restaurant` | `"telephone": "+852-9436-1184"` | 삭제(키 없음) |
| 히어로 CTA | `tel:+85294361184` 버튼 | `Instagram DM` / `IG 私訊查詢` / `IG 私信咨询` / `인스타 DM 문의` — `@solsot.hk` DM 링크(`T["cta_dm"]`) |
| 푸터 연락처 | `tel:` 링크 1줄 | `Instagram DM @solsot.hk` 링크 1줄 |

- 빌드 스크립트의 기준 URL도 `github.io/solsot-central/` → `https://solsot.hk/`로 맞췄다(canonical·`og:url`·`og:image`·JSON-LD `@id`/`url`/`image`/`menu`). 라이브 `index.html`은 12/14에 손으로 고친 상태였고, 이번 빌드 결과가 라이브와 **바이트 단위로 동일**하다.
- 라이브에 남아 있던 `https://solsot.hk/preview.html`(12/12 커밋본)에 전화번호 3곳이 있어 재빌드본으로 교체·배포했다(`fc46c23`).
- 검증: `solsot.hk/`·`index.html`·`preview.html`·`robots.txt`·`sitemap.xml` 모두 `9436`·`tel:` 0건, JSON-LD `Restaurant`에 `telephone` 키 없음, 히어로 CTA·푸터 정상 렌더(데스크톱 EN·KO 확인).

## 디자인 (2026-12-11 저녁, 한옥 다이닝 리뉴얼)

사진이 주인공인 미니멀 에디토리얼 구성. 장식용 SVG 도형·배지·박스 중첩을 걷어내고
넉넉한 여백, 명조 계열 타이포(Cormorant Garamond + Noto Serif KR), 헤어라인 규칙선만 사용한다.

- 팔레트: 페이퍼 `#FAF7F0` · 먹 `#1C1713` · 월넛 `#241811` · 놋쇠 `#A2834F`
- 섹션 번호는 `01`~`07`, 목록 번호는 `01`~`07` (CJK 숫자는 작은 크기에서 획으로 보여 교체)
- 흐름: 히어로(한옥 대문/처마) → 01 About(실제 매장 홀) → 02 Menu(소반 위 한 상) → 03 Good to know(창호지 문) → 04 How to eat → 05 Reviews(손님이 남긴 후기) → 06 Visit(돌담·대문 밖) → 07 FAQ → 푸터
- 히어로에 솔솥 공식 워드마크(크림), About 섹션 상단에 솔솥 공식 워드마크(먹색)를 크게 배치
- 헤더 가운데 카테고리 내비게이션 **`홈 · 소개 · 메뉴 · 후기 · 오시는 길`** (EN `HOME · ABOUT · MENU · REVIEWS · VISIT`, 廣東話 `首頁·品牌·菜單·食評·前往`, 简体 `首页·品牌·菜单·食评·前往`). 영문은 Playfair Display 대문자 + 자간 `.11em`(데스크톱 16px), 한글·한자는 Noto Serif KR/TC/SC 17.5px, 활성 탭은 먹색 + 놋쇠 2px 밑줄. 1080px 이하에서 브랜드·언어 아래 두 번째 줄, 640px 이하에서는 5칸 균등 그리드로 겹침·잘림 없이 들어간다.
- 첫 진입 시 별도 인트로·오프닝 애니메이션 없이 히어로와 상단 내비게이션이 즉시 보인다. (2026-12-11 저녁 한옥 창살문 오프닝 애니메이션 제거)

## 카테고리 뷰 (2026-12-11 밤 개편)

한 페이지 세로 스크롤을 없애고, 선택한 카테고리의 뷰만 보여준다(나머지는 `display:none`).
JS가 없으면 모든 뷰가 그대로 보이는 폴백을 둔다(`html.js .view{display:none}`).

| 탭 | 해시 | 담긴 내용 |
|---|---|---|
| 홈 | `#home` | 한옥 대문 히어로(워드마크·한 줄 소개·길찾기/인스타 DM·메뉴 보기/오시는 길 바로가기·주소·영업시간·라스트오더·1인 1메뉴) |
| 소개 | `#about` | `01` 한 솥에 담긴 정성 + 매장 홀 사진 → 솥밥 먹는 법 3단계 → 알아두시면 좋은 안내(월넛 밴드, 7개 항목) |
| 메뉴 | `#menu` | `02` 메뉴 — 메인 12 · 한상 2(저녁 한정) · 사이드 4, 스테이크 솥밥 사진 |
| 후기 | `#reviews` | `03` 후기 — 구글 4.5★ · 262개 + 별점 5점 원문 6편 |
| 오시는 길 | `#visit` | `04` 돌담·기와 대문 밴드 + 주소·영업시간·오는 길·지도 버튼·매장 외관 + FAQ 9문 |

- 탭 클릭·로고 클릭은 `history.pushState`로 해시만 바꾸고 해당 뷰를 표시한 뒤 최상단으로 스크롤한다. 뒤로가기·새로고침·`#menu` 직접 접속도 같은 뷰로 열린다(`.view{scroll-margin-top:120px}`로 헤더에 가리지 않음).
- 언어 전환은 `data-lang`만 바꾸므로 보고 있던 탭이 그대로 유지된다(예: 메뉴 탭에서 EN으로 바꿔도 `#menu` 유지).

## 서체 (2026-12-11 밤, 명조·세리프 개편)

사용자 피드백("글씨체가 밋밋하다")에 따라 Google Fonts에서 명조·세리프를 제대로 불러와 계층을 만들었다.

| 쓰임 | 폰트 |
|---|---|
| 디스플레이·제목·카테고리·메뉴명 | `Playfair Display`(영문) + `Noto Serif KR / TC / SC`(한글·한자) — `--serif` |
| 한국어 제목·상단 카테고리 | `Playfair Display`(영문) + **`Song Myung`**(한글) — `--serif-ko`, `html[data-lang="ko"]`에서만 적용 |
| 후기 인용문 | `Cormorant Garamond` + `Noto Serif KR` — `--read-serif` (가벼운 리딩 세리프) |
| 본문·작은 라벨·가격 | `Noto Sans KR` + 시스템 산세리프 — `--sans` |

- 2026-12-11 밤 사용자 요청("송명체 좋다")으로 **Song Myung**을 추가했다. 한글 제목·상단 카테고리·메뉴 소제목·FAQ 질문은 Song Myung(400 한 가지 굵기라 `font-weight:400` 고정), 영문은 Playfair가 먼저 잡고, 광둥어·간체는 Song Myung을 거치지 않고 `Noto Serif TC/SC`로 간다(`--serif`에는 Song Myung을 넣지 않고 `--serif-ko`를 따로 둔 이유).
- `index.html`이 `fonts.googleapis.com`에서 7개 패밀리를 한 번에 받는다. 미리보기 미니앱은 외부 요청이 막혀 있으므로 `build_site.py`가 `--serif`/`--serif-ko`/`--read-serif`를 `Hahmlet`, `--sans`를 `Pretendard`로 바꿔 인라인한다.

- `index.html`이 `fonts.googleapis.com`에서 6개 패밀리를 한 번에 받는다. 미리보기 미니앱은 외부 요청이 막혀 있으므로 `build_site.py`가 `--serif`/`--read-serif`를 `Hahmlet`, `--sans`를 `Pretendard`로 바꿔 인라인한다.
- 제목·메뉴명 굵기는 Playfair/Noto Serif의 획 대비를 살리려고 500으로 낮췄다(기존 600). 본문은 읽기 편한 산세리프를 유지한다.

## 메뉴 목록 (2026-12-11 밤, 사진 확대 모달 제거 — 2026-12-21 라이트박스 재도입)

> 2026-12-21: 메뉴 클릭 시 고해상도 사진을 큰 화면으로 보는 라이트박스가 다시 들어갔다. 위의 **고화질 메뉴 사진 교체 · 라이트박스 (2026-12-21)** 참고.

- 대표 메뉴 2종(**Steak Hot Pot Rice**, **Sea Bream & Scallop Hot Pot Rice**)의 메뉴명 옆에 작은 놋쇠 배지 `Signature / 대표 / 招牌`를 붙인다(`build_site.py`의 `SIGNATURE` 집합, `.dish .sig`). 전복 솥밥에는 달지 않는다(사용자 지시 2026-12-11). 배지는 메뉴명 안에 인라인이라 좁은 화면에서 이름과 함께 줄바꿈된다.
- 메뉴 항목은 **깔끔한 목록 카드**로만 보인다. 항목을 눌러도 아무 창이 열리지 않는다(포인터 커서·호버 확대·포커스 링·`#lightbox` 모달 HTML/CSS/JS 모두 제거, `ac7c5d5` 되돌림 = `58010f0`).
- 메뉴명·가격·한글/중문 표기·설명·크롭 사진(`images/menu-01~18.jpg`, 640×640)은 그대로.
- 상단 5탭 내비게이션·단독 뷰 전환·세리프 서체는 이 제거와 무관하게 유지된다.

## 인스타그램 연결 (2026-12-11 밤)

- 홈 히어로의 바로가기 줄(`.hero-links`)에 **`Instagram @solsot.hk ↗`** 링크를 추가했다(메뉴 보기 · 오시는 길 옆).
- 후기 탭 평점 옆에 구글 후기 링크 아래 **`@solsot.hk` 버튼**(테두리 박스 + IG 아이콘)을 두었다. 핸들은 소문자 그대로 표시한다(`.rev-btn.ig`는 `text-transform:none`).
- 푸터 '찾아오시는 길' 목록의 Instagram 링크는 그대로 둔다. 세 곳 모두 `https://www.instagram.com/solsot.hk/`로 바로 간다.
- 인스타 게시물 사진(`downloads/tripadvisor-photos/ig_*.jpg`, 2250×2814)은 대부분 홍보 문구·자막이 구워져 있어 갤러리로 쓰지 않았다. 인스타 '포인트'는 소개 탭의 먹는 법 영상 블록이 맡는다.

## 솥밥 먹는 법 영상 (인스타 릴스, 2026-12-11 확인)

- 원본: `https://www.instagram.com/solsot.hk/reel/DR1Z82gkWHd/` — 2025-12-04 게시, **27.7초 · 1920×1080 (16:9) · 영어 자막·SOLSOT 워터마크 내장**.
- 원본 보관: `assets/src-video/howto.mp4` (VP9, 5.75MB, 배포 안 함).
- 웹 자산: `assets/solsot-howto.mp4` (H.264 720p, CRF30, 약 2.8MB), `assets/solsot-howto-poster.jpg`, `assets/solsot-howto-still-*.jpg`(3.0s·13.5s·22.8s, 1600px).
- 소개 탭 세 단계 아래에 상시 노출된다. `build_site.py`가 기본으로 만든다(`SOLSOT_HOWTO_VIDEO=0`으로 끌 수 있다). `<video autoplay muted loop playsinline>` + 포스터 + 캡션 + `@solsot.hk` 원본 릴스 링크. 시안 페이지 `howto-video.html`은 라이브 반영과 함께 삭제했다.
- 라이브 검증(2026-12-11 23:05 KST/HKT, 커밋 `1a64117`, Pages `built`): `#about`에서 `readyState 4`, `videoWidth 1280×720`, 27.7초, 음소거 재생 중, `played` 끝이 27.7478(끝까지 재생 후 루프). 데스크톱 1920px·390px(iframe 390×844) 모두 가로 넘침 없음(390에서 영상 335×188, 캡션 12px). 증거: `evidence/2026-12-11-live-howto-video-desktop-ko.png`, `evidence/2026-12-11-live-howto-video-390-ko.png`

## 손님 후기 섹션 (2026-12-11 갱신)

- `build_site.py`의 `REVIEWS` 목록이 원본이다. 구글 지도 `Sol-Sot Central (솔솥)`(place_id `ChIJJYoNQyMBBDQR7Ej3PWn66mg`)의 실제 후기 **4점 2편 + 5점 4편**을 골라 작성자명·별점·작성 시점·본문을 그대로 싣는다. 별점은 `★★★★☆`처럼 빈 별까지 표시한다.
- 현재 실린 후기(2026-12-11 직접 확인): 5★ HYE SEUNG LEE(6개월 전) · 4★ Logan S. Y(3개월 전) · 5★ Tina Kang(1년 전) · 4★ m h(1개월 전) · 5★ Vivian Cheung(1년 전) · 5★ abby chan(6개월 전). 목록에 걸린 긴 후기는 `More`를 눌러 전문을 확인했다(이전에 `…`로 잘려 있던 Vivian·Tina·abby 후기도 전문으로 교체).
- 소개 문구에서 "5점 후기만 골랐다"는 표현은 사용자 지시(2026-12-11)로 4개 국어 모두 뺐다. 소개는 "손님이 구글 지도에 남긴 후기" 한 줄, 아래 노트는 "원문 그대로, 손님이 쓴 언어 그대로, 문구 수정 없음"만 밝힌다.
- 번역하지 않고 손님이 쓴 언어 그대로 표시하며, 카드마다 EN/한국어/中文/粵語 표기를 붙인다.
- 평점 요약(4.5 · 262)은 2026-12-11 Google Maps에서 확인한 값이다. 후기가 늘면 숫자를 함께 갱신한다.
- 후기 문구를 고치거나 새로 지어내지 말 것. 새 후기를 넣을 때는 구글 지도에서 원문을 다시 확인하고 `More`로 전문을 연다.

## 폴더 구조 (소스)

| 파일 | 설명 |
|---|---|
| `build_site.py` | 4개 언어 콘텐츠를 dict로 들고 index.html·preview.html·preview-app.html을 생성하는 빌드 스크립트 |
| `style.css` | 디자인 CSS (사진 중심 미니멀 레이아웃, 다국어 전환 규칙 포함) |
| `index.html` | 배포본 (생성물 — 직접 고치지 말고 build_site.py를 고칠 것) |
| `preview.html` | 배포 미리보기용 자체 완결본 (모든 사진·로고를 data URI로 인라인, 외부 요청 0건. 먹는 법 영상만 `assets/solsot-howto.mp4` 상대경로 — `dist/assets/`에 같은 파일이 있다) |
| `preview-app.html` | 미니앱용 페이지 — preview.html에서 `<video>`를 같은 자리의 포스터 스틸(`assets/solsot-howto-poster.jpg`)로 바꿔 둔 것. 미니앱 폴더는 css/gif/jpg/js/m4a/mp3/png/svg/ttf/webp/woff만 올릴 수 있어 MP4를 넣을 수 없다 |
| `assets/` | 생성한 한옥 건축/공간 사진 + 실제 매장 스테이크 솥밥 사진 (웹 최적화본) |
| `assets/src/` | 생성 원본(고해상도) — 배포하지 않음 |
| `img/` | 워드마크 SVG, 실제 매장 사진(storefront 등), 로고 PNG |
| `images/` | 메뉴판에서 크롭한 메뉴별 사진 18장 (`menu-01.jpg`~`menu-18.jpg`, 640×640) + 라이트박스용 고해상도본 `images/large/menu-01.jpg`~`menu-18.jpg`(1200×1200) |
| `dist/` | 배포용 git 작업 사본 (여기서 commit/push) — `dist/assets/`, `dist/images/`, `dist/images/large/` 포함 |
| `evidence/` | 검증 스크린샷 |

`dist/`를 갱신하는 순서: `python3 build_site.py` → `cp index.html style.css preview.html dist/` → `cp assets/*.jpg dist/assets/` → `cp images/*.jpg dist/images/ && mkdir -p dist/images/large && cp images/large/*.jpg dist/images/large/` → `cd dist && git add -A && git commit && git push`.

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

- 미리보기 미니앱 `69d5e559-4b06-498d-892d-d13e6f21a27a` (🍚) — `work/solsot-preview/index.html`(= `preview-app.html` 복사본) + `work/solsot-preview/assets/solsot-howto-poster.jpg`로 업데이트. 영상 자리에는 포스터 스틸이 서고 아래 인스타 링크로 원본 릴스를 연다.
  네트워크가 막혀 있으므로 사진·로고·폰트를 모두 인라인한다(외부 요청 0건 확인).
