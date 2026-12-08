# 보장영역 배너 프로토타입

차량 리스트 보장영역 배너의 모션과 스크롤 동작을 화면 목업에서 확인하는 프로토타입입니다.
목업 안을 스크롤하면 접힌 배너가 상단에 붙는 스크롤 배너로 바뀌고, 배너를 누르면 펼쳐집니다.

- 프로토타입: https://socar-bora.github.io/coverage-banner-motion/
- 케이스: 완전보장 · 실속보장 · 완전면책
- 상태: 스크롤 전 접힘 · 스크롤 전 펼침 · 스크롤 접힘 · 스크롤 펼침

## 파일

- `lottie/` — Lottie JSON
  - 스크롤 전 접힘: 케이스별 헤드라인 텍스트 물결(`…-text-wave.json`), 뱃지 회전(`…-badge-spin-3d-lite.json`), 배너 전체(`…-banner-motion-lite.json`)
  - 펼침(스크롤 전·스크롤 공통): 타이틀 텍스트 물결(`expanded-title-text-wave.json`), 케이스별 배너 전체(`expanded-…-banner-motion-lite.json`). 뱃지 회전은 접힘과 같은 파일
  - 스크롤 접힘: 케이스별 배너 전체(`…-scroll-banner.json`). 실속보장은 문구가 바뀌지 않는 정지 파일
- `gif/` — 케이스별 GIF
  - 스크롤 전 접힘: 화면 목업, 배너, 텍스트, 뱃지
  - 스크롤 전 펼침(`expanded-…`): 화면 목업, 배너
  - 스크롤 접힘(`scroll-…`): 화면 목업, 배너. 실속보장 배너는 정지 이미지(PNG)
  - 스크롤 펼침(`scroll-expanded-…`): 화면 목업

## 바로 가는 주소

주소 뒤에 붙이고, 여러 개는 `&`로 잇습니다. 예: `?state=scroll-expanded&case=full-waiver`

- `?state=pre-collapsed` · `pre-expanded` · `scroll-collapsed` · `scroll-expanded`
- `?case=full-coverage` · `value-coverage` · `full-waiver`
- `?view=banners` — 배너만 보기
