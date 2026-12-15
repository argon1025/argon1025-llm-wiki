---
name: CLI-접속과-명령
description: 터미널에서 어느 앱에 연결하고 워크플로 검증과 호출 결과를 어떻게 판정하는가?
---

# CLI 접속과 명령

CLI는 실행 중인 앱에 연결한다. 터미널이나 외부 스크립트에서 쓰려면 앱 설정에서 `yes-chef`를 연결한다. macOS는 실행 파일의 심볼릭 링크를 만들고 Windows는 사용자 `PATH`에 실행 폴더를 추가한다. 노드에서는 엔진이 에이전트의 `PATH`에 CLI를 넣으므로 이 단계가 필요 없다. [출처: yes-chef `packages/core/src/system/cli-link.ts`의 `posixLink`·`windowsPath`, `packages/core/src/engine/node-env.ts`의 `nodeEnv`, `packages/view/src/screens/settings/CliSection.tsx`]

접속 주소는 `YES_CHEF_API_URL`이 우선이다. 지정하지 않으면 `config.json`의 포트, 빌드 기본 포트 순으로 `127.0.0.1`에 연결한다. 기본 빌드의 포트는 `4720`이다. [출처: yes-chef `.env`, `packages/cli/src/config.ts`의 `readConfigPort`, `packages/cli/src/run.ts`의 `call`]

| 목적 | 명령과 판정 |
| --- | --- |
| 기존 정의 확인 | `yes-chef workflows`에서 ID를 찾고 `yes-chef workflow ID` 응답의 `definition`만 추출한다. `workflow schema`는 현재 앱의 정의 형식을 반환한다. |
| 검증·저장 | `yes-chef workflow validate < workflow.json`은 오류가 있어도 결과를 표준 출력에 쓰고 코드 `1`로 끝난다. 경고만 있으면 저장할 수 있다. `workflow save [ID]`에 같은 JSON을 주면 ID가 있을 때 정의 전체를 교체하고 생략하면 새 워크플로를 만든다. |
| 플러그인·프로필 조회 | `yes-chef plugins`로 노드·데이터 소스·프로필 유형을, `yes-chef profiles`로 저장한 프로필을 조회한다. 시크릿은 값이 저장된 필드명만 보인다. |
| 프로필 저장 | `yes-chef profile save [ID]`는 표준 입력에서 JSON을 읽는다. `withoutSecrets`가 항상 켜진다. 시크릿 키를 보내면 빈 문자열이라도 저장을 거절하므로 키를 뺀다. |
| 작업 생성 | `yes-chef trigger ID`는 첫 CLI 트리거를 사용한다. `--input`이 표준 입력보다 우선이고 JSON으로 해석되면 해당 타입으로 전송한다. 작업 입력 스키마가 없으면 엔진이 항목을 텍스트로 바꾸며 `null`은 빈 문자열이 된다. 빈 표준 입력은 `null`, 명시한 `--input ''`은 빈 문자열이다. |
| 작업 목록 | `yes-chef tasks --workflow ID --status stopped`처럼 워크플로와 [상태](작업-상태와-알림.md)를 지정할 수 있다. 각 필터는 생략할 수 있다. |
| 작업 조회 | `yes-chef task ID`는 상태·결과·실행 이력을 반환한다. 작업 노드 안에서 `yes-chef task`만 호출하면 자기 작업을 조회한다. `yes-chef task ID --events --after 20 --limit 50`은 20번 다음부터 최대 50건을 읽는다. 이벤트 조회에는 ID가 필요하다. |

[출처: yes-chef `packages/cli/src/run.ts`의 `commands`·`editor`·`task`·`trigger`, `packages/core/src/engine/create-task.ts`의 `pickTrigger`, `packages/core/src/engine/task-title.ts`의 `inputText`, `packages/core/src/engine/plugins.ts`의 `schemaFor`·`visibleProfile`]

일반 명령의 성공 결과는 표준 출력 JSON이다. 도움말과 버전은 텍스트다. 실패하면 표준 오류와 종료 코드를 함께 본다. `2`는 앱 연결 실패, `64`는 명령 사용법 오류, `1`은 그 밖의 오류다. [출처: yes-chef `packages/cli/src/run.ts`의 `run`·`call`]

## 노드의 결과와 질문을 선언할 때

`yes-chef done`과 `yes-chef ask`는 실행 ID가 있는 에이전트 전용이다. 작업 에이전트는 완료 결과를 `done`의 표준 입력으로 보내고, 답변이 필요하면 `ask`를 호출하고 질문은 대화에 남긴다. 목록 조회 에이전트는 `done`으로 항목 배열만 보낸다. [출처: yes-chef `packages/cli/src/run.ts`의 `declaration`, `packages/core/src/engine/declare.ts`의 `declareTask`, `packages/core/src/engine/lists.ts`]

출력 스키마가 있는 작업 노드는 엔진이 `done`을 받을 때 JSON으로 해석해 검사한다. 거절되면 오류를 고쳐 다시 선언한다. 스키마가 없으면 결과를 텍스트로 저장하고 작업 대화에 Markdown으로 표시한다. 수락 후의 판정은 [턴 종료 신호](완료와-질문-선언.md)에 따른다. [출처: yes-chef `packages/core/src/engine/declare.ts`의 `declareTask`, `packages/view/src/screens/task-dialog/StepLog.tsx`, `packages/view/src/screens/task-dialog/StepValue.tsx`]

[작업 제어](작업-중단과-재개.md)와 [워크플로 삭제](워크플로-저장과-변경.md#워크플로-전체-삭제)는 화면 또는 로컬 HTTP API에서 처리한다. CLI에는 중단·재개·확인 후 진행 명령이 없으며 향후 지원 여부는 미정이다. [출처: yes-chef `packages/cli/src/run.ts`의 `commands`, `packages/core/src/http/conversation-routes.ts`, `packages/core/src/http/workflow-routes.ts`]
