# Lab 03. GitHub Spec Kit으로 Todo List 웹 애플리케이션 만들기

> **실습 목표:** Spec-Driven Development(SDD) 방식으로 요구사항을 명세하고, 계획·작업 분해·구현·검증까지 진행한다.  
> **환경:** Windows PowerShell, VS Code, Next.js, TypeScript, Tailwind CSS, GitHub Spec Kit  
> **AI Assistant:** GitHub Copilot Chat (Agent 모드)

---

## 1. 실습 개요

### 1.1 학습 목표

이번 실습에서는 GitHub Spec Kit을 사용해 Todo List 웹 애플리케이션을 개발한다. 코드를 먼저 작성하는 대신, 요구사항을 명세하고 구현 계획과 작업 목록을 만든 다음 단계적으로 구현한다.

실습을 통해 다음을 익힌다.

- Constitution으로 프로젝트 공통 개발 원칙 수립
- Specify로 기능 요구사항과 수용 기준 작성
- Clarify로 모호한 요구사항 구체화
- Plan으로 기술 설계 및 구현 전략 수립
- Tasks로 구현 작업 분해
- Analyze로 명세·계획·작업 간 일관성 검토
- Implement로 코드 구현
- Vitest와 Playwright를 활용한 테스트 및 품질 검증
- TDD의 Red → Green 흐름으로 버그 수정

### 1.2 실습 시나리오

개인 일정과 해야 할 일을 관리하는 Todo List 앱을 만든다. 사용자는 할 일을 등록하고, 완료 여부를 변경하고, 삭제하거나 편집할 수 있어야 한다. 새로고침 후에도 데이터가 유지되어야 한다.

| 기능 | 설명 | 우선순위 |
|---|---|---|
| 할 일 추가 | 제목(필수), 설명(선택) 입력 | P1 |
| 완료 상태 변경 | 완료/미완료 전환 | P1 |
| 할 일 삭제 | 목록에서 항목 제거 | P1 |
| 필터링 | 전체/진행 중/완료 | P1 |
| 데이터 유지 | 새로고침 후에도 목록 유지 | P1 |
| 할 일 편집 | 제목과 설명 수정 | P1 |
| 입력값 검증 | 제목·설명 길이 및 필수값 검증 | P2 |
| 동시 편집 방지 | 한 번에 하나의 항목만 편집 | P2 |
| 다크모드 | 라이트/다크 테마 전환 | P2 |
| 반응형 UI | 모바일과 데스크톱 지원 | P2 |

P1은 핵심 기능, P2는 사용성과 품질을 높이는 기능을 의미한다. 우선순위는 실습 예시이며 명세 검토 과정에서 조정할 수 있다.

### 1.3 전체 진행 흐름

```text
프로젝트 및 환경 확인
        ↓
Constitution — 개발 원칙 수립
        ↓
Specify — 요구사항 명세
        ↓
Clarify — 모호한 요구사항 구체화
        ↓
Plan — 기술 설계 및 구현 계획
        ↓
Tasks — 작업 단위 분해
        ↓
Analyze — 일관성 및 누락 검토
        ↓
Implement — 코드 구현
        ↓
테스트 및 품질 검증
        ↓
최종 결과 확인
```

| 단계 | 핵심 질문 | 주요 산출물 |
|---|---|---|
| Constitution | 어떤 원칙을 지킬 것인가? | `constitution.md` |
| Specify | 무엇을 만들 것인가? | `spec.md` |
| Clarify | 모호한 부분은 없는가? | 명세의 결정사항 |
| Plan | 어떤 기술과 구조로 만들 것인가? | `plan.md` 및 설계 문서 |
| Tasks | 어떤 순서로 작업할 것인가? | `tasks.md` |
| Analyze | 문서 간 모순이나 누락은 없는가? | 분석 결과 |
| Implement | 실제 코드를 어떻게 구현할 것인가? | 애플리케이션 코드와 테스트 |

---

## 2. 사전 준비 및 프로젝트 확인

### 2.1 준비 사항

다음 도구가 설치되어 있어야 한다.

- Visual Studio Code
- Node.js 24 LTS 및 npm
- Git
- uv
- GitHub Spec Kit CLI (`specify`)
- GitHub Copilot 확장 및 Copilot Chat 사용 권한
- Lab 01에서 구성한 Vitest 및 Playwright 테스트 환경

설치 상태를 확인한다.

```powershell
node --version
npm --version
git --version
uv --version
specify --help
```

### 2.2 Next.js 프로젝트 생성

앞선 실습에서 프로젝트를 생성하지 않았다면 실행한다.
C:\SDD\speckit 폴더를 생성하고 이동한다.

```powershell
npx create-next-app@latest todolist-app --typescript --eslint --tailwind --app --disable-git
```

프로젝트 생성 질문에는 강의 기준으로 다음과 같이 선택한다.

| 질문 | 선택 |
|---|---|
| React Compiler 사용 여부 | Yes |
| `src/` 디렉터리 사용 여부 | No |
| Import alias 사용자 정의 여부 | No |

이미 프로젝트가 있다면 중복 생성하지 않는다.

### 2.3 프로젝트 열기

```powershell
cd C:\SDD\speckit\todolist-app
code .
Get-Location
```

위 경로는 예시다. 실제 프로젝트를 생성한 위치에 맞게 이동한다. 현재 위치가 `todolist-app` 프로젝트 폴더인지 확인한다.

**실습 원칙**

- 새 Next.js 프로젝트라면 Todo List 기능은 아직 없는 상태입니다.
- 기존 Todo 프로젝트라면 현재 기능과 테스트를 먼저 확인합니다.
- 이번 실습에서는 Todo List의 전체 기능을 명세하고 구현합니다.
- 기존 코드가 있다면 AI에게 먼저 분석시키고 재사용합니다. 확인하지 않은 코드를 임의로 새로 작성하지 않습니다.

---

### 2.4 기존 애플리케이션 상태 확인

새로 생성한 Next.js 프로젝트에는 기본 시작 화면만 존재한다. 따라서 할 일 추가, 완료 처리, 삭제 기능이 이미 구현되어 있다고 가정하면 안 된다.

```powershell
npm run dev
```

브라우저에서 `http://localhost:3000`을 열어 현재 화면을 확인한 뒤 서버를 종료한다.

```text
Ctrl + C
```

**실습 원칙**

- 새 Next.js 프로젝트라면 Todo List 기능은 아직 없는 상태다.
- 기존 Todo 프로젝트라면 현재 기능과 테스트를 먼저 확인한다.
- 이번 실습에서는 Todo List의 전체 기능을 명세하고 구현한다.
- 기존 코드가 있다면 AI에게 먼저 분석시키고 재사용한다. 확인하지 않은 코드를 임의로 새로 작성하지 않는다.

### 2.5 Spec Kit 초기화 확인

사전 준비 Lab에서 이미 초기화했다면 다시 실행하지 않습니다.

```powershell
Get-ChildItem .github\prompts
```

초기화되지 않은 경우 프로젝트 루트에서 실행합니다.

```powershell
specify init .
```

**specify-cli가 미설치된 경우**

