# Lab 01: Next.js 프로젝트에 테스트 환경 설정하기

## 1. 실습 개요

### 학습 목표

이 실습에서는 기존 Next.js 프로젝트에 테스트 환경을 구성하고, 간단한
테스트를 작성하여 정상적으로 실행되는지 확인합니다.

-   Vitest를 이용한 유닛 테스트 및 React 컴포넌트 테스트 환경 구축
-   Playwright를 이용한 E2E 테스트 환경 구축
-   테스트 파일과 설정 파일의 위치 및 역할 이해
-   테스트 명령어 실행과 실패 시 기본 점검 방법 습득
-   후속 실습인 **3-Files SDD**를 진행할 수 있는 테스트 기반 마련

### 실습 범위

  -----------------------------------------------------------------------
  구분                                이번 실습에서 수행할 내용
  ----------------------------------- -----------------------------------
  Vitest                              테스트 러너 및 jsdom 환경 설정

  React Testing Library               React 컴포넌트 렌더링 및 사용자
                                      동작 검증

  Playwright                          Chromium 기반 E2E 테스트 환경 설정

  테스트 코드                         Counter 컴포넌트 단위 테스트 및
                                      홈페이지 응답 확인

  프로젝트 설정                       기존 TypeScript 설정을 유지하면서
                                      테스트 관련 설정 추가
  -----------------------------------------------------------------------

> **중요:** 이 문서는 이미 생성된 Next.js + TypeScript 프로젝트를
> 기준으로 합니다. 기존 프로젝트의 `package.json`, `tsconfig.json`,
> `next.config.*` 파일을 무조건 교체하지 마세요. 기존 설정을 보존하면서
> 필요한 부분만 추가합니다.

------------------------------------------------------------------------

## 2. 사전 준비사항 및 Next.js 프로젝트 생성

다음 환경을 준비합니다.

- Node.js 24 LTS
- npm 11.x 권장
- PowerShell 또는 VS Code 터미널
- 기본적인 React 및 TypeScript 지식

> **버전 기준:** 이 문서는 Node.js 24 LTS를 기준으로 진행합니다.
> Node.js 25와 같은 홀수 메이저 버전은 LTS가 아니므로 교육 및 실습 환경에서는
> Node.js 24 LTS로 버전을 통일하는 것을 권장합니다. Vitest 5.1.2는
> `@types/node` 22 이상(또는 24 이상 계열)이 필요하므로 TypeScript용 Node
> 타입 패키지도 별도로 확인해야 합니다.

### 2.1 Node.js 및 npm 설치 확인

PowerShell을 열고 다음 명령어를 실행합니다.

```powershell
node -v
npm -v
```

권장 환경은 다음과 같습니다.

| 항목 | 권장 버전 |
|---|---|
| Node.js | 24.x LTS |
| npm | 11.x |
| TypeScript용 Node 타입 | `@types/node` 24.x |

Node.js 버전이 `v24.x.x`로 표시되는지 확인합니다. Node.js를 변경하거나
설치한 직후에는 PowerShell을 완전히 종료한 뒤 새 터미널을 열어 버전을
다시 확인합니다. 명령어를 찾을 수 없다는 오류가 발생하면 Node.js 설치와
PATH 설정을 먼저 확인합니다.

#### `node -v`가 `v25.x.x`로 표시되는 경우

현재 `node -v` 결과가 `v25.x.x`라면 이 실습의 기준 버전과 다릅니다.
Vitest 5.1.2는 Node.js 25를 지원 범위에 포함하지 않으므로 Node.js 24 LTS로
전환한 뒤 패키지 설치와 테스트를 진행합니다.

**nvm-windows가 이미 설치된 경우**에만 다음 명령을 사용합니다.

```powershell
nvm install 24.24.0
nvm use 24.24.0
node -v
```

`nvm`이 명령으로 인식되지 않으면 nvm-windows가 설치되어 있지 않거나 PATH에
등록되지 않은 것입니다. nvm을 따로 설치하지 않고 진행하려면 다음 방법을
사용합니다.

