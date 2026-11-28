---
description: 화면에 보이는 액션 결과·안내 문구를 추가하거나 고칠 때
---

# 메시지 카탈로그

## 적용 대상

- edu-fit-frontend의 사용자 노출 액션 결과·안내 문구

## 규칙

- 토스트·조회 실패·빈 상태 문구는 도메인별 키로 모은 메시지 카탈로그(MESSAGES, COM-04)에 두고, 화면 코드는 문구를 직접 쓰지 않고 키로 참조함
- 삭제 확인 본문·검증 오류·입력 라벨(수업 폼 공용 문구 포함)은 MESSAGES에 두지 않고 컴포넌트와 폼 훅에 직접 씀
- 화면 이슈가 토스트·조회 실패·빈 상태 문구를 추가할 때는 MESSAGES에 키를 추가함
- 업무 세그먼트(TaskSegment)로 색인하는 안내 문구(MESSAGES.studentTasks.emptyHint)는 사용처에서 Partial<Record<TaskSegment, string>>로 받아 색인함 — MESSAGES는 shared 코드라 features의 TaskSegment를 import하지 않음

MESSAGES에 둘 문구와 컴포넌트에 직접 쓸 문구의 구분은 edu-fit-frontend@5d09e23 `.ai-docs/workspace/argon1025-42/plan.md`의 확정 결정 기본값(2026-11-07 계획 승인)에 따름
