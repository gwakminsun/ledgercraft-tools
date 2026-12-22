# Free Tools Site — LedgerCraft Studio · 택스렛저랩

무료 계산기 2개를 한 주소 아래에 묶은 **정적 SEO 사이트 번들**입니다. 서버·빌드·외부 요청 없이 동작하며, **GitHub Pages**(`gwakminsun/ledgercraft-tools`, 무료)에 배포되어 있습니다.

## 라이브 주소

| 페이지 | URL |
|---|---|
| 스튜디오 허브 (LedgerCraft Studio · 택스렛저랩) | https://gwakminsun.github.io/ledgercraft-tools/ |
| US — Free Freelance True Hourly Rate Calculator (2027) | https://gwakminsun.github.io/ledgercraft-tools/true-rate/ |
| KR — 2027 프리랜서 3.3%·2.2% 실수령액 계산기 | https://gwakminsun.github.io/ledgercraft-tools/kr-tax/ |
| robots.txt / sitemap.xml | https://gwakminsun.github.io/ledgercraft-tools/robots.txt · `.../sitemap.xml` |

- GitHub 저장소: https://github.com/gwakminsun/ledgercraft-tools (`main` / root, Deploy from a branch)
- canonical · og:url · og:image · JSON-LD · sitemap.xml · robots.txt 의 기준 주소는 모두 위 GitHub Pages 주소로 설정되어 있습니다. (플레이스홀더 없음)

## 폴더 구조

```
free-tools-site/
├── index.html              # 스튜디오 허브 — 두 계산기·유료 도구 링크
├── true-rate/
│   ├── index.html          # US Free Freelance True Hourly Rate Calculator (2027)
│   └── og-image.png        # 1200×630 OG 카드
├── kr-tax/
│   ├── index.html          # KR 2027 프리랜서 3.3%·2.2% 실수령액 계산기
│   └── og-image.png        # 1200×630 OG 카드
├── assets/
│   └── og-hub.png          # 허브 OG 카드 (1200×630)
├── robots.txt
├── sitemap.xml
└── README.md               # 이 파일
```

## 업데이트·재배포 방법

정적 사이트라 빌드 단계가 없습니다. 이 폴더의 파일을 고쳐 `gwakminsun/ledgercraft-tools` 저장소 `main` 브랜치에 커밋·푸시하면 1~2분 안에 반영됩니다. (GitHub 웹 UI 업로드도 동일)

- **다른 호스팅(Cloudflare Pages 등)으로 옮길 경우**에만 `https://gwakminsun.github.io/ledgercraft-tools` 를 새 기준 주소로 일괄 치환하세요 (끝에 `/` 없이). 대상: `index.html`, `true-rate/index.html`, `kr-tax/index.html`, `robots.txt`, `sitemap.xml`, 그리고 `../launch-kit-ready.md`.
- 내부 링크는 전부 상대 경로(`true-rate/index.html`, `../index.html`)라서 하위 경로(`/<저장소>/`)에서도 그대로 동작합니다.

## 배포 후 확인 체크리스트

- [ ] `https://gwakminsun.github.io/ledgercraft-tools/` — 허브가 열리고 카드 2개의 CTA가 각 계산기로 이동
- [ ] `.../true-rate/` — 기본값에서 `$122.72/hour` 표시, CTA 3개가 `https://minsun5.gumroad.com/l/true-rate-profit-os` 로 이동
- [ ] `.../kr-tax/` — 오늘 날짜 기준 3.3%, `2027-01-01` 로 바꾸면 2.2%·2,934,000원(300만 원 기준), CTA가 `https://kmong.com/gig/972502` 로 이동
- [ ] `.../robots.txt`, `.../sitemap.xml` 접근 가능
- [ ] Google Search Console(URL-prefix 속성) + Bing Webmaster Tools 에서 `sitemap.xml` 제출 → URL 검사로 색인 요청
- [ ] Google **Rich Results Test** 로 `/true-rate/`, `/kr-tax/` FAQ 리치 결과 인식 확인
- [ ] OG 미리보기(카카오톡/디스코드/X 등)에서 카드 이미지가 `og-image.png` / `assets/og-hub.png` 로 표시되는지 확인

## 알아둘 점

- **크몽 링크**: `kr-tax/index.html` 의 `#kmong-link` 와 허브의 크몽 CTA는 `https://kmong.com/gig/972502` 로 설정돼 있습니다. 상품이 **심사 승인되기 전에는 404**일 수 있으며, 허브에는 그 안내 문구가 표시됩니다. 승인되면 안내 문구(`※ 크몽 상품(#972502)은 심사 승인 후…`)는 지워도 됩니다.
- **원본과의 관계**: `true-rate/index.html` 은 `projects/monetization/true-rate-os/free-calculator/index.html`, `kr-tax/index.html` 은 `projects/monetization/freelancer-tax-app/free-calculator/index.html` 의 복사본입니다. 번들에서는 canonical·OG·JSON-LD URL, `og:image`, 허브로 돌아가는 링크(`../index.html`), US 페이지의 favicon 만 추가로 바꿨습니다. 원본 계산기를 수정하면 번들 사본에도 같은 변경을 반영하세요.
- **외부 요청 없음**: 세 페이지 모두 인라인 CSS/JS/SVG와 data-URI favicon만 사용합니다. 페이지 로드 시 외부 도메인으로 요청이 나가지 않습니다. (og-image는 메타 태그에만 쓰이고 페이지가 불러오지 않습니다.)
- **OG 이미지 재생성**: `projects/monetization/free-tools-site-checks/make_og.py` (프로젝트 내 번들 폰트 사용, 네트워크 불필요).
- **검증 스크립트**: `projects/monetization/free-tools-site-checks/verify_site.py` → 결과 `verification.json`, 스크린샷 `shots/`.
- **비용**: GitHub Pages 무료 티어 · 계정 생성·배포는 별도 작업(`🌐 GitHub Pages 무료 SEO 계산기 배포`)에서 진행. 이 번들 제작 과정에서는 지출 0원.