1. [Node.js 공식 다운로드 페이지](https://nodejs.org/en/download)에서
   **Node.js 24 LTS Windows Installer (.msi)**를 다운로드해 설치합니다.
2. 설치가 끝나면 열려 있는 PowerShell과 VS Code 터미널을 모두 닫고 새로 엽니다.
3. 다음 명령으로 설치 버전을 확인합니다.

```powershell
node -v
npm -v
```

`node -v`가 `v24.x.x`로 표시되어야 합니다. 계속 `v25.x.x`로 나오면
`where.exe node`를 실행해 Node.js 실행 파일 경로를 확인하고, Windows의
설치된 앱에서 기존 Node.js 25를 제거한 뒤 Node.js 24 LTS를 다시 설치하고
터미널을 새로 엽니다.

> Node.js 실행 버전(`node -v`)과 TypeScript 타입 패키지 버전
> (`@types/node`)은 서로 다른 항목입니다. Node.js가 24.x여도 프로젝트의
> `@types/node`가 20.x로 남아 있으면 Vitest 설치 시 peer dependency
> 충돌이 발생할 수 있습니다.

### 2.2 작업 폴더로 이동

이미 Next.js 프로젝트가 있다면 `package.json`이 있는 프로젝트 루트로 이동합니다. 새 프로젝트를 만드는 경우에는 2.3절의 명령이 작업 폴더를 만들고 이동하므로 여기서 폴더를 따로 준비하지 않아도 됩니다.

예를 들어 기존 프로젝트가 `C:\sdd\3-file-system`에 있다면 다음과 같이 실행합니다. 이 예시 경로는 실제 프로젝트 경로로 바꾸세요.

```powershell
Set-Location C:\sdd\3-file-system
```

현재 폴더가 Next.js 프로젝트인지 확인합니다. `package.json`이 없거나 `next` 의존성이 없다면 2.3절에서 새 프로젝트를 생성합니다.

```powershell
if (Test-Path .\package.json) {
  $projectPackage = Get-Content .\package.json -Raw | ConvertFrom-Json
  if ($projectPackage.dependencies.next -or $projectPackage.devDependencies.next) {
    Write-Output "Next.js 프로젝트입니다. 2.3절을 건너뛰고 2.4절로 이동합니다."
  } else {
    Write-Output "Next.js 프로젝트가 아닙니다. 2.3절에서 새 프로젝트를 생성하세요."
  }
} else {
  Write-Output "package.json이 없습니다. 2.3절에서 새 프로젝트를 생성하세요."
}
```

기존 프로젝트가 아닌 폴더에서 작업 중이어도 괜찮습니다. 새 프로젝트는 현재 폴더를 사용하지 않고 2.3절에서 정한 새 폴더에 생성합니다.

### 2.3 새 Next.js 프로젝트 생성

새 프로젝트는 항상 `C:\20261231-next-sdd` 폴더에 생성합니다. 다음 명령은 C 드라이브로 이동한 뒤 프로젝트 폴더를 만들고 그 안에 Next.js 프로젝트를 설치합니다. 이미 같은 폴더가 있다면 명령을 실행하지 말고, 아직 사용하지 않은 폴더 이름으로 바꾸세요.

```powershell
Set-Location C:\sdd\3-file-system
npx create-next-app@latest 20261231-next-sdd --use-npm
Set-Location C:\sdd\3-file-system\20261231-next-sdd
```

이후 실습의 프로젝트 루트는 `C:\20261231-next-sdd`입니다. 기존에 있던 `C:\20261231-01` 등의 폴더는 수정하지 않으며, 이후 명령은 새 프로젝트 폴더에서 실행합니다.

설치 과정에서 질문이 표시되면 다음 구성을 권장합니다. 질문 문구와 항목은 create-next-app 버전에 따라 달라질 수 있습니다.

| 설정 항목 | 권장 선택 |
|---|---|
| TypeScript | Yes |
| Linter | ESLint |
| React Compiler | No (이번 실습에서는 사용하지 않음) |
| Tailwind CSS | Yes |
| `src/` directory | No |
| App Router | Yes |
| Import alias | 기본값 `@/*` 유지 |

설치가 끝나면 프로젝트 파일이 현재 폴더에 생성됩니다.

### 2.4 프로젝트 생성 여부 확인

다음 명령어로 Next.js 의존성과 App Router 페이지 파일이 모두 있는지 확인합니다.

```powershell
$projectPackage = Get-Content .\package.json -Raw | ConvertFrom-Json
$hasNext = $projectPackage.dependencies.next -or $projectPackage.devDependencies.next
$hasAppPage = (Test-Path .\app\page.tsx) -or (Test-Path .\src\app\page.tsx)

if (-not $hasNext -or -not $hasAppPage) {
  throw "Next.js 의존성 또는 app/page.tsx, src/app/page.tsx가 없습니다. Next.js 프로젝트 루트인지 확인하세요."
}

Write-Output "Next.js 프로젝트 확인 완료"
```

`package.json`만 있고 `next` 의존성이나 페이지 파일이 없다면 Next.js 프로젝트가 아닙니다. 올바른 프로젝트 루트로 이동하거나 2.3절의 새 폴더 생성 절차를 따릅니다.

새 프로젝트의 주요 파일은 다음과 같은 형태입니다. 기존 프로젝트를 사용한다면 경로는 해당 프로젝트의 위치로 바꾸어 생각합니다. create-next-app 버전에 따라 일부 파일은 다를 수 있습니다.

```text
C:\20261231-next-sdd
├── app/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── public/
├── node_modules/
├── package.json
├── package-lock.json
├── tsconfig.json
├── next.config.ts
└── eslint.config.mjs
```

### 2.5 기존 의존성 설치 및 Next.js 실행 확인

프로젝트 루트에서 다음 명령어를 실행합니다.

```powershell
npm install
```

그다음 개발 서버를 실행합니다.

```powershell
npm run dev
```

브라우저에서 다음 주소를 엽니다.

```text
http://localhost:3000
```

Next.js 기본 페이지가 정상적으로 표시되면 성공입니다. PowerShell로 돌아와 `Ctrl + C`를 눌러 개발 서버를 종료합니다.

**이 단계에서 Next.js가 정상 실행되지 않는다면 Vitest와 Playwright 설치를 진행하지 말고 먼저 Next.js 오류를 해결합니다.**

### 2.6 `npm install`의 ENOENT 오류가 발생하는 경우

다음과 같은 오류는 현재 디렉터리에 `package.json`이 없을 때 발생합니다.

```text
npm error code ENOENT
npm error path C:\20261231-next-sdd\package.json
npm error enoent Could not read package.json
```

확인 및 해결 순서:

1. `pwd` 명령어로 현재 위치를 확인합니다.
2. `dir` 또는 `Test-Path .\package.json`으로 `package.json` 존재 여부를 확인합니다.
3. 새 프로젝트가 필요하다면 2.3절의 명령을 실행합니다.
4. `C:\20261231-next-sdd`로 이동합니다.
5. 해당 폴더의 `package.json`이 있는지 확인한 뒤 `npm install`을 실행합니다.

`npm install`을 실행하기 전에 반드시 현재 위치가 `package.json`이 있는 프로젝트 루트인지 확인합니다.

### 2.7 프로젝트 구조 확인

이후 실습의 기본 경로는 `app/`을 사용하는 구조입니다. 생성 과정에서 `src/` 디렉터리를 선택했다면 `src/app/`과 `src/components/`를 기준으로 경로를 조정합니다.


## 3. 실습 단계

### 1단계: Vitest 및 관련 패키지 설치

Vitest와 React Testing Library를 설치합니다. 이 실습은 Vitest와 커버리지
패키지의 버전을 `5.1.2`로 맞추고, TypeScript용 Node 타입을 24 계열로
지정합니다.

```powershell
npm install -D vitest@5.1.2 @vitest/coverage-v8@5.1.2 @types/node@^24 @vitejs/plugin-react vite-tsconfig-paths @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**중요한 버전 조건**

- `vitest@5.1.2`와 `@vitest/coverage-v8@5.1.2`는 같은 버전으로 설치합니다.
- Vitest 5.1.2의 peer dependency 조건에 맞춰 `@types/node`를 24 계열로
  설치합니다. 기존 프로젝트에서 `@types/node@20.x`를 사용 중이라면
  위 명령어로 업데이트합니다.
- Node.js 실행 환경도 Node.js 24 LTS를 사용합니다.
- `--force` 또는 `--legacy-peer-deps` 옵션으로 충돌을 무시하지 않습니다.

설치 후 버전을 확인합니다.

```powershell
node -v
npm ls vitest @vitest/coverage-v8 @types/node
```

Node.js는 `v24.x.x`, Vitest와 coverage 패키지는 각각 `5.1.2`,
`@types/node`는 `24.x.x` 계열인지 확인합니다.

#### 1.1 패키지 역할

  -----------------------------------------------------------------------
  패키지                              역할
  ----------------------------------- -----------------------------------
  `vitest`                            유닛 테스트 실행

  `@vitejs/plugin-react`              React JSX 및 TSX 테스트 지원

  `vite-tsconfig-paths`               tsconfig.json의 경로 별칭 인식

  `@testing-library/react`            React 컴포넌트 렌더링 및 검증

  `@testing-library/jest-dom`         `toBeInTheDocument()` 등의 DOM 매처
                                      제공

  `@testing-library/user-event`       실제 사용자 동작에 가까운 이벤트
                                      테스트

  `jsdom`                             테스트에서 브라우저 DOM 환경 제공

  `@vitest/coverage-v8`               V8 기반 테스트 커버리지 측정
  -----------------------------------------------------------------------

> `@vitest/coverage-v8`은 Vitest와 동일한 버전으로 맞추는 것이 안전합니다.
> 이 실습에서는 두 패키지를 모두 `5.1.2`로 고정합니다.

------------------------------------------------------------------------


### 2단계: Playwright 설치

E2E 테스트를 위한 Playwright를 설치합니다.

``` bash
npm install -D @playwright/test
```

우선 Chromium 브라우저를 설치합니다.

``` bash
npx playwright install chromium
```

Linux 환경에서 브라우저 시스템 의존성까지 설치해야 한다면 다음 명령어를
사용할 수 있습니다.

``` bash
npx playwright install --with-deps chromium
```

> Windows 또는 macOS에서는 일반적으로
> `npx playwright install chromium`부터 실행하면 됩니다. `--with-deps`는
> 주로 Linux 환경에서 시스템 패키지 설치가 필요한 경우 사용합니다.

설치 여부를 확인합니다.

``` bash
npx playwright --version
```

이번 실습에서는 우선 Chromium만 사용합니다. Firefox와 WebKit 테스트는
Chromium 테스트가 정상적으로 완료된 후 확장합니다.

------------------------------------------------------------------------


### 3단계: Vitest 설정 파일 생성

#### 3.1 vitest.config.ts 생성

프로젝트 루트에서 파일이 없을 때만 빈 파일을 생성합니다. 파일이 이미 있다면 덮어쓰지 말고 기존 내용을 검토해 필요한 설정만 반영합니다.

```powershell
if (-not (Test-Path .\vitest.config.ts)) {
  New-Item -ItemType File -Path .\vitest.config.ts | Out-Null
}
```

VS Code에서 `vitest.config.ts`를 열고 아래 설정을 입력한 뒤 저장합니다.

``` typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [
    react(),
    tsconfigPaths(),
  ],

  test: {
    environment: 'jsdom',

    // describe, it, expect를 전역으로 사용하지 않고
    // 테스트 파일에서 명시적으로 import합니다.
    globals: false,

    setupFiles: ['./tests/setup.ts'],

    include: [
      'tests/unit/**/*.{test,spec}.{js,ts,jsx,tsx}',
    ],

    exclude: [
      '**/node_modules/**',
      '**/.next/**',
      '**/dist/**',
      'tests/e2e/**',
    ],

    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/**',
        'tests/**',
        '**/*.config.*',
        '.next/**',
        'next-env.d.ts',
      ],
    },
  },
})
```

#### 3.2 설정 설명

| 설정 | 설명 |
|---|---|
| `react()` | React 컴포넌트의 JSX/TSX 변환 지원 |
| `tsconfigPaths()` | TypeScript 경로 별칭 적용 |
| `environment: 'jsdom'` | 브라우저 DOM 환경 구성 |
| `globals: false` | Vitest API를 명시적으로 import |
| `setupFiles` | 테스트 실행 전에 공통 설정 파일 로드 |
| `include` | 유닛 테스트 파일 검색 범위 |
| `exclude` | E2E 및 빌드 결과 등 제외 |
| `coverage.provider` | V8 커버리지 엔진 사용 |

> **주의:** `vitest.config.ts`는 Vitest 전용 설정입니다. Next.js의
> `next.config.ts`를 대체하거나 수정하는 파일이 아닙니다.

------------------------------------------------------------------------


### 4단계: Playwright 설정 파일 생성

프로젝트 루트에서 파일이 없을 때만 빈 파일을 생성합니다. 파일이 이미 있다면 기존 내용을 덮어쓰지 마세요.

```powershell
if (-not (Test-Path .\playwright.config.ts)) {
  New-Item -ItemType File -Path .\playwright.config.ts | Out-Null
}
```

VS Code에서 `playwright.config.ts`를 열고 아래 설정을 입력한 뒤 저장합니다.

``` typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',

  fullyParallel: true,

  forbidOnly: !!process.env.CI,

  retries: process.env.CI ? 2 : 0,

  workers: process.env.CI ? 1 : undefined,

  reporter: 'html',

  use: {
    baseURL: 'http://127.0.0.1:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
      },
    },
  ],

  webServer: {
    command: 'npm run dev -- --hostname 127.0.0.1',
    url: 'http://127.0.0.1:3000',
    reuseExistingServer: !process.env.CI,
    timeout: 120 * 1000,
  },
})
```

#### 4.1 주요 설정 설명

| 설정 | 설명 |
|---|---|
| `testDir` | E2E 테스트 파일 위치 |
| `fullyParallel` | 테스트를 병렬 실행할 수 있도록 설정 |
| `forbidOnly` | CI에서 `test.only` 사용 방지 |
| `retries` | CI 환경에서 실패한 테스트 재시도 |
| `reporter` | HTML 테스트 결과 리포트 생성 |
| `baseURL` | 테스트 대상 애플리케이션 주소 |
| `projects` | 테스트할 브라우저 프로젝트 |
| `webServer` | E2E 실행 전 개발 서버 자동 실행 |

Playwright의 `webServer` 설정을 사용하므로 E2E 테스트를 실행하기 위해
별도 터미널에서 개발 서버를 미리 실행할 필요는 없습니다.

> 이미 3000번 포트를 사용하는 개발 서버가 실행 중이면 해당 서버를
> 재사용할 수 있습니다. 기존 서버가 다른 프로젝트의 서버라면 테스트
> 결과가 달라질 수 있으므로 종료한 뒤 실행하는 것이 좋습니다.

------------------------------------------------------------------------


### 5단계: 테스트 폴더 구조 생성

프로젝트 루트에서 테스트 폴더와 `setup.ts`를 준비합니다. 기존 파일은 덮어쓰지 않습니다.

```powershell
New-Item -ItemType Directory -Force .\tests\unit, .\tests\e2e | Out-Null
if (-not (Test-Path .\tests\setup.ts)) {
@'
import '@testing-library/jest-dom/vitest'
import { cleanup } from '@testing-library/react'
import { afterEach } from 'vitest'

afterEach(() => {
  cleanup()
})
'@ | Set-Content -Path .\tests\setup.ts -Encoding utf8
}
```

각 테스트 코드는 VS Code에서 안내된 경로와 파일명으로 새 파일을 만들고 내용을 입력합니다. 준비되는 구조는 다음과 같습니다.

``` text
tests/
├── unit/
│   └── Counter.test.tsx
├── e2e/
│   └── home.spec.ts
└── setup.ts
```

#### 5.1 tests/setup.ts 생성

앞의 PowerShell 명령으로 생성한 `tests/setup.ts`를 엽니다. 이미 한 줄짜리 설정 파일을 만들었다면 기존 내용을 아래 코드로 교체하고 저장합니다.

``` typescript
import '@testing-library/jest-dom/vitest'
import { cleanup } from '@testing-library/react'
import { afterEach } from 'vitest'

