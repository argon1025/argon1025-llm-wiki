---
description: 화면 검증을 위해 next dev 개발 서버를 띄울 때
---

# 개발 서버 실행

## 규칙

- worktree에서 화면을 검증할 때 포트 3101을 기본 체크아웃 개발 서버가 쓰고 있으면 다른 포트(예: `next dev -p 3109`)로 띄우고 백엔드 `CORS_ORIGINS`에 그 origin을 더함
- 로그인·만료 브라우저 검증은 저장소가 분리된 `{이름}.localhost:{포트}` origin에서 하고 백엔드 `CORS_ORIGINS`에 그 origin을 더함 — 세션이 localStorage라 같은 origin(`localhost:{포트}`)의 다른 탭과 storage 이벤트·만료 타이머를 공유함

## 함정

- Next.js 16 개발 서버는 같은 프로젝트 디렉터리에서 두 번째 `next dev`를 거부함(`Another next dev server is already running`) — 화면 검증은 이미 떠 있는 서버를 쓰거나 그 프로세스를 정리한 뒤 띄움
- 저장소를 분리하려고 개발 서버를 `127.0.0.1:{포트}`로 열면 하이드레이션되지 않음 — Next.js 16 개발 서버가 `allowedDevOrigins` 기본값으로 `127.0.0.1`의 `/_next` 개발 리소스 요청을 막고 `*.localhost`는 허용함
- Next.js 16 개발 서버는 라우트 그룹(`(app)`) 아래에 라우트 폴더를 여러 개 한 번에 만들면 일부를 인식하지 못해 404를 내며 `touch`로도 반영되지 않고 재기동해야 반영됨
- 새 라우트가 개발 서버에서만 404이고 같은 시점 `next build`는 그 라우트를 만들면 코드보다 개발 서버 재기동을 먼저 확인함
- 이전 커밋을 별도 git worktree로 띄워 화면을 비교할 때 `node_modules`는 심볼릭 링크 대신 APFS 복제(`cp -cR`)로 둠 — 심볼릭 링크면 Next.js 16 Turbopack이 `Symlink [project]/node_modules is invalid, it points out of the filesystem root`로 개발 서버를 띄우지 못함
