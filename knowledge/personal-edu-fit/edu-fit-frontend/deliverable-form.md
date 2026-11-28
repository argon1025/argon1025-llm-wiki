---
description: 업무 산출물 작성 폼을 열거나 역할별 저장 흐름을 고칠 때
---

# 산출물 작성 폼

## 적용 대상

- edu-fit-frontend의 선생·원장 산출물 작성 화면과 폼 훅

## 규칙

- 산출물 작성 화면은 캐시가 아니라 마운트 뒤 새로 받은 업무 상세(`refetchOnMount: 'always'`, `isFetchedAfterMount`)로 폼을 엶 — 산출물 저장이 전체 교체라 옛 캐시로 시작하면 다른 사람의 저장을 덮어씀
- 산출물 작성 화면은 작성 중 업무 상세의 창 포커스·재연결 재조회(`refetchOnWindowFocus`·`refetchOnReconnect`)를 끔 — 작성 중 재조회가 404·상태 변화를 받으면 입력을 잃음
- 선생·원장 산출물 폼 훅은 액션 목록·제목 규칙(`actions`·`titleRule`)을 첫 렌더 값으로 고정함 — 상태 변경 성공 뒤 이동 전에 상세 캐시 status가 바뀌면 아직 마운트된 폼이 완료 건 액션·제목 필수 표식으로 다시 그려짐
- 산출물 작성의 폼 훅(`useTeacherDeliverableForm`·`useDirectorDeliverableForm`)·mutation·화면은 선생·원장 역할별로 따로 두고, 두 역할이 공유하는 코드는 lib 세그먼트의 산출물 순수 함수뿐임
- 산출물 폼 규칙을 바꿀 때는 두 역할 훅과 두 화면의 저장 흐름을 함께 고침 — 같은 상태 코드 약 120줄이 두 훅에 중복됨(의도된 동작)

정책 출처는 edu-fit-frontend@70727a4의 `.ai-docs/workspace/argon1025-21/feedback.md`(why)와 `plan.md`(확정 결정 역할별 분리·특이 사항 역할 훅 중복)이다.

## 함정

- 산출물 작성 화면에서 고른 공유 파일·후속 탐구 파일 순서는 저장 뒤 다시 들어오면 업로드 순(fileId 오름차순)으로 바뀜(정상) — 산출물 응답의 파일 순서는 [컨설팅 업무 처리 흐름](../consulting-task-workflow.md)의 산출물 규칙을 따름
- 산출물 작성 화면도 바뀐 입력이 있을 때 브라우저 뒤로가기·앞으로가기는 확인 없이 이동함(의도된 동작) — 이탈 확인 훅(`useLeaveGuard`)이 쓰는 Next.js App Router에 이동 차단 API가 없음

정책 출처는 edu-fit-frontend@70727a4의 `.ai-docs/workspace/argon1025-21/feedback.md`(constraint)와 `plan.md`(특이 사항)이다.