afterEach(() => {
  cleanup()
})
```

이 설정은 Vitest에서 jest-dom의 DOM 매처를 등록하고, 각 테스트가 끝난 뒤 React Testing Library가 렌더링한 DOM을 정리합니다. Vitest 설정에서 `globals: false`를 사용하므로 `afterEach`를 `vitest`에서 명시적으로 import합니다.

예를 들어 다음과 같은 검증 코드를 사용할 수 있습니다.

``` typescript
expect(element).toBeInTheDocument()
expect(element).toBeVisible()
expect(element).toHaveTextContent('Hello')
```

------------------------------------------------------------------------


### 6단계: 예제 유닛 테스트 작성

기존 Next.js 홈페이지의 내용이나 템플릿에 의존하지 않고 독립적인
컴포넌트로 테스트 환경을 검증합니다.

프로젝트 루트에서 아래 명령으로 `components` 디렉터리와 빈 파일을 준비합니다. `src/` 구조라면 아래의 대체 명령을 사용합니다. 기존 파일은 덮어쓰지 않습니다.

```powershell
New-Item -ItemType Directory -Force .\components | Out-Null
if (-not (Test-Path .\components\Counter.tsx)) {
  New-Item -ItemType File -Path .\components\Counter.tsx | Out-Null
}
```

`src/app` 구조인 경우:

```powershell
New-Item -ItemType Directory -Force .\src\components | Out-Null
if (-not (Test-Path .\src\components\Counter.tsx)) {
  New-Item -ItemType File -Path .\src\components\Counter.tsx | Out-Null
}
```

VS Code에서 생성한 `components/Counter.tsx` 또는 `src/components/Counter.tsx`를 열고 아래 코드를 입력한 뒤 저장합니다.

> 프로젝트에서 `src` 디렉터리를 사용하는 경우
> `src/components/Counter.tsx`에 생성해도 됩니다. 이 경우 테스트 파일의
> import 경로가 tsconfig.json의 별칭과 일치하는지 확인합니다.

#### Counter 컴포넌트 작성

``` tsx
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)

  return (
    <section>
      <h2>Counter Test</h2>

      <p aria-live="polite">
        Count: {count}
      </p>

      <button
        type="button"
        onClick={() => setCount((prev) => prev + 1)}
      >
        Increment
      </button>
    </section>
  )
}
```

#### 컴포넌트 설명

-   `'use client'`: Next.js App Router에서 클라이언트 컴포넌트로 지정
-   `useState`: 현재 카운트 상태 관리
-   `setCount`: 버튼 클릭 시 카운트 증가
-   `aria-live`: 상태 변경을 보조기술에 전달
-   `Increment`: 테스트에서 사용자 동작을 식별할 버튼 이름

------------------------------------------------------------------------


#### 유닛 테스트 파일 작성

##### 작업 위치 확인

아래 PowerShell 명령과 파일 생성 명령은 **프로젝트 루트에서** 실행합니다. 프로젝트 루트란 `package.json`과 `vitest.config.ts`가 있는 폴더입니다. 새 프로젝트를 만들었다면 `C:\20261231-next-sdd`가 프로젝트 루트입니다.

현재 위치와 파일을 확인합니다.

```powershell
Get-Location
Test-Path .\package.json
Test-Path .\vitest.config.ts
```

두 `Test-Path` 결과가 모두 `True`여야 합니다. 아니라면 프로젝트 루트로 이동합니다. 새 프로젝트를 만들었다면:

```powershell
Set-Location C:\20261231-next-sdd
```

기존 프로젝트를 사용하는 경우에는 `C:\20261231-next-sdd` 대신 실제 프로젝트 경로를 입력합니다.

##### 테스트 파일 생성

생성할 빈 테스트 파일명은 **`Counter.test.tsx`**입니다. 프로젝트 루트에서 `tests/unit/Counter.test.tsx` 경로에 준비합니다. 앞서 7단계에서 폴더를 만들었지만, 없는 경우를 대비해 다시 생성 명령을 실행해도 됩니다. 기존 파일은 덮어쓰지 않습니다.

```powershell
New-Item -ItemType Directory -Force .\tests\unit | Out-Null
if (-not (Test-Path .\tests\unit\Counter.test.tsx)) {
  New-Item -ItemType File -Path .\tests\unit\Counter.test.tsx | Out-Null
}
```

VS Code에서 **현재 프로젝트 폴더**의 `tests/unit/Counter.test.tsx`를 열고 아래 코드를 입력한 뒤 저장합니다. 파일의 전체 경로는 `<프로젝트 루트>\tests\unit\Counter.test.tsx`입니다.

``` tsx
import { describe, it, expect } from 'vitest'
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import Counter from '@/components/Counter'

