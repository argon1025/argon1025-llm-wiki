---
description: 수업 설정 모달에서 수정·삭제·등록 제출을 다룰 때
---

# 수업 설정 모달

## 규칙

- 수업 설정 수정 모달은 학생·과목·담당 선생을 읽기 전용(LockedWho)으로 둠 — edu-fit-backend 수정(PATCH /api/director/courses/:courseId)은 세 값을 받으면 400임([수업 설정과 시간표](../course-lesson-schedule.md))
- 수업 설정 수정 모달에는 새 설정 등록으로 가는 버튼을 두지 않고, 담당 선생 교체는 원장이 수업 설정 등록으로 새 설정을 직접 만듦
- 수업 설정 모달은 삭제 성공 뒤 목록 키(directorCourseKeys.lists())만 무효화함 — 상세 키(directorCourseKeys.detail)까지 무효화하면 닫히는 동안 남은 상세 조회가 404 COURSE_NOT_FOUND를 받아 성공 토스트 뒤에 찾을 수 없음 토스트가 뜸
- 수업 설정 등록 모달은 제출이 처리 중(isPending)이거나 등록 성공(create.isSuccess)이면 제출을 막음 — 성공 뒤 닫히는 동안 isPending이 false로 돌아와 같은 조합이 중복 생성될 수 있음

정책 출처는 edu-fit-frontend@1c9137b `.ai-docs/workspace/argon1025-40/feedback.md`의 사용자 확인 2026-11-06(수정 모달의 새 설정 등록 이동 버튼 제거)이고, 나머지 제약은 같은 파일의 constraint·correction 항목이다.

## 함정

- 수업 설정 삭제 확인(DirectorCourseDeleteDialog) 문구에는 리포트가 계속 조회된다고 쓰지 않음 — 원장만 계속 조회하고 선생은 설정 삭제로 담당 범위를 벗어난 학생의 리포트를 본인 작성분도 404 REPORT_NOT_FOUND로 받음([수업 기록과 리포트](../lesson-note-report.md))
