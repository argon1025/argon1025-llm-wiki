---
description: 프론트엔드에 새 파일·기능 폴더를 만들거나 shared로 옮길 때
---

# 프론트엔드 폴더 구조

## 적용 대상

- edu-fit-frontend의 src 아래 코드 배치 (경량 기능 폴더 구조)

## 규칙

| 위치 | 두는 코드 |
|---|---|
| src/app | 라우팅 파일·루트 레이아웃·globals.css만 (개발 전용 dev/**·mock/**는 예외) |
| src/features/{기능} | 한 기능 전용 코드를 ui·api·model·lib 세그먼트로 나눠 둠 |
| src/shared | 둘 이상 기능이 쓰는 코드 |
| src/shared/ui | shadcn 생성물만 |
| src/shared/components | 직접 만든 공용 컴포넌트 |

- src/app의 page·layout은 컴포넌트 배치만 함
- 기능 폴더는 다른 기능 폴더를 import하지 않음
- import 방향은 app → features → shared만 허용함
- 한 기능만 쓰던 코드를 다른 기능도 쓰게 되면 그 이슈에서 shared로 승격함
- 기능 폴더는 auth·app-shell·members·inquiry-axes·consulting·course·subjects이며 각 화면 이슈가 자기 폴더를 만듦
- 수업 계열 화면(수업 설정·시간표 등)은 기능 폴더 course 하나에 두고 과목 관리는 subjects 기능 폴더에 따로 둠

수업 계열 기능 폴더 배치의 출처는 edu-fit-frontend@1c9137b·@e239e44 `.ai-docs/workspace/argon1025-40/feedback.md`·`argon1025-41/feedback.md`의 사용자 확인(2026-11-07)이다.

### 역할별 분리

- consulting 기능은 api·model·ui 세그먼트마다 student/·teacher/·director/ 하위 폴더에 역할 전용 코드를 두고 여러 역할 공용 코드는 세그먼트 루트에, 순수 함수 lib는 역할 하위 폴더 없이 기능 루트에 둠
- consulting 기능은 역할 하위 폴더에 둔 파일·export 이름에도 역할 접두어를 유지함
- consulting·course 기능에서 역할 API·쿼리 키·문구를 다루는 훅·조회·mutation·이벤트 처리는 주입형 공용 코어 없이 역할별 파일로 나눔
- consulting·course 기능에서 역할 개념 없는 범용 훅(useUploads·useLeaveGuard·useTaskListParams 등)은 역할별로 나누지 않고 공유함
- consulting·course 기능의 컴포넌트는 역할 간 요구가 같으면 공용 하나로 두고, 역할별로 다른 점이 생기면 role prop·역할 분기 없이 역할 전용 컴포넌트로 나눔
- course 기능의 시간 격자(TimeGrid)·주 이동(WeekNav)·시수 대조(HoursSection)는 역할·API·문구를 모르는 순수 컴포넌트 하나로 두고 역할 화면이 공유함

역할별 분리의 출처는 edu-fit-frontend@2432e78 `.ai-docs/workspace/argon1025-19/feedback.md`·@7bceb06 `argon1025-20/plan.md`의 사용자 결정(2026-10-22)과 @5d09e23 `argon1025-42/plan.md`의 course 적용 확정 결정(2026-11-07)이고, 시간표 순수 컴포넌트 공유는 위 수업 계열 기능 폴더와 같은 사용자 확인이다.

### 다른 기능의 쿼리·훅이 필요할 때

- consulting 기능은 원장 업무 화면의 학생 이름 검색·학생 상세 조회를 members의 studentQueries 대신 자체 쿼리(directorTaskQueries)로 둠 — consulting은 members를 import할 수 없음
- 원장 업무 화면의 학생 이름 검색 디바운스(300ms)는 members의 useNameSearch 대신 FilterPicker 안에서 처리함 — consulting은 members를 import할 수 없음
- 과목 목록 쿼리(Subject·subjectKeys·subjectQueries)는 shared/api에 둠 — 기능 폴더끼리 import할 수 없고, 과목 관리·선생 담당 과목·수업 설정 화면이 같은 키를 써야 과목 변경 뒤 선택지가 함께 갱신됨
- course 기능은 학생·선생 조회를 members 쿼리 대신 자체 쿼리(directorStudentQueries·directorTeacherQueries)로 두고 키 값을 달리함 — course는 members를 import할 수 없고 키가 같으면 캐시가 섞임