describe('Counter Component', () => {
  it('처음 렌더링할 때 카운트가 0이어야 한다', () => {
    render(<Counter />)

    expect(screen.getByText('Count: 0')).toBeInTheDocument()
  })

  it('버튼을 클릭하면 카운트가 1 증가해야 한다', async () => {
    const user = userEvent.setup()

    render(<Counter />)

    await user.click(
      screen.getByRole('button', { name: 'Increment' }),
    )

    expect(screen.getByText('Count: 1')).toBeInTheDocument()
  })

  it('버튼을 두 번 클릭하면 카운트가 2가 되어야 한다', async () => {
    const user = userEvent.setup()

    render(<Counter />)

    const button = screen.getByRole('button', {
      name: 'Increment',
    })

    await user.click(button)
    await user.click(button)

    expect(screen.getByText('Count: 2')).toBeInTheDocument()
  })
})
```

#### 테스트 항목

| 테스트 | 검증 내용 |
|---|---|
| 초기 상태 | 컴포넌트 렌더링 시 0 표시 |
| 단일 클릭 | 버튼 클릭 후 1 표시 |
| 연속 클릭 | 버튼 두 번 클릭 후 2 표시 |

#### 경로 별칭 확인

위 예제에서는 다음 경로를 사용합니다.

``` typescript
import Counter from '@/components/Counter'
```

##### `tsconfig.json` 파일 생성 스크립트 (PowerShell)

`tsconfig.json`은 **프로젝트 루트**, 즉 `package.json`이 있는 폴더에
둡니다. 예를 들어 새 프로젝트에서는
`C:\20261231-next-sdd\tsconfig.json`입니다. 명령은 프로젝트 루트에서
실행합니다.

Next.js 프로젝트를 생성할 때 `tsconfig.json`이 이미 만들어져 있다면
아래 생성 스크립트는 실행하지 마세요. 기존 파일을 보존하고, 기존
`compilerOptions` 안에 필요한 `paths` 설정만 추가하거나 병합합니다.
파일이 없는 경우에만 다음 스크립트로 기본 설정 파일을 생성합니다.

```powershell
if (Test-Path .\tsconfig.json) {
  Write-Output "tsconfig.json이 이미 있습니다. 기존 파일을 유지하고 필요한 설정만 병합하세요."
} else {
  $tsconfig = @'
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    ".next/dev/types/**/*.ts"
  ],
  "exclude": ["node_modules"]
}
'@
  Set-Content -Path .\tsconfig.json -Value $tsconfig -Encoding UTF8
  Write-Output "프로젝트 루트에 tsconfig.json을 생성했습니다."
}
```

`compilerOptions`에 다음과 같은 경로 별칭이 설정되어 있어야 합니다.

``` json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