```powershell
uv tool install specify-cli
```

안내에 따라 AI Assistant는 `copilot`, Script Type은 `ps`를 선택합니다. 초기화 화면과 선택지는 Spec Kit 버전에 따라 달라질 수 있으므로 실제 화면의 안내를 따릅니다.

#### GitHub Copilot과 OpenAI Codex 함께 설치하기

GitHub Spec Kit의 `specify init`을 사용할 때 하나의 프로젝트 폴더에 GitHub Copilot과 OpenAI Codex를 함께 설치할 수 있습니다.

**① Copilot 초기 설치**

```powershell
specify init . --integration copilot
```

**② Codex 추가 설치**

```powershell
specify integration install codex --force
```

#### 설치 후 폴더 구조

```text
my-project/
│
├── .specify/
│   ├── memory/
│   │   └── constitution.md
│   ├── templates/
│   └── integration.json
│
├── .github/
│   └── skills/
│       └── speckit-*/
│
├── .agents/
│   └── skills/
│       └── speckit-*/
│
├── src/
├── index.html
└── README.md
```

- `.github/skills/`: Copilot용
- `.agents/skills/`: Codex용
- `.specify/`: 공통 SDD 명세 및 템플릿

#### 두 AI 에이전트의 SDD 명령어 비교

두 에이전트는 동일한 SDD 작업 절차를 수행하지만 명령어 호출 방식이 다릅니다.

| SDD 작업 단계 | GitHub Copilot | OpenAI Codex |
|---|---|---|
| 요구사항 명세 | `/speckit-specify` | `$speckit-specify` |
| 기술 설계 | `/speckit-plan` | `$speckit-plan` |
| 작업 분해 | `/speckit-tasks` | `$speckit-tasks` |
| 구현 | `/speckit-implement` | `$speckit-implement` |

실제 호출 형식은 각 에이전트에 설치된 스킬과 버전에 따라 확인합니다.

예를 들어 다음과 같은 방식으로 활용할 수 있습니다.

1. GitHub Copilot으로 프로젝트 요구사항을 작성합니다.
2. Codex로 기술 설계 및 구현 계획을 검토합니다.
3. GitHub Copilot 또는 Codex로 작업을 구현합니다.
4. 다른 에이전트를 활용하여 코드와 구현 결과를 검토합니다.

#### 2.5.1 다중 에이전트 사용 시 주의사항

두 에이전트가 같은 프로젝트를 공유할 수 있지만 몇 가지 주의사항이 있습니다.

- **기본 활성화 에이전트:** Codex를 추가 설치해도 기존 Copilot이 자동으로 기본 에이전트에서 교체되지는 않습니다.
- **공통 명세 공유:** 두 에이전트가 동일한 `specs/` 폴더와 프로젝트 소스코드를 활용할 수 있습니다.
- **확장 기능 관리:** Spec Kit의 Extension과 Preset은 기본 활성화된 에이전트에 맞춰 등록됩니다. 다른 에이전트에서도 사용하려면 해당 에이전트를 활성화하고 관련 항목을 등록해야 합니다.
- **동시 수정 주의:** 두 에이전트가 동일한 파일을 동시에 수정하면 코드 충돌이나 명세 불일치가 발생할 수 있으므로 작업 단위를 구분하는 것이 좋습니다.
- **변경 사항 확인:** 에이전트를 전환하거나 작업을 마친 후 Git diff를 통해 변경 사항을 확인하는 것이 좋습니다.

필요한 경우 다음 명령어로 기본 에이전트를 전환할 수 있습니다.

```powershell
# GitHub Copilot 활성화
specify integration use copilot

# OpenAI Codex 활성화
specify integration use codex
```

#### 핵심 정리

Spec Kit은 하나의 프로젝트에서 여러 AI 코딩 에이전트를 활용할 수 있도록 지원합니다.

GitHub Copilot과 OpenAI Codex를 함께 설치하면 다음과 같은 개발 환경을 구성할 수 있습니다.

- 하나의 프로젝트 폴더에서 두 AI 에이전트 사용
- 동일한 SDD 명세와 프로젝트 소스코드 공유
- Copilot과 Codex를 번갈아 활용한 개발 및 코드 검토
- AI 에이전트 간 역할 분담을 통한 개발 생산성 향상




### 2.5 Spec Kit 초기화 확인

사전 준비 Lab에서 이미 초기화했다면 다시 실행하지 않는다.

```powershell
Get-ChildItem .github\prompts
```

초기화되지 않은 경우 프로젝트 루트에서 실행한다.

```powershell
specify init .
```

specify-cli 가 미설치 시 :
```
uv tool install specify-cli
```

안내에 따라 AI Assistant는 `copilot`, Script Type은 `ps`를 선택한다. 초기화 화면과 선택지는 Spec Kit 버전에 따라 달라질 수 있으므로 실제 화면의 안내를 따른다.

GitHub Spec Kit의 specify init을 사용할 때 하나의 프로젝트 폴더에 GitHub Copilot과 OpenAI Codex를 함께 설치할 수 있습니다.
① Copilot 초기 설치
```
specify init . --integration copilot
```
② Codex 추가 설치
```
specify integration install codex --force
```
설치 후 폴더 구조
my-project/
│
├── .specify/
│   ├── memory/
│   │   └── constitution.md
│   ├── templates/
│   └── integration.json
│
├── .github/
│   └── skills/
│       └── speckit-*/
│
├── .agents/
│   └── skills/
│       └── speckit-*/
│
├── src/
├── index.html
└── README.md

- .github/skills/: Copilot용
- .agents/skills/: Codex용
- .specify/: 공통 SDD 명세 및 템플릿

두 에이전트는 동일한 SDD 작업 절차를 수행하지만 명령어 호출 방식이 다릅니다.

SDD 작업 단계

GitHub Copilot

OpenAI Codex

요구사항 명세

/speckit-specify

$speckit-specify

기술 설계

/speckit-plan

$speckit-plan

작업 분해

/speckit-tasks

$speckit-tasks

구현

/speckit-implement

$speckit-implement

실제 호출 형식은 각 에이전트에 설치된 스킬과 버전에 따라 확인합니다.

예를 들어 다음과 같은 방식으로 활용할 수 있습니다.

GitHub Copilot으로 프로젝트 요구사항을 작성합니다.

Codex로 기술 설계 및 구현 계획을 검토합니다.

GitHub Copilot 또는 Codex로 작업을 구현합니다.

다른 에이전트를 활용하여 코드와 구현 결과를 검토합니다.

2.5.8 다중 에이전트 사용 시 주의사항

두 에이전트가 같은 프로젝트를 공유할 수 있지만 몇 가지 주의사항이 있습니다.

기본 활성화 에이전트: Codex를 추가 설치해도 기존 Copilot이 자동으로 기본 에이전트에서 교체되지는 않습니다.

공통 명세 공유: 두 에이전트가 동일한 specs/ 폴더와 프로젝트 소스코드를 활용할 수 있습니다.

