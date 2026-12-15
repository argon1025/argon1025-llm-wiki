---
name: 답변-카드와-A2UI
description: 작업 대화에서 버튼이나 다이어그램을 표시하고 잘못된 응답을 어떻게 처리하는가?
---

# 답변 카드와 A2UI

작업 에이전트의 답변 텍스트에 `<a2ui>` 블록을 넣는다. 사용자가 버튼으로 고른 값은 세션에 메시지로 전달된다. 질문 대기로 전환하려면 별도로 `yes-chef ask`를 선언한다. 다음 노드에 넘길 결과는 `yes-chef done`의 표준 입력에 쓴다. [출처: yes-chef 설계 AC-6~AC-7·AU-1~AU-6, `packages/core/src/engine/agent-run.ts`, `packages/view/src/a2ui/action.ts`]

| 상황 | 동작 |
| --- | --- |
| A2UI 설정 | 기본은 켜짐이다. 끄면 텍스트로 처리한다. 목록 조회와 워크플로 도우미에는 작업용 처리기를 연결하지 않는다. 서브에이전트는 블록을 작성하지 않는다. |
| 다이어그램 | `Diagram`에 Mermaid 텍스트를 준다. |
| 단계별 재생 | `FlowSimulation`에 노드·연결·단계 배열을 순서대로 준다. 각 단계의 `at`에는 강조할 노드의 `id`를 넣는다. |
| 카탈로그 | `GET /api/a2ui/catalog`는 두 추가 컴포넌트만 반환한다. 기본 컴포넌트는 별도 카탈로그에서 읽는다. |

[출처: yes-chef 설계 AU-2·AU-6~AU-10, `packages/core/src/a2ui/processor.ts`, `packages/view/src/a2ui/catalog.ts`, `packages/view/src/a2ui/FlowSimulation.tsx`]

블록 검증 오류가 남으면 정지 시 에이전트 프로세스당 한 번 수정을 요청한다. 선언 누락 재요청과 횟수를 따로 센다. 화면에서 렌더러를 불러오지 못해도 나머지 대화와 입력창은 유지한다. 텍스트로도 답할 수 있다. [출처: yes-chef 설계 AU-3~AU-5, `packages/core/src/engine/agent-run.ts`, `packages/view/src/conversation/Timeline.tsx`]

## 흐름 시뮬레이션 예시

아래 예시에서 사용자가 다음 단계로 넘기면 강조 표시가 주문 API에서 큐로, 이어서 발주 워커로 이동한다. [출처: yes-chef 설계 AU-9, `packages/core/src/a2ui/processor.test.ts`, `packages/view/src/a2ui/FlowSimulation.tsx`]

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