기존 프로젝트가 `src` 디렉터리를 기준으로 별칭을 설정했다면 해당 설정을
유지하고 테스트 import 경로를 실제 위치에 맞게 조정합니다.

------------------------------------------------------------------------


### 7단계: 예제 E2E 테스트 작성

이 단계도 **프로젝트 루트**에서 진행합니다. 6단계와 같은 PowerShell 창을 사용 중이고 현재 위치를 바꾸지 않았다면 이미 올바른 위치입니다. 확실하지 않으면 먼저 `Get-Location`을 실행하고, 결과가 프로젝트 루트가 아니면 6단계의 작업 위치 확인 절차에 따라 루트로 이동합니다.

생성할 빈 테스트 파일명은 **`home.spec.ts`**입니다. 프로젝트 루트에서 `tests/e2e/home.spec.ts` 경로에 준비합니다. 기존 파일은 덮어쓰지 않습니다.

```powershell
New-Item -ItemType Directory -Force .\tests\e2e | Out-Null
if (-not (Test-Path .\tests\e2e\home.spec.ts)) {
  New-Item -ItemType File -Path .\tests\e2e\home.spec.ts | Out-Null
}
```

VS Code에서 **현재 프로젝트 폴더**의 `tests/e2e/home.spec.ts`를 엽니다. 파일의 전체 경로는 `<프로젝트 루트>\tests\e2e\home.spec.ts`입니다. 아래 코드 전체를 복사해 파일에 붙여넣고 저장합니다.

``` typescript
import { test, expect } from '@playwright/test'

test.describe('Next.js Application E2E', () => {
  test('홈페이지가 정상적으로 로드되어야 한다', async ({ page }) => {
    const response = await page.goto('/')

    expect(response).not.toBeNull()
    expect(response?.ok()).toBeTruthy()

    await expect(page).toHaveURL('/')
    await expect(page.locator('body')).toBeVisible()
  })
})
```

이번 테스트는 특정 Next.js 시작 템플릿의 제목, 로고, 외부 링크를
가정하지 않습니다. 대신 실제 애플리케이션이 정상적으로 열리고 HTTP
응답이 성공하는지 확인합니다.

#### 테스트 항목

-   홈페이지 접속 가능 여부
-   HTTP 응답 성공 여부
-   브라우저 URL 확인
-   페이지 본문 표시 여부