확장 기능 관리: Spec Kit의 Extension과 Preset은 기본 활성화된 에이전트에 맞춰 등록됩니다. 다른 에이전트에서도 사용하려면 해당 에이전트를 활성화하고 관련 항목을 등록해야 합니다.

동시 수정 주의: 두 에이전트가 동일한 파일을 동시에 수정하면 코드 충돌이나 명세 불일치가 발생할 수 있으므로 작업 단위를 구분하는 것이 좋습니다.

변경 사항 확인: 에이전트를 전환하거나 작업을 마친 후 Git diff를 통해 변경 사항을 확인하는 것이 좋습니다.

필요한 경우 다음 명령어로 기본 에이전트를 전환할 수 있습니다.

# GitHub Copilot 활성화
specify integration use copilot

# OpenAI Codex 활성화
specify integration use codex

핵심 정리

Spec Kit은 하나의 프로젝트에서 여러 AI 코딩 에이전트를 활용할 수 있도록 지원합니다.

GitHub Copilot과 OpenAI Codex를 함께 설치하면 다음과 같은 개발 환경을 구성할 수 있습니다.

하나의 프로젝트 폴더에서 두 AI 에이전트 사용

동일한 SDD 명세와 프로젝트 소스코드 공유

Copilot과 Codex를 번갈아 활용한 개발 및 코드 검토

AI 에이전트 간 역할 분담을 통한 개발 생산성 향상


### 2.6 Git 기준선 확인

Git 저장소가 아직 없다면 초기화한다.

```powershell
git init
git branch -M main
git status
```

사용자 정보가 등록되어 있지 않다면 본인 정보로 설정한다.

```powershell
git config --global user.name "본인 이름"
git config --global user.email "본인 이메일"
```

기준선 커밋을 만든다.

```powershell
git add .
git commit -m "chore: initialize Next.js project and Spec Kit"
```

이미 Git 저장소가 있다면 `git init`이나 기준선 커밋을 중복 실행하지 말고 현재 상태를 먼저 확인한다.

---

## 3. Copilot Chat 사용 방법

1. VS Code에서 Copilot Chat을 연다. 단축키는 환경에 따라 다를 수 있으므로 Chat 아이콘을 사용해도 된다.
2. 가능한 경우 **Agent 모드**를 선택한다.
3. 프로젝트 루트 폴더를 열었는지 확인한다.
4. AI가 제안하는 파일 변경과 명령 실행을 검토한 뒤 승인한다.

**실습 중 지켜야 할 원칙**

- AI가 현재 프로젝트 파일을 확인했는가?
- 기존 코드와 설정을 재사용했는가?
- 명세에 없는 기능을 임의로 추가하지 않았는가?
- 기존 기능을 삭제하거나 변경하지 않았는가?
- 테스트를 실제로 실행했는가?

AI가 생성한 문서와 코드는 자동으로 정답이 되는 것이 아니다. 개발자는 요구사항과 결과물을 비교하고 검증해야 한다.

---

## 4. Step 1 — Constitution: 프로젝트 개발 원칙 수립

### 4.1 Constitution이란?

Constitution은 프로젝트 전반에서 지켜야 할 개발 원칙과 품질 기준을 정의하는 문서다.

예를 들어 사용할 기술, 코드 구조, 테스트 방식, 접근성, 사용자 경험의 기준을 정한다. 특정 기능 하나가 아니라 프로젝트 전체에 적용되는 공통 기준이다.

### 4.2 명령 실행

Copilot Chat에서 실행한다.

```text
/speckit.constitution
```

다음 내용을 입력한다.

```text
이 프로젝트는 개인의 할 일을 관리하는 Todo List 웹 애플리케이션이다.

다음 원칙을 프로젝트의 개발 헌법으로 작성해줘.

[기술 및 구조 원칙]
1. Next.js App Router, React, TypeScript를 사용한다.
2. 스타일링은 Tailwind CSS를 기본으로 사용한다.
3. 컴포넌트는 역할과 책임에 따라 분리한다.
4. React Hooks를 기본 상태 관리 수단으로 사용하고 불필요한 외부 상태 관리 라이브러리는 추가하지 않는다.
5. 기존 프로젝트 구조와 코드를 먼저 분석하고 가능한 한 재사용한다.
6. 함수와 컴포넌트는 단일 책임을 갖도록 구성한다.
7. 모바일과 데스크톱에서 모두 사용할 수 있는 반응형 UI를 제공한다.
8. 핵심 로직에는 초심자가 이해할 수 있는 적절한 설명을 제공한다.
9. 사용자에게 표시되는 문구는 한국어로 작성한다.

[테스트 및 품질 원칙]
1. 단위 및 컴포넌트 테스트는 Vitest와 React Testing Library를 사용한다.
2. E2E 테스트는 Playwright를 사용한다.
3. 수용 기준은 검증 가능한 테스트 시나리오와 연결한다.
4. 버그 수정은 가능한 경우 실패하는 테스트를 먼저 작성하고 수정 후 통과 여부를 확인한다.
5. 정상 흐름과 예외 상황을 함께 검증한다.
6. ESLint와 TypeScript 검사를 통과해야 한다.
7. 키보드 조작과 접근성을 고려한다.
8. 375px 모바일 화면에서도 주요 기능이 정상 동작해야 한다.

각 원칙이 기술적 결정과 구현에 어떤 영향을 주는지도 설명해줘.
```

### 4.3 생성 결과 확인

일반적인 파일 위치는 다음과 같다.

```text
.specify/
└── memory/
    └── constitution.md
```

```powershell
code .specify\memory\constitution.md
```

**확인 사항**

- [ ] 기술 스택과 개발 원칙이 명확한가?
- [ ] 기존 코드 재사용 원칙이 포함되었는가?
- [ ] 테스트 원칙이 구체적인가?
- [ ] 접근성과 반응형 기준이 포함되었는가?
- [ ] 서로 충돌하는 원칙은 없는가?

Constitution은 프로젝트 원칙이 변경되면 갱신할 수 있는 문서다.

---

## 5. Step 2 — Specify: 요구사항 명세 작성

### 5.1 Specify란?

Specify는 사용자가 원하는 기능과 기대 결과를 명확하게 정의하는 단계다. 이 단계에서는 **무엇을 만들 것인가(What)**에 집중한다.

예를 들어 “사용자는 할 일을 등록할 수 있어야 한다”는 요구사항이다. 반면 “useState로 상태를 관리한다”는 구현 방법이므로 Plan 단계에서 결정하는 것이 적절하다.

### 5.2 명령 실행

```text
/speckit.specify
```

다음 요구사항을 입력한다.

