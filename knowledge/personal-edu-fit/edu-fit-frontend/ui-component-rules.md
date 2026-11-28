---
description: shadcn 컴포넌트를 설치·수정·조합하거나 치수·radius·hover·선택 상태를 맞출 때
---

# UI 컴포넌트 규칙

## 규칙

- 화면 커스텀은 CSS 변수 토큰(:root·.dark) → @theme inline 매핑·@utility → 사용처 className·조합 컴포넌트 → 생성물 직접 수정 순서로 하며, 앞 단계로 해결되면 다음 단계로 넘어가지 않음
- shadcn 스타일을 전환하면 components.json의 style 변경과 기존 생성물 재설치(shadcn add <name> --overwrite)만으로 끝나며 globals.css는 바뀌지 않음 — 스타일 레지스트리에 cssVars가 없음
- shadcn 생성물은 모든 화면에 같은 값을 쓰는 컨트롤 크기·radius·안쪽 여백·hover·선택 상태 규칙 범위만 직접 수정하고, 재설치(--overwrite)·업스트림 갱신 뒤 같은 규칙을 다시 적용함 — 재설치가 수정분을 덮어씀

### 컨트롤 치수

- 버튼 높이는 28·36·44·48px, 토글 높이는 36·44·48px이며 둘 다 기본은 44px
- 입력·선택 트리거는 높이 44px이며, 입력·선택·여러 줄 입력의 배경은 카드색
- 안쪽 여백은 컨트롤·팝오버·알림 20px, 카드·대화상자·시트 32px, 표 셀 세로 16px·가로 20px
- 라벨-입력 간격은 6px

### radius

- 기준 --radius는 0.5625rem

| 대상 | radius |
|---|---|
| 컨트롤·면 컨테이너 | 3xl(×2.2 = 19.8px) |
| 메뉴·선택 항목, 탭 트리거 | 2xl |
| 앱 셸 panel | 4xl |
| Badge·Checkbox·Radio·Switch·Avatar·Tooltip·Skeleton | 고유 형태 유지 |

### hover·선택 상태

- 버튼·토글 hover는 글자색 8% 겹침
- 선택 상태의 브랜드(primary) 채움은 Toggle·ToggleGroup 눌림과 Sidebar 활성 메뉴에만 적용하며 Tabs 활성 항목은 흰 바탕 세그먼트를 유지함

### 부속 요소 적용

- 치수·radius·hover·선택 상태 규칙이 이름으로 정하지 않은 의존·부속 요소는 같은 규칙을 요소 종류대로 연장 적용하며 재설치 시 함께 재적용함

| 요소 | 적용 |
|---|---|
| InputGroup | 입력 컨트롤 규칙(44px, 좌우 20px, 카드색 배경, 3xl) |
| InputGroup 안쪽 버튼 | 2xl |
| kbd | rounded-4xl 고유 형태 유지 |
| Pagination | 줄임표 size-11, 이전·다음 아이콘 쪽 pl-3!·pr-3! |
| SidebarInput | h-9, 카드색 배경 |
| Sidebar 메뉴·하위 메뉴 버튼 | 높이 유지, radius만 2xl, 활성 시 액션·배지·아이콘 글자색도 primary-foreground |
| TabsList | 방향과 무관하게 3xl |
| Calendar 루트 | rounded-3xl |

## 절차

- shadcn 컴포넌트 설치는 `yes n |`로 기존 파일 덮어쓰기를 거부하고, shadcn init·apply 재실행은 금지하며, 설치 후 globals.css가 바뀌지 않았는지 diff로 확인함

## 함정

- ToggleGroupItem의 data-[state=on]: 클래스는 동작하지 않음 — Base UI Toggle은 눌림 상태를 aria-pressed·data-pressed로만 표시하고 data-state를 붙이지 않음
- Toggle·ToggleGroup 눌림 브랜드 채움은 toggleVariants의 aria-pressed:bg-primary가 담당함
- 체크 카드마다 Field인 격자는 바깥을 Field 대신 FieldSet·FieldLegend로 감쌈 — shadcn Checkbox(group-has-disabled/field)는 가장 가까운 Field만이 아닌 모든 상위 Field에 반응해 잠긴 카드 하나가 모든 체크박스를 흐림
- 다른 대화상자 안에서 여는 중첩 Dialog·AlertDialog 콘텐츠에는 shadow-2xl을 더해 부모와 구분함 — Base UI는 중첩 대화상자의 backdrop을 그리지 않아(Backdrop forceRender 기본 false) 부모 모달이 어두워지지 않음
- 화면 검증 스크립트는 링크 버튼(nativeButton={false} render={<Link />})을 a[href]나 getByRole('button')으로 찾음 — Base UI가 `<a role="button">`으로 렌더링해 getByRole('link')에 잡히지 않음
- 범례(FieldLegend) 옆 안내 문구는 FieldLegend에 flex 클래스를 주지 않고 인라인 span으로 붙임 — `<legend>`에 flex를 주면 폭이 내용의 최소 폭으로 줄어 범례가 단어마다 줄바꿈됨
- date-fns format의 locale에는 react-day-picker 10의 ko(react-day-picker/locale)를 그대로 넘기고 date-fns 로케일을 따로 import하지 않음 — DayPickerLocale이 DateFnsLocale을 확장함
- 확인 창을 확인 버튼(AlertDialogAction)으로 처리하면 확인 처리에서 open 상태를 직접 닫음 — 공용 AlertDialogAction은 Base UI Close가 아닌 일반 Button이라 눌러도 창이 닫히지 않고 AlertDialogCancel만 창을 닫음
- 공용 PopoverContent를 `shadcn add popover --overwrite`로 재설치하면 Positioner로 넘기던 anchor가 빠져 시간표 앵커 팝오버가 깨짐 — anchor 통과는 생성물 수정 범위 밖에서 승인받아 직접 더한 의도된 수정이라 재설치가 덮어씀

## 결정

- shadcn 스타일은 base-nova 대신 base-maia를 씀 — 알약형 버튼·입력, 원형 아이콘 버튼, 큰 카드 radius를 생성물 수정 없이 재현하며, base-nova는 사용처마다 rounded-full 등 className이 필요함