> 이 테스트는 애플리케이션의 HTTP 응답과 기본 페이지 로딩을 확인하는
> Smoke Test입니다. 실제 서비스 기능을 검증하는 E2E 시나리오는 후속 개발
> 과정에서 기능별로 추가합니다.

------------------------------------------------------------------------


### 8단계: package.json 스크립트 추가

기존 `package.json`의 `scripts` 항목에 다음 명령어를 추가합니다. 2단계에서 새 프로젝트를 생성했다면 기본 스크립트가 이미 있으므로, 아래 테스트 관련 항목만 기존 `scripts` 객체에 병합합니다.

**기존 scripts를 통째로 교체하지 말고 필요한 항목만 병합합니다.**

``` json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint",
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:report": "playwright show-report"
  }
}
```

> 위 JSON은 scripts 구성 예시입니다. 기존 프로젝트의 다른 명령어가
> 있다면 삭제하지 말고 함께 유지합니다. `lint` 명령은 기존 ESLint 설정과
> 프로젝트 버전에 맞춰 유지합니다.

#### 명령어 설명

| 명령어 | 기능 |
|---|---|
| `npm test` | Vitest Watch 모드 실행 |
| `npm run test:run` | 유닛 테스트 1회 실행 |
| `npm run test:coverage` | 테스트 커버리지 측정 |
| `npm run test:e2e` | Playwright E2E 테스트 |
| `npm run test:e2e:ui` | Playwright UI 모드 |
| `npm run test:e2e:report` | HTML 리포트 확인 |

------------------------------------------------------------------------


## 4. 테스트 실행하기

아래 테스트 명령은 모두 **프로젝트 루트에서 PowerShell 또는 VS Code 터미널에 입력**합니다. 프로젝트 루트는 `package.json`이 있는 폴더이며, 새 프로젝트를 생성했다면 `C:\20261231-next-sdd`입니다. 다른 폴더에서 터미널을 열었거나 현재 위치가 확실하지 않으면 다음과 같이 이동하고 확인합니다.

```powershell
Set-Location C:\20261231-next-sdd
Get-Location
Test-Path .\package.json
node -v
```

기존 프로젝트를 사용하는 경우 `Set-Location` 뒤에 실제 프로젝트 루트 경로를 입력합니다. `Test-Path` 결과가 `True`인지 확인하고, Node.js가 `v24.x.x`인지도 확인한 다음 테스트를 실행합니다. `v25.x.x`가 표시되면 2.1절의 안내에 따라 Node.js 24 LTS로 전환하세요. 버전을 전환한 뒤 프로젝트 루트에서 `npm install`을 실행하고 테스트를 진행합니다. Vitest 유닛 테스트를 실행할 때는 개발 서버를 별도로 켜둘 필요가 없습니다.

아래 순서대로 진행합니다.

### Vitest 실행

실행 전에 `tests/setup.ts`가 5.1절의 최신 내용인지 확인합니다. 특히 이전에 한 줄짜리 설정만 작성했다면 먼저 `cleanup()`을 실행하는 설정으로 교체해야 합니다. Vitest 설정에서 `globals: false`를 사용하는 경우 각 테스트 후 DOM 정리를 직접 등록해야 테스트 간 렌더링 결과가 남지 않습니다.

``` bash
npm run test:run
```

정상 실행 시 다음과 같이 3개의 테스트가 통과해야 합니다.

``` text
✓ tests/unit/Counter.test.tsx
  ✓ 처음 렌더링할 때 카운트가 0이어야 한다
  ✓ 버튼을 클릭하면 카운트가 1 증가해야 한다
  ✓ 버튼을 두 번 클릭하면 카운트가 2가 되어야 한다

Test Files  1 passed (1)
Tests       3 passed (3)
```

실제 출력 형식은 Vitest 버전에 따라 다를 수 있습니다.

### Watch 모드 실행

``` bash
npm test
```

Watch 모드에서는 테스트 파일이 변경되면 관련 테스트를 다시 실행합니다.

종료하려면 `Ctrl + C`를 누릅니다.

### 커버리지 실행

``` bash
npm run test:coverage
```

정상적으로 실행되면 터미널에 커버리지 결과가 표시되고 `coverage/`
디렉터리에 리포트가 생성됩니다.

HTML 리포트는 다음 파일을 브라우저에서 열어 확인할 수 있습니다.

``` text
coverage/index.html
```

### Playwright E2E 테스트 실행

``` bash
npm run test:e2e
```

Playwright가 설정에 따라 개발 서버를 실행하고 Chromium에서 테스트를
수행합니다.

정상 실행 시 홈페이지 로딩 테스트가 통과해야 합니다.

### Playwright UI 모드

``` bash
npm run test:e2e:ui
```

UI 모드에서 테스트를 선택하고 실행 결과를 확인할 수 있습니다.

### HTML 리포트 확인

``` bash
npm run test:e2e:report
```

실행 결과가 HTML 리포트로 표시됩니다.

------------------------------------------------------------------------

## 5. 전체 프로젝트 구조 확인

실습 완료 후 예상 구조는 다음과 같습니다.

``` text
프로젝트 루트/
├── app/ 또는 src/app/
├── components/
│   └── Counter.tsx
├── public/
├── tests/
│   ├── unit/
│   │   └── Counter.test.tsx
│   ├── e2e/
│   │   └── home.spec.ts
│   └── setup.ts
├── node_modules/
├── coverage/                  # 커버리지 실행 후 생성
├── playwright-report/         # Playwright 리포트 생성 후 확인
├── package.json
├── package-lock.json
├── tsconfig.json              # 기존 파일 유지
├── next.config.ts             # 기존 파일 유지
├── vitest.config.ts
└── playwright.config.ts
```

`src`를 사용하는 프로젝트라면 `components`의 위치와 import 경로를 해당
프로젝트 구조에 맞게 조정합니다.

------------------------------------------------------------------------

## 6. 자주 발생하는 오류 및 해결 방법

### 6.1 `Cannot find module '@/components/Counter'`

**원인**

-   `tsconfig.json`의 경로 별칭 설정 오류
-   `vite-tsconfig-paths` 플러그인 미설정
-   컴포넌트 실제 위치와 import 경로 불일치