```text
개인용 Todo List 웹 애플리케이션을 개발한다.

사용자가 해야 할 일을 등록하고 관리할 수 있는 직관적인 웹 애플리케이션을 만든다.

[기능 요구사항]

1. 할 일 추가
- 제목은 필수이며 설명은 선택 사항이다.
- 제목이 비어 있으면 등록할 수 없다.
- 등록한 항목은 목록에 표시되어야 한다.

2. 완료 상태 변경
- 체크박스로 완료/미완료 상태를 변경할 수 있다.
- 완료된 항목은 시각적으로 구분한다.

3. 할 일 삭제
- 삭제 버튼으로 항목을 삭제할 수 있다.
- 삭제한 항목은 목록에서 사라져야 한다.

4. 목록 필터링
- 전체, 진행 중, 완료 탭을 제공한다.
- 선택한 필터에 해당하는 항목만 표시한다.

5. 데이터 유지
- 새로고침 후에도 목록이 유지되어야 한다.
- 브라우저 로컬 저장소를 사용한다.

6. 할 일 편집
- 기존 항목의 제목과 설명을 수정할 수 있다.
- 편집 모드에서 저장과 취소를 선택할 수 있다.
- 취소하면 수정 전 내용이 유지되어야 한다.

7. 입력값 검증
- 제목은 필수이며 1~100자까지 허용한다.
- 설명은 500자까지 허용한다.
- 유효하지 않은 값은 저장하지 않고 안내한다.

8. 동시 편집 방지
- 한 번에 하나의 항목만 편집할 수 있다.
- 한 항목을 편집하는 동안 다른 항목의 편집과 삭제 동작은 제한한다.

9. 다크모드
- 라이트 모드와 다크 모드를 전환할 수 있다.
- 배경과 주요 UI 요소도 테마에 맞게 변경한다.

10. 반응형 UI
- 모바일 375px과 데스크톱 1280px에서 정상적으로 사용할 수 있어야 한다.

[사용자 경험]
- 안내 문구는 한국어로 표시한다.
- 할 일이 없을 때 빈 목록 안내 문구를 표시한다.
- 완료된 항목은 제목에 취소선을 표시한다.
- 입력 오류의 원인을 이해할 수 있는 메시지를 표시한다.

[수용 기준]
각 기능에 대해 Given-When-Then 방식으로 검증 가능한 수용 기준을 작성한다.
사용자 스토리를 P1, P2 우선순위로 구분한다.
구현 기술이나 파일 경로를 요구사항에 불필요하게 포함하지 않는다.
```

### 5.3 생성된 명세 확인

일반적인 구조 예시:

```text
specs/
└── 001-todo-list/
    ├── spec.md
    └── checklists/
        └── requirements.md
```

실제 번호와 경로는 Spec Kit 버전 및 기존 명세에 따라 달라질 수 있다.

```powershell
Get-ChildItem specs -Recurse
```

확인한 실제 경로의 파일을 연다.

```powershell
code specs\001-todo-list\spec.md
```

### 5.4 명세 검토

**사용자 스토리 예시**

```text
US1: 사용자는 새로운 할 일을 등록할 수 있다.
US2: 사용자는 할 일의 완료 상태를 변경할 수 있다.
US3: 사용자는 할 일을 삭제할 수 있다.
US4: 사용자는 기존 할 일을 편집할 수 있다.
```

**기능 요구사항 예시**

모호한 문장:

```text
할 일 편집 기능을 편리하게 제공한다.
```

검증 가능한 문장:

```text
사용자는 편집 버튼을 클릭하여 해당 할 일의
제목과 설명을 수정할 수 있어야 한다.
```

**수용 기준 예시**

```text
Given 사용자가 할 일 목록을 보고 있고
When 제목을 입력한 후 추가 버튼을 클릭하면
Then 새로운 할 일이 목록에 표시되어야 한다.
```

**Edge Case 확인**

- 제목 없이 등록을 시도하는 경우
- 제목이 100자를 초과하는 경우
- 설명이 500자를 초과하는 경우
- 편집 중 취소하는 경우
- 완료된 항목을 편집하는 경우
- 필터가 적용된 상태에서 항목을 수정하는 경우
- 저장 데이터가 없거나 손상된 경우

**검토 체크리스트**

- [ ] 사용자 스토리가 우선순위별로 정리되었는가?
- [ ] 기능 요구사항이 명확하고 검증 가능한가?
- [ ] 수용 기준이 Given-When-Then으로 작성되었는가?
- [ ] 정상 상황과 예외 상황이 모두 포함되었는가?
- [ ] 특정 구현 기술에 지나치게 종속되지 않았는가?

---

## 6. Step 3 — Clarify: 요구사항 명확화

### 6.1 Clarify란?

처음 작성한 요구사항에는 모호한 부분이 있을 수 있다.

예를 들어 “할 일을 편집할 수 있어야 한다”만으로는 편집 방식, 저장과 취소, 키보드 동작, 다중 편집 허용 여부를 알 수 없다.

Clarify는 질문과 답변을 통해 이러한 모호함을 줄이는 단계다.

### 6.2 명령 실행

```text
/speckit.clarify
```

AI가 질문하면 맥락을 확인하고 답변한다.

### 6.3 실습에서 사용할 결정사항 예시

| 질문 | 결정사항 |
|---|---|
| 편집 모드 진입 방법 | 각 항목에 별도 편집 버튼 제공 |
| 편집 UI | 목록 안에서 인라인 편집 |
| 설명 입력 중 Enter | 줄바꿈 |
| 제목 입력 중 Enter | 저장 |
| ESC 키 | 변경사항 취소 |
| 저장 버튼 | 유효성 검증 후 저장 |
| 편집 중 다른 항목 편집 | 다른 항목의 편집 버튼 비활성화 |
| 완료된 항목 편집 | 가능 |
| 취소 시 데이터 | 편집 시작 전 내용 유지 |

실제 질문이 위 표와 다르면 질문의 의도에 맞게 결정한다.

### 6.4 결정사항 반영 확인

`spec.md`의 Clarifications 섹션을 확인한다.

- [ ] 결정사항이 기록되었는가?
- [ ] `[NEEDS CLARIFICATION]` 표시가 남아 있지 않은가?
- [ ] 결정사항이 사용자 스토리와 요구사항에 반영되었는가?
- [ ] 서로 충돌하는 요구사항이 없는가?

Clarify는 단순히 질문에 답하는 단계가 아니라 개발자와 사용자가 같은 요구사항을 이해하도록 만드는 과정이다.

---

## 7. Step 4 — Plan: 기술 설계 및 구현 계획

### 7.1 Plan이란?

Specify가 무엇을 만들 것인지 정의한다면 Plan은 어떤 기술과 구조로 구현할 것인지 결정한다.

이 단계에서 기술 스택, 컴포넌트 구성, 상태 관리, 데이터 저장, 테스트 전략 등을 정한다.

### 7.2 명령 실행

```text
/speckit.plan
```

다음 내용을 입력한다.

