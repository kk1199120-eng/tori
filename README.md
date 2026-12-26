# 토리아이스 과천부림점 공개 안내 페이지

과천 부림동 24시간 무인 아이스크림·과자 할인점 **토리아이스 과천부림점**의 공개 홍보·안내용 정적 웹페이지입니다.
GitHub Pages로 배포되며, 네이버 스마트플레이스·카카오맵·당근 비즈프로필의 "홈페이지" 링크로 연결해 검색 노출과 신뢰도를 높이는 데 사용합니다.

- 배포 주소: <https://kk1199120-eng.github.io/tori/>
- 저장소: <https://github.com/kk1199120-eng/tori>

## 구성 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 본문, 디자인(CSS 인라인), SEO 메타태그, 구조화 데이터(JSON-LD)가 모두 들어 있는 단일 파일 |
| `robots.txt` | 검색 로봇 허용 및 사이트맵 위치 안내 |
| `sitemap.xml` | 검색엔진용 사이트맵 |
| `favicon.svg`, `apple-touch-icon.png` | 브라우저 탭·홈 화면 아이콘 |
| `og-image.png` | 카카오톡·SNS 공유 시 보이는 대표 이미지(1200×630) |
| `assets/products/*.webp` | `인기 판매 TOP 15` 상품 이미지(480×480, 투명 배경 WebP, 각 제조사 공식 제품 이미지) |
| `screenshot-desktop.png`, `screenshot-mobile.png` | 배포 후 화면 확인용 스크린샷 |

## 나중에 정보를 바꾸려면 (영업시간·전화번호·주소 등)

1. 저장소의 `index.html`을 엽니다.
2. 화면에 보이는 문구와 아래 위치를 **함께** 고칩니다. (검색엔진은 메타태그·구조화 데이터를 함께 읽습니다.)
   - **영업시간**: `매장 한눈에 보기`의 운영시간 카드, `자주 묻는 질문` 1번, footer 안내 문구, 그리고 `<script type="application/ld+json">`의 `openingHoursSpecification`.
   - **전화번호(확인 후 추가할 때)**: 운영시간 카드 또는 별도 연락처 항목에 `tel:` 링크로 표시하고, JSON-LD `LocalBusiness`에 `"telephone": "02-...-...."`를 추가합니다. FAQ 답변에도 함께 적습니다.
   - **주소·주차·지하철 거리**: `오시는 길` 섹션, `매장 한눈에 보기` 카드, FAQ 답변, JSON-LD의 `address`·`geo`·`hasMap`.
   - **지도 링크**: `index.html` 안의 네이버 지도(`map.naver.com/p/search/...`), 카카오맵(`map.kakao.com/link/map/...`), 구글 지도(`maps.google.com/?cid=...`) 주소 3종. 페이지에 각각 여러 번 나오므로 모두 바꿉니다.
   - **인기 판매 TOP 15 (품목·판매가)**: `인기 판매 TOP 15` 섹션의 `top-card` 15개(순위·이름·가격·이미지)와 `<script type="application/ld+json">`의 `ItemList` 15개를 **함께** 고칩니다. 사진은 `assets/products/`에 같은 파일명으로 넣습니다. 매출·원가·재고 수치는 넣지 않습니다.
   - **공유 이미지 문구**를 바꾸려면 `og-image.png`를 새로 만들어 같은 이름으로 올립니다.
3. `main` 브랜치에 커밋하고 푸시하면 1~3분 안에 사이트에 자동 반영됩니다.
4. 반영 후 다음을 한 번 해 두면 검색 노출에 도움이 됩니다.
   - 네이버 서치어드바이저(<https://searchadvisor.naver.com>)와 구글 서치 콘솔(<https://search.google.com/search-console>)에 사이트를 등록하고 `sitemap.xml`을 제출합니다.
   - 네이버 스마트플레이스·카카오맵·당근 비즈프로필의 홈페이지(웹사이트) 항목에 위 배포 주소를 붙여 넣습니다.

## 공개 페이지에 넣지 않는 정보

사업자등록번호, 개인 연락처(휴대전화·이메일), 매출·원가·재고 등 내부 정보는 이 페이지에 넣지 않습니다.
매장 공개용 전화번호가 확정되면 위 방법으로 추가합니다.