**확인 사항**

1.  `components/Counter.tsx` 파일이 실제로 존재하는지 확인합니다.
2.  `tsconfig.json`의 `paths` 설정을 확인합니다.
3.  `vitest.config.ts`에 `tsconfigPaths()`가 적용되어 있는지 확인합니다.
4.  `src/components`에 파일을 만들었다면 import 경로를 조정합니다.

### 6.2 `Invalid Chai property: toBeInTheDocument`

**원인**

jest-dom 매처가 Vitest에 등록되지 않은 경우입니다.

**해결**

`tests/setup.ts`에 다음 코드가 있는지 확인합니다.

``` typescript
import '@testing-library/jest-dom/vitest'
```

그리고 `vitest.config.ts`에 다음 설정이 있는지 확인합니다.

``` typescript
setupFiles: ['./tests/setup.ts'],
```

#### `Found multiple elements` 또는 버튼 조회가 실패하는 경우

앞선 테스트에서 렌더링한 컴포넌트가 정리되지 않으면 다음 테스트에도 DOM이 남아 같은 이름의 버튼이 여러 개 발견될 수 있습니다. `vitest.config.ts`에서 `globals: false`를 사용한다면 `tests/setup.ts`에 `afterEach`와 `cleanup`을 import하고, 테스트 후 `cleanup()`을 실행하는지 확인합니다. 5.1절의 설정을 사용한 뒤 다시 실행합니다.

### 6.3 `Failed to resolve import`

**원인**

의존 패키지가 설치되지 않았거나 import 경로와 실제 파일 위치가 일치하지 않는 경우입니다.

**해결**

먼저 의존성이 `package.json`에 등록되어 있는지 확인합니다.

```powershell
npm ls vitest @vitejs/plugin-react vite-tsconfig-paths
```

패키지가 `package.json`에 이미 등록되어 있지만 `node_modules`에 설치되지 않은 경우:

```powershell
npm install
```

필요한 패키지가 `package.json`에도 없다면 실제 누락된 패키지를 지정해 설치합니다. 예를 들어 `vite-tsconfig-paths`가 누락된 경우:

```powershell
npm install -D vite-tsconfig-paths
```

패키지가 모두 설치되어 있다면 import 경로의 대소문자와 실제 파일 위치를 확인합니다. 예를 들어 `Counter.tsx`가 `src/components/`에 있다면 `tsconfig.json`의 alias와 테스트 import가 그 경로를 가리켜야 합니다.

### 6.4 `No test files found`

**원인**

테스트 파일 위치 또는 이름이 `include` 패턴과 일치하지 않는 경우입니다.

**확인**

``` text
tests/unit/Counter.test.tsx
```

`vitest.config.ts`의 `include` 패턴과 실제 파일 위치가 일치하는지
확인합니다.

### 6.5 Playwright 브라우저 실행 오류

**원인**

Chromium 바이너리가 설치되지 않았거나 설치가 불완전한 경우입니다.

**해결**

``` bash
npx playwright install chromium
```

### 6.6 Playwright에서 포트 사용 오류

**원인**

3000번 포트에서 다른 개발 서버가 실행 중이거나 서버 실행에 실패한
경우입니다.

**해결**

1.  기존 개발 서버가 실행 중인지 확인합니다.
2.  다른 프로젝트의 서버라면 종료합니다.
3.  `playwright.config.ts`의 `baseURL`과 `webServer.url`이 일치하는지
    확인합니다.
4.  다시 실행합니다.

``` bash
npm run test:e2e
```

### 6.7 Vitest 설치 중 `ERESOLVE` 및 `@types/node` 버전 충돌

**대표적인 오류**

```text
npm error code ERESOLVE
Could not resolve dependency
peerOptional @types/node@"^22.0.0 || >=24.0.0" from vitest@5.1.2
Found: @types/node@20.x
```

**원인**

Vitest 5.1.2가 요구하는 `@types/node` peer dependency 범위와 프로젝트에
설치된 `@types/node@20.x`가 일치하지 않는 경우입니다. Node.js 실행 버전과
`@types/node` 패키지 버전은 별개이므로 각각 확인해야 합니다.

**해결 순서**

1. Node.js 24 LTS를 사용하고 있는지 확인합니다.

```powershell
node -v
```

2. 프로젝트 루트에서 아래 명령어를 실행해 Node 타입과 Vitest 패키지 버전을
   함께 맞춥니다.