```text
현재 프로젝트 구조와 constitution.md, spec.md를 먼저 분석해줘.

다음 기준에 따라 구현 계획을 작성해줘.

[기술 스택]
- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- React Hooks 기반 상태 관리
- Browser Local Storage
- Vitest + React Testing Library
- Playwright
- ESLint 및 TypeScript

[설계 원칙]
1. 기존 프로젝트 구조와 설정을 우선 재사용한다.
2. Todo 입력, 목록, 항목, 필터, 테마 기능을 역할별로 분리한다.
3. 데이터 처리와 UI 로직의 책임을 적절히 분리한다.
4. 한 번에 하나의 항목만 편집하도록 상태를 관리한다.
5. Local Storage 초기 로딩과 저장 과정에서 데이터 유실 및 hydration 문제를 고려한다.
6. 테스트 가능한 구조로 설계한다.
7. 불필요한 라이브러리나 복잡한 아키텍처를 추가하지 않는다.

[테스트 전략]
- 유효성 검증 단위 테스트
- Todo 상태 변경 테스트
- 컴포넌트 렌더링 및 사용자 이벤트 테스트
- Local Storage 데이터 유지 테스트
- Playwright 기반 주요 사용자 흐름 테스트
- 모바일 화면 확인

[UI/UX]
- 카드 형태의 Todo 항목
- 명확한 버튼과 입력 안내
- 반응형 레이아웃
- 라이트/다크 테마
- 키보드 조작 및 접근성 고려

spec.md와 constitution.md를 준수하는 구현 계획을 작성해줘.
기존 프로젝트와 충돌하거나 추가 확인이 필요한 부분도 표시해줘.
```

### 7.3 생성 산출물 확인

일반적인 예시:

```text
specs/
└── 001-todo-list/
    ├── spec.md
    ├── plan.md
    ├── research.md
    ├── data-model.md
    ├── quickstart.md
    └── contracts/
```

파일 구성은 Spec Kit 버전에 따라 달라질 수 있다.

### 7.4 Plan 검토

**plan.md**

- [ ] 기존 프로젝트 기술 스택과 일치하는가?
- [ ] 컴포넌트와 폴더 구조가 설명되어 있는가?
- [ ] 데이터 저장 및 상태 관리 방식이 명확한가?
- [ ] 테스트 전략이 정의되어 있는가?
- [ ] 불필요한 라이브러리가 추가되지 않았는가?

**data-model.md**

- [ ] Todo 데이터의 필드가 명확한가?
- [ ] ID, 제목, 설명, 완료 상태, 생성일 등이 정의되어 있는가?
- [ ] 편집 후 수정일 관리가 필요한가?

**contracts 문서**

- [ ] 추가, 수정, 삭제, 완료 상태 변경 동작이 정의되어 있는가?
- [ ] 입력값과 결과가 명확한가?
- [ ] 유효성 검증 규칙이 일치하는가?

**quickstart.md**

- [ ] 개발 환경 설정 및 실행 방법이 있는가?
- [ ] 테스트 실행 방법이 있는가?
- [ ] 수동 테스트 시나리오가 있는가?

문서가 생성되었다는 사실만으로 설계가 완성된 것은 아니다. 명세와 비교하여 기술적 선택이 적절한지 검토한다.

---

## 8. Step 5 — Tasks: 구현 작업 분해

### 8.1 Tasks란?

Tasks는 Plan에서 결정한 설계를 실제로 실행할 수 있는 작은 작업으로 나누는 단계다.

예를 들어 Todo 데이터 타입 정의, 추가 로직, 목록 컴포넌트, 편집 테스트, 편집 구현, E2E 테스트 등으로 분해한다.

### 8.2 명령 실행

```text
/speckit.tasks
```

### 8.3 생성된 tasks.md 확인

```powershell
Get-ChildItem specs -Recurse -Filter tasks.md
```

실제 경로를 확인한 뒤 파일을 연다.

```powershell
code specs\001-todo-list\tasks.md
```

### 8.4 작업 구조 예시

아래는 이해를 돕기 위한 예시이며 실제 작업 번호와 내용은 생성된 `tasks.md`를 기준으로 한다.

| 단계 | 작업 내용 |
|---|---|
| Phase 1 | 프로젝트 구조 및 공통 설정 확인 |
| Phase 2 | Todo 데이터 모델과 공통 로직 |
| Phase 3 | 할 일 추가 및 목록 표시 |
| Phase 4 | 완료 상태 변경 및 삭제 |
| Phase 5 | 필터링 및 Local Storage |
| Phase 6 | 할 일 편집 |
| Phase 7 | 입력값 검증 및 동시 편집 방지 |
| Phase 8 | 다크모드 및 반응형 UI |
| Phase 9 | 단위 테스트 및 E2E 테스트 |
| Phase 10 | 전체 품질 검증 |

### 8.5 Tasks 검토

- [ ] 주요 기능이 작업으로 분해되었는가?
- [ ] 각 작업의 대상 파일이나 모듈이 명확한가?
- [ ] 선행 작업과 후속 작업 관계가 정리되었는가?
- [ ] 테스트 작업이 적절히 포함되었는가?
- [ ] 병렬 진행이 가능한 작업이 구분되었는가?
- [ ] 완료 여부를 확인할 수 있는가?

**주의:** 실제 `tasks.md`에 T007, T010 등의 번호가 없다면 예시 번호를 그대로 사용하지 않는다. 실제 파일에 생성된 작업 ID를 기준으로 요청한다.

### 8.6 TDD 작업 순서

가능한 경우 다음 순서를 적용한다.

```text
테스트 작성
    ↓
테스트 실행: 실패(Red)
    ↓
기능 구현
    ↓
테스트 실행: 통과(Green)
    ↓
코드 개선 및 회귀 테스트
```

---

## 9. Step 6 — Analyze: 일관성 검토

### 9.1 Analyze란?

Analyze는 명세, 구현 계획, 작업 목록 사이에 누락이나 모순이 없는지 확인하는 단계다.

예를 들어 다음 문제를 찾는다.

- Spec에는 편집 기능이 있지만 Tasks에는 편집 작업이 없는 경우
- Plan에는 Local Storage를 사용한다고 되어 있지만 Tasks에 저장 작업이 없는 경우
- 수용 기준은 있지만 테스트 작업이 없는 경우
- Constitution에서 제한한 라이브러리가 Plan에 추가된 경우

### 9.2 명령 실행

```text
/speckit.analyze
```

### 9.3 분석 결과 확인

| 검토 항목 | 확인 내용 |
|---|---|
| 요구사항 누락 | Spec의 기능이 Tasks에 반영되었는가? |
| 설계 일관성 | Plan이 Spec을 충족하는가? |
| 원칙 준수 | Constitution과 일치하는가? |
| 테스트 추적성 | 수용 기준마다 검증 방법이 있는가? |
| 모순 여부 | 문서 간 충돌이 없는가? |
| 불필요한 작업 | 요구사항과 무관한 작업이 추가되지 않았는가? |

### 9.4 문제 반영

```text
Analyze 결과에서 발견한 문제를 설명해줘.

각 문제에 대해 다음 내용을 정리해줘.
1. 문제가 발생한 문서와 항목
2. 문제가 발생한 이유
3. 수정해야 할 내용
4. 영향을 받는 다른 문서

기존 요구사항을 임의로 변경하지 말고,
필요한 수정 사항을 제안해줘.
```

수정이 필요한 경우 Spec, Plan, Tasks를 함께 검토한다.

> Analyze는 명세와 계획의 일관성을 확인하는 단계다. 코드 품질이나 실제 기능 동작까지 검증하는 것은 아니다.

---

## 10. Step 7 — Implement: 코드 구현

### 10.1 Implement란?

