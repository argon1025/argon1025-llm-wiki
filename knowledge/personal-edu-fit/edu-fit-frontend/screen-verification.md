---
description: 모바일 폭·사이드바·목록 전환·시간표 화면을 브라우저로 검증할 때
---

# 화면 검증

## 규칙

- 390px 폭 화면을 검증할 때는 창 크기를 줄이지 않고 같은 origin 페이지에 폭 390px iframe을 넣어 그 안에 그려지는 사이드바 모바일 시트(AppSidebar)로 확인함 — Chrome 창은 폭 500px 아래로 줄어들지 않음
- 시간표 본문(TimetableBody)을 Playwright로 검사할 때 선택자(`[data-day]`·빈 주 문구)에 `:visible`을 붙임 — 폭 1024 미만 하루 격자와 7일 격자를 모두 DOM에 그리고 CSS로만 숨김
- 시간표 시수 값(HoursValue)을 innerText로 검사할 때는 sr-only 요소를 뺀 뒤 읽음 — 시수 값에 sr-only 이름이 있어 화면 표기와 달라짐

## 함정

- 화면 검증에서 사이드바 왼쪽 아래 테마 토글(ThemeToggle) 첫 버튼은 좌표로 누르지 않고 DOM에서 찾아 클릭함 — Next 개발 표시기(N 버튼)가 그 자리를 덮어 좌표로 누르면 개발 도구 메뉴가 열림
- Playwright로 업무 목록(학생·원장·선생)을 검사할 때 세그먼트 탭·쪽을 바꾼 직후 `tbody tr`을 읽지 않고 새 목록 요청 응답이나 기대 행을 기다림 — 목록 쿼리가 `keepPreviousData`로 이전 조건의 행을 그대로 보임