```powershell
npm install -D vitest@5.1.2 @vitest/coverage-v8@5.1.2 @types/node@^24 @vitejs/plugin-react vite-tsconfig-paths @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

3. 설치 결과를 확인합니다.

```powershell
npm ls vitest @vitest/coverage-v8 @types/node
```

4. 다음 버전 구성이 확인되면 설치 단계가 완료된 것입니다.

```text
vitest@5.1.2
@vitest/coverage-v8@5.1.2
@types/node@24.x.x
```

**주의**

- `--force`와 `--legacy-peer-deps`로 의존성 충돌을 강제로 무시하지 않습니다.
- 오류가 반복되면 `node -v`, `npm -v`, `npm ls next react @types/node`와
  전체 ERESOLVE 로그를 확인합니다.
- 오류가 발생했다는 이유만으로 `package-lock.json`이나 `node_modules`를
  먼저 삭제하지 않습니다. 먼저 실제 충돌 패키지와 버전을 확인합니다.

### 6.8 Next.js Server Component 테스트 오류

**원인**

Next.js App Router의 Server Component는 일반적인 Vitest + React Testing
Library 환경에서 그대로 렌더링하기 어려울 수 있습니다.

**해결**

-   이번 실습에서는 독립적인 Client Component인 `Counter.tsx`를
    테스트합니다.
-   Server Component의 데이터 처리 로직은 가능한 경우 별도 함수로 분리해
    유닛 테스트합니다.
-   서버 렌더링과 실제 브라우저 동작은 Playwright E2E 테스트로
    검증합니다.

> 모든 Next.js 기능이 Vitest의 일반적인 컴포넌트 렌더링만으로 검증되는
> 것은 아닙니다. 특히 Server Component, 서버 전용 API, Next.js 런타임
> 기능은 테스트 방법을 별도로 설계해야 합니다.

------------------------------------------------------------------------

## 7. 실습 완료 체크리스트

### 환경 구성

-   [ ] Node.js 24 LTS 및 npm 버전 확인
-   [ ] `@types/node` 24.x 설치 확인
-   [ ] 기존 Next.js 프로젝트 정상 실행 확인
-   [ ] Vitest 5.1.2 및 React Testing Library 설치
-   [ ] `@vitest/coverage-v8` 5.1.2 설치
-   [ ] Vitest와 coverage 패키지의 버전 일치 확인
-   [ ] Playwright 설치
-   [ ] Chromium 브라우저 설치

### 설정 파일

-   [ ] `vitest.config.ts` 생성
-   [ ] `playwright.config.ts` 생성
-   [ ] `tests/setup.ts` 생성
-   [ ] 기존 `tsconfig.json` 설정 유지 및 경로 별칭 확인
-   [ ] `package.json`에 테스트 스크립트 추가

### 테스트 코드

-   [ ] `components/Counter.tsx` 생성
-   [ ] `tests/unit/Counter.test.tsx` 생성
-   [ ] `tests/e2e/home.spec.ts` 생성
-   [ ] Vitest 테스트 3개 통과
-   [ ] Playwright E2E 테스트 통과
-   [ ] 커버리지 리포트 생성 확인

------------------------------------------------------------------------

## 8. Lab 01 완료 기준

다음 조건을 모두 만족해야 Lab 01을 완료한 것으로 판단합니다.

### 기준 개발 환경

| 항목 | 기준 버전 |
|---|---|
| Node.js | 24.x LTS |
| npm | 11.x 권장 |
| Next.js | 프로젝트 생성 시 설치된 버전 유지 |
| React | 프로젝트 생성 시 설치된 버전 유지 |
| Vitest | 5.1.2 |
| `@vitest/coverage-v8` | 5.1.2 |
| `@types/node` | 24.x |

| 평가 항목 | 완료 조건 |
|---|---|
| Vitest 환경 | Node.js 24 LTS 및 호환 타입 패키지 구성에서 설정 오류 없이 실행 |
| 컴포넌트 테스트 | Counter 테스트 3개 통과 |
| Playwright 환경 | Chromium 실행 성공 |
| E2E 테스트 | 홈페이지 Smoke Test 통과 |
| 커버리지 | 커버리지 리포트 생성 |
| 프로젝트 구조 | 테스트 파일과 설정 파일이 지정된 위치에 존재 |

단순히 패키지를 설치한 것만으로 완료 처리하지 않습니다. 실제 테스트 실행
결과를 확인해야 합니다.

------------------------------------------------------------------------

## 9. 다음 실습: 3-Files SDD

Lab 01이 완료되면 다음 단계에서 **3-Files SDD** 실습을 진행합니다.

이번 실습은 다음 실습을 위한 테스트 기반을 구축하는 단계입니다.

### 실습 간 연결

  단계          주요 내용
  ------------- ---------------------------------------------------
  Lab 01        Vitest 및 Playwright 테스트 환경 구축
  Lab 01 검증   유닛 테스트와 E2E 테스트 정상 실행 확인
  다음 실습     3-Files SDD 방식으로 요구사항과 구현 및 검증 진행

### 다음 실습으로 넘어가기 전 확인 사항

1.  `npm run test:run`이 정상적으로 통과해야 합니다.
2.  `npm run test:e2e`가 정상적으로 통과해야 합니다.
3.  `vitest.config.ts`와 `playwright.config.ts`가 프로젝트 루트에
    존재해야 합니다.
4.  테스트 명령어를 실행하는 방법을 이해해야 합니다.
5.  기존 프로젝트의 설정 파일과 디렉터리 구조를 임의로 변경하지 않아야
    합니다.

> **중요:** Lab 01은 테스트 환경을 구축하는 실습입니다. 3-Files SDD의
> 구체적인 파일 구성, 역할 분담, 개발 절차 및 산출물은 다음 실습
> 문서에서 별도로 정의합니다.

------------------------------------------------------------------------

## 10. 설치 명령어 모음

실습 중 설치 단계에서 다시 확인할 수 있도록 핵심 명령어를 정리합니다.

### Node.js 및 npm 버전 확인

```powershell
node -v
npm -v
```

### Next.js 프로젝트 의존성 설치

```powershell
npm install
```

### Vitest 및 React Testing Library 설치

```powershell
npm install -D vitest@5.1.2 @vitest/coverage-v8@5.1.2 @types/node@^24 @vitejs/plugin-react vite-tsconfig-paths @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

### 설치 버전 확인

```powershell
npm ls vitest @vitest/coverage-v8 @types/node
```

### Playwright 설치

```powershell
npm install -D @playwright/test
npx playwright install chromium
```

------------------------------------------------------------------------

## 11. 참고 자료

-   [Vitest 공식 문서](https://vitest.dev/)
-   [Vitest Coverage 공식 문서](https://vitest.dev/guide/coverage.html)
-   [Playwright 공식 문서](https://playwright.dev/docs/intro)
-   [React Testing Library 공식
    문서](https://testing-library.com/docs/react-testing-library/intro/)
-   [Testing Library User
    Event](https://testing-library.com/docs/user-event/intro/)
-   [Next.js 공식 문서](https://nextjs.org/docs)
-   [Next.js Testing 가이드](https://nextjs.org/docs/app/guides/testing)

------------------------------------------------------------------------

## 실습 마무리

이번 실습의 핵심은 테스트 도구를 설치하는 것이 아니라, **다음 개발
실습에서 작성한 코드를 반복적으로 검증할 수 있는 실행 환경을 확보하는
것**입니다.

Vitest로 컴포넌트와 함수의 동작을 검증하고, Playwright로 브라우저에서
애플리케이션이 정상적으로 동작하는지 확인합니다.

이 환경이 정상적으로 구축되었다면 다음 단계인 3-Files SDD 실습을 진행할
준비가 된 것입니다.
