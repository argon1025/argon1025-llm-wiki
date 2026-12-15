---
name: 답변-카드와-A2UI
description: 작업 대화에서 버튼이나 다이어그램을 표시하고 잘못된 응답을 어떻게 처리하는가?
---

# 답변 카드와 A2UI

작업 에이전트가 질문·보고·설명을 화면으로 보여 주려면 답변 텍스트에 `<a2ui>` 블록을 넣는다. 사용자가 버튼으로 고른 값은 세션에 메시지로 전달된다. 질문 대기로 전환하려면 별도로 `yes-chef ask`를 선언한다. 다음 노드에 넘길 결과는 `yes-chef done`의 표준 입력에 쓴다. [출처: yes-chef `packages/core/src/prompts/ko.ts`의 `system`, `packages/core/src/engine/agent-run.ts`의 `start`, `packages/view/src/a2ui/action.ts`의 `actionMessage`]

| 상황 | 동작 |
| --- | --- |
| A2UI 설정 | 앱 설정의 `a2ui`로 모든 작업 에이전트에 대해 켜거나 끈다. 기본은 켜짐이며 끄면 답변을 텍스트로 처리한다. 노드별 설정은 추후 결정한다. 목록 조회와 도우미에는 이 처리기를 연결하지 않는다. 서브에이전트는 블록을 작성하지 않는다. |
| 다이어그램 | `Diagram`에 Mermaid 텍스트를 준다. 흐름도는 `flowchart`, 시퀀스 다이어그램은 `sequenceDiagram`, 상태도는 `stateDiagram-v2`로 시작한다. |
| 단계별 재생 | `FlowSimulation`에 노드·연결·단계 배열을 순서대로 준다. 각 단계의 `at`에는 강조할 노드의 `id`를 넣는다. 이전·다음·재생 버튼으로 따라가며 해당 노드와 단계별 설명을 확인한다. |
| 카탈로그 | `GET /api/a2ui/catalog`는 두 추가 컴포넌트만 반환한다. 기본 컴포넌트는 별도 카탈로그에서 읽는다. 에이전트가 작성한 HTML을 격리해 띄우는 컴포넌트는 제공하지 않는다. |

[출처: yes-chef `packages/core/src/config/config-store.ts`의 `DEFAULT_CONFIG`, `packages/view/src/screens/settings/SettingsScreen.tsx`의 `Settings`, `packages/core/src/engine/engine.ts`의 `createEngine`, `packages/core/src/http/system-routes.ts`의 `registerSystemRoutes`, `packages/core/src/a2ui/catalog/yes-chef.json`의 `Diagram`, `packages/view/src/a2ui/catalog.ts`의 `createProcessor`, `packages/view/src/a2ui/FlowSimulation.tsx`의 `FlowSimulationView`]

블록 검증 오류가 남으면 정지 시 에이전트 프로세스당 한 번 수정을 요청한다. 선언 누락 재요청과 횟수를 따로 센다. 화면은 해당 블록이 있을 때 렌더러를 불러온다. 불러오지 못해도 나머지 대화와 입력창은 유지하므로 텍스트로 답할 수 있다. [출처: yes-chef `packages/core/src/a2ui/processor.ts`의 `createA2uiProcessor`, `packages/core/src/engine/agent-run.ts`의 `start`, `packages/view/src/conversation/Timeline.tsx`의 `TextPartView`]

## 흐름 시뮬레이션 예시

아래 예시에서 사용자가 다음 단계로 넘기면 강조 표시가 주문 API에서 큐로, 이어서 발주 워커로 이동한다. [출처: yes-chef `packages/core/src/a2ui/processor.test.ts`의 `FlowSimulation`, `packages/view/src/a2ui/FlowSimulation.tsx`의 `FlowSimulationView`]

```text
<a2ui>
surface("sim")
root = FlowSimulation(
  [{id: "api", label: "주문 API"}, {id: "queue", label: "큐"}, {id: "worker", label: "발주 워커"}],
  [{from: "api", to: "queue"}, {from: "queue", to: "worker"}],
  [{at: "api", note: "주문 저장, 상태 PENDING"}, {at: "queue", note: "메시지 발행"}, {at: "worker", note: "재고 차감 실패, 3회 재시도"}]
)
</a2ui>
```