Implement는 작성한 명세, 계획, 작업 목록을 기준으로 실제 코드를 구현하는 단계다.

### 10.2 구현 시작

```text
/speckit.implement
```

처음부터 모든 작업을 무조건 한 번에 수행하도록 하기보다는 작업 목록을 확인하고 기능 단위로 진행한다.

요청 예시:

```text
tasks.md의 첫 번째 미완료 작업을 확인해줘.

작업의 목적과 수정 대상 파일을 설명하고,
기존 프로젝트 구조를 확인한 다음 해당 작업만 진행해줘.

작업 완료 후 다음을 보고해줘.
1. 변경한 파일
2. 주요 변경 내용
3. 실행한 테스트
4. 테스트 결과
5. 남아 있는 문제
```

### 10.3 구현 원칙

- 실제 `tasks.md`에 등록된 작업 ID를 사용한다.
- 작업 전에 관련 파일을 확인한다.
- 테스트를 작성했다면 실제로 실행한다.
- 테스트 결과를 확인하지 않고 통과했다고 보고하지 않는다.
- 완료한 작업의 체크 표시를 확인한다.
- 기존 기능이 손상되지 않았는지 회귀 테스트를 수행한다.

### 10.4 기능별 구현 및 검증

**Phase A. 기본 Todo 기능**

구현: 데이터 타입, 할 일 추가, 목록 표시, 완료 상태 변경, 삭제

검증:
- 제목을 입력하면 목록에 추가되는가?
- 완료 상태가 정상적으로 바뀌는가?
- 삭제한 항목이 목록에서 제거되는가?

**Phase B. 데이터 저장 및 필터링**

구현: Local Storage, 전체/진행 중/완료 필터, 초기 데이터 로딩

검증:
- 새로고침 후 데이터가 유지되는가?
- 필터에 맞는 항목만 표시되는가?
- 저장 데이터가 없을 때 오류가 발생하지 않는가?

**Phase C. 편집 기능**

구현: 편집 버튼, 인라인 편집, 제목·설명 수정, 저장·취소, 수정일 갱신

검증:
- 편집 모드로 전환되는가?
- 저장하면 수정 내용이 반영되는가?
- 취소하면 기존 값이 유지되는가?
- 완료된 항목도 편집할 수 있는가?

**Phase D. 유효성 검증 및 동시 편집 방지**

구현: 제목 필수 검증, 제목 100자 제한, 설명 500자 제한, 오류 메시지, 단일 편집

검증:
- 빈 제목을 저장할 수 없는가?
- 길이 제한을 초과한 값이 저장되지 않는가?
- 다른 항목의 편집 버튼이 비활성화되는가?
- 저장 또는 취소 후 다른 항목을 편집할 수 있는가?

**Phase E. 다크모드 및 반응형 UI**

구현: 테마 전환, 배경·텍스트 색상, 모바일 레이아웃, 접근성

검증:
- 테마 전환 시 배경과 텍스트가 함께 변경되는가?
- 375px 화면에서 주요 기능을 사용할 수 있는가?
- 버튼과 입력 필드에 접근 가능한 이름이 있는가?
- 키보드만으로 주요 기능을 사용할 수 있는가?

---

## 11. 테스트 및 품질 검증

### 11.1 실제 테스트 명령 확인

먼저 `package.json`을 연다.

```powershell
code package.json
npm run
```

실제 등록된 스크립트를 확인한다. 아래는 예시이며 프로젝트에 존재하는 명령만 사용한다.

```json
{
  "scripts": {
    "test": "vitest",
    "test:coverage": "vitest --coverage",
    "test:e2e": "playwright test"
  }
}
```

### 11.2 의존성 설치

필요한 의존성이 설치되지 않았다면 실행한다.

```powershell
npm install
```

### 11.3 ESLint 검사

```powershell
npm run lint
```

### 11.4 TypeScript 검사

```powershell
npx tsc --noEmit
```

### 11.5 Vitest 실행

```powershell
npm run test -- --run
```

주요 테스트 대상:

- Todo 데이터 생성 및 수정
- 완료 상태 변경
- 삭제
- 필터링
- 입력값 검증
- Local Storage
- 편집 저장 및 취소

특정 테스트 파일만 실행하려면 실제 파일 경로를 사용한다.

```powershell
npx vitest run 경로\to\test-file.test.tsx
```

### 11.6 Playwright 실행

브라우저 바이너리가 설치되지 않았다면 설치한다.

```powershell
npx playwright install
```

E2E 테스트를 실행한다.

```powershell
npx playwright test
```

리포트를 확인한다.

```powershell
npx playwright show-report
```

### 11.7 수동 테스트

브라우저에서 `http://localhost:3000`을 열고 확인한다.

| 항목 | 테스트 방법 | 기대 결과 |
|---|---|---|
| 할 일 추가 | 제목 입력 후 등록 | 목록에 표시 |
| 빈 제목 | 제목 없이 등록 | 오류 안내 |
| 완료 처리 | 체크박스 클릭 | 완료 상태 변경 |
| 삭제 | 삭제 버튼 클릭 | 항목 제거 |
| 필터링 | 필터 탭 선택 | 해당 항목 표시 |
| 데이터 유지 | 등록 후 새로고침 | 데이터 유지 |
| 편집 | 수정 후 저장 | 변경 내용 표시 |
| 편집 취소 | 변경 후 취소 | 기존 내용 유지 |
| 제목 길이 | 100자 초과 입력 | 저장 차단 |
| 설명 길이 | 500자 초과 입력 | 저장 차단 |
| 동시 편집 방지 | 다른 항목 편집 시도 | 버튼 비활성화 |
| 다크모드 | 테마 전환 | 배경 및 텍스트 변경 |
| 반응형 | 375px 화면 확인 | 주요 기능 사용 가능 |

---

## 12. Checklist: 구현 결과 품질 검증

### 12.1 Checklist란?

Checklist는 구현 결과가 명세와 품질 기준을 충족하는지 점검하는 항목이다. Implement가 끝났다고 모든 기능이 완성되었다고 판단해서는 안 된다.

### 12.2 명령 실행

```text
/speckit.checklist testing
```

다음 요청을 추가한다.

```text
spec.md의 모든 기능 요구사항과 수용 기준을 기준으로
테스트 관점의 품질 체크리스트를 작성해줘.

constitution.md의 테스트 원칙도 반영해줘.

다음 항목을 구분해줘.
1. 기능별 정상 동작
2. 입력값 유효성 검증
3. 예외 상황
4. 데이터 저장 및 복원
5. 편집 및 취소
6. 접근성
7. 모바일 반응형
8. 단위 테스트
9. E2E 테스트

실제 코드와 테스트를 근거로 통과 여부를 판단해줘.
확인하지 못한 항목은 통과로 표시하지 말고
미검증 상태로 구분해줘.
```

### 12.3 결과 확인 및 보완

```powershell
Get-ChildItem specs -Recurse -Filter testing.md
```

실제 생성된 파일을 열고 미통과 항목을 확인한다.

