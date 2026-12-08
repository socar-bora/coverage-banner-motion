# 보장영역 배너 모션 프리뷰

차량 리스트 보장영역 배너(스크롤 전)의 닫힘·펼침 두 상태 Lottie 모션 프리뷰입니다.

- 프리뷰: https://socar-bora.github.io/coverage-banner-motion/
- `lottie/` — Lottie JSON
  - 닫힘: 케이스별 헤드라인 텍스트 물결(`…-text-wave.json`), 뱃지 회전(`…-badge-spin-3d-lite.json`)
  - 펼침: 타이틀 텍스트 물결(`expanded-title-text-wave.json`, 세 케이스 공통), 케이스별 배너 전체(`expanded-…-banner-motion-lite.json`). 뱃지 회전은 닫힘과 같은 파일
- `gif/` — 케이스별 GIF. 닫힘(화면 목업, 배너, 텍스트, 뱃지)과 펼침(`expanded-…`: 화면 목업, 배너)

주소 뒤에 붙여 바로 열 수 있습니다.

- `?state=expanded` — 펼침 상태
- `?case=value-coverage`, `?case=full-waiver` — 실속보장, 완전면책
- `?view=banners` — 배너만 보기
- 여러 개는 `&`로 잇습니다. 예: `?state=expanded&case=full-waiver`
