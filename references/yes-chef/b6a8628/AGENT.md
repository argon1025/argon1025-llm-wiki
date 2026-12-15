# yes-chef 개발 가이드

> [YesChef 업무 목차](../../../knowledge/yes-chef/_index.md) · [등록 당시 자료](README.md) · `yes-chef@b6a8628 AGENT.md`

yes-chef는 사용자가 실행 중인 작업에 개입할 수 있는 로컬 워크플로 앱입니다. 엔진이 실행 순서와 상태를 관리하고, 에이전트와 플러그인은 자신이 맡은 단계의 결과를 반환합니다.

## 작업을 시작할 때

| 바꾸는 내용      | 먼저 볼 문서                                                                  | 구현 진입점                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 제품 동작과 상태 | [요구사항](requirements.md) · [용어집](glossary.md)                 | 작업·실행·이벤트(`packages/core/src/records.ts`)                                                                        |
| 의존 방향과 저장 | [아키텍처](architecture.md#저장소-구조)                                  | 호스트 조립(`packages/core/src/core.ts`) · 엔진 조립(`packages/core/src/engine/engine.ts`)                              |
| HTTP·SSE·CLI     | [로컬 API](api.md) · [CLI](architecture.md#cli)                     | 라우트(`packages/core/src/http/app.ts`) · 공개 타입(`packages/core/src/api-types.ts`) · 명령(`packages/cli/src/run.ts`) |
| 화면과 편집기    | 화면(`packages/view/README.md`) · 그래프(`packages/view/src/graph/README.md`) | 화면 조립(`packages/view/src/app/RouteView.tsx`)                                                                        |
| Electron·패키징  | 데스크톱(`packages/desktop/README.md`)                                        | 메인 프로세스(`packages/desktop/src/main.ts`) · 빌드(`packages/desktop/scripts/build.ts`)                               |

요구사항과 아키텍처의 ID는 코드와 테스트에서 참조합니다. 동작을 바꾸면 해당 항목과 테스트를 함께 갱신하세요. [요구와 구현이 다른 부분](requirements.md#현재-구현의-제약)은 구분해 기록합니다. [출시 전 리팩터링 기록](refactoring.md)은 당시의 판단과 측정 결과입니다.

## 로컬 실행

Node 버전(`.node-version`)과 pnpm 버전(`package.json`)을 확인합니다. 아래 명령은 저장소 루트와 macOS 셸 기준입니다.

```sh
pnpm install --frozen-lockfile
export YES_CHEF_HOME="$(mktemp -d)"
pnpm dev
```

- **브라우저**에서 `http://127.0.0.1:5173`을 엽니다. 루트 `pnpm dev`는 CLI를 빌드한 뒤 엔진과 Vite를 시작합니다. 포트는 [빌드 설정](#빌드-설정)에서 바꿀 수 있습니다.
- **Electron**에서 확인할 때는 `pnpm dev`를 종료하고 두 터미널에서 아래 명령을 각각 실행합니다. Electron이 엔진을 직접 실행하므로 별도 Node 엔진과 포트가 겹칩니다.
- 실제 에이전트를 실행하려면 사용할 CLI(`claude` 또는 `codex`)에 로그인하고 `PATH`에 등록하세요. Windows에서는 `claude.exe`와 `codex.exe`를 찾습니다.

```sh
pnpm --filter @yes-chef/view dev
YES_CHEF_HOME="$(mktemp -d)" pnpm --filter @yes-chef/desktop dev
```

기본 데이터 폴더는 [`~/.yes-chef`](architecture.md#저장)입니다. 임시 폴더는 작업·프로필·스케줄을 분리합니다. 사용자의 외부 서비스 로그인은 그대로입니다. 테스트에는 임시 데이터와 Mock을 쓰고 실제 계정의 인증값을 문서, 워크플로, 로그에 남기지 마세요.

다른 터미널에서 CLI를 확인하려면 엔진을 띄운 셸과 같은 `YES_CHEF_HOME` 경로를 지정하고 `"$YES_CHEF_HOME/bin/yes-chef" workflows`를 실행합니다. `YES_CHEF_API_URL`이 있으면 해당 주소가 설정 파일의 포트보다 우선합니다. `YES_CHEF_RUN_ID`와 `YES_CHEF_CHAT_ID`는 엔진이 에이전트에 전달합니다.

## 빌드 설정

루트 `.env`(`.env`)에는 공개할 빌드 기본값만 커밋합니다. 인증 정보와 비공개 저장소 주소는 넣지 마세요. 설정 생성기(`scripts/build-config.js`)가 설치·개발·빌드 시 각 패키지의 `src/build-config.generated.ts`에 필요한 값만 씁니다. 설정을 바꾸면 개발 서버를 다시 시작하거나 앱을 다시 빌드하세요. 설치한 앱과 CLI는 실행 위치의 `.env`를 읽지 않습니다.

| 키                        | 용도                                                                                               |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| `DEFAULT_API_PORT`        | 엔진·CLI의 기본 포트와 Vite의 API 프록시 대상                                                      |
| `DEV_SERVER_PORT`         | Vite가 수신하고 Electron 개발 창이 접속할 포트                                                     |
| `UPDATE_PROVIDER`         | 현재 `github`만 지원                                                                               |
| `UPDATE_REPOSITORY`       | GitHub 저장소 이름을 `owner/repo` 형식으로 지정                                                    |
| `YES_CHEF_PLUGIN_MARKETS` | [마켓 목록](architecture.md#설치와-불러오기) JSON 배열. 실행 환경 변수가 빌드 기본값보다 우선 |

포트는 1024~65535 사이의 서로 다른 정수로 지정하세요. 엔진과 CLI는 사용자가 저장한 포트를 우선합니다. Vite는 `config.json`을 읽지 않으므로 개발할 때는 기본 포트를 쓰거나 위 예시처럼 임시 데이터 폴더를 사용하세요.

엔진의 최신 릴리스 조회와 electron-builder의 게시 설정은 같은 GitHub 저장소를 사용합니다. `pack`과 `dist`는 릴리스를 자동 게시하지 않습니다.

## 지켜야 할 경계

```text
desktop → startCore → 구현체 주입 → createEngine
view · cli → 로컬 HTTP → 기능별 엔진 API
view/api ← SSE ← 엔진의 상태 변경
app/RouteView → screens → 공용 화면 모듈
```

- **Core**에서 HTTP 라우트는 요청과 응답을 변환합니다. 실행 규칙은 `engine`에 두고, 파일·스케줄러·에이전트·OS 알림 구현은 조립부에서 연결합니다.
- **View와 CLI**는 `@yes-chef/core/api`에서 타입만 가져옵니다. Core와 View에 각각 구현된 템플릿 해석과 작업 분류를 바꾸면 계약 테스트(`test/contracts.test.js`)로 일치를 확인하세요.
- **화면**끼리 직접 참조하지 않습니다. HTTP·SSE와 캐시 갱신은 `view/src/api`, 작업과 도우미의 공통 대화 UI는 `conversation`, React 없이 실행할 편집 규칙은 `workflow`에 둡니다.
- **기록**은 상태와 실행 결과, 표시용 이벤트를 구분합니다. 복구(`packages/core/src/engine/recovery.ts`)를 바꾸면 완료·질문 선언 직후 종료와 외부 응답 대기 중 재시작을 검증하세요.

## 확장 지점

| 대상        | 추가할 곳                                                                                                                                                                                                                                                             | 확인할 동작                                                                                                            |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 언어        | 언어 목록(`packages/core/src/languages.ts`), 화면 사전(`packages/view/src/i18n/index.tsx`), 스키마 라벨(`packages/view/src/screens/workflow-editor/schema-labels.ts`), 프롬프트(`packages/core/src/prompts/index.ts`), 데스크톱 문구(`packages/desktop/src/texts.ts`) | 플러그인 `package.nls.{언어}.json`과 기본 문구, 사용자 입력 보존                                                       |
| 스킨        | 테마 목록(`packages/view/src/theme/catalog.ts`), 팔레트(`packages/view/src/theme/palette.css`), 이름 번역                                                                                                                                                             | 저장 ID와 명암 모드 분리, 설정 미리보기와 재시작                                                                       |
| 플러그인    | 플러그인 계약(`packages/core/src/plugins/contract.ts`) · [설치와 불러오기](architecture.md#설치와-불러오기)                                                                                                                                                      | 프로필과 저장소 분리, 중단 신호, 메타데이터 번역, 내장 플러그인의 패키징                                               |
| AI 에이전트 | AgentAdapter(`packages/core/src/agents/adapter.ts`) · 등록(`packages/core/src/core.ts`)                                                                                                                                                                               | `adapters`는 전체 목록을 교체합니다. 내장 어댑터도 쓰려면 `[...createBuiltinAdapters(options), myAdapter]`를 넘깁니다. |

언어와 스킨은 소스에 등록하고 다시 빌드합니다. 사용자 플러그인은 [최소 예제](architecture.md#플러그인의-모양)처럼 설치한 뒤 앱에서 다시 불러옵니다. 프로필, 폴링, 데이터 소스 구현은 [텔레그램](https://github.com/argon1025/yes-chef-plugins/blob/82fa7765a1c550888a41c9b0d11bc4c85236b9d2/plugins/telegram/README.md)을 참고하세요.

기본 마켓 테스트는 임시 Git 저장소를 사용합니다. 텔레그램 플러그인의 계약도 검증하려면 임시 데이터 폴더에 공식 마켓의 텔레그램을 설치하고 `YES_CHEF_TEST_PLUGINS="$YES_CHEF_HOME/plugins" pnpm test`를 실행하세요. Bot API 호출은 Mock으로 대체합니다.

플러그인은 앱 프로세스에서 사용자 권한으로 실행됩니다. `store.json`은 평문입니다. [프로필 시크릿](architecture.md#플러그인-설정-프로필)도 Node 단독 실행이나 OS 암호화를 쓸 수 없는 환경에서는 평문으로 저장합니다.

## 변경 검증

```sh
pnpm test:architecture
pnpm --filter @yes-chef/core test
pnpm typecheck && pnpm lint && pnpm test
```

첫 두 명령은 개발 중 경계와 패키지를 따로 확인할 때 씁니다. 패키지 이름은 변경한 곳에 맞춥니다. `pnpm test`에는 의존성 검사(`test/architecture.test.js`), 계약 테스트와 모든 패키지 테스트가 포함됩니다.

호스트, 내장 플러그인, 배포 리소스를 바꿨다면 빌드 후 빈 데이터 폴더로 스모크 테스트(`packages/desktop/README.md#--smoke`)를 실행합니다.

```sh
pnpm build:desktop
YES_CHEF_HOME="$(mktemp -d)" pnpm --filter @yes-chef/desktop exec electron dist/main.js --smoke
```

이 명령은 패키징 전 빌드와 `packages/core/plugins`를 사용합니다. `SMOKE OK`는 로컬 엔진, HTML, 내장 플러그인 등록과 CLI 실행을 확인합니다. 시작 시 GitHub 릴리스 조회를 시도하지만 실제 에이전트 실행이나 텔레그램 연동은 검사하지 않습니다.

`pnpm --filter @yes-chef/desktop run pack`으로 앱을 만든 뒤 패키지의 실행 파일(`packages/desktop/README.md#--smoke`)로 다시 검사하면 기본 도구만 포함한 배포 리소스를 확인할 수 있습니다. 설치 파일은 `pnpm --filter @yes-chef/desktop run dist`로 만듭니다.
