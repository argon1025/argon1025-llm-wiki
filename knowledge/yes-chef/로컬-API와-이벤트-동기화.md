---
name: 로컬-API와-이벤트-동기화
description: 로컬 요청이 거절되거나 실시간 연결이 끊겼을 때 오류와 누락된 기록을 어떻게 확인하는가?
---

# 로컬 API와 이벤트 동기화

화면과 CLI가 같은 엔진에 연결됐는지 `GET /api/health`의 `port`부터 확인한다. 엔진은 `127.0.0.1`에서 로컬 HTTP API 하나만 연다. 사용자 인증이 없어 같은 컴퓨터의 다른 OS 계정도 호출할 수 있으므로 개인 PC에서 쓰는 것을 전제로 한다. [출처: yes-chef `packages/core/src/http/server.ts`의 `serveApp`, `packages/core/src/http/app.ts`의 `createApp`, `packages/core/src/http/origin-guard.ts`의 `originGuard`, `packages/core/src/http/system-routes.ts`의 `registerSystemRoutes`]

화면과 CLI는 이 API를 함께 쓴다. 화면 전용 Electron IPC로 엔진 기능을 따로 열지 않는다. [CLI 명령](CLI-접속과-명령.md)의 범위는 조회, 트리거 호출, 워크플로 검증·저장, 시크릿을 제외한 설정 프로필 저장, 완료·질문 선언이다. 작업 제어와 삭제 등 모든 HTTP 기능이 CLI에 있는 것은 아니다. [출처: yes-chef `packages/view/src/api/client.ts`, `packages/cli/src/run.ts`, `packages/desktop/src/main.ts`, `test/architecture.test.js`]

## 응답별 다음 조치

| 응답 | 확인할 내용 |
| --- | --- |
| `403 FORBIDDEN_ORIGIN` | `Host`는 `localhost:포트` 또는 `127.0.0.1:포트`여야 한다. `Origin`은 생략하거나 허용 주소에 `http://`를 붙인다. 개발 모드도 호스트를 제한하며 포트만 달라도 허용한다. |
| `403 FORBIDDEN` | `/trigger`에는 CLI 호출 트리거가 필요하다. 워크플로의 `/tasks`에는 직접 트리거나 목록이 있는 Cron을 지정한다. |
| `400` / `404` | 본문·쿼리 형식과 리소스 ID를 각각 확인한다. 종료된 실행의 선언도 `404`다. |
| `409` | 최신 상태·승인 요청 ID·플러그인 사용처를 다시 읽는다. 같은 요청을 반복하기 전에 충돌 원인을 해소한다. |
| `422` | 일반 오류는 `error.code`와 `error.message`를 읽는다. `error.issues`는 선택 항목이다. 실행 선언의 검증 오류는 `{ok:false, errors}`다. |
| `200` | 워크플로 검증은 `errors`, 프로필 버튼은 `ok`, 도우미 실행은 상태와 이벤트도 확인한다. |
| `500` | 엔진이 처리하지 못한 오류다. 응답의 `error.code`와 `error.message`를 확인한다. |

[출처: yes-chef `packages/core/src/http/app.ts`, `packages/core/src/http/origin-guard.ts`, `packages/core/src/http/errors.ts`, `packages/core/src/http/conversation-routes.ts`, `packages/core/src/http/plugin-routes.ts`, `packages/core/src/engine/create-task.ts`, `packages/core/src/triggers/cron.ts`]

## 실시간 연결 복구

`GET /api/stream`의 `message`에서 `data`를 JSON으로 읽어 `type`별로 처리한다. 서버가 구독 직후 보내는 `connected`와 15초마다 보내는 `heartbeat`는 모두 SSE 주석이다. 이벤트 ID와 과거 이벤트 재전송은 제공하지 않는다. [출처: yes-chef `packages/core/src/http/stream-route.ts`]

**앱 화면**은 1초부터 최대 30초까지 간격을 두 배씩 늘려 재연결한다. 연결이 복구되면 조회 캐시를 무효화하고 구독 중인 쿼리를 다시 요청한다. 작업·도우미 대화별 이벤트는 전체를 다시 읽어 조회 중 받은 이벤트와 병합한다. [출처: yes-chef `packages/view/src/api/stream.ts`의 `connectStream`, `packages/view/src/api/sync.ts`, `packages/view/src/api/queries.ts`의 `taskEventsQuery`·`chatEventsQuery`, `packages/view/src/api/cache.ts`의 `mergeEvents`]

**외부 클라이언트**에서 증분 조회하려면 작업·도우미 대화별 마지막 `seq`를 `after`에 넣어 그 다음 기록부터 읽는다. 생략하면 순번이 0보다 큰 기록을 읽는다. `limit`은 작업 기록만 지원하며 앞에 0이 없는 양의 정수를 받는다.

마지막으로 받은 순번이 20이면 다음과 같이 요청한다. 작업 기록은 최대 50건, 도우미 대화는 남은 기록 전체를 받는다.

```http
GET /api/tasks/:id/events?after=20&limit=50
GET /api/chats/:id/events?after=20
```

[출처: yes-chef `packages/core/src/http/conversation-routes.ts`의 `after`, `packages/core/src/store/journal.ts`]