1. 미통과 원인을 확인한다.
2. 관련 Spec과 Task를 확인한다.
3. 수정 방향을 요청한다.
4. 코드를 수정한다.
5. 관련 테스트를 다시 실행한다.
6. 전체 테스트로 회귀 여부를 확인한다.
7. 체크리스트를 다시 검토한다.

테스트를 실행하지 않았거나 동작을 확인하지 않은 항목은 통과 처리하지 않는다.

---

## 13. 심화 실습: TDD로 다크모드 버그 수정

### 13.1 실습 목적

다크모드 토글 버튼을 누르면 글자색은 변경되지만 페이지 배경색은 흰색으로 남아 있는 버그가 있다고 가정한다.

테스트를 먼저 작성해 문제를 재현하고, 코드를 수정한 뒤 테스트가 통과하는지 확인한다.

### 13.2 TDD 흐름

```text
버그 상황 확인
    ↓
실패하는 테스트 작성
    ↓
테스트 실행 — Red
    ↓
원인 분석 및 코드 수정
    ↓
테스트 재실행 — Green
    ↓
전체 회귀 테스트
```

### 13.3 Step 1. 원인 후보 확인

Copilot Chat에 입력한다.

```text
현재 다크모드 기능을 분석해줘.

다크모드 전환 시 글자색은 변경되지만
페이지 배경색이 흰색으로 남아 있는 문제가 있다고 가정해.

현재 테마 적용 방식과 관련 파일을 찾아서
어떤 요소에 다크모드 클래스와 배경색이 적용되는지 설명해줘.

아직 코드는 수정하지 말고 원인 후보를 정리해줘.
```

### 13.4 Step 2. 실패하는 테스트 작성 (Red)

실제 프로젝트의 Playwright 테스트 구조를 먼저 확인한다. 다크모드 테스트 파일이 없다면 기존 설정과 테스트 패턴에 맞춰 생성한다.

```text
다크모드 토글 시 페이지 배경색이 실제로 변경되는지
Playwright E2E 테스트를 작성해줘.

1. 기본 라이트 모드 배경색 확인
2. 다크모드 버튼 클릭
3. 실제 배경 요소의 배경색 확인
4. 기대한 다크모드 배경색과 비교

현재 버그가 존재한다는 가정하에
테스트가 실패하는지 확인할 수 있도록 작성해줘.
```

배경색 검증 코드 예시:

```typescript
test('다크모드 전환 시 배경색이 변경된다', async ({ page }) => {
  await page.goto('/');

  await page.getByRole('button', {
    name: /다크모드|테마 전환/i
  }).click();

  await expect(page.locator('body')).toHaveCSS(
    'background-color',
    'rgb(10, 10, 10)'
  );
});
```

이 코드는 예시다. 실제 버튼의 접근성 이름, 배경색, 배경이 적용된 DOM 요소에 맞게 수정한다.

### 13.5 Step 3. 테스트 실행 (Red)

```powershell
npx playwright test darkmode
```

실패 예시:

```text
Expected: rgb(10, 10, 10)
Received: rgb(255, 255, 255)
```

테스트 실패 원인이 실제 배경색 불일치인지, 테스트 환경 오류인지 구분한다.

### 13.6 Step 4. 원인 분석 및 수정

```text
다크모드 배경색 검증 테스트가 실패하고 있어.

현재 프로젝트의 Tailwind CSS 버전과 설정을 먼저 확인해줘.

다음 내용을 점검해줘.
1. 다크모드 상태가 실제로 변경되는가?
2. dark 클래스 또는 현재 프로젝트의 테마 적용 방식이 올바른가?
3. 배경색 클래스가 실제 페이지 배경 요소에 적용되는가?
4. CSS 우선순위나 전역 스타일이 배경색을 덮어쓰지 않는가?
5. hydration 과정에서 테마가 초기화되거나 변경되지 않는가?

기존 프로젝트 설정과 일치하는 방법으로 수정하고
테스트도 실행해줘.
```

**주의:** Tailwind CSS 버전에 따라 다크모드 설정 방식이 다를 수 있다. `tailwind.config.ts`에 `darkMode: 'class'`를 무조건 추가하지 말고 설치된 버전과 실제 프로젝트 설정을 확인한 뒤 수정한다.

### 13.7 Step 5. 테스트 재실행 (Green)

```powershell
npx playwright test darkmode
```

통과한 뒤 전체 테스트를 실행한다.

```powershell
npm run test -- --run
npx playwright test
```

브라우저에서도 직접 다크모드 전환을 확인한다.

- [ ] Red 단계에서 실제 버그를 검출했는가?
- [ ] 실패 원인이 실제 배경색 문제였는가?
- [ ] 프로젝트 설정에 맞게 수정했는가?
- [ ] Green 단계에서 테스트가 통과했는가?
- [ ] 전체 테스트에서 기존 기능이 손상되지 않았는가?

---

## 14. 최종 결과물 확인

### 14.1 Spec Kit 산출물

```powershell
Get-ChildItem specs -Recurse
```

구조 예시:

```text
todolist-app/
├── .github/
│   └── prompts/
├── .specify/
│   └── memory/
│       └── constitution.md
├── specs/
│   └── 001-todo-list/
│       ├── spec.md
│       ├── plan.md
│       ├── research.md
│       ├── data-model.md
│       ├── quickstart.md
│       ├── tasks.md
│       ├── contracts/
│       └── checklists/
├── app/
├── components/
├── hooks/
├── types/
├── tests/
└── package.json
```

위 구조는 예시다. 실제로 생성된 파일과 폴더를 기준으로 확인한다.

### 14.2 기능 확인

- [ ] 할 일 추가
- [ ] 완료 및 해제
- [ ] 삭제
- [ ] 전체/진행 중/완료 필터링
- [ ] 새로고침 후 데이터 유지
- [ ] 제목 및 설명 편집
- [ ] 편집 저장 및 취소
- [ ] 입력값 검증
- [ ] 동시 편집 방지
- [ ] 다크모드
- [ ] 반응형 화면

### 14.3 품질 확인

- [ ] ESLint 통과
- [ ] TypeScript 검사 통과
- [ ] Vitest 통과
- [ ] Playwright 통과
- [ ] 수동 테스트 완료
- [ ] Checklist 미검증 항목 확인
- [ ] Spec과 실제 구현 결과 비교

### 14.4 Git 변경사항 확인

```powershell
git status
git diff --stat
```

변경 내용을 검토한 뒤 커밋한다.

```powershell
git add .
git commit -m "feat: build todo list with GitHub Spec Kit"
```

---

## 15. 자주 발생하는 문제와 해결 방법

### 15.1 Copilot Chat에서 `/speckit.*` 명령어가 보이지 않는 경우

확인 사항:

1. VS Code에서 올바른 프로젝트 폴더를 열었는가?
2. GitHub Copilot 확장이 설치되어 있는가?
3. Copilot Chat 사용 권한이 있는가?
4. Spec Kit 초기화가 완료되었는가?
5. `.github/prompts/`에 관련 프롬프트 파일이 있는가?

```powershell
Get-ChildItem .github\prompts
```

### 15.2 `specify` 명령을 찾을 수 없는 경우

