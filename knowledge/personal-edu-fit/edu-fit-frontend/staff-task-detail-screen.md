---
description: 원장·선생 업무 상세 화면의 완료 건 제한이나 이력·재조회를 다룰 때
---

# 원장·선생 업무 상세 화면

## 적용 대상

- edu-fit-frontend의 원장·선생 업무 상세 화면과 edu-fit-backend 업무 API 응답

## 규칙

- 원장·선생 업무 상세에서 완료(COMPLETED) 업무에 거는 프론트 제한은 원장 '신청 내용 수정' 숨김(`canDirectorEditRequest`, BR-38) 하나뿐임 — edu-fit-backend가 완료 업무의 마감일 변경·재배정·배정 취소를 막지 않음
- 업무 상세는 담당자 배정·배정 취소·마감일 변경 뒤 응답으로 캐시를 고치지 않고 역할 루트 키(`directorTaskKeys.all`·`teacherTaskKeys.all`) 무효화로 상세·이력·댓글을 다시 불러옴 — 배정·배정 취소·선생 마감일 변경 응답은 요약 객체이고 원장 마감일 변경만 상세 전체임

출처는 edu-fit-frontend@7bceb06 `.ai-docs/workspace/argon1025-20/feedback.md`의 constraint와 `src/features/consulting/model/task-status.ts`의 `canDirectorEditRequest` 주석이다.

## 함정

- 원장 업무 상세에서 완료(COMPLETED) 업무를 배정 취소하면 접수(RECEIVED)로 돌아감 — edu-fit-backend가 완료 업무의 배정 취소를 막지 않고 화면도 숨기지 않음([배정 취소](../consulting-task-workflow.md))
- 업무 상세 이력에는 행위자 역할을 표시할 수 없음(정상) — 업무 히스토리 응답의 행위자(`actor`)는 `{ id, name }`뿐이고 댓글 작성자(`author`)와 달리 `role`이 없음

출처는 edu-fit-frontend@7bceb06 `.ai-docs/workspace/argon1025-20/feedback.md`의 constraint이다.
