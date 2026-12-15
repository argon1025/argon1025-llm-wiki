---
name: PR-리뷰-반영과-답글
description: PR 작성자는 어떤 지적을 고치고 이미 답한 스레드는 어떻게 처리하는가?
---

# PR 리뷰 반영과 답글

`pancake:pr-fix`는 최신 소스와 리뷰 본문·코멘트·후속 답글을 함께 읽는다. 과거에 반영했다고 답한 스레드도 새로운 지적이 있거나 문제가 재발하면 현재 코드에서 다시 확인한다. [출처: [my-claude-plugin-market#87](https://github.com/argon1025/my-claude-plugin-market/pull/87), my-claude-plugin-market@10052bb `pancake/skills/pr-fix/SKILL.md`]

| 판단 | 작성자가 할 일 |
|---|---|
| 근거가 있고 PR 범위에 맞음 | 기존 계약을 지키며 고친다. 제안한 방법이 계약을 깨면 문제만 해결할 방법을 고른다. |
| 이미 해결됐거나 제안이 성립하지 않음 | 확인한 근거를 원래 지적에 답한다. |
| 사람의 결정이 필요함 | 해당 사항만 물어보고 독립적인 수정은 계속한다. |

[출처: [my-claude-plugin-market#87](https://github.com/argon1025/my-claude-plugin-market/pull/87), my-claude-plugin-market@10052bb `pancake/skills/pr-fix/SKILL.md`]

수정을 검증하고 커밋을 PR 소스 브랜치에 push한 뒤 원래 지적에 커밋과 검증 결과를 남긴다. 다시 호출하면 달라진 내용과 빠진 답글만 처리한다. 스레드 종료는 [리뷰어](PR-리뷰와-재검토.md)에게 맡긴다. [출처: my-claude-plugin-market@10052bb `pancake/skills/pr-fix/SKILL.md`, `pancake/references/environment.md` 제5절]
