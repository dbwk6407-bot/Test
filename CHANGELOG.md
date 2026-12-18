# Changelog

## [2.0.4] - 2026-12-17

### 추가
- `store.js`: Dexie.js 기반 계산 이력 저장소 (별도 DB `ct-history`, 기존 데이터 무영향)
  - ATE Mix / 가연성 / 검지관 계산 실행 시 자동 기록
  - [패키지 관리] 탭 "계산 이력" 카드: 목록 보기 · 비우기
  - 백업(.ctbackup)에 `history` 필드 추가(선택), 복원 시 반영 (구버전 백업과 호환)
- `README.md`, `CHANGELOG.md`, `.gitignore` (공개 저장소 보호용)
- `vendor/dexie.min.js` 4.4.7 + `vendor/LICENSE-Dexie.txt` (Apache-2.0)

### 변경
- `index.html`: `SHELL_VER 2.0.3 → 2.0.4`, Dexie 로드, 계산 이력 카드와 기록 훅,
  서비스 워커 "새 버전 준비됨" 배너 (업데이트 적용 편의)
- `sw.js`: 캐시 `ct-shell-2.0.3 → ct-shell-2.0.4`, `vendor/` 2개 파일을 캐시 목록에 추가

### 검증 상태
- 성공: JS 문법 검사(node --check) — sw.js / store.js / index.html 인라인 스크립트
- 미실행: 실제 기기(폰/iPad)·실제 Pyodide 로드·오프라인 동작 — 사용자 확인 필요

## [2.0.3] - 이전
- 공개 Shell 기반 비공개 모듈 패키지 아키텍처 최초 확립 (지침 16장).
