---
description: 원장 과목 관리 화면의 목록 순서나 추가·수정 뒤 갱신을 다룰 때
---

# 과목 관리 화면 목록 순서

## 적용 대상

- edu-fit-frontend의 원장 과목 관리 화면(SubjectsScreen)

## 규칙

- 과목 목록(GET /api/director/subjects)은 응답 순서를 다시 정렬하지 않고 그대로 씀 — 서버 이름순([과목 마스터](../subject-inquiry-axis-master.md))은 DB collation을 따라 흉내 내면 어긋남
- 과목 추가·이름 수정이 성공하면 목록 쿼리(subjectKeys.all)를 무효화해 다시 불러옴 — 서버가 정한 새 순서를 반영함

출처는 edu-fit-frontend@60774b4 `.ai-docs/workspace/argon1025-39/feedback.md`의 constraint이다.

## 함정

- 과목 목록을 `localeCompare(name, 'ko')`로 정렬하면 한글이 라틴 문자보다 앞에 와 서버 응답 순서(이모지 → 숫자 → 라틴(대소문자 무시) → 한글)와 어긋남
- 위 서버 응답 순서는 검증 서버 DB의 응답 기준이며 운영 DB의 collation은 확인되지 않음
