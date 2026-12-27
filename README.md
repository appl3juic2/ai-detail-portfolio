# AI 상세페이지 제작 포트폴리오 (원페이지)

스마트스토어 초보 셀러를 위한 **AI 활용 상세페이지 제작** 외주 서비스 소개 원페이지입니다.
모든 작업물은 가상 브랜드 **MOONLIT**으로 제작한 데모 샘플이며, 실제 고객 사례·후기가 아닙니다.

**▶ 라이브: https://appl3juic2.github.io/ai-detail-portfolio/**

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 포트폴리오 원페이지 — 히어로 · 작업물 · 가격 3단 · 진행 절차 · FAQ · 문의 |
| `sample-detail.html` | 작업물 01 샘플 상세페이지 전체 (MOONLIT 달빛 무드 캔들 200g · 가상 데모) |
| `assets/fonts/` | Pretendard woff2 6종 (SIL Open Font License 1.1) |
| `assets/img/` | 상세페이지·카드뉴스 미리보기 PNG 5장 |
| `.nojekyll` | Jekyll 처리 없이 정적 파일 그대로 서빙 |

## 배포

- GitHub Pages · `main` 브랜치 `/` 루트 · 빌드 도구 없음
- 외부 CDN·외부 이미지·외부 스크립트 없음. 모든 자산은 상대 경로(`assets/...`)라 `/ai-detail-portfolio/` 서브경로에서 그대로 동작합니다.

## 크몽 서비스 URL 교체 위치

크몽 서비스 등록 후에는 `index.html`의 **CONTACT 섹션 버튼 한 곳**만 바꾸면 됩니다.

- 바로 위 주석: `<!-- 크몽 등록 후 이 버튼의 href에 서비스 URL을 붙여넣으면 됩니다. -->`
- 버튼: `<a class="btn" href="#pricing">크몽 서비스 페이지에서 문의 →</a>` → `href`에 크몽 서비스 URL 입력
- 아래 안내문: `※ 서비스 링크는 크몽 등록 후 연결됩니다. 가격·구성은 크몽 서비스 페이지 기준입니다.` 문구를 등록 상태에 맞게 수정

## 안내

- 본 페이지에는 개인 연락처·이메일·전화번호를 게시하지 않습니다.
- 표시 가격·구성·기간은 등록 시점에 달라질 수 있습니다.
- 폰트: Pretendard (SIL Open Font License 1.1). 이미지는 CSS·SVG 자체 제작.
