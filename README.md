# ChemToolbox (공개 Shell)

혼합가스 안전·분석 통합 도구 — GitHub Pages 에 올려 쓰는 서버 없는 정적 PWA 입니다.

이 저장소는 **공개 Shell(기본 프로그램)** 만 담습니다. 실제 계산 코드와 데이터는 별도의
비공개 패키지(`.ctpkg` / `.ctbundle`)로 만들어, 앱 안의 [패키지 관리] 화면에서 이 기기에
등록하는 방식입니다. (공개 Shell + 비공개 모듈 패키지 아키텍처, 지침 16장 참조)

## 적용(배포) 방법

1. 배포용 ZIP 의 내용 전체를 이 저장소 루트에 덮어쓴다.
2. GitHub Pages 설정이 `main` / `(root)` 인지 확인한다.
3. 배포 후 앱을 **두 번** 열어야 새 버전이 적용된다. (서비스 워커 갱신 특성)
   - v2.0.4 부터는 새 버전이 준비되면 화면 아래에 "새 버전이 준비되었습니다" 배너가 뜨고,
     [새로고침해서 적용] 을 누르면 바로 적용된다.
   - iPad 홈 화면 앱이 갱신되지 않을 때: Safari 설정 → 웹사이트 데이터 삭제 후 다시 [홈 화면에 추가].

## 버전 이력

### v2.0.4 (2026-12-17)
- 신규: **계산 이력 저장소 (Dexie.js 4.4.7, Apache-2.0)** — ATE Mix·가연성·검지관 계산 결과를
  기기의 IndexedDB(`ct-history`)에 기록. [패키지 관리] 탭의 "계산 이력" 카드에서 확인·삭제.
  백업(.ctbackup)에 이력이 함께 저장되고 복원 시 돌아온다.
  - 기존 데이터(`ct-store`, localStorage)와는 **완전히 별개 저장소**라서 기존 기능·데이터에 영향 없음.
  - 스키마 변경 시에는 `store.js` 에 `version(n+1)` 블록을 추가하는 방식(마이그레이션)으로 진행.
- 개선: 서비스 워커 업데이트 배너(위 참조). `vendor/dexie.min.js` 를 오프라인 캐시 목록에 추가.
- 캐시 버전: `ct-shell-2.0.4`

### v2.0.3 (이전 버전)
- 공개 Shell + 패키지 등록/롤백/백업 구조 확립, Pyodide 자체 호스팅, SHA-256 무결성 검사.

## 외부 라이브러리 (vendor/)

| 파일 | 버전 | 라이선스 | 출처 |
|---|---|---|---|
| `vendor/dexie.min.js` | 4.4.7 | Apache-2.0 (`vendor/LICENSE-Dexie.txt`) | https://github.com/dexie/Dexie.js |

- Pyodide 는 `pyodide/` 폴더에 자체 호스팅 (MPL-2.0, https://github.com/pyodide/pyodide).
- 그 외 외부 요청: 없음. (PubChem 조회는 사용자가 CAS 조회에서 직접 요청할 때만 발생)

## 이 저장소에 올리면 안 되는 것

`.ctpkg` / `.ctbundle` / `.ctbackup` 패키지·백업 파일, 검지관 CSV, `gastube.db`, 실제 업무
자료, API 키·개인 정보. (`.gitignore` 참조) 계산 코드·DB 는 비공개 저장소에서 관리합니다.
