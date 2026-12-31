# 휴가콕 · 2027 황금연휴·면세·환율 계산기 — 공개 웹 배포본

`mini-apps/tripkok/index.html` (Pickle 미니앱, 117,008B)을 그대로 입력으로 삼아
**Cloudflare Pages 공개 웹(정적 배포)**용으로 새로 만든 사본입니다. 미니앱 원본은 수정하지 않습니다.

- 사이트명: **휴가콕 · 2027 황금연휴·면세·환율 계산기**
- 한 줄 소개: 2027 공휴일 24일(대체공휴일 7회)·공휴일 72일·휴일 119일·3일 이상 연휴 10회 · 황금연휴 6종(설날 9일·추석 9일·10월 10일) · 휴대품 기본면세 $800·간이세율 20%·자진신고 48,587원 vs 97,174원 vs 111,056원 · 주류 2L·$400·담배 1종류·향수 100ml · 환율 1달러 1,334.80원
- 배포 주소: `https://tripkok-kr.pages.dev/` (Cloudflare Pages 프로젝트명 `tripkok-kr`)
- GitHub 저장소: `https://github.com/hubiolab-hue/tripkok` (Public · 저장소 루트가 배포 파일)
- 빌드 스크립트: `work/tripkok-web-build/build.py` (+ `sites_tripkok.py`, `content_tripkok.py`, `trips_g12.py`, `trips_g34.py`, `trips_g56.py`, `refcalc.py`, `og.html`, `render_og.py`, `verify_local.py`)

```bash
python3 work/tripkok-web-build/build.py https://tripkok-kr.pages.dev
LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu python3 work/tripkok-web-build/render_og.py
LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu python3 work/tripkok-web-build/verify_local.py
```

## Cloudflare Pages 배포 설정

| 설정 | 값 |
| --- | --- |
| Framework preset | **None** |
| Build command | **없음(비움)** |
| Build output directory | **`/`** (저장소 루트) |
| Root directory | **`/`** |
| Production branch | `main` |

빌드 과정 없이 저장소 루트의 정적 파일을 그대로 배포합니다. `_headers` 파일로 보안 헤더와 캐시를 설정합니다.

## 구성 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 단일 페이지 앱 (탭 4개: 📅 연차·연휴 / 🧳 면세 계산 / 💱 환율 계산 / 🗂️ 내 여행) — 원본 미니앱과 동일한 기능·디자인에 공개 웹용 메타·상단 가이드 링크·가이드 진입 카드·FAQ·상호 링크 21곳·면책 푸터 추가 |
| `robots.txt` | `User-agent: *`·`Yeti` 허용 + 사이트맵 주소 |
| `sitemap.xml` | 홈·`/guide/`·가이드 6편, 총 8 URL, `lastmod 2026-12-31` |
| `rss.xml` | RSS 2.0 피드 (홈 + 앱 기능 안내 4건 + 가이드 6편 item, `xmlns:atom` self 링크) |
| `guide/index.html`, `guide/guide.css`, `guide/*.html` | 2027 공휴일·황금연휴·면세·환율 가이드 6편과 가이드 허브(`/guide/`) |
| `ads.txt` | Google AdSense 게시자 승인 목록 (`google.com, pub-8579220439104541, DIRECT, f08c47fec0942fa0`) |
| `favicon.svg` | 휴가콕 아이콘(인디고 블루 바탕 + 흰 달력 체크) |
| `og-image.png` | Open Graph / Twitter Card 대표 이미지 (1200×630) |
| `_headers` | Cloudflare Pages 보안 헤더·캐시 설정 |
| `_redirects` | Cloudflare Pages — `.html` canonical 주소를 그대로 200으로 서빙(기본 308 리다이렉트 방지) |
| `404.html` | 없는 주소에 404 응답(기본 index.html 폴백 방지) + 홈·가이드 안내 |
| `README.md` | 이 문서 |

## 미니앱 원본과 다른 점

1. **SEO 메타**: 확장 `<title>`, `description`, `keywords`, `author`, `robots`, `canonical`, RSS 자동발견, Open Graph, Twitter Card, JSON-LD(`WebApplication` + `WebSite` + `FAQPage`, 무료 도구 `offers.price = 0`), `google-site-verification` 2종(`Jb3v6Ms37-rl0pfiyZFiq8zWE1jOR-OjkKrclGq-mjI` + GSC 발급 토큰 `gGSgt515…` 병기). 네이버 소유확인 메타는 아직 없어 삽입하지 않았습니다.
2. **Google AdSense**: `google-adsense-account`(`ca-pub-8579220439104541`) 메타 + `adsbygoogle.js` 스크립트 + `ads.txt`.
3. **웹폰트**: 본문 Pretendard를 CDN에서 불러온다(실패 시 시스템 대체 서체로 표시).
4. **가이드 6편** `/guide/`:
   ① 2027년 공휴일 달력 총정리 — 공휴일 72일·휴일 119일·대체공휴일 7회
   ② 2027년 황금연휴 6종 연차 쓰는 법 — 설날·추석 9일, 10월 최장 10일
   ③ 2027년 노동절·제헌절 대체공휴일과 현충일 대체공휴일이 없는 이유
   ④ 해외여행자 휴대품 면세 한도 $800·초과 세금 계산법
   ⑤ 주류·담배·향수 별도면세 총정리 (주류 2L·$400·병수 제한 폐지·담배 1종류·향수 100ml)
   ⑥ 세관 자진신고 30% 감면(최대 20만 원) vs 미신고 가산세 40%·60%
   각 편은 고유 title·description·canonical, `BreadcrumbList`+`FAQPage`+`Article` JSON-LD, FAQ 6문항, 표·체크리스트·콜아웃·관련 가이드·CTA·「함께 쓰면 좋은 도구」 21곳 포함.
5. **홈 상단** `a.top-guide`: 가이드 모음(`/guide/`) 진입 링크. **홈 하단** `section.xl-sec`: 가이드 모음 진입 카드 + 「함께 쓰면 좋은 도구」 21곳(자기 제외, 새 창 `rel="noopener"`). 기존 ‘연관 도구’ 카드(`div.links.siblinks`)에는 차세콕을 추가해 5곳(시급콕·요금콕·절세콕·쿠폰콕·차세콕)을 유지.
6. **홈 FAQ** `section.faq-mini`: 화면에 보이는 자주 묻는 질문 6개(= 홈 `FAQPage` JSON-LD).
7. **하단 푸터** `footer.site-foot`: 저장 기록은 브라우저 localStorage(`tk:leave:`·`tk:duty:`·`tk:plan:`·`tk:fx:`)에만 · Google AdSense 제3자 쿠키 · 정부 기관·관세청과 무관한 무료 계산기 안내.
8. **`<noscript>` 안내** 문구 추가. 원본에 SVG 심볼 참조가 없어 glyph 심볼은 추가하지 않았습니다.
9. JavaScript 동작·법령 상수·계산 로직·4개 탭·localStorage 키(`tk:leave:`·`tk:leave:total`·`tk:duty:`·`tk:plan:`·`tk:fx:`·`tk_tab`)·디자인 토큰은 미니앱과 동일(본문 `<script>` 문자열 동일, sha256 `b40d0871fb8216828ad83b2321606aff1f9f94e974e513963c79af4c68b8dfff`).
