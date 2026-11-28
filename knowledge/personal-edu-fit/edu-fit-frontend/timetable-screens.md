---
description: 시간표의 주 경계·시수 대조·수업 팝업과 폼을 다룰 때
---

# 시간표 화면

## 규칙

- 시간표의 주 계산에는 일요일 시작인 업무 캘린더 유틸(`monthGrid`)을 쓰지 않고 course의 월요일 시작 주 유틸(`WEEK_STARTS_ON`)을 씀 — 섞어 쓰면 두 화면의 주 경계가 달라짐
  - 출처는 edu-fit-frontend@e239e44 argon1025-41 feedback.md의 사용자 확인(2026-11-06)이다.
- 학생 시수 대조(`studentRowKey`)는 `(subject.id, teacher.id)`로 수업과 수업 설정을 맞춰 같은 키의 설정 시수를 합친 한 행으로 그리고 학생 응답에 `courseId`를 추가하지 않음 — 학생 수업 응답에 `courseId`가 없음([수업 설정과 시간표](../course-lesson-schedule.md))
  - 출처는 edu-fit-frontend@e239e44 argon1025-41 feedback.md의 사용자 확인(2026-11-07)이다.
- 선생·원장 시간표는 학생 시수 매칭 코드(`studentRowKey`)를 복사하지 않음 — 선생·원장 수업 응답에는 `courseId`가 있어 맞춤 방식이 다름
  - 출처는 edu-fit-frontend@e239e44 argon1025-41 feedback.md constraint이다.
- 선생·원장 시간표의 시수 대조 행은 수업 설정(`courseId`) 단위임 — 같은 (학생, 과목, 담당 선생) 수업 설정 중복이 허용됨([수업 설정과 시간표](../course-lesson-schedule.md))
  - 출처는 edu-fit-frontend@5d09e23 argon1025-42 feedback.md와 edu-fit-frontend@e2c6e18 argon1025-43 feedback.md의 사용자 확인(2026-11-07)이다.
- 선생·원장 시간표는 같은 (학생, 과목, 담당 선생) 설정이 여럿이면 시수 대조 행과 수업 설정 선택지에 묶음을 가르는 첫 값(기간 → 기본 강의실 → 주 횟수·회당 분 → 설정 ID 순)을 구분 표기(`courseDistinction`)로 붙임
  - 출처는 edu-fit-frontend@5d09e23 argon1025-42 feedback.md의 사용자 확인(2026-11-07)과 plan.md 확정 결정(수업 설정 표기)이다.
- 시수 대조는 목표 / 현재를 시간 형식(`formatHours`, 예: 1시간 40분 / 2시간)으로만 표기하고 요구사항 CLS-13의 분·시간 병기를 따르지 않음(의도된 동작)
  - 출처는 edu-fit-frontend@e239e44 argon1025-41 feedback.md의 사용자 확인(2026-11-06, 목업 B안 "ok B안으로 진행")이다.
- 수업 폼(`useLessonForm`)은 강의실을 비우면 빈 문자열이 아니라 `room: null`을 보냄 — edu-fit-backend는 수업 생성에서 `room`을 생략하면 기본 강의실을 복사하고 빈 문자열은 그대로 저장함([수업 설정과 시간표](../course-lesson-schedule.md))
  - 출처는 edu-fit-frontend@5d09e23 argon1025-42 feedback.md constraint이다.
- 수업 수정 폼(`useLessonForm`)은 날짜·시각 중 하나라도 바뀌면 `startAt`·`endAt`을 함께 PATCH로 보냄 — API로 저장된 자정 넘는 수업의 시작만 고치면 종료가 서버 값으로 남아 24시간 넘는 수업이 저장됨
  - 출처는 edu-fit-frontend@5d09e23 argon1025-42 plan.md 확정 결정(팝업·폼)이다.
- 수업 삭제 확인 문구(`DeleteLessonDialog`)에는 '보존'을 쓰지 않고 '시간표와 시수 대조에서 빠집니다.'를 씀 — 기록 행은 남아도 수업 기록 API가 삭제된 수업에 404 `LESSON_NOT_FOUND`를 돌려 화면에서 볼 수 없음([수업 기록과 리포트](../lesson-note-report.md))
  - 출처는 edu-fit-frontend@5d09e23 argon1025-42 plan.md 확정 결정(삭제 확인)과 edu-fit-frontend@e2c6e18 argon1025-43 plan.md 외부 계약·feedback.md constraint이다.
- 수업 삭제 확인(`DeleteLessonDialog`)은 수업 기록(`latestNote`)이 있는 수업에만 '이 수업에 남긴 수업 기록은 더 이상 볼 수 없게 됩니다.'를 더함
  - 출처는 edu-fit-frontend@5d09e23 argon1025-42 plan.md 확정 결정(삭제 확인)이다.
- 시간표 수업 팝업의 앵커 팝오버·하단 시트 전환 기준은 격자가 하루 보기로 바뀌는 `lg`(64rem, 폭 1024)이며 기준이 768인 `useIsMobile`을 쓰지 않음 — 쓰면 768~1023 폭의 하루 보기에 팝오버가 뜸
  - 출처는 edu-fit-frontend@e2c6e18 argon1025-43 feedback.md constraint이다.

## 함정

- 자정을 넘겨 다음 주로 이어지는 수업은 시작한 주의 배정 시수에 전부 들어감(정상) — 기간 수업 조회가 시작 시각이 [from, to)인 수업만 돌려줌([수업 설정과 시간표](../course-lesson-schedule.md))
  - 출처는 edu-fit-frontend@e239e44 argon1025-41 feedback.md constraint이다.
- 자정을 넘기는 수업은 시간 격자(`TimeGrid`)가 시작한 날 24:00까지만 그리고 카드 시각은 실제 종료 시각을 씀(정상)
  - 출처는 edu-fit-frontend@e239e44 argon1025-41 feedback.md constraint이다.
