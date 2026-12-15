# 로컬 HTTP API

> [YesChef 업무 목차](../../../knowledge/yes-chef/_index.md) · [등록 당시 자료](README.md) · `yes-chef@b6a8628 docs/api.md`

`view`와 `cli`는 엔진을 HTTP로 호출하고 `@yes-chef/core/api`(`packages/core/src/api-types.ts`)에서 타입만 가져옵니다. 엔진 계약(`packages/core/src/engine/contracts.ts`)에는 응답과 스트림 이벤트, 라우트(`packages/core/src/http/app.ts`)에는 요청 처리 방식이 있습니다.

[앱·설정](#앱과-설정) · [플러그인·프로필](#플러그인과-프로필) · [워크플로·트리거](#워크플로와-트리거) · [작업](#작업) · [도우미 대화](#도우미-대화) · [실행 선언](#실행-선언) · [SSE](#실시간-이벤트)

## 접속과 오류

- **주소**는 기본 `http://127.0.0.1:4720`입니다. 서버는 `127.0.0.1`에서만 수신하고 사용자 인증은 하지 않습니다. 같은 컴퓨터의 다른 계정도 API를 호출할 수 있습니다.
- **요청 출처**는 Host·Origin 검사(`packages/core/src/http/origin-guard.ts`)를 거칩니다. `Host`는 `127.0.0.1:<포트>` 또는 `localhost:<포트>`여야 합니다. `Origin`은 생략하거나 두 주소 중 하나에 `http://`를 붙입니다. 개발 모드에서는 포트 제한을 풉니다.
- **도우미 기록**은 CLI가 `YES_CHEF_CHAT_ID`를 `X-Yes-Chef-Chat` 헤더로 보낼 때 남습니다. 해당 대화가 있으면 저장 시 `workflow-saved` 또는 `profile-saved` 이벤트를 추가합니다.
- **응답**은 기본 200 JSON입니다. 삭제 성공은 본문 없는 204입니다. 아이콘은 이미지, `/api/stream`은 SSE입니다.

일반 오류(`packages/core/src/http/errors.ts`)는 `{ error: { code, message, issues? } }` 형식입니다. [실행 선언](#실행-선언)의 결과 검증 실패는 별도 응답을 사용합니다.

| HTTP | 코드                            | 조건                                                   |
| ---- | ------------------------------- | ------------------------------------------------------ |
| 400  | `INVALID`                       | 요청 본문 또는 쿼리 형식 오류                          |
| 403  | `FORBIDDEN_ORIGIN`, `FORBIDDEN` | 허용하지 않은 출처 또는 트리거 호출                    |
| 404  | `NOT_FOUND`                     | 경로, 리소스 또는 진행 중인 실행이 없음                |
| 409  | `CONFLICT`                      | ID 중복, 현재 상태에서 불가능한 조작, 만료된 승인 요청 |
| 422  | `INVALID`                       | 엔진에서 정의·입력·프로필 등의 검증 실패               |
| 500  | `INTERNAL`                      | 처리하지 못한 오류                                     |

## 앱과 설정

| 메서드 | 경로                | 요청 본문            | 성공 응답       | 비고                                                                |
| ------ | ------------------- | -------------------- | --------------- | ------------------------------------------------------------------- |
| GET    | `/api/health`       | —                    | `Health`        | `port`는 현재 수신 포트                                             |
| GET    | `/api/config`       | —                    | `AppConfig`     |                                                                     |
| PUT    | `/api/config`       | `Partial<AppConfig>` | `AppConfig`     | 포트 변경은 다음 시작 때 적용                                       |
| GET    | `/api/agents`       | —                    | `AgentInfo[]`   | 에이전트별 상태와 모델·권한 선택지. 조회 실패 사유는 `error`에 표시 |
| GET    | `/api/update`       | —                    | `UpdateInfo`    | 최근 확인한 버전과 다운로드 주소                                    |
| GET    | `/api/cli-link`     | —                    | `CliLinkStatus` | 터미널의 CLI 연결 상태                                              |
| POST   | `/api/cli-link`     | —                    | `CliLinkStatus` | 연결 시도 후 `linked`, `error`, `manual` 확인                       |
| GET    | `/api/a2ui/catalog` | —                    | 카탈로그 JSON   | Yes Chef 추가 컴포넌트만 제공. 기본 카탈로그는 별도 등록            |

`GET /api/agents`는 등록된 어댑터별로 `status`를 반환합니다. `available`은 선택 가능한 모델이 있는 상태이며 실제 실행 성공을 보장하지 않습니다. 실행 파일 누락은 `not-installed`, 로그인 필요는 `login-required`, 선택 가능한 모델 없음은 `no-models`, 조회 실패는 `error`입니다. 다시 호출하면 상태를 갱신합니다. `nodeDefaultPermission`은 작업 노드 전용 기본값이고 `permissionModes[].default`는 도우미와 목록 조회의 기본값입니다.

## 플러그인과 프로필

| 메서드 | 경로                                | 요청 본문              | 성공 응답             | 비고                                                                               |
| ------ | ----------------------------------- | ---------------------- | --------------------- | ---------------------------------------------------------------------------------- |
| GET    | `/api/plugins`                      | —                      | `PluginInfo[]`        | 읽지 못한 플러그인은 `error` 포함                                                  |
| GET    | `/api/plugin-markets`               | —                      | `PluginMarket[]`      | 설정한 마켓 목록                                                                   |
| GET    | `/api/plugin-markets/:id`           | —                      | `MarketCatalog`       | 기본 브랜치의 커밋과 플러그인별 버전·지원 여부                                     |
| POST   | `/api/plugins/change`               | `PluginChange`         | `PluginInfo[]`        | 설치·업데이트·삭제 후 목록                                                         |
| POST   | `/api/plugins/reload`               | —                      | `PluginInfo[]`        | 플러그인 폴더를 다시 읽음                                                          |
| GET    | `/api/plugins/folder`               | —                      | `PluginFolder`        | 사용자가 플러그인을 넣는 폴더                                                      |
| GET    | `/api/plugins/:id/icon`             | —                      | 아이콘 파일           | `node` 또는 `source` 중 하나만 지정. 둘 다 생략하면 기본 아이콘, 파일이 없으면 404 |
| GET    | `/api/profiles`                     | —                      | `ProfileInfo[]`       | `values`는 일반 값, `secrets`는 저장한 시크릿 이름                                 |
| POST   | `/api/profiles`                     | `CreateProfileRequest` | `ProfileInfo`         | `plugin`, `type`, `name`, `values` 필수                                            |
| PUT    | `/api/profiles/:id`                 | `UpdateProfileRequest` | `ProfileInfo`         | `name`과 `values`는 선택 사항                                                      |
| POST   | `/api/profiles/:id/actions/:action` | —                      | `ProfileActionResult` | 저장한 프로필의 버튼 ID로 실행. 없는 프로필이나 버튼은 404                         |
| DELETE | `/api/profiles/:id`                 | —                      | `204`                 |                                                                                    |

- **설치·업데이트**는 `action`에 `install` 또는 `update`를 지정하고 `market`, `id`, 대상 `version`과 목록의 `revision`을 보냅니다.
- **삭제**는 `action: "remove"`와 `market`, `id`, 설치된 `version`을 보냅니다.
- **충돌**은 409 `CONFLICT`입니다. 호환성 위반과 사용 중인 플러그인 삭제는 `issues`에 각각 `plugin-incompatible`, `plugin-in-use` 코드와 사용처를 반환합니다.
- **프로필 수정** 요청에서 `values`를 생략하면 값을 유지합니다. 보내면 일반 필드 전체를 교체합니다. 현재 스키마의 시크릿을 생략하거나 빈 문자열로 보내면 이전 값을 유지하며, 이전 값을 열 수 없다면 다시 입력해야 합니다.
- **시크릿 제외** 옵션 `withoutSecrets: true`는 필수 시크릿을 나중에 입력할 수 있게 합니다. 시크릿 키를 보내면 빈 문자열이어도 422입니다. `yes-chef profile save`는 이 옵션을 항상 켭니다.
- **버튼 실행**은 응답이 200이어도 `ok`를 확인합니다. 실패 시 `reason`은 `profile`(프로필 확인 실패), `timeout`(10초), `failed`(실행 실패) 중 하나입니다. 플러그인의 반환값과 예외 원문은 보내지 않습니다.

## 워크플로와 트리거

| 메서드 | 경로                                                | 요청 본문               | 성공 응답           | 비고                                                                                           |
| ------ | --------------------------------------------------- | ----------------------- | ------------------- | ---------------------------------------------------------------------------------------------- |
| GET    | `/api/workflow-schema`                              | —                       | `JsonSchema`        | 엔진 검증에 쓰는 JSON Schema                                                                   |
| GET    | `/api/workflows`                                    | —                       | `WorkflowSummary[]` |                                                                                                |
| POST   | `/api/workflows`                                    | `SaveWorkflowRequest`   | `WorkflowDetail`    | `id`를 생략하면 생성. 중복은 409, 저장 검증 실패는 422                                         |
| POST   | `/api/workflows/validate`                           | `{ definition }`        | `ValidationResult`  | 저장하지 않고 검증 결과 반환                                                                   |
| GET    | `/api/workflows/:id`                                | —                       | `WorkflowDetail`    |                                                                                                |
| PUT    | `/api/workflows/:id`                                | `{ definition }`        | `WorkflowDetail`    | 정의 전체 교체. 저장 검증 실패는 422                                                           |
| DELETE | `/api/workflows/:id`                                | —                       | `204`               | 작업·기록·워크스페이스·공유 폴더·목록 삭제. 중단 가능 작업 또는 목록 조회 에이전트 실행 중 409 |
| POST   | `/api/workflows/:id/tasks`                          | `CreateTaskRequest`     | `TaskRecord`        | `trigger` ID 필수. 직접 트리거 또는 목록이 있는 Cron                                           |
| POST   | `/api/workflows/:id/trigger`                        | `{ input?: JsonValue }` | `TaskRecord`        | 첫 CLI 호출 트리거 사용. 없으면 403                                                            |
| GET    | `/api/workflows/:id/triggers/:trigger/list`         | —                       | `ListState`         | `taken`은 이 워크플로에서 작업을 만든 항목 ID                                                  |
| POST   | `/api/workflows/:id/triggers/:trigger/list/refresh` | —                       | `ListState`         | 고정 목록은 즉시 반영. 외부 조회는 `fetching` 상태로 응답할 수 있음                            |

- **검증** 요청에 `definition` 키가 없으면 400입니다. 키가 있으면 검증 오류가 있어도 200으로 `errors`, `warnings`, `definition`을 반환합니다. 검증 오류(`packages/core/src/workflow/validate.ts`)가 하나라도 있으면 `definition`은 `null`입니다. 경고만 있으면 정의를 반환하며 저장할 수 있습니다.
- **CLI 트리거**에 `{}`를 보내면 엔진에 `null`을 전달합니다. 입력 처리(`packages/core/src/engine/create-task.ts`) 시 스키마가 없으면 한 항목의 값을 `""`로 변환하고, 있으면 `null`을 검증해 허용하지 않는 경우 422를 반환합니다.
- **오류 위치**인 `Issue.path`(`packages/core/src/workflow/types.ts`)는 선택 사항입니다. `node` 또는 `trigger`가 있으면 그 항목, 없으면 정의 루트가 기준입니다. 입력 이름 `a.b`는 `["inputs", "a.b"]`로 전달합니다. 편집기는 `path`와 `code`로 위치를 찾고 `message`는 표시용으로 씁니다.
- **목록 선택**은 한 항목도 `{"trigger":"prs","items":["PR-1"]}`처럼 배열로 보냅니다. 항목별 모드에서는 한 건, 일괄 모드에서는 한 건 이상을 선택합니다. 빈 배열은 400, 선택 누락·중복·직접 입력과의 혼용은 422, 목록에 없는 ID는 404입니다. 같은 트리거·출처에서 이미 조회 중이면 새로고침 요청을 합칩니다.
- **작업 입력**은 기본값인 `taskMode: "each"`에서 항목 하나입니다. `"batch"`에서는 한 호출의 입력을 배열로 저장합니다. CLI, 고정값, 직접 입력도 한 요소의 배열입니다. 목록 작업은 `trigger.selection`에 생성 방식과 항목 ID를 `{"mode":"batch","ids":["PR-1","PR-2"]}` 형태로 기록합니다.

## 작업

| 메서드 | 경로                       | 요청 본문         | 성공 응답      | 비고                                                                                                                       |
| ------ | -------------------------- | ----------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------- |
| GET    | `/api/tasks`               | —                 | `TaskRecord[]` | 생성 역순. `workflow`와 `status`는 선택 필터이며 함께 쓰면 두 조건을 모두 적용                                             |
| GET    | `/api/tasks/:id`           | —                 | `TaskDetail`   | 현재 상태, 노드별 최신 결과, 실행 기록                                                                                     |
| GET    | `/api/tasks/:id/events`    | —                 | `TaskEvent[]`  | 선택 쿼리 `after`, `limit`                                                                                                 |
| POST   | `/api/tasks/:id/message`   | `MessageRequest`  | `TaskRecord`   | [에이전트 노드에 `text` 전송](architecture.md#작업-상태). 중지·질문·완료 확인 대기 중에는 세션 ID 필요. `display`는 표시용 |
| POST   | `/api/tasks/:id/approval`  | `ApprovalRequest` | `TaskRecord`   | 요청 `id`와 승인 여부 또는 질문별 답변 전송                                                                                |
| POST   | `/api/tasks/:id/proceed`   | —                 | `TaskRecord`   | 완료 확인 대기                                                                                                             |
| POST   | `/api/tasks/:id/rerun`     | —                 | `TaskRecord`   | 질문·완료 확인 대기 또는 중지                                                                                              |
| POST   | `/api/tasks/:id/close`     | —                 | `TaskRecord`   | 종료 전의 모든 상태                                                                                                        |
| POST   | `/api/tasks/:id/resume`    | —                 | `TaskRecord`   | 중지 사유가 `interrupted`일 때                                                                                             |
| POST   | `/api/tasks/:id/interrupt` | —                 | `TaskRecord`   | 실행 대기·실행 중·외부 응답 대기·도구 사용 승인 대기                                                                       |

`status`는 [작업 상태](architecture.md#작업-상태) 6종 중 하나입니다. `status=`처럼 빈 값을 보내면 400입니다. 상태에 맞지 않는 조작이나 대기 중인 승인 ID와 다른 응답은 409입니다.

```http
GET /api/tasks?workflow=workflow_k3f9x2ab&status=action-required
GET /api/tasks/task_h2s1c9p3/events?after=20&limit=50
```

작업과 도우미 대화 기록은 `seq > after`인 이벤트를 순서대로 반환합니다. `after`는 0 이상의 정수이고 기본값은 0입니다. 작업 기록만 `limit`으로 개수를 제한할 수 있습니다. 생략하면 전부 반환하고, 지정하면 앞에 0이 없는 양의 정수여야 합니다. `after=`, `limit=`, `limit=01`은 400입니다.

### 도구 승인과 질문 답변

작업의 `current.approval`과 도우미의 `approval`은 같은 형식입니다. `questions`가 있으면 질문 순서대로 선택한 라벨 또는 직접 입력한 문자열을 배열에 담아 보냅니다. `multiSelect`가 참이면 여러 값을, `allowCustom`이 참이면 직접 입력한 값 하나를 포함할 수 있습니다. `isSecret` 답변은 답변 이벤트에 빈 배열로 남습니다.

```json
{ "id": "q1", "answers": [["Sonnet"], ["검토", "테스트"]] }
```

일반 승인에는 `{ "id": "a1", "allow": true }`를 보냅니다. `allow: false`는 승인 거절 또는 질문 건너뛰기입니다. `allow`와 `answers`를 함께 보내면 400, 질문에 허용만 보내거나 질문과 답변이 맞지 않으면 422입니다. 응답이 유효하지 않으면 대기를 유지합니다.

## 도우미 대화

| 메서드 | 경로                       | 요청 본문            | 성공 응답      | 비고                                                              |
| ------ | -------------------------- | -------------------- | -------------- | ----------------------------------------------------------------- |
| POST   | `/api/chats`               | `CreateChatRequest`  | `ChatRecord`   | 첫 메시지의 `text`, `agent`, `model` 필수                         |
| GET    | `/api/chats`               | —                    | `ChatRecord[]` | 최근에 바뀐 순                                                    |
| GET    | `/api/chats/:id`           | —                    | `ChatRecord`   |                                                                   |
| GET    | `/api/chats/:id/events`    | —                    | `ChatEvent[]`  | 선택 쿼리 `after`                                                 |
| POST   | `/api/chats/:id/message`   | `ChatMessageRequest` | `ChatRecord`   | 에이전트·모델 지정은 400. 권한 모드만 다음 프로세스부터 변경 가능 |
| POST   | `/api/chats/:id/approval`  | `ApprovalRequest`    | `ChatRecord`   | 요청 `id`와 승인 여부 또는 질문별 답변 전송. 불일치 시 409        |
| POST   | `/api/chats/:id/interrupt` | —                    | `ChatRecord`   | `idle`이면 409                                                    |
| DELETE | `/api/chats/:id`           | —                    | `204`          | `idle`에서만 가능. 그 외에는 409                                  |

에이전트 또는 모델을 누락하면 400입니다. 빈 값, 모델 `default`, 미등록 에이전트로 대화를 만들면 422입니다. 등록된 에이전트라도 프로세스 시작(`packages/core/src/engine/chats.ts`)에 실패하면 대화 생성·메시지 전송이 200과 `idle` 상태를 반환할 수 있습니다. 이 경우 `error` 이벤트에 사유가 남습니다.

## 실행 선언

| 메서드 | 경로                  | 요청 본문     | 성공 응답         | 비고                                                          |
| ------ | --------------------- | ------------- | ----------------- | ------------------------------------------------------------- |
| GET    | `/api/runs/:run/task` | —             | `TaskDetail`      | 실행 중인 작업의 에이전트 노드 전용                           |
| POST   | `/api/runs/:run/done` | `DoneRequest` | `DeclareResponse` | `result`는 문자열. 목록 조회는 항목 배열을 JSON 문자열로 전송 |
| POST   | `/api/runs/:run/ask`  | —             | `DeclareResponse` | 목록 조회 에이전트는 질문 불가                                |

선언 처리(`packages/core/src/engine/declare.ts`)에서 작업 노드의 출력 스키마가 있으면 `result`를 JSON으로 해석해 검증합니다. 없으면 마지막 줄바꿈 하나만 제거합니다. 200은 선언을 수락했다는 뜻입니다. 같은 턴의 마지막 유효한 선언을 기준으로 [종료 신호에 따라 상태를 결정](architecture.md#cli)합니다. `turn-end`가 `ok: false`이면 `done`을 수락했어도 작업은 `stopped/error`가 되며 목록 조회도 실패합니다.

| HTTP | 상황                                                                    | 응답                              |
| ---- | ----------------------------------------------------------------------- | --------------------------------- |
| 200  | 선언 수락                                                               | `{ ok: true }`                    |
| 422  | 결과 검증 실패 또는 목록 조회 에이전트의 `ask`                          | `{ ok: false, errors: string[] }` |
| 400  | 잘못된 본문                                                             | `ApiError`                        |
| 404  | 없거나 종료된 실행, 첫 프롬프트를 보내기 전의 실행(컨텍스트 압축 중 등) | `ApiError`                        |

## 실시간 이벤트

| 메서드 | 경로          | 요청 본문 | 성공 응답 | 비고                                                                                |
| ------ | ------------- | --------- | --------- | ----------------------------------------------------------------------------------- |
| GET    | `/api/stream` | —         | SSE       | `text/event-stream`. `message`의 `data`를 JSON으로 읽어 `StreamEvent.type`으로 구분 |

서버(`packages/core/src/http/stream-route.ts`)는 연결 직후 `: connected`, 15초마다 `: heartbeat` 주석을 보냅니다. 이벤트 ID를 부여하거나 지난 이벤트를 재전송하지 않습니다.

화면(`packages/view/src/api/stream.ts`)은 1초부터 최대 30초까지 대기 시간을 두 배씩 늘리며 재연결합니다. 재연결에 성공하면 모든 조회 캐시를 무효화하고 구독 중인 쿼리만 즉시 다시 요청합니다. 작업·대화 기록은 마지막 `seq`를 `after`로 넘겨 보충할 수 있습니다.

캐시 동기화(`packages/view/src/api/sync.ts`)에서 `task-event.last`는 별도 `task` 이벤트 없이 작업 요약을 갱신합니다. 워크플로 삭제는 `workflows` 이벤트로 알려 작업 목록도 다시 읽습니다.
