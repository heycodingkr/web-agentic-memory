# MCP 프로토콜 거절 알림 4090 배포

2026-11-30 22:08:51 KST에 MeshCode #1054를 운영에 반영했다. 같은 날 20:14:09와 20:14:22 KST의 알림은 각각 `POST /mcp`, HTTP 200, `operation=unknown`, `invalid_input` 진단 기록과 일치했다. 이전 디스패처는 미지원 메서드, 누락됐거나 문자열이 아닌 도구 이름, 미등록 도구를 같은 값으로 기록했다. 당시 저장된 두 행으로는 구체 사유를 구분할 수 없다.

JSON 및 유한 SSE 응답의 `error.data.error_reason`과 진단 문서의 `mcp_rpc_error_reason`에 고정 코드를 기록한다. 미지원 notification은 빈 HTTP 202 응답을 반환하고 진단 문서에 `method_not_found`를 기록한다. 진단 메일은 이 필드가 있는 프로토콜 거절을 건너뛴다. [진단 명세](../spec/diagnostics.md)

| 항목 | 결과 |
| --- | --- |
| 운영 릴리스 | `20261130T130217Z-main-6c574f0` |
| 배포 소스 | `6c574f09423bbcd8d53433fee589c324322eea5e` |
| 이전 릴리스 | `20261127T234557Z-main-9c8d2e2` |
| 실행 API SHA-256 | `e450f436bb7d343b9567a6025f0dfd4ac2b9e453d48215159a17d44595969665` |
| DB 백업 | `/var/backups/web-agentic-memory/20261130T130217Z-main-6c574f0/production-before.dump` |

## 검증

- 수정 전 라우터 응답과 SQLite에서 사유가 누락됐고, 메일 테스트는 프로토콜 거절 네 건까지 발송 대상으로 분류했다. 수정 후 로컬 Rust 538개, 웹 84개, fmt와 Clippy를 통과했다. 메일 테스트는 프로토콜 거절을 제외하고 서버 오류를 포함했다.
- 고정 Linux 빌더에서 457개가 통과했다. 여기에는 일회용 PostgreSQL의 application 18개, email auth 2개, diagnostics 2개가 포함된다. 배포 바이너리를 별도 PostgreSQL에 연결해 세 사유 코드, 빈 202 응답, 정상 expand의 trace를 저장 행과 대조했다.
- 운영 HTTPS에서도 같은 다섯 trace가 PostgreSQL 기록과 일치했다. MCP 도구 10개와 버전 고정 expand, apex·API health, 공개 페이지 세 개의 해시를 확인했다. 실행 바이너리와 설치된 웹 파일 138개의 해시가 검증한 패키지와 일치했다.
- 전환 전후 공개 메모리의 현재 버전 38쌍, 공식 점수 880점, 운영 설정 12개의 해시·권한·소유자가 일치했다. 이전 릴리스를 보존했고 권한 0600의 백업은 `pg_restore -l`로 확인했다.

소스 비교에서 운영 전용 파일은 0개였다. 업로드 파일 9개와 Linux 소스 475개의 해시를 확인했다. macOS tar가 추가한 AppleDouble 파일은 업로드 전에 제거했다. 패키저의 기본 동작은 MeshCode #1055에 기록했다.

빌드와 검증 근거는 서버의 `builds/20261130T130217Z-main-6c574f0/`와 로컬의 Git 제외 디렉터리 `build/deploy-4090/mcp-rpc-20261130-W2qMC9/`에 있다. [운영 릴리스와 복구 절차](../../deploy/4090/release/README.md)
