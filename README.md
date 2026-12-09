# ⚡ 실시간 마감임박 쿠팡특가

쿠팡 골드박스·카테고리 특가 8개를 모은 정적 랜딩페이지입니다.
모든 이미지·링크가 상대 경로라서 폴더째 올리면 그대로 동작합니다(외부 라이브러리 없음).

## 폴더 구조

```
coupang-deals-site/
├── index.html        페이지 한 장 (HTML+CSS+JS 인라인)
├── images/
│   ├── deal-1.jpg ~ deal-8.jpg   657×657 정사각 상품 이미지
└── notes.md          상품 8개의 실제 가격·정가·할인율·상품 URL·단축 링크 기록
```

## 올리는 방법

**GitHub Pages**
1. GitHub에서 새 저장소를 만듭니다(Public 권장).
2. 이 폴더의 `index.html`과 `images/` 폴더를 저장소 최상위에 올립니다.
3. Settings → Pages → Branch를 `main`, 폴더를 `/ (root)`로 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 으로 열립니다.

**Cloudflare Pages**
1. dash.cloudflare.com → Workers & Pages → Pages → 프로젝트 만들기.
2. "직접 업로드"로 이 폴더를 끌어다 놓으면 끝입니다.

## 내용 고칠 때

- 상품을 바꾸려면 `index.html`에서 해당 `<article class="card">` 한 덩어리를 고치면 됩니다.
  - `data-category` : `생활·주방` / `식품` / `가전·IT` / `뷰티` (필터 칩과 같은 글자여야 함)
  - `img src` : `images/deal-N.jpg`
  - `.badge-discount` : 할인율 숫자
  - `.price`, `.base-price` : 판매가 / 정가
  - `.bar span style="width:84%"` : 진행 바 (할인율과 같게)
  - `href` 와 `data-link` : 쿠팡 파트너스 단축 링크 (`https://link.coupang.com/a/...`) — 두 곳 모두 같은 링크
- 가격은 쿠팡에서 수시로 바뀌므로, 주기적으로 `notes.md`의 표와 화면을 맞춰 갱신하면 됩니다.

## 꼭 지켜야 하는 것

- 쿠팡 파트너스 규정상 모든 글 첫 부분(또는 하단)에 대가성 문구를 넣어야 합니다.
  이 페이지에는 이미 하단에 들어가 있습니다:
  "이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다."
- 이 문구는 지우지 마세요.
