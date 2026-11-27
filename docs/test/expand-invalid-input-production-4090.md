# MCP expand 진단 사유 4090 배포

2026-11-28 08:51:12 KST에 #990을 운영에 반영했다. 유효하지 않은 인수나 찾을 수 없는 메모리·버전은 MCP 응답과 알림 메일에 고정 사유 코드로 표시된다. 진단 문서는 선택 필드 `expand_error_reason`에 같은 코드를 저장해 이전 릴리스에서도 읽을 수 있다. 원래 trace `22437048125f21b999982b746d87be98`에는 사유 코드가 없어 거절 원인을 복원할 수 없다. [진단 명세](../spec/diagnostics.md)

| 항목 | 결과 |
| --- | --- |
| 운영 릴리스 | `20261127T234557Z-main-9c8d2e2` |
| 배포한 소스 | `9c8d2e248c56a05a9d3c61095879cbb73c1ef3f0` |
| 이전 릴리스 | `20261120T023439Z-main-adea96b` |
| 실행 API SHA-256 | `c3eeac1dba9300181c7b69a7d21642e062eaa7f81cf2e1b98a9bfe5567fccaca` |
| DB 백업 | `/var/backups/web-agentic-memory/20261127T234557Z-main-9c8d2e2/production-before.dump` |
| 보존 확인 | 메모리·현재 버전 ID 38쌍, 공식 점수 880점, 설정 파일 12개의 해시·권한·소유자 일치 |

## 검증

- #992는 macOS에서 CLI 테스트 fixture의 연결 소켓이 nonblocking 모드를 상속해 `WouldBlock`을 반환하는 문제였다. 수정 전 기존 테스트에서 재현했다. 연결을 받은 소켓을 blocking으로 설정한 뒤 같은 테스트 바이너리를 20회 실행해 200개 검사에 통과했다. 테스트 수정 커밋 `2d26820`은 배포 소스의 이력에 포함된다.
- 로컬 Rust 537개 통과, 32개 ignored. 웹 테스트 84개, fmt, Clippy 및 diff 검사 통과. 고정 Linux builder에서는 456개가 통과했다. Linux 기본 실행의 ignored 항목 중 PostgreSQL application, email auth, diagnostics 검사를 일회용 DB에서 별도로 실행했다.
- 운영 전용 소스가 0개임을 확인했다. 소스 manifest 641개 파일, Linux에서 푼 소스 474개 파일, 정적 웹 138개 파일의 해시를 대조했다. 업로드 파일 9개의 SHA-256이 일치했다.
- 배포 바이너리를 사용한 일회용 PostgreSQL 검사에서 JSON 문자열 level은 `invalid_level`, SSE의 미등록 버전은 `memory_not_found`를 반환했다. 두 실패에서 응답 본문·헤더·DB의 trace와 사유가 일치했다. 정상 expand의 응답 헤더 trace도 DB와 일치했다. 메일 본문 형식은 자동 테스트에서 확인했다.
- 운영에서 apex/API health, MCP 도구 목록, 버전을 고정한 정상 expand, 공개 페이지를 확인했다. 정상 expand trace `9b6b973361914e06966d7f40349a1fca`가 PostgreSQL에 기록됐다. 제공 중인 웹 엔트리 3개와 실행 중인 API 바이너리가 패키지 해시와 일치했다.

전환 시 이전 릴리스와 권한 0600의 PostgreSQL 백업을 보존했다. 서버의 `builds/20261127T234557Z-main-9c8d2e2/`와 로컬의 Git 제외 경로 `build/deploy-4090/expand-reason-20261127T234359Z/`에서 빌드 및 검증 기록을 확인할 수 있다. [운영 릴리스와 복구 절차](../../deploy/4090/release/README.md)