```powershell
uv tool list
```

목록에 `specify-cli`가 있는지 확인한다. 없다면 설치한다.

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

PowerShell을 새로 열고 확인한다.

```powershell
specify --help
```

### 15.3 테스트 명령이 실행되지 않는 경우

```powershell
npm run
```

`package.json`에 테스트 스크립트가 등록되어 있는지 확인한다. Vitest가 설치되어 있어도 `test` 스크립트가 없으면 `npm run test`는 실행되지 않는다.

### 15.4 Playwright 브라우저 오류

```powershell
npx playwright install
npx playwright test
```

### 15.5 3000번 포트 충돌

```powershell
netstat -ano | findstr :3000
```

다른 포트로 실행할 수 있다.

```powershell
npm run dev -- -p 3001
```

브라우저에서 `http://localhost:3001`을 연다.

### 15.6 Local Storage 데이터가 새로고침 후 사라지는 경우

확인 사항:

- 최초 로딩 시 저장된 데이터를 읽는가?
- 초기 로딩 전에 빈 배열을 저장해 기존 데이터를 덮어쓰지 않는가?
- 상태 변경 후 저장 로직이 실행되는가?
- JSON 파싱 오류를 처리하는가?

Copilot Chat 요청 예시:

```text
Local Storage 데이터가 새로고침 후 사라지는 문제가 있어.

기존 구현을 분석하고 다음을 확인해줘.
1. 최초 렌더링 시 저장된 데이터가 읽히는가?
2. 로딩 완료 전에 빈 배열을 저장하지 않는가?
3. todos 변경 시 저장 로직이 실행되는가?
4. JSON 파싱 오류와 예외 상황을 처리하는가?

원인을 설명하고 기존 구조를 유지하면서 수정해줘.
관련 테스트도 작성하고 실행해줘.
```

### 15.7 명세와 작업 목록이 일치하지 않는 경우

Spec을 변경했다면 Plan과 Tasks도 함께 확인한다.

```text
Spec 변경
   ↓
Plan 영향 확인
   ↓
Tasks 추가 및 수정
   ↓
Analyze 재실행
   ↓
Implement
```

명세만 변경하고 구현 작업을 수정하지 않으면 기능이 누락될 수 있다.

---

## 16. 전체 명령어 요약

| 단계 | 명령 또는 작업 | 목적 |
|---|---|---|
| 프로젝트 생성 | `npx create-next-app@latest ...` | Next.js 프로젝트 생성 |
| 프로젝트 열기 | `code .` | VS Code에서 열기 |
| Spec Kit 초기화 | `specify init .` | Spec Kit 환경 구성 |
| Constitution | `/speckit.constitution` | 개발 원칙 수립 |
| Specify | `/speckit.specify` | 요구사항 명세 |
| Clarify | `/speckit.clarify` | 요구사항 명확화 |
| Plan | `/speckit.plan` | 기술 설계 및 계획 |
| Tasks | `/speckit.tasks` | 작업 분해 |
| Analyze | `/speckit.analyze` | 문서 간 일관성 검토 |
| Implement | `/speckit.implement` | 코드 구현 |
| Checklist | `/speckit.checklist testing` | 품질 점검 |
| 개발 서버 | `npm run dev` | 애플리케이션 실행 |
| Lint | `npm run lint` | 코드 검사 |
| TypeScript | `npx tsc --noEmit` | 타입 검사 |
| Vitest | `npm run test -- --run` | 단위 및 컴포넌트 테스트 |
| Playwright | `npx playwright test` | E2E 테스트 |
| Git 상태 | `git status` | 변경사항 확인 |
| Git 커밋 | `git add .` / `git commit` | 변경 이력 기록 |

---

## 17. 학습 정리

### 17.1 Spec-Driven Development의 핵심

| 단계 | 핵심 개념 | 이해해야 할 내용 |
|---|---|---|
| Constitution | 개발 원칙 | 프로젝트 공통 기준 |
| Specify | 요구사항 | 무엇을 만들어야 하는가? |
| Clarify | 명확화 | 모호한 요구사항을 어떻게 해석할 것인가? |
| Plan | 설계 | 어떤 구조와 기술로 구현할 것인가? |
| Tasks | 작업 분해 | 어떤 작은 단위로 나눌 것인가? |
| Analyze | 일관성 | 명세·설계·작업이 일치하는가? |
| Implement | 구현 | 계획한 작업을 코드로 만들기 |
| Checklist | 품질 검증 | 요구사항이 실제로 충족되었는가? |

### 17.2 AI 시대 개발자의 역할

1. **요구사항 정의:** 사용자의 요구를 명세로 표현하는 능력
2. **설계 검토:** AI가 제안한 기술과 아키텍처를 판단하는 능력
3. **작업 관리:** 큰 기능을 작은 작업으로 분해하는 능력
4. **결과 검증:** 생성된 코드가 요구사항과 일치하는지 확인하는 능력
5. **품질 관리:** 테스트와 코드 리뷰로 오류와 기술적 부채를 줄이는 능력

### 17.3 심화 학습 과제

| 과제 | 추가 기능 | 학습 목표 |
|---|---|---|
| Lab 03-1 | 우선순위 설정 | 데이터 모델 확장 |
| Lab 03-2 | 카테고리 및 태그 | 필터링과 검색 |
| Lab 03-3 | 마감일 및 정렬 | 날짜 처리 |
| Lab 03-4 | 드래그 앤 드롭 | 사용자 인터랙션 |
| Lab 03-5 | 서버 데이터 저장 | 데이터 계층 확장 |
| Lab 03-6 | 사용자 인증 | 인증 및 권한 관리 |

각 과제는 별도 Spec을 작성하고 기존 Constitution과 설계 원칙을 재사용해 진행한다.

---

## 18. 참고 자료

- [GitHub Spec Kit 공식 저장소](https://github.com/github/spec-kit)
- [GitHub Spec Kit 문서](https://github.com/github/spec-kit/tree/main/docs)
- [Next.js 공식 문서](https://nextjs.org/docs)
- [React 공식 문서](https://react.dev/)
- [TypeScript 공식 문서](https://www.typescriptlang.org/docs/)
- [Tailwind CSS 공식 문서](https://tailwindcss.com/docs)
- [Vitest 공식 문서](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Playwright 공식 문서](https://playwright.dev/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)

---

## 실습 완료 기준

다음 세 가지를 모두 만족하면 Lab 03을 완료한 것이다.

1. **명세 산출물:** Constitution, Spec, Plan, Tasks 및 분석·검증 결과를 확인했다.
2. **애플리케이션:** Todo List의 주요 기능이 정상 동작한다.
3. **품질 검증:** 테스트, 타입 검사, 수동 테스트를 수행하고 발견된 문제를 수정했다.

**마지막으로 기억할 것**

```text
명세 없이 바로 코드를 작성하지 않는다.
AI가 생성한 결과를 무조건 정답으로 받아들이지 않는다.
요구사항과 구현 결과를 항상 비교하고 검증한다.
```

이것이 이번 Lab 03에서 익혀야 할 Spec-Driven Development의 핵심이다.
