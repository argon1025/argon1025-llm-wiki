# yes-chef 용어집

> [YesChef 업무 목차](../../../knowledge/yes-chef/_index.md) · [등록 당시 자료](README.md) · `yes-chef@b6a8628 docs/glossary.md`

[요구사항](requirements.md) · [아키텍처](architecture.md) · 한국어 화면 문구(`packages/view/src/i18n/ko.ts`) · 영어 화면 문구(`packages/view/src/i18n/en.ts`)

문서와 화면은 이 용어집의 한국어·영어 명칭을 사용합니다. 문서와 구현이 다르면 코드의 동작과 데이터 구조를 기준으로 문서를 수정합니다.

| 구분                        | 확인할 내용                                                   |
| --------------------------- | ------------------------------------------------------------- |
| [상태와 제어](#상태와-제어) | 작업 상태·사유, 대시보드 집계, 작업 제어                      |
| [도메인 용어](#도메인-용어) | 워크플로, 노드, 트리거, 워크플로 도우미, 플러그인 설정 프로필 |
| [표현과 표기](#표현과-표기) | 화면과 개발 문서에서 쓰는 표현                                |
| [코드 식별자](#코드-식별자) | 메서드·타입·번역 키, 저장 형식과 외부 계약                    |

## 상태와 제어

### 작업 집계

**진행 중**은 실행 대기·실행 중·외부 응답 대기의 합계입니다. **열린 작업**은 여기에 사용자 확인이 필요한 작업을 더한 목록입니다. 아래는 여섯 상태에 작업이 하나씩 있을 때의 집계 예시(`packages/view/src/tasks/status.ts`)입니다.

| 범위          | 한국어        | 영어            | 코드와 집계 결과                                          |
| ------------- | ------------- | --------------- | --------------------------------------------------------- |
| 상태 배지     | 실행 중       | Running         | `status === 'running'` 1건                                |
| 요약·사이드바 | 진행 중       | Active          | `active` 3건. 실행 대기·실행 중·외부 응답 대기            |
| 사용자 확인   | 확인 필요     | Needs attention | `attention` 2건. 사용자 응답 대기·중지                    |
| 카드 목록     | 열린 작업     | Open tasks      | `splitTasks().open` 5건. 진행 중과 확인 필요를 합산       |
| 기록 목록     | 작업 히스토리 | Task history    | `splitTasks().finished` 1건. 완료와 사용자 종료 모두 포함 |

`active`, `attention`, `finished`는 TaskGroup(`packages/core/src/records.ts`) 값입니다. 오늘 종료(`packages/view/src/screens/dashboard/summary.ts`)는 작업 히스토리에서 `updatedAt`이 오늘인 건만 셉니다.

대시보드에서 워크플로를 선택하면 요약과 두 작업 목록에 같은 필터가 적용됩니다. 사이드바(`packages/view/src/app/sidebar/Sidebar.tsx`)의 대시보드 건수는 필터와 관계없이 전체 진행 중 작업을 셉니다.

### 작업 상태와 사유

[작업 상태](architecture.md#작업-상태)는 상태 6개와 사유 8개로 구분합니다. TaskStatus(`packages/core/src/records.ts`)는 `TaskReasons`의 키이고, `TaskReason`은 사유 문자열의 유니온입니다. `TaskState`가 상태와 사유의 유효한 조합을 정의합니다.

| `TaskStatus`      | 한국어           | 영어                       | 의미                                    |
| ----------------- | ---------------- | -------------------------- | --------------------------------------- |
| `queued`          | 실행 대기        | Queued                     | 작업 생성 직후이거나 실행 순서를 기다림 |
| `running`         | 실행 중          | Running                    | 노드를 실행하고 있음                    |
| `waiting`         | 외부 응답 대기   | Awaiting external response | 플러그인이 외부 서비스의 응답을 확인 중 |
| `action-required` | 사용자 응답 대기 | Action required            | 앱에서 답변·승인·확인을 기다림          |
| `stopped`         | 중지             | Stopped                    | 오류나 중단으로 자동 진행이 중지됨      |
| `finished`        | 종료             | Finished                   | 이 작업에서는 더 진행할 수 없음         |

| 소속 상태         | `TaskReason`  | 한국어                   | 영어                |
| ----------------- | ------------- | ------------------------ | ------------------- |
| `action-required` | `question`    | 질문                     | Question            |
|                   | `approval`    | 도구 사용 승인           | Tool approval       |
|                   | `review`      | 완료 확인                | Review              |
| `stopped`         | `error`       | 실행 오류                | Execution error     |
|                   | `undeclared`  | 선언 누락                | Missing declaration |
|                   | `interrupted` | 사용자 요청 또는 앱 종료 | Interrupted         |
| `finished`        | `done`        | 완료                     | Completed           |
|                   | `closed`      | 사용자 종료              | Closed by user      |

상태 배지(`packages/view/src/status.tsx`)는 `stateLabel()`로 상태와 사유를 함께 표시합니다. 작업 카드와 그래프의 `stateCaption()`은 사용자 응답 대기와 중지 사유를 짧게 표시합니다.

| 위치             | 한국어                  | 영어                       |
| ---------------- | ----------------------- | -------------------------- |
| 질문 대기 배지   | 사용자 응답 대기 · 질문 | Action required · Question |
| 같은 작업의 카드 | 답변 필요               | Reply needed               |
| 오류 중지 배지   | 중지 · 실행 오류        | Stopped · Execution error  |
| 같은 작업의 카드 | 실행 오류               | Failed                     |

`interrupted`는 사용자가 중단한 경우(`packages/core/src/engine/human.ts`)와 앱 종료 후 복구한 경우(`packages/core/src/engine/recovery.ts`)에 공통으로 씁니다. 어느 쪽인지는 상세 메시지에서 확인합니다.

### 작업 제어

HumanAction(`packages/core/src/records.ts`) 값은 엔진 메서드(`packages/core/src/engine/human.ts`)와 [API 경로](api.md)의 마지막 구간에 그대로 쓰입니다. 버튼 이름은 실행 가능한 상태(`packages/view/src/tasks/actions.ts`)와 동작에 맞춥니다.

| 값과 메서드   | 한국어       | 영어       | 적용 조건과 동작                                                                 |
| ------------- | ------------ | ---------- | -------------------------------------------------------------------------------- |
| `proceed()`   | 확인 후 진행 | Proceed    | 완료 확인 후 다음 노드로 이동하고, 마지막 노드면 작업 완료                       |
| `resume()`    | 재개         | Resume     | `stopped/interrupted`에서 저장한 세션이나 폴링 상태를 사용. 없으면 처음부터 실행 |
| `rerun()`     | 노드 재실행  | Rerun node | 질문·완료 확인·중지 상태에서 현재 설정으로 새 노드 실행을 시작                   |
| `interrupt()` | 중단         | Interrupt  | 진행 중 그룹 또는 도구 사용 승인 대기에서 중단. 이후 재개 가능                   |
| `close()`     | 작업 종료    | Close task | `finished` 이외의 모든 상태에서 `finished/closed`로 종료. 재개 불가              |

`stopped/interrupted`에서 이어 갈 세션이나 폴링 상태가 없으면 두 API 모두 노드를 처음부터 실행합니다. 작업 대화(`packages/view/src/screens/task-dialog/TaskActions.tsx`)는 중복되는 **노드 재실행**을 숨기고 **재개**를 누르면 처음부터 실행할지 묻습니다.

예를 들어 `telegram/ask`가 `waiting`에 진입해 폴링 상태를 저장(`packages/core/src/engine/plugin-node.ts`)했다면 **재개**는 `poll()`부터, **노드 재실행**은 `execute()`부터 시작합니다. 질문 전송 후 상태를 저장하기 전에 중단되면 재개해도 메시지를 다시 보낼 수 있습니다.

### 객체별 상태 구분

| 대상           | 코드                            | 한국어 / 영어                                                                                          | 구분 기준                                                                                                                                      |
| -------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 노드 실행 기록 | `RunRecord.status`              | `done` 완료 / Completed, `failed` 실패 / Failed, `cancelled` 취소 / Cancelled                          | 실행 기록(`packages/core/src/engine/node-runner.ts`) 한 건의 결과. 작업의 종료 여부와 별개                                                  |
| 에이전트 선언  | `declareDone()`, `declareAsk()` | `done` 완료 선언 / Declare completion, `ask` 질문 선언 / Request user input                            | 노드가 `yes-chef done`으로 테스트 실패를 보고해도 노드 실행은 완료될 수 있음                                                                   |
| 도우미 대화    | `ChatStatus`                    | `idle` 대기 / Idle, `running` 응답 중 / Responding, `approval` 승인 대기 / Awaiting approval           | 대화 상태(`packages/core/src/records.ts`)는 작업 상태와 독립적                                                                              |
| 서브에이전트   | `SubagentStatus`                | `running` 실행 중 / Running, `done` 완료 / Completed, `failed` 실패 / Failed, `stopped` 중지 / Stopped | 서브에이전트(`packages/core/src/agents/adapter.ts`) 한 개의 상태                                                                            |
| 목록 조회      | `ListState.status`              | `idle` 대기 / Idle, `fetching` 조회 중 / Fetching, `error` 오류 / Error                                | 조회 상태(`packages/core/src/engine/contracts.ts`)는 공개 API 타입(`packages/core/src/api-types.ts`)으로도 제공. 작업 생성과는 별도 단계 |

## 도메인 용어

### 워크플로와 실행 단위

워크플로 정의(`packages/core/src/workflow/types.ts`)와 작업 저장 타입(`packages/core/src/records.ts`)에서 사용하는 실행 단위입니다.

| 한국어             | 영어                   | 코드                                                    | 의미와 표기 기준                                                                               |
| ------------------ | ---------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 워크플로           | Workflow               | `WorkflowDefinition`, `getWorkflow()`                   | 트리거, 시작 노드, 노드와 연결을 정의한 실행 절차                                              |
| 워크플로 그룹      | Workflow group         | `WorkflowGroup`(`packages/core/src/config/types.ts`) | 사이드바에서 워크플로를 묶는 사용자 설정. 상태별 집계인 `TaskGroup`과 구분                     |
| 워크플로 엔진      | Workflow engine        | `EngineApi`, `createEngine()`                           | [노드 실행·상태 전이·복구](architecture.md#프로세스-구조)를 담당                               |
| CLI                | Command-line interface | `yes-chef`, `run()`                                     | [로컬 API를 호출하는 명령줄 도구](architecture.md#cli)                                         |
| 트리거             | Trigger                | `TriggerDefinition`, `callTrigger()`                    | 작업을 시작할 조건과 입력을 정의                                                               |
| 작업               | Task                   | `TaskRecord`, `createTask()`                            | 입력 하나를 처리하는 워크플로 실행 단위. 한 작업 안에서 노드를 순서대로 실행                   |
| 노드               | Node                   | `NodeDefinition`, `startNode()`                         | 워크플로에 정의한 단계. 노드 이름을 바꿔도 ID는 유지                                           |
| 노드 실행          | Node run               | `CurrentRun`, `beginRun()`                              | 노드를 한 번 실행할 때마다 새 실행 ID를 발급                                                   |
| 노드 실행 기록     | Node run history       | `RunRecord`, `runs.jsonl`                               | 종료된 노드 실행별 상태·결과·세션·비용                                                         |
| 작업 이벤트        | Task event             | `TaskEvent`, `events.jsonl`                             | 메시지, 도구 호출, 상태 변경 등 작업 중 발생한 이벤트                                          |
| 작업 폴더          | Task directory         | `workflows/{workflowId}/tasks/{taskId}/`                | [데이터 루트](architecture.md#저장) 아래에 작업별로 생성. 상태·기록 파일과 워크스페이스를 포함 |
| 워크스페이스       | Workspace              | `workspaceDir()`, `ctx.task.workspace`                  | 같은 작업의 노드가 함께 쓰는 전용 `workspace/`. 편집기의 현재 작업 경로(`$task.workspace`)     |
| 워크플로 공유 폴더 | Workflow shared folder | `workflows/{workflowId}/shared/`                        | 같은 워크플로의 작업들이 함께 쓰는 공간. 편집기의 워크플로 공유 경로(`$workflow.shared`)       |
| 작업 디렉터리      | Working directory      | `StartOptions.cwd`                                      | 프로세스가 시작하는 경로. 작업·목록 조회·도우미 대화마다 달라짐                                |

```text
워크플로 PR 리뷰
├ 작업 A (PR 123) → 리뷰 노드 실행 1회차 → 같은 노드 재실행 2회차
└ 작업 B (PR 456) → 리뷰 노드 실행 1회차
```

### 노드와 데이터 전달

| 한국어         | 영어                       | 코드                                                                                                                           | 의미와 표기 기준                                                                                                         |
| -------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| 에이전트 노드  | Agent node                 | `AgentNode` · `agent`                                                                                                          | 프롬프트를 실행하고 완료·질문을 선언                                                                                     |
| 조건 노드      | Condition node             | `ConditionNode` · `condition`                                                                                                  | 비교 결과로 참·거짓 분기를 선택. 다음 노드가 참조할 출력은 없음                                                          |
| 플러그인 노드  | Plugin node                | `PluginNode` · `plugin`                                                                                                        | `use`로 플러그인의 노드 정의를 참조                                                                                      |
| 노드 연결      | Edge                       | `EdgeDefinition`, `edges`                                                                                                      | 다음에 실행할 노드를 지정. 조건 분기는 `when`으로 구분                                                                   |
| 입력 매핑      | Input mapping              | `inputs`, `itemInput()`(`packages/core/src/triggers/items.ts`), `resolveInputs()`(`packages/core/src/nodes/bindings.ts`) | 트리거는 목록 항목을 워크플로 입력으로, 플러그인 노드는 바인딩을 실행 입력으로 변환                                      |
| 입력 바인딩    | Input binding              | `Binding`, `NodeBinding`                                                                                                       | `Binding`은 참조 또는 고정값. 플러그인 노드의 `NodeBinding`은 문자열 템플릿도 허용                                       |
| 참조           | Reference                  | `parseRef()`, `resolveRef()`                                                                                                   | 트리거 입력(`input.pr`), 노드 결과(`n1.summary`), 기본 변수(`$today`)에서 값을 조회                                      |
| 고정값         | Literal value              | `{ value: … }`, `isLiteral()`                                                                                                  | 참조 해석 없이 그대로 사용할 JSON 값                                                                                     |
| 기본 변수      | Built-in variable          | `BuiltinRef`, `BUILTIN_REFS`                                                                                                   | 노드 시작 시 엔진이 값을 정하는 [문자열 참조](architecture.md#노드-기본-변수)                                            |
| 문자열 템플릿  | String template            | `TemplateBinding`, `resolveTemplate()`, `resolvePrompt()`                                                                      | 플러그인 입력과 에이전트 프롬프트에서 `{ template: "{{n1.summary}}" }`의 참조를 치환. 일반 프롬프트 문자열은 그대로 전달 |
| 입력 스키마    | Input schema               | `WorkflowDefinition.input`, `PluginNodeDef.input`                                                                              | 워크플로나 플러그인 노드가 받을 값의 구조                                                                                |
| 출력 스키마    | Output schema              | `AgentNode.output`, `PluginNodeDef.output`                                                                                     | 노드가 반환할 값의 구조. 생략 시 에이전트는 텍스트, 플러그인은 결과 없음                                                 |
| 실행 결과      | Result                     | `RunRecord.result`, `TaskDetail.results`                                                                                       | 실제 실행으로 얻은 값. 그래프의 입출력 정의는 '출력', 실행 기록의 값은 '결과'로 표기                                     |
| 직전 결과      | Previous result            | `previousResult()`                                                                                                             | 결과를 남긴 가장 최근 노드의 값. 재실행 중인 노드 자신의 이전 결과는 제외                                                |
| 검증 오류·경고 | Validation error / warning | `Issue`, `ValidationResult.errors`, `warnings`                                                                                 | 오류는 저장을 막고 경고는 저장을 허용                                                                                    |

입력 처리(`packages/core/src/nodes/bindings.ts`)와 직전 결과 조회(`packages/core/src/engine/history.ts`)는 다른 경로입니다. 예를 들어 리뷰 → 알림 → 수정 순서라면 알림은 출력이 없으므로 수정 노드의 직전 결과는 리뷰 결과입니다.

### 조건 연산자

조건 노드의 연산자 12개(`packages/core/src/workflow/types.ts`)는 `CONDITION_OPS`에서 `ConditionOp` 타입을 만듭니다. 편집기·그래프·실행 기록에서 같은 이름을 쓰고, 공간이 좁은 그래프에서는 비교 기호를 씁니다.

| 코드 값                    | 한국어                                 | 영어                                       |
| -------------------------- | -------------------------------------- | ------------------------------------------ |
| `eq`, `ne`                 | 같음 (=), 다름 (≠)                     | Equals, Does not equal                     |
| `contains`, `not-contains` | 포함, 미포함                           | Contains, Does not contain                 |
| `starts-with`, `ends-with` | 다음으로 시작, 다음으로 끝남           | Starts with, Ends with                     |
| `gt`, `gte`, `lt`, `lte`   | 초과 (>), 이상 (≥), 미만 (<), 이하 (≤) | Greater than, At least, Less than, At most |
| `empty`, `not-empty`       | 비어 있음, 비어 있지 않음              | Is empty, Is not empty                     |

비어 있음 판정(`packages/core/src/nodes/condition.ts`)은 속성 누락, `null`, `""`, `[]`, `{}`을 포함하며 `0`과 `false`는 제외합니다.

### 트리거와 목록

시작 방식은 `manual`, `cron`, `cli` 세 가지입니다. 목록 선택(`packages/view/src/screens/workflow-detail/triggers.ts`)은 화면에서 입력을 받는 방식입니다. 목록이 있는 Cron 트리거도 사용자가 항목을 선택해 실행할 수 있습니다.

| 한국어                   | 영어                                  | 코드                                                     | 의미와 표기 기준                                                                                                                               |
| ------------------------ | ------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 시작 블록                | Start block                           | `START_BLOCK_ID`, `WorkflowDefinition.start`             | 트리거별 입력에 적용할 작업 생성 방식과 항목 스키마를 정하는 블록. 출력 선은 첫 실행 노드를 지정                                               |
| 작업 생성 방식           | Create tasks                          | `WorkflowDefinition.taskMode`                            | ‘항목별로’(`each`)는 한 항목당 작업 하나, ‘한 번에’(`batch`)는 한 트리거의 한 호출당 작업 하나. 대상이 없으면 작업을 만들지 않음               |
| 시작 방식                | Trigger mode                          | `TriggerOn`, `TriggerDefinition.on`                      | 트리거 정의에 저장하는 값                                                                                                                      |
| 직접 트리거              | Direct trigger                        | `manual`                                                 | 직접 입력과 목록 선택을 지원                                                                                                                   |
| Cron                     | Cron                                  | `cron`, `CronScheduler`                                  | cron 표현식에 따라 실행. 호출 주체는 스케줄러 또는 목록에서 항목을 선택한 사용자                                                               |
| CLI 호출                 | CLI                                   | `cli`, `triggerByCli()`                                  | `yes-chef trigger` 명령으로 호출                                                                                                               |
| 호출 주체                | Trigger caller                        | `TriggerCaller`                                          | `ui` 화면, `schedule` 스케줄러, `cli` CLI. 시작 방식과 별도                                                                                    |
| 입력 방식                | Input method                          | `screen.editor.trigger.inputFrom`                        | 직접 트리거는 직접 입력 또는 목록 선택, Cron은 고정값 또는 목록 조회                                                                           |
| 직접 입력·목록 선택      | Manual input / Select from list       | `invocation()`, `triggerType.manual`, `triggerType.list` | 화면의 실행 옵션. `on: "list"`는 지원하지 않음                                                                                                 |
| 목록 출처                | Item source                           | `ItemSource`, `TriggerDefinition.from`                   | 고정 목록(`values`), 플러그인 데이터 소스(`use`), 에이전트(`agent`) 중 하나                                                                    |
| 데이터 소스              | Data source                           | `PluginSourceDef.items()`                                | 항목 배열을 반환하는 플러그인 함수. 실행 시점은 트리거가 결정                                                                                  |
| 목록 항목                | List item                             | `PluginItem`, `ListItem`, `parseItems()`                 | 항목 변환(`packages/core/src/triggers/items.ts`) 시 ID를 문자열로 바꾸고 제목이 비어 있으면 ID를 사용                                       |
| 새 항목만·매번 모든 항목 | New items only / All items every time | `each`의 `new`, `all`                                    | `new`는 직전 주기 목록(`packages/core/src/triggers/items.ts`)과 이 트리거의 기존 작업에 모두 없는 항목 ID만 실행. `all`은 매 주기 전체 실행 |

`new`는 해당 트리거에서 목록 출처를 처음 쓰거나 바꾼 뒤 첫 주기 조회가 성공하면 비교 기준만 저장합니다. 수동 새로고침은 이 기준을 바꾸지 않습니다.

목록 입력에서 `item`은 항목의 `data` 전체입니다. [입력 매핑](architecture.md#트리거의-구조)에는 `id`와 `title`이 자동으로 포함되지 않습니다.

```text
목록 항목    { "id": "123", "title": "PR", "data": { "url": "pr/123" } }
item         { "url": "pr/123" }
item.url     "pr/123"
```

### 에이전트와 대화

| 한국어          | 영어               | 코드와 적용 범위                                                                                                                                                    |
| --------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 워크플로 도우미 | Workflow assistant | `chatSystem()`. 워크플로와 플러그인 설정 프로필을 관리하고 작업 기록을 분석하는 역할                                                                                |
| 도우미 대화     | Assistant chat     | `ChatRecord`, `ChatEventBody`(`packages/core/src/records.ts`), `createChat()`. 여러 워크플로를 다룰 수 있는 독립 대화                                            |
| 작업 대화       | Task conversation  | `TaskDialog`, `TaskEvent`. 작업 한 건의 대화와 진행 기록                                                                                                            |
| 에이전트 어댑터 | Agent adapter      | `AgentAdapter.start()`로 에이전트 프로세스를 시작하고 `AgentRun`으로 제어                                                                                           |
| 세션 재사용     | Reuse session      | `SessionSetting.mode`의 `new`는 새 세션, `continue`는 `from`으로 지정한 앞 노드의 세션 재사용. 같은 작업·에이전트·모델일 때만 허용. 중단한 노드의 `resume()`과 구분 |
| 컨텍스트 압축   | Context compaction | `AgentRun.compact()`. 편집기에는 '전송 전 컨텍스트 압축'으로 표기                                                                                                   |
| 턴              | Turn               | `turn-end`로 구분하는 에이전트 응답 단위. `AgentTurn`(`packages/core/src/engine/turn.ts`)은 작업·도우미·목록 조회의 에이전트 프로세스 수명과 승인 순서를 관리    |
| 에이전트 질문   | Agent question     | `onQuestion()` 요청은 질문 카드에 표시하고 턴을 유지한다. `approval.questions`가 있으면 답변 대기 / Awaiting your answer로 표시한다                                 |
| 도구 사용 승인  | Tool approval      | `onApproval()` 요청에 작업은 `answerApproval()`, 도우미는 `answerChatApproval()`(`packages/core/src/engine/types.ts`)로 답변. 목록 조회는 승인 요청을 거절       |
| 동시 실행 한도  | Concurrency limit  | `AppConfig.maxConcurrentAgents`. 동시 실행할 에이전트 노드 수를 제한                                                                                                |
| 예상 비용       | Estimated cost     | `costToday`. 오늘 갱신된 작업의 누적 비용 / Cumulative cost of tasks updated today                                                                                  |

워크플로 도우미는 에이전트의 역할입니다. 사용자가 도우미와 나누는 대화 한 건은 `Chat` 리소스입니다.

### 플러그인과 설정

| 한국어                     | 영어                               | 코드와 적용 범위                                                                                                                                                 |
| -------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 내장 플러그인              | Built-in plugin                    | `PluginInfo.builtin`이 참인 플러그인 전체. `chef-core`만 가리킬 때는 '기본 플러그인' / Core plugin                                                               |
| 셰프의 도구                | Chef's Tools                       | [기본 플러그인](architecture.md#설치와-불러오기) `chef-core`의 한국어 표시 이름(`packages/core/plugins/chef-core/package.nls.ko.json`)                        |
| 알림 보내기·작업 제목 변경 | Send notification / Set task title | `chef-core/notify`, `chef-core/set-title`. 실행할 동작을 노드 이름에 표시                                                                                        |
| 텔레그램                   | Telegram                           | [`telegram`](https://github.com/argon1025/yes-chef-plugins/blob/82fa7765a1c550888a41c9b0d11bc4c85236b9d2/plugins/telegram/README.md). 봇 프로필로 메시지 전송·질문·목록 조회                         |
| 플러그인 참조              | Plugin reference                   | `use`에 `폴더 ID/노드 또는 데이터 소스 이름`을 저장. `telegram/send-message`는 노드, `telegram/new-messages`는 데이터 소스                                       |
| 플러그인 설정 프로필       | Plugin configuration profile       | `ProfileInfo`, `StoredProfile`. 여러 노드와 트리거에서 재사용할 플러그인 설정에 이름을 붙여 저장한 단위. 문맥이 분명한 화면에서는 프로필 / Profile로 줄여 표기   |
| 플러그인 설정 프로필 유형  | Plugin configuration profile type  | `ProfileTypeDef`, `PluginProfileType`. 필요한 설정의 스키마를 정의                                                                                               |
| 프로필 상세 항목           | Profile details                    | `ProfileTypeDef.details`의 안내 문구(`label`)와 버튼(`button`). `runProfileAction()`은 저장된 프로필 ID와 버튼 ID로 `check-bot`, `test-message` 같은 동작을 실행 |
| 시크릿·시크릿 필드         | Secret / Secret field              | `format: "password"`. 첫 안내에 '토큰·비밀번호 등'을 함께 표시. `ProfileInfo.secrets`는 저장된 필드명 목록                                                       |
| 폴링 상태                  | Polling state                      | `CurrentRun.state`, `PluginPollArgs.state`. 플러그인이 응답을 다시 확인할 때 쓰는 데이터                                                                         |
| 폴링 함수·폴링 간격        | Poll function / Polling interval   | `poll()`, `pollIntervalSeconds`. 사용자 안내에는 '응답 확인 간격' 사용                                                                                           |
| 플러그인 저장소            | Plugin store                       | `ctx.store`, `PluginStore`. 같은 플러그인의 노드와 데이터 소스가 공유하는 평문 키·값 저장소                                                                      |
| 플러그인 다시 불러오기     | Reload plugins                     | `reloadPlugins()`. 트리거 목록 새로고침(`refreshList()`)과 구분                                                                                                  |

플러그인 타입(`packages/core/src/plugins/contract.ts`)과 워크플로 타입(`packages/core/src/workflow/types.ts`)에서 `profile`은 위치에 따라 의미가 다릅니다. 문서에서는 무엇을 넣어야 하는지 명시합니다.

```text
PluginNodeDef.profile    플러그인 설정 프로필 유형 이름   "bot"
PluginNode.profile       플러그인 설정 프로필 ID          "profile_k3f9x2ab"
PluginNodeArgs.profile   실행 시 설정값                   { botToken: "…", chatId: "…" }
```

## 표현과 표기

한국어 문구(`packages/view/src/i18n/ko.ts`)와 영어 문구(`packages/view/src/i18n/en.ts`)는 같은 키를 쓰고, 화면에서 하는 일과 개발 문서에서 설명하는 타입을 구분합니다.

| 한국어                          | 영어                                   | 적용 기준                                                                         |
| ------------------------------- | -------------------------------------- | --------------------------------------------------------------------------------- |
| 대시보드                        | Dashboard                              | 전체 또는 선택한 워크플로의 요약과 작업 목록을 보여 주는 `DashboardScreen`        |
| 사용자·사용자 동작·작업 제어    | User / User actions / Task controls    | 사용자 역할, 타임라인, 버튼 영역을 각각 구분                                      |
| 완료 후 확인 요청               | Request review on completion           | `pauseAfter` 설정. 노드 완료 후 사용자가 확인해야 진행                            |
| 버튼·컴포넌트·컴포넌트 카탈로그 | Button / Component / Component catalog | [A2UI와 화면 구현](architecture.md#추가-컴포넌트)                                 |
| 다이어그램·흐름 시뮬레이션      | Diagram / Flow simulation              | A2UI 컴포넌트(`packages/core/src/a2ui/catalog.ts`) `Diagram`, `FlowSimulation` |
| 텍스트·문자열·빈 문자열         | Text / String / Empty string           | 사용자가 읽는 내용은 텍스트, 타입은 문자열, `""`는 빈 문자열                      |
| 배열·허용값                     | Array / Allowed values                 | JSON Schema의 `array`·`enum` 설명에 적용. 화면에서는 목록·선택지 유지             |
| 분기·순환 연결                  | Branch / Cycle                         | 그래프 설명의 참·거짓 분기와 순환 검증                                            |
| 메타데이터·진입점               | Metadata / Entry point                 | 플러그인 패키지와 모듈 설명                                                       |
| 결과 전달                       | Result handoff                         | 노드 사이에 결과를 전달하는 동작                                                  |
| 호출하다·반환하다·예외를 던지다 | Call / Return / Throw                  | 함수 설명에 적용. API가 오류 응답을 반환하는 경우와 구분                          |
| 선택·수정·삭제                  | Select / Edit / Delete                 | 저장된 항목에 적용. 검색어 삭제는 '지우기', 선택 취소는 '선택 해제'               |
| 릴리스·macOS·Windows            | Release / macOS / Windows              | 배포 문서와 설정 화면. 서비스 이름 `GitHub Releases`는 유지                       |

### 화면 문구 예시

| 위치                                            | 한국어                                                                                                                 | 영어                                                                                                                     |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 종료 안내(`packages/desktop/src/texts.ts`)   | 앱을 다시 열고 작업 대화에서 ‘재개’를 누르세요. 저장된 진행 정보가 없으면 노드를 처음부터 실행합니다. 지금 종료할까요? | Reopen the app and select Resume in the task conversation. The node starts over if there is no saved progress. Quit now? |
| 도우미 안내(`packages/view/src/i18n/ko.ts`)  | 토큰과 비밀번호는 대화에 적지 마세요. 프로필 카드에서 ‘입력’을 누르세요.                                               | Keep tokens and passwords out of chat. Select Enter on the profile card.                                                 |
| 편집기(`packages/view/src/i18n/ko.ts`)       | 목록 항목을 워크플로 입력에 매핑                                                                                       | Map list items to workflow inputs                                                                                        |
| 조건 검증(`packages/core/src/prompts/ko.ts`) | ‘포함’ 연산자는 문자열과 배열에만 사용할 수 있습니다. 비교 값은 123입니다.                                             | The Contains operator only supports strings and arrays. Received 123.                                                    |

## 코드 식별자

[CLI](architecture.md#cli)의 `yes-chef trigger`는 생성한 `TaskRecord`를 JSON으로 출력합니다. `yes-chef task <id>`의 응답에는 작업 정보(`task`), 노드별 최신 결과(`results`), 노드 실행 기록(`runs`)이 있습니다. 작업 에이전트는 `YES_CHEF_RUN_ID`가 있으면 작업 ID를 생략할 수 있습니다. `--events`로 이벤트를 조회할 때는 작업 ID가 필요합니다.

작업 에이전트의 턴이 정상 종료되면 엔진은 마지막으로 수락한 `done` 또는 `ask`를 기준으로 상태를 판정합니다. [턴 자체가 실패](architecture.md#cli)하면 유효한 선언이 있어도 실행 오류로 중지합니다. 목록 조회 에이전트는 항목 배열을 담은 `done`만 사용할 수 있습니다.

메서드는 기존 엔진 API(`packages/core/src/engine/types.ts`)의 패턴을 따릅니다. 목록은 `listTasks()`, 단건은 `getTask()`, 변경은 `createWorkflow()`·`updateWorkflow()`·`deleteWorkflow()`처럼 동작과 대상을 함께 적습니다. 타입은 `TaskRecord`처럼 명사로, 조건 판정은 `isFinished()`·`canInterrupt()`처럼 참일 때의 의미로 이름을 짓습니다.

### 내부 식별자

| 구분             | 식별자                                                                                                | 역할                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 집계 함수        | `isActive()`(`packages/view/src/tasks/status.ts`)                                                  | `TASK_GROUP[status] === 'active'`를 검사. 요약·사이드바 집계 필드도 `active`                                     |
| 집계 문구 키     | `screen.dashboard.active`, `screen.dashboard.attention`(`packages/view/src/i18n/ko.ts`)            | `nav.active`는 진행 중인 작업 수. 노드의 작업 목록은 `screen.detail.nodeTasks`, 짧은 상태 표기는 `tasks.label.*` |
| 내부 구분값      | `Live.kind`(`packages/core/src/engine/task-state.ts`)의 `'queued'`                                 | 에이전트가 실행 슬롯을 기다리는 상태. `TaskStatus`의 `waiting`은 플러그인의 외부 응답 대기                       |
| 목록 선택 기록   | `TaskRecord.trigger.selection`(`packages/core/src/records.ts`)                                     | 목록 작업의 생성 방식과 해당 작업에 포함한 항목 ID 배열                                                          |
| 트리거 메서드    | `TriggerKind.resolveInput()`(`packages/core/src/triggers/types.ts`)                                | 직접 트리거·Cron·CLI 호출 정보에서 입력값을 결정                                                                 |
| 작업 생성        | `prepareTask()`, `callTrigger()`(`packages/core/src/engine/create-task.ts`)                        | 워크플로 잠금 안에서 입력을 결정하고 저장한 뒤, 작업 잠금 안에서 첫 노드를 시작                                  |
| 실행 완료        | `completeNodeRun()`(`packages/core/src/engine/node-runner.ts`)                                     | 현재 노드 실행을 완료 처리. 다음 노드가 없으면 `advance()`가 작업을 종료                                         |
| 작업 조회        | `getTaskByRunId()`, `getTaskEvents()`(`packages/core/src/engine/types.ts`)                         | 실행 ID로 작업을 찾거나 작업 ID로 이벤트를 조회                                                                  |
| 설정 조회        | `getPluginFolder()`, `getPluginIcon()`, `getWorkflowSchema()`(`packages/core/src/engine/types.ts`) | 폴더, 아이콘 바이트와 미디어 타입, 워크플로 정의 스키마 조회                                                     |
| 작업 제어 타입   | `TaskAction`(`packages/view/src/api/client.ts`)                                                    | 화면에서 사용하는 코어 공개 타입 `HumanAction`의 별칭                                                            |
| 트리거 실행 옵션 | `triggerType.list`(`packages/view/src/i18n/ko.ts`)                                                 | 화면에서 목록 선택을 표시하는 번역 키. 저장하는 시작 방식은 `TriggerOn`으로 정의                                 |

### 저장 형식과 외부 계약

| 대상             | 식별자                                                                                       | 이유                                                                                                                                                                          |
| ---------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 작업 목록        | `TaskBoard`(`packages/view/src/tasks/TaskBoard.tsx`)의 `tasks.running`과 `tasks.history`  | 목록 분류(`packages/view/src/tasks/status.ts`)는 `open`과 `finished`를 사용                                                                                                |
| 상태와 제어      | `TaskStatus`, `TaskReason`, `TaskGroup`, `HumanAction`과 각 값                               | 상태 필터(`packages/cli/src/run.ts`), 그룹별 건수(`packages/core/src/engine/contracts.ts`), [작업 제어 경로](api.md)에서 사용                                           |
| 노드·트리거 정의 | `NodeType`, `TriggerOn`, `ConditionOp`, `on`, `from`, `input`, `inputs`                      | `workflow.json`과 검증 스키마에 사용. 문자열 유니온을 별도 TypeScript `enum`으로 바꿀 필요가 없음                                                                             |
| 플러그인 API     | `execute()`, `poll()`, `items()`, `ctx.updateTask()`                                         | 외부 플러그인이 구현하거나 호출하는 계약(`packages/core/src/plugins/contract.ts`). `updateTask()`는 작업 제목만 변경하며 데이터 소스에서 호출하면 거부                     |
| 명령과 식별자    | `yes-chef done`, `yes-chef ask`, `YES_CHEF_RUN_ID`, `X-Yes-Chef-Chat`, `chef-core/set-title` | 사용자가 작성한 스크립트·워크플로와 기존 연동에서 참조                                                                                                                        |
| 세션·권한        | `AgentNode.permission`, `StartOptions.permissionMode`, `resumeSessionId`                     | 워크플로 설정(`packages/core/src/workflow/types.ts`)과 어댑터 실행 옵션(`packages/core/src/agents/adapter.ts`)의 경계. 문서에는 '권한 모드'와 '재사용할 세션 ID'로 표기 |

한국어 문구를 바꿀 때는 번역 키의 `{name}`, `{count}` 같은 변수와 사용자가 작성한 프롬프트를 보존합니다. 플러그인은 [언어별 표시 문구](architecture.md)만 번역하고 JSON Schema의 `enum`, `const`, `default` 값은 유지합니다.
