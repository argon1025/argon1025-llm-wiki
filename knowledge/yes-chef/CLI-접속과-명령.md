---
name: CLI-접속과-명령
description: 터미널에서 어느 앱에 연결하고 워크플로 검증과 호출 결과를 어떻게 판정하는가?
---

# CLI 접속과 명령

앱을 먼저 켠다. 터미널에서는 설정에서 연결한 `yes-chef`를 쓰고, 노드 안에서는 엔진이 `PATH`에 넣은 CLI를 쓴다. 접속 주소는 `YES_CHEF_API_URL`이 우선이다. 지정하지 않으면 `config.json`의 포트, 빌드 기본 포트 순으로 `127.0.0.1`에 연결한다. 기본 빌드의 포트는 `4720`이다. [출처: yes-chef@b6a8628 `docs/architecture.md` AK-1~AK-5, `.env`, `packages/cli/src/run.ts`, `packages/core/src/system/cli-bin.ts`]

| 목적 | 명령과 판정 |
| --- | --- |
| 기존 정의 확인 | `yes-chef workflows`에서 ID를 찾고 `yes-chef workflow ID` 응답의 `definition`만 추출한다. `workflow schema`는 현재 앱의 정의 형식을 반환한다. |
| 검증·저장 | `yes-chef workflow validate < workflow.json`은 오류가 있어도 결과를 표준 출력에 쓰고 코드 `1`로 끝난다. 경고만 있으면 저장할 수 있다. `workflow save ID`에 같은 JSON을 넘기면 해당 정의 전체를 교체한다. |
| 프로필 저장 | `yes-chef profile save [ID]`는 표준 입력에서 JSON을 읽는다. `withoutSecrets`가 항상 켜진다. 시크릿 키를 보내면 빈 문자열이라도 저장을 거절하므로 키를 뺀다. |
| 작업 생성 | `yes-chef trigger ID`는 첫 CLI 트리거를 사용한다. `--input`이 표준 입력보다 우선이고 JSON으로 해석되면 해당 타입으로 전송한다. 작업 입력 스키마가 없으면 엔진이 항목을 텍스트로 바꾸며 `null`은 빈 문자열이 된다. 빈 표준 입력은 `null`, 명시한 `--input ''`은 빈 문자열이다. |
| 작업 조회 | `yes-chef task ID --events --after 20 --limit 50`은 20번 다음부터 최대 50건을 읽는다. 작업 노드 안에서 `yes-chef task`만 호출하면 자기 작업을 조회한다. 이벤트 조회에는 ID가 필요하다. |

[출처: yes-chef@b6a8628 `docs/architecture.md` AC-1~AC-9, `packages/cli/src/run.ts`, `packages/core/src/http/workflow-routes.ts`, `packages/core/src/engine/create-task.ts`, `packages/core/src/engine/task-title.ts`, `packages/core/src/engine/plugins.ts`]

일반 명령의 성공 결과는 표준 출력 JSON이다. 도움말과 버전은 텍스트다. 실패하면 표준 오류와 종료 코드를 함께 본다. `2`는 앱 연결 실패, `64`는 명령 사용법 오류, `1`은 그 밖의 오류다. [출처: yes-chef@b6a8628 `packages/cli/src/run.ts`]

`done`과 `ask`는 실행 ID가 있는 에이전트 전용이다. 목록 조회 에이전트는 `done`으로 항목 배열만 보낸다. 작업 제어와 삭제는 화면 또는 [HTTP API](../../references/yes-chef/b6a8628/api.md)에서 처리한다. [출처: yes-chef@b6a8628 `docs/requirements.md` N-2~N-3, `packages/core/src/engine/declare.ts`, `packages/cli/src/run.ts`]
