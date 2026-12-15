---
name: PR-생성과-리뷰어-선정
description: GitHub PR의 베이스와 리뷰어를 어떻게 고르고 어떤 경우에 게시를 멈추는가?
---

# PR 생성과 리뷰어 선정

`pancake:pr-create`는 작업 브랜치의 커밋으로 원본 저장소에 PR을 만든다. 같은 소스 저장소·브랜치에서 같은 대상으로 열린 PR이 있으면 기존 링크를 돌려준다. 포크에서 작업했다면 포크의 소스 브랜치에 push하고 원본을 병합 대상으로 삼는다. [출처: [my-claude-plugin-market#81](https://github.com/argon1025/my-claude-plugin-market/pull/81), my-claude-plugin-market@10052bb `pancake/skills/pr-create/SKILL.md`, `pancake/references/environment.md` 제5절]

## 베이스와 리뷰어

두 항목은 각각 사용자 지정, 프로젝트 규칙, 원본 저장소의 최근 머지 이력 순으로 정한다. [출처: [my-claude-plugin-market#82](https://github.com/argon1025/my-claude-plugin-market/pull/82)]

| 항목 | 선례를 적용하는 방법 |
|---|---|
| 베이스 | 기능 개발과 릴리스를 구분해 같은 목적의 PR이 주로 머지된 브랜치를 고른다. 선례가 없으면 기본 브랜치를 쓰고 같은 유형에서도 후보가 갈리면 묻는다. |
| 리뷰어 | 같은 베이스와 유사한 범위에서 반복해서 요청받은 사람이나 팀을 찾는다. 완료된 요청도 보도록 GitHub 타임라인을 확인한다. 작성자는 제외하며 근거가 없으면 지정하지 않는다. |

[출처: [my-claude-plugin-market#82](https://github.com/argon1025/my-claude-plugin-market/pull/82), my-claude-plugin-market@10052bb `pancake/references/environment.md` 제5절]

## 게시 전후

새 PR을 만들 때 변경 이유를 확인할 수 없으면 배경을 묻는다. 미커밋 파일이 있으면 새 파일까지 목록으로 보여 주고 현재 커밋만 올릴지 확인한다. 범위가 정해지면 별도 초안 승인 없이 게시하고 베이스와 리뷰 요청 결과를 확인한다. 지정 실패는 PR 링크와 함께 알린다. [출처: my-claude-plugin-market@10052bb `pancake/skills/pr-create/SKILL.md`]

계획과 이슈가 다르면 계획을 따른다. 작업 내역과 영향도는 원격 베이스와 커밋의 차이에서 찾고 검증 결과는 이미 확인한 내용이나 채워진 검증 메모에서 가져온다. PR 작성만을 위해 테스트를 실행하거나 검증 기록을 요청하지 않는다. 검증하지 않은 경우와 기록이 없어 실행 여부를 모르는 경우를 구분한다. 형제 PR이나 머지·배포 순서를 알릴 때만 연결 절을 둔다. [출처: [my-claude-plugin-market#83](https://github.com/argon1025/my-claude-plugin-market/pull/83), my-claude-plugin-market@10052bb `pancake/references/pr-template.md`, `pancake/skills/pr-create/SKILL.md`]
