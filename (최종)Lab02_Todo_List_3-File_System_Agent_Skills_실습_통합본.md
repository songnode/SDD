# Lab 02. Spec-Driven AI 개발 실습: 원형 3-File System
## 1. 실습 개요
### 1.1 실습 목표
이번 실습에서는 AI 코딩 도구를 활용하여 요구사항을 정의하고, 개발 작업을 세분화한 다음, 작은 작업 단위로 하나씩 구현하는 3-File System을 학습합니다.

AI에게 기능 전체를 한 번에 구현하도록 요청하는 대신 다음 과정을 거쳐 개발을 진행합니다.
1. 개발할 기능의 요구사항을 정의합니다.
2. PRD를 기반으로 Parent Task와 Subtask를 생성합니다.
3. Subtask를 하나씩 구현합니다.
4. 구현 결과를 테스트하고 검토합니다.
5. 사용자가 승인하면 작업 완료 상태를 갱신합니다.
6. 다음 Subtask를 진행합니다.
이번 실습을 완료하면 다음 내용을 이해할 수 있습니다.
- PRD(Product Requirements Document)를 활용한 요구사항 정의
- Parent Task와 Subtask를 활용한 작업 분해
- 작업 목록(Task List) 기반의 AI 개발
- Subtask 단위의 점진적 구현
- AI 구현 결과에 대한 사용자 검토 및 승인
- 테스트와 작업 완료 상태 관리
- Git을 활용한 변경사항 관리
### 1.2 3-File System이란?
3-File System은 Ryan Carson이 소개한 AI 협업 개발 방식입니다.

핵심은 세 개의 Markdown 프롬프트 파일을 이용하여 AI 개발 과정을 구조화하는 것입니다.
| 파일 | 주요 역할 |
| --- | --- |
| create-prd.md | 사용자 아이디어를 분석하여 PRD 작성 |
| generate-tasks.md | PRD를 Parent Task와 Subtask로 분해 |
| process-task-list.md | 작업 목록을 기준으로 Subtask를 하나씩 구현하고 검토 |
각 파일은 독립적인 문서가 아니라 하나의 개발 프로세스로 연결됩니다.

#### 핵심 용어
- **Parent Task:** PRD에 정의된 기능을 구현하기 위한 상위 작업 단위입니다.
- **Subtask:** Parent Task를 실제 구현하고 검증할 수 있는 작은 작업으로 나눈 단위입니다.
### 1.3 원본 자료와 현재 저장소 버전의 차이
이번 실습은 Ryan Carson이 소개한 초기 3-File 방식의 개발 절차를 학습하는 것을 목표로 합니다.

현재 원형 저장소인 [snarktank/ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)는 `create-prd.md`와 `generate-tasks.md` 두 파일을 제공합니다. 이 실습은 초기 3-File 방식의 학습을 위해 `process-task-list.md` 역할도 별도로 구성합니다.

따라서 이번 실습에서는 다음과 같이 구분합니다.
| 구분 | 내용 |
| --- | --- |
| 초기 3-File 방식 | PRD 생성 → Task 생성 → 작업별 실행 및 검토 |
| 현재 원본 저장소 | PRD 생성 → Task 생성 |
| 이번 교육 실습 | 초기 3-File 방식의 세 단계 모두 실습 |
| 실습 환경 | VS Code + GitHub Copilot Agent Skills (Copilot harness 기준), Prompt Files (Local harness를 사용하는 경우) |
참고:
- Ryan Carson 원본 저장소
- 원본 저장소의 최신 README
- process-task-list.md 제거 관련 설명
### 1.4 전체 개발 프로세스
```mermaid
flowchart TD
  A[기능 아이디어] --> B[create-prd: PRD 작성]
  B --> C[사용자 검토 및 승인]
  C --> D[generate-tasks: Parent Task 생성]
  D --> E[사용자 검토 및 승인]
  E --> F[Subtask 생성]
  F --> G[process-task-list: Subtask 하나 구현]
  G --> H[테스트 및 결과 보고]
  H --> I{사용자 승인}
  I -- 수정 요청 --> G
  I -- 승인 --> J[Subtask 완료 처리]
  J --> K{남은 Subtask가 있는가?}
  K -- 예 --> G
  K -- 아니오 --> L[전체 검증 및 Git 변경사항 관리]
```





### 1.5 3-File System의 핵심 원칙
| 원칙 | 설명 |
| --- | --- |
| 먼저 정의 | 코드를 작성하기 전에 PRD 작성 |
| 먼저 계획 | PRD를 기반으로 전체 작업 목록 작성 |
| 작게 분해 | Parent Task를 Subtask로 분해 |
| 하나씩 구현 | 한 번에 하나의 Subtask만 실행 |
| 검토 후 진행 | 구현 결과를 사용자가 확인 |
| 상태 관리 | 완료된 Subtask를 작업 목록에 표시 |
## 2. 주요 개념과 용어
### 2.1 PRD (Product Requirements Document)
PRD는 제품 또는 기능의 요구사항을 정의하는 문서입니다.

개발을 시작하기 전에 무엇을 만들 것인지, 누구를 위한 기능인지, 어떤 문제를 해결할 것인지를 명확하게 정의합니다.

PRD에는 일반적으로 다음 내용이 포함됩니다.
- 기능의 목적과 개요
- 해결하려는 문제
- 주요 사용자
- 사용자 스토리
- 기능 요구사항
- 비기능 요구사항
- 포함 범위와 제외 범위
- 성공 기준
- 미해결 사항
PRD는 이후 Task를 생성하고 구현 결과를 검증하는 기준 문서입니다.
### 2.2 Parent Task
Parent Task는 PRD에 정의된 기능을 구현하기 위한 상위 작업입니다.

여러 개의 관련 Subtask를 포함합니다.

예를 들어 Todo List 앱을 개발한다면 다음과 같이 구성할 수 있습니다.
```text
1.0 프로젝트 기본 구조 구성
2.0 할일 등록 기능 구현
3.0 할일 목록 조회 기능 구현
4.0 할일 완료 및 삭제 기능 구현
5.0 데이터 저장 기능 구현
6.0 필터링 기능 구현
7.0 테스트 및 최종 검증
```


Parent Task는 전체 개발 작업의 큰 단위를 나타냅니다.
### 2.3 Subtask
Subtask는 Parent Task를 실제 구현 가능한 작은 작업으로 세분화한 것입니다.

예를 들어 다음과 같습니다.
```text
2.0 할일 등록 기능 구현
  2.1 Todo 데이터 타입 정의
  2.2 할일 입력 컴포넌트 생성
  2.3 할일 등록 이벤트 구현
  2.4 입력값 유효성 검사 구현
  2.5 할일 등록 테스트 작성
```


Subtask는 가능한 한 독립적으로 구현하고 검증할 수 있는 크기로 작성합니다.
### 2.4 Task List
Task List는 개발에 필요한 Parent Task와 Subtask를 정리한 작업 목록입니다.

작업별 진행 상태를 Markdown 체크박스로 관리합니다.
```markdown
## Tasks

- [ ] 0.0 Create feature branch
  - [ ] 0.1 Create and checkout a new branch

- [ ] 1.0 프로젝트 기본 구조 구성
  - [ ] 1.1 기존 프로젝트 구조 확인
  - [ ] 1.2 Todo 데이터 타입 정의
  - [ ] 1.3 기본 컴포넌트 구조 구성


```
작업이 완료되면 다음과 같이 변경합니다.
- [x] 1.1 기존 프로젝트 구조 확인


### 2.5 Definition of Done (DoD)
DoD는 작업이 완료되었다고 판단하기 위한 기준입니다.

예를 들어 다음 조건을 확인합니다.
1. 요구한 기능이 구현되었는가?
2. 코드가 기존 프로젝트 구조와 규칙을 준수하는가?
3. 관련 테스트가 통과했는가?
4. 기존 기능에 문제가 발생하지 않았는가?
5. 구현 결과를 사용자가 확인하고 승인했는가?
### 2.6 사용자 승인 기반 개발
AI가 코드를 작성했다고 해서 작업이 완료된 것은 아닙니다.

Subtask 하나를 구현한 후 AI는 결과를 보고하고 사용자의 검토를 기다립니다.
- 승인: 현재 Subtask를 완료 처리하고 다음 작업으로 이동합니다.
- 수정 요청: 현재 Subtask만 수정하고 다시 검토를 요청합니다.
- 테스트 실패: 실패 원인을 분석하고 해결한 후 재검증합니다.
이 과정을 통해 개발자가 AI의 구현 결과를 지속적으로 통제할 수 있습니다.
## 3. 실습 환경 준비
### 3.1 사전 요구사항
| 항목 | 준비 내용 |
| --- | --- |
| Lab 01 | SDD 기본 개념 학습 완료 |
| Node.js | 설치 및 실행 가능 |
| npm | 설치 및 실행 가능 |
| VS Code | 설치 |
| GitHub 계정 | 로그인 |
| GitHub Copilot | Copilot Chat 및 Agent 기능 사용 가능 |
| Git | 설치 |
| 실습 프로젝트 | 기존 Next.js 프로젝트 |
### 3.2 프로젝트 환경 확인
프로젝트 루트 디렉터리에서 PowerShell을 실행합니다.
```powershell
node -v
```
```powershell
npm -v
```


Next.js 프로젝트의 패키지 구성을 확인합니다.
```powershell
npm ls next react react-dom typescript
```


프로젝트의 package.json 파일을 열어 설치된 패키지와 실행 스크립트를 확인합니다.

예시:
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint ."
  }
}


실제 프로젝트의 package.json에 존재하는 스크립트만 사용해야 합니다.
주의: 기존 프로젝트에 이미 패키지가 설치되어 있다면 무조건 npm install을 다시 실행하거나 패키지 버전을 변경하지 않습니다. 현재 환경을 먼저 확인합니다.

### 3.3 개발 서버 실행
프로젝트에 dev 스크립트가 있는지 확인한 후 실행합니다.
```powershell
npm run dev
```


브라우저에서 다음 주소에 접속합니다.
```powershell
http://localhost:3000
```


기존 프로젝트가 정상적으로 실행되는지 확인합니다.
### 3.4 Git 상태 확인
먼저 Git 저장소인지 확인합니다.
```powershell
git status
```


실습 시작 전에 기존 변경사항이 있는지 확인합니다.

실습용 브랜치를 생성할 경우 다음 명령을 사용합니다.
```powershell
git switch -c feature/sdd-3-file-lab
```


이미 동일한 브랜치가 존재한다면 기존 브랜치를 사용하거나 다른 이름으로 생성합니다.

기존 작업 중인 파일이 있다면 커밋하거나 별도로 보관한 후 진행합니다.
## 4. 3-File System 실습용 파일 구성
### 4.1 실습 파일 구조
이번 실습은 GitHub Copilot Prompt Files와 프로젝트 공통 지침 파일을 함께 사용합니다. 현재 VS Code 공식 문서 기준 Prompt Files는 Local harness에서만 실행되고, Local harness는 2027년 2월 제거 예정입니다. 따라서 교육 전에 사용할 VS Code 버전과 Agent harness를 확인합니다.

원형 3-File System의 세 가지 프롬프트를 VS Code 환경에서 사용할 수 있도록 .prompt.md 형식으로 구성합니다.

프로젝트 루트에 다음 구조를 생성합니다.

```text
project-root/
│
├── .github/
│   ├── copilot-instructions.md  # 프로젝트 공통 지침
│   ├── prompts/                 # Local harness용 Prompt Files
│   │   ├── create-prd.prompt.md
│   │   ├── generate-tasks.prompt.md
│   │   └── process-task-list.prompt.md
│   └── skills/                  # Copilot harness용 Agent Skills
│       ├── create-prd/
│       │   └── SKILL.md
│       ├── generate-tasks/
│       │   └── SKILL.md
│       └── process-task-list/
│           └── SKILL.md
│
├── tasks/
│   ├── prd-todo-list.md
│   └── tasks-todo-list.md
│
├── app/
├── package.json
└── README.md
```

위 구조에서 `app/` 등 기존 프로젝트 디렉터리는 예시입니다. 실제 프로젝트의 구조를 그대로 유지합니다.
| 파일 | 역할 |
| --- | --- |
| 파일 또는 폴더 | 역할 |
| --- | --- |
| `.github/prompts/*.prompt.md` | Local harness에서 사용하는 Prompt Files |
| `.github/skills/<skill-name>/SKILL.md` | Copilot harness에서 사용하는 Agent Skills |
| `.github/copilot-instructions.md` | 프로젝트 공통 지침 |
| `tasks/prd-todo-list.md` | 생성된 PRD |
| `tasks/tasks-todo-list.md` | 생성된 Task List |

`.github/copilot-instructions.md`는 Copilot이 프로젝트 전반에서 참고할 공통 지침 파일입니다.

`.github/prompts/`는 Local harness에서 호출하는 Prompt Files를 저장하는 디렉터리입니다.

`.github/skills/`는 Copilot harness에서 호출하는 Agent Skills를 저장하는 디렉터리입니다. 각 Skill은 별도 폴더와 `SKILL.md` 파일로 구성합니다.

`tasks/`는 실제 생성되는 PRD와 Task List를 저장하는 디렉터리입니다.
### 4.2 폴더와 파일 생성
PowerShell에서 프로젝트 루트 기준으로 실행합니다.
```powershell
New-Item -ItemType Directory -Force .github/prompts
```
```powershell
New-Item -ItemType Directory -Force tasks
```


Copilot 공통 지침 파일과 프롬프트 파일을 생성합니다.
```powershell
New-Item -ItemType File .github/copilot-instructions.md
```
```powershell
New-Item -ItemType File .github/prompts/create-prd.prompt.md
```
```powershell
New-Item -ItemType File .github/prompts/generate-tasks.prompt.md
```
```powershell
New-Item -ItemType File .github/prompts/process-task-list.prompt.md
```


이미 파일이 존재한다면 새로 만들지 말고 기존 파일을 편집합니다.

#### `.github/copilot-instructions.md` 예시 내용

이 파일에는 저장소 전체에 적용할 짧고 확인 가능한 지침을 작성합니다. 아래 예시를 프로젝트 구조와 `package.json`에 맞게 조정합니다. 이 실습에서는 해당 파일을 필수 산출물로 관리합니다.

```markdown
# 프로젝트 공통 지침

## 프로젝트 구조
- 기존 Next.js 프로젝트의 디렉터리와 라우팅 방식을 먼저 확인하고 그대로 따릅니다.
- 변경 전에 관련 코드와 `package.json`의 스크립트를 확인합니다.

## 구현 원칙
- 승인된 PRD와 현재 Subtask 범위에 맞춰 구현합니다.
- 이미 설치된 라이브러리와 프로젝트 코딩 스타일을 우선 사용합니다.
- 브라우저 전용 API인 `localStorage`는 서버 렌더링 중 실행하지 않습니다.

## 검증
- 실제로 정의된 테스트, 타입 검사, 린트, 빌드 명령만 실행합니다.
- 실행하지 않은 검증은 통과로 보고하지 않고 미실행 사유를 기록합니다.
```

이 내용은 예시입니다. 프로젝트에서 확인하지 않은 프레임워크 설정이나 명령을 사실처럼 적지 않습니다.

#### Prompt Files와의 역할 구분

`copilot-instructions.md`에는 프로젝트 공통 규칙을 두고, Prompt Files에는 PRD 작성·작업 분해·Subtask 구현처럼 호출할 때마다 수행할 절차를 둡니다. 공통 지침은 `/` 명령으로 실행하는 프롬프트가 아닙니다.

### 4.3 Copilot 설정 및 Prompt Files를 Agent Skills로 변환

이 단계에서는 세 가지 프롬프트를 GitHub Copilot에서 사용할 수 있도록 준비합니다.

먼저 실행 환경에 따라 두 가지 방식을 구분해야 합니다.

| 실행 환경 | 사용하는 파일 | 설명 |
| --- | --- | --- |
| Local harness | `.github/prompts/*.prompt.md` | Prompt Files를 슬래시 명령으로 실행 |
| Copilot harness | `.github/skills/<skill-name>/SKILL.md` | Agent Skills를 슬래시 명령으로 실행 |

**중요:** `.github/prompts/`에 Prompt Files를 만들었다고 해서 Copilot harness의 `/` 명령어 목록에 자동으로 나타나는 것은 아닙니다. Copilot harness에서 사용하려면 Agent Skills로 변환해야 합니다.

이번 실습은 Copilot harness를 기준으로 진행합니다. 기존 Prompt Files는 원형 3-File System의 프롬프트 원본으로 보관하고, 같은 내용을 Agent Skills로 옮겨 사용합니다.

#### Step 1. VS Code 프로젝트와 Copilot 설정 확인

1. VS Code에서 실습 프로젝트의 루트 폴더를 엽니다.
2. GitHub Copilot Chat을 엽니다.
3. GitHub 계정으로 로그인되어 있는지 확인합니다.
4. Chat 화면에서 Agent 모드를 선택합니다.
5. 현재 세션의 Agent harness가 Copilot인지 확인합니다.

프로젝트 루트는 `.github` 폴더와 `package.json` 파일이 보이는 최상위 폴더입니다.

#### Step 2. Prompt Files를 Agent Skills로 변환

VS Code에는 Prompt Files를 Agent Skills로 변환하는 기능이 제공되는 환경이 있습니다. 먼저 자동 변환 메뉴가 있는지 확인합니다.

1. `Ctrl + Shift + P`를 눌러 Command Palette를 엽니다.
2. `Chat: Open Customizations`를 검색하고 실행합니다.
3. Customizations 화면에서 `Migrations` 항목을 찾습니다.
4. `Convert Prompt to Skills` 항목이 표시되면 선택합니다.
5. 다음 세 Prompt Files를 선택합니다.
   - `create-prd.prompt.md`
   - `generate-tasks.prompt.md`
   - `process-task-list.prompt.md`
6. `Migrate`를 실행합니다.

**자동 변환 메뉴가 보이지 않는 경우**

VS Code 버전이나 현재 환경에 따라 `Convert Prompt to Skills` 항목이 표시되지 않을 수 있습니다. 메뉴를 찾느라 실습을 중단하지 말고 아래의 수동 변환 방법을 사용합니다. 자동 변환 메뉴가 없어도 수동으로 동일한 Skill 구조를 만들 수 있습니다.

#### Step 3. Agent Skills 폴더 생성

프로젝트 루트에서 PowerShell을 실행합니다.

```powershell
New-Item -ItemType Directory -Force .github/skills/create-prd
New-Item -ItemType Directory -Force .github/skills/generate-tasks
New-Item -ItemType Directory -Force .github/skills/process-task-list
```

각 폴더 안에 `SKILL.md` 파일을 생성합니다.

```powershell
New-Item -ItemType File -Force .github/skills/create-prd/SKILL.md
New-Item -ItemType File -Force .github/skills/generate-tasks/SKILL.md
New-Item -ItemType File -Force .github/skills/process-task-list/SKILL.md
```

생성 후 폴더 구조가 다음과 같은지 확인합니다.

```text
.github/
├── copilot-instructions.md
├── prompts/
│   ├── create-prd.prompt.md
│   ├── generate-tasks.prompt.md
│   └── process-task-list.prompt.md
└── skills/
    ├── create-prd/
    │   └── SKILL.md
    ├── generate-tasks/
    │   └── SKILL.md
    └── process-task-list/
        └── SKILL.md
```

#### Step 4. Prompt 내용을 SKILL.md로 옮기기

Agent Skill은 `SKILL.md` 파일의 YAML Frontmatter와 본문으로 구성됩니다.

- `name`: Skill 이름입니다. 부모 폴더 이름과 같아야 합니다.
- `description`: Skill이 수행하는 작업을 간단히 설명합니다.
- `disable-model-invocation: true`: AI가 자동으로 Skill을 선택하지 않도록 하고, 사용자가 슬래시 명령으로 직접 실행하도록 합니다.

아래 예시처럼 각 `SKILL.md`의 맨 위에 Frontmatter를 작성하고, 기존 Prompt File의 본문을 이어서 붙여 넣습니다.

**① create-prd Skill**

파일 경로: `.github/skills/create-prd/SKILL.md`

```markdown
---
name: create-prd
description: 사용자 아이디어를 분석하고 명확화 질문을 거쳐 PRD를 작성한다.
disable-model-invocation: true
---

# PRD 생성 지침

기존 `.github/prompts/create-prd.prompt.md`의 Frontmatter를 제외한
본문 전체를 이 위치에 복사합니다.
```

**② generate-tasks Skill**

파일 경로: `.github/skills/generate-tasks/SKILL.md`

```markdown
---
name: generate-tasks
description: 승인된 PRD를 기반으로 Parent Task와 Subtask를 생성한다.
disable-model-invocation: true
---

# Task List 생성 지침

기존 `.github/prompts/generate-tasks.prompt.md`의 Frontmatter를 제외한
본문 전체를 이 위치에 복사합니다.
```

**③ process-task-list Skill**

파일 경로: `.github/skills/process-task-list/SKILL.md`

```markdown
---
name: process-task-list
description: Task List를 기준으로 Subtask 하나씩 구현하고 검증한다.
disable-model-invocation: true
---

# Task List 처리 지침

기존 `.github/prompts/process-task-list.prompt.md`의 Frontmatter를 제외한
본문 전체를 이 위치에 복사합니다.
```

위 코드는 파일의 시작 부분을 보여 주는 예시입니다. 실제 실습에서는 `기존 ... 본문 전체를 복사합니다`라는 안내 문장을 남겨 두는 것이 아니라, 각 Prompt File에 작성한 실제 지침을 복사해야 합니다.

**복사할 때 주의할 점**

1. 기존 Prompt File의 `---`부터 두 번째 `---`까지의 Frontmatter는 복사하지 않습니다.
2. `# PRD 생성 지침` 등 실제 프롬프트 본문부터 마지막 문장까지 복사합니다.
3. Skill 파일의 Frontmatter는 위 예시처럼 별도로 작성합니다.
4. `name` 값과 폴더 이름이 정확히 일치하는지 확인합니다.
5. 원본 `.prompt.md` 파일은 변환 결과를 검증할 때까지 삭제하지 않습니다.

#### Step 5. Copilot에서 Agent Skills 활성화 여부 확인

일반적으로 VS Code의 Agent Skills 기능은 기본 활성화되어 있습니다. 인식되지 않는 경우 Workspace 설정 파일인 `.vscode/settings.json`에 다음 설정이 있는지 확인할 수 있습니다.

```json
{
  "chat.useAgentSkills": true
}
```

`.vscode/settings.json` 파일이 이미 있다면 기존 설정을 삭제하지 말고 해당 항목만 추가하거나 값을 확인합니다. JSON 파일이므로 항목 사이의 쉼표도 확인합니다.

#### Step 6. 새 Copilot Chat 세션에서 명령어 확인

Skill 파일을 저장한 후 새 Copilot Chat 세션을 시작합니다.

채팅 입력창에 `/`를 입력하고 다음 세 가지 명령이 표시되는지 확인합니다.

```text
/create-prd
/generate-tasks
/process-task-list
```

명령어를 선택해 실행하면 해당 Skill에 작성한 지침을 바탕으로 작업을 수행합니다.

#### Step 7. 인식되지 않을 때 확인할 사항

명령어가 표시되지 않으면 다음 항목을 순서대로 확인합니다.

- [ ] 프로젝트 루트 폴더를 VS Code에서 열었는가?
- [ ] Agent harness가 Copilot으로 선택되어 있는가?
- [ ] Skill 파일이 `.github/skills/<skill-name>/SKILL.md`에 있는가?
- [ ] 파일명이 정확히 `SKILL.md`인가? (`skill.md`와 대소문자도 구분해 확인)
- [ ] `name` 값이 부모 폴더 이름과 일치하는가?
- [ ] `description`이 작성되어 있는가?
- [ ] YAML Frontmatter의 시작과 끝에 `---`가 있는가?
- [ ] `user-invocable: false`로 설정되어 있지 않은가?
- [ ] `chat.useAgentSkills` 설정이 비활성화되어 있지 않은가?
- [ ] 파일을 저장한 후 새 Copilot Chat 세션을 열었는가?

추가로 VS Code의 Agent Customizations 화면에서 Skills 항목에 세 가지 Skill이 등록되어 있는지 확인합니다.

#### 4.3 실습 완료 조건

- [ ] Copilot harness를 선택했는가?
- [ ] 기존 Prompt Files 세 개를 확인했는가?
- [ ] 자동 변환 메뉴를 확인했는가?
- [ ] 메뉴가 없으면 Agent Skills 폴더를 수동으로 생성했는가?
- [ ] 세 개의 `SKILL.md` 파일을 생성했는가?
- [ ] 기존 Prompt 본문을 각 Skill 파일로 옮겼는가?
- [ ] 새 Copilot Chat에서 세 가지 슬래시 명령어를 확인했는가?

## 5. 첫 번째 파일: create-prd.prompt.md
### 5.1 PRD 생성 프롬프트의 목적
첫 번째 파일은 사용자가 설명한 기능 아이디어를 구체적인 PRD로 변환하는 역할을 합니다.

AI가 사용자의 설명만으로 임의로 개발을 시작하지 않도록 합니다.

먼저 요구사항을 분석하고, 불명확한 부분에 대해서만 명확화 질문을 수행합니다.

원형의 PRD 작성 방식에서는 질문을 지나치게 많이 하지 않고 핵심적인 질문 3~5개 정도로 제한합니다.
### 5.2 프롬프트 파일 작성
.github/prompts/create-prd.prompt.md 파일에 다음 내용을 입력합니다. Copilot harness를 사용하는 경우에는 같은 본문을 `.github/skills/create-prd/SKILL.md`의 Frontmatter 아래에도 넣습니다. 두 파일의 지침 내용이 달라지지 않도록 함께 관리합니다.

```markdown
---
name: create-prd
description: 사용자 아이디어를 분석하여 PRD를 작성한다.
agent: agent
---

# PRD 생성 지침

당신은 숙련된 Product Manager입니다.

사용자가 설명한 기능 아이디어를 분석하여
개발자가 실제로 구현할 수 있는 수준의
Product Requirements Document(PRD)를 작성해야 합니다.

1. 기본 원칙

- 사용자의 요구사항을 임의로 확대하지 않습니다.
- 모호한 요구사항은 명확화 질문을 통해 확인합니다.
- 질문은 가장 중요한 내용 3~5개로 제한합니다.
- 이미 명확하게 설명된 내용은 반복해서 질문하지 않습니다.
- 기술 구현 방법보다 기능의 목적과 요구사항을 우선합니다.
- 요구사항의 포함 범위와 제외 범위를 명확히 구분합니다.
- PRD는 개발자가 이해하기 쉬운 수준으로 작성합니다.

2. 명확화 질문

PRD 작성 전에 요구사항을 분석합니다.

다음 항목 중 중요한 내용이 불명확하면 질문합니다.

1. 해결하려는 문제와 개발 목적
2. 주요 사용자
3. 핵심 기능
4. 기능 범위와 제외 범위
5. 성공 및 완료 기준

질문은 번호를 붙여 작성합니다.

선택지가 필요한 질문은 A, B, C, D 형식으로 작성합니다.

사용자가 쉽게 답변할 수 있도록 구성합니다.

예시:

1. 이 기능의 주요 목적은 무엇인가?

   A. 개인 업무 관리
   B. 팀 업무 관리
   C. 프로젝트 일정 관리

2. 데이터 저장 방식은 무엇인가?

   A. 브라우저 로컬 저장
   B. 서버 데이터베이스
   C. 아직 결정하지 않음

3. PRD 작성 구조

PRD는 다음 목차를 기준으로 작성합니다.

# PRD: [기능명]

1. 개요
- 기능명
- 기능 설명
- 개발 목적

2. 목표
- 주요 목표
- 기대 효과
- 성공 기준

3. 사용자 스토리

사용자 관점에서 기능을 정의합니다.

예시:

As a 사용자,
I want 기능,
So that 목적을 달성할 수 있다.

4. 기능 요구사항

기능별로 다음 내용을 작성합니다.

- 요구사항 ID
- 기능명
- 상세 설명
- 입력 조건
- 처리 조건
- 출력 결과
- 예외 상황

5. 비기능 요구사항

필요한 항목을 정의합니다.

- 성능
- 보안
- 접근성
- 반응형 지원
- 유지보수성

6. 제외 범위 (Non-Goals)

이번 개발에서 구현하지 않을 기능을 정의합니다.

7. 디자인 고려사항

- 화면 구성
- UI/UX 요구사항
- 디자인 제약사항

8. 기술 고려사항

기존 프로젝트의 기술 스택과 구조를 고려합니다.

9. 성공 기준

기능의 성공 여부를 판단할 수 있는 조건을 작성합니다.

10. 미해결 사항

추가 확인이 필요한 내용을 정리합니다.

4. PRD 저장

요구사항이 충분히 명확해지면 PRD를 작성합니다.

파일 경로:

tasks/prd-todo-list.md

PRD 작성 후 다음을 확인합니다.

- 요구사항이 명확하게 정의되었는가?
- 기능 범위가 적절한가?
- 제외 범위가 정의되었는가?
- 개발자가 이해할 수 있는 수준인가?
- 성공 기준이 구체적인가?

5. 작업 제한

이 단계에서는 코드를 작성하지 않습니다.

PRD 작성과 요구사항 정리만 수행합니다.

PRD 작성이 완료되면 사용자에게 검토를 요청합니다.

사용자가 승인하기 전까지 다음 단계로 진행하지 않습니다.


```
### 5.3 PRD 생성 실습
GitHub Copilot Chat을 열고 다음 명령을 실행합니다.
```powershell
/create-prd
```

다음 요구사항을 기반으로 Todo List 앱의 PRD를 작성해줘.

개인 사용자가 자신의 할일을 관리할 수 있는
간단한 웹 애플리케이션을 만들고 싶어.

필요한 기능은 다음과 같아.

1. 할일 추가: 제목은 필수, 설명은 선택
2. 할일 목록 조회
3. 할일 완료 체크 및 해제
4. 할일 삭제
5. 전체, 진행중, 완료 상태별 필터링
6. 브라우저 localStorage 자동 저장 및 새로고침 후 복원
7. 다크모드 지원 및 테마 전환
8. 모바일과 데스크톱을 지원하는 반응형 디자인

대상 사용자는 개인 사용자야.
기존 Next.js 프로젝트를 활용하고, 2일 안에 완성할 MVP 수준으로 구현하고 싶어.
로그인, 서버 데이터베이스, 다중 사용자 기능은 이번 범위에서 제외해줘.

먼저 요구사항을 분석하고
부족한 내용이 있으면 핵심 질문을 해줘.


### 5.4 명확화 질문 답변
AI가 질문을 하면 요구사항을 구체적으로 답변합니다.

예시:
1. 할일 등록 시 필요한 정보는?
   - 제목
   - 상세 설명은 선택사항

2. 할일 수정 기능이 필요한가?
   - 이번 MVP에서는 제외

3. 데이터 저장 방식은?
   - 브라우저 localStorage 사용

4. 로그인 기능이 필요한가?
   - 필요 없음

5. 모바일 지원이 필요한가?
   - 모바일과 데스크톱 모두 지원

6. 디자인 방향은?
   - 단순하고 직관적인 Todo 관리 화면


위 답변은 실습 예시입니다. 실제로는 AI가 제시한 질문에 맞춰 답변합니다.
### 5.5 생성된 PRD 검토
AI가 다음 파일을 생성했는지 확인합니다.
tasks/prd-todo-list.md


PRD를 열어 다음 내용을 검토합니다.
- [ ] 기능 요구사항이 충분히 구체적인가?
- [ ] MVP 범위가 적절한가?
- [ ] 제외 기능이 명확한가?
- [ ] 데이터 저장 방식이 정의되었는가?
- [ ] 성공 기준이 명확한가?
- [ ] 기존 프로젝트의 제약사항이 고려되었는가?
필요한 경우 Copilot에게 수정 요청을 합니다.

PRD가 확정되기 전에는 다음 단계로 넘어가지 않습니다.

#### 실습 완료 조건
- [ ] PRD 생성 프롬프트 작성
- [ ] AI 명확화 질문에 답변
- [ ] PRD 파일 생성
- [ ] PRD 내용 검토
- [ ] PRD 최종 승인
## 6. 두 번째 파일: generate-tasks.prompt.md
### 6.1 작업 분해 프롬프트의 목적
두 번째 파일은 PRD를 기반으로 실제 개발에 필요한 작업 목록을 생성합니다.

원형 방식에서는 작업을 두 단계로 나누어 생성합니다.

1단계: Parent Task 생성

PRD를 분석하여 전체 개발에 필요한 상위 작업을 생성합니다.

이 단계에서는 Subtask를 생성하지 않습니다.

Parent Task 목록을 사용자에게 보여주고 검토를 받습니다.

2단계: Subtask 생성

사용자가 Go라고 응답하면 각 Parent Task를 실제 구현 가능한 Subtask로 세분화합니다.

이 과정을 통해 작업 계획을 먼저 검토한 후 상세 구현 계획을 확정할 수 있습니다.
### 6.2 프롬프트 파일 작성
.github/prompts/generate-tasks.prompt.md 파일에 다음 내용을 입력합니다. Copilot harness를 사용하는 경우에는 같은 본문을 `.github/skills/generate-tasks/SKILL.md`의 Frontmatter 아래에도 넣습니다. 두 파일의 지침 내용이 달라지지 않도록 함께 관리합니다.

```markdown
---
name: generate-tasks
description: PRD를 기반으로 Parent Task와 Subtask를 생성한다.
agent: agent
---

# Task List 생성 지침

당신은 숙련된 Technical Project Manager이자
Software Engineer입니다.

PRD를 분석하여 실제 개발이 가능한 수준의
상세 작업 목록을 생성해야 합니다.

1. 기본 원칙

- PRD에 정의된 요구사항을 기준으로 작업을 생성합니다.
- PRD에 없는 기능을 임의로 추가하지 않습니다.
- 기존 프로젝트의 기술 스택과 디렉터리 구조를 확인합니다.
- 작업은 구현 가능한 작은 단위로 분해합니다.
- 작업 간 의존성을 고려합니다.
- 각 작업에 명확한 완료 기준을 정의합니다.
- 테스트 및 검증 작업을 포함합니다.
- Parent Task와 Subtask를 구분합니다.

2. 작업 생성 절차

다음 두 단계로 작업을 생성합니다.

### Phase 1. Parent Task 생성

PRD를 분석하여 상위 작업 목록을 생성합니다.

이 단계에서는 Subtask를 생성하지 않습니다.

첫 번째 작업은 다음과 같습니다.

### 0.0 Create feature branch

단, 사용자가 브랜치를 생성하지 않도록 요청한 경우에는 제외합니다.

이후 기능 구현에 필요한 Parent Task를 생성합니다.

Parent Task는 다음 형식으로 작성합니다.

### 1.0 Parent Task 제목
### 2.0 Parent Task 제목
### 3.0 Parent Task 제목

Parent Task를 생성한 후 사용자에게 보여줍니다.

다음 문구로 사용자에게 확인을 요청합니다.

"I have generated the high-level tasks based on your requirements.
Ready to generate the sub-tasks? Respond with 'Go' to proceed."

사용자가 승인하기 전까지 Subtask를 생성하지 않습니다.

### Phase 2. Subtask 생성

사용자가 Go라고 응답하면
각 Parent Task를 작은 Subtask로 분해합니다.

Subtask는 다음 형식으로 작성합니다.

### 1.1 Subtask 설명
### 1.2 Subtask 설명
### 2.1 Subtask 설명
### 2.2 Subtask 설명

첫 번째 숫자는 Parent Task 번호입니다.

두 번째 숫자는 해당 Parent Task에 속한 Subtask 번호입니다.

Subtask는 실제 개발자가 구현할 수 있는 수준으로 구체적으로 작성합니다.

3. 작업 분해 기준

1. 하나의 Subtask는 하나의 명확한 목표를 가집니다.
2. 여러 기능을 하나의 Subtask에 무리하게 묶지 않습니다.
3. 관련 코드 수정 범위를 명확하게 정의합니다.
4. 선행 작업이 있다면 명시합니다.
5. 구현 후 검증할 수 있어야 합니다.
6. 너무 큰 작업은 다시 분해합니다.
7. 테스트가 필요한 작업은 테스트 내용을 포함합니다.

4. Relevant Files

Task List에는 Relevant Files 항목을 포함합니다.

작업 과정에서 생성하거나 수정할 것으로 예상되는 파일을 정리합니다.

각 파일에는 파일의 역할과 관련 테스트 파일을 표시합니다.

예시:

- app/page.tsx
  - Todo 화면 구성

- components/todo-form.tsx
  - Todo 입력 컴포넌트

- lib/types.ts
  - Todo 데이터 타입 정의

실제 프로젝트 구조를 확인한 후 작성합니다.

존재하지 않는 디렉터리나 파일을 임의로 가정하지 않습니다.

5. Task List 파일 구조

파일 경로:

tasks/tasks-todo-list.md

다음 구조를 기준으로 작성합니다.

# Tasks: Todo List

## Relevant Files

관련 파일과 목적을 작성합니다.

## Notes

- 테스트 실행 방법
- 프로젝트 관련 참고사항
- 구현 시 주의사항

## Instructions for Completing Tasks

각 Subtask를 완료하면 체크박스를 갱신합니다.

완료되지 않은 작업은 완료 처리하지 않습니다.

## Tasks

- [ ] 0.0 Create feature branch
  - [ ] 0.1 Create and checkout a new branch

- [ ] 1.0 프로젝트 기본 구조 구성
  - [ ] 1.1 프로젝트 구조 확인
  - [ ] 1.2 Todo 데이터 타입 정의

- [ ] 2.0 할일 등록 기능 구현
  - [ ] 2.1 입력 컴포넌트 생성
  - [ ] 2.2 등록 이벤트 구현

6. 작업 완료 관리

- Subtask 하나씩 실행합니다.
- 완료된 Subtask는 즉시 체크합니다.
- 완료되지 않은 작업을 임의로 완료 처리하지 않습니다.
- 새로 발견된 작업은 Task List에 추가합니다.
- 관련 파일 목록을 지속적으로 업데이트합니다.
- 사용자가 승인하지 않은 작업은 완료 처리하지 않습니다.

7. 작업 생성 제한

이 단계에서는 실제 코드를 구현하지 않습니다.

작업 목록 생성만 수행합니다.

Parent Task 생성 후 사용자의 Go 응답을 기다립니다.

Subtask 생성 후에는 사용자에게 최종 검토와 승인을 요청합니다.


```
### 6.3 Parent Task 생성
GitHub Copilot Chat에서 다음 명령을 실행합니다.
```powershell
/generate-tasks
```

PRD 파일:
tasks/prd-todo-list.md

PRD를 분석하여 개발에 필요한 Parent Task를 먼저 생성해줘.

아직 Subtask는 만들지 말고,
Parent Task의 목적과 범위만 정리해줘.

기존 Next.js 프로젝트 구조도 확인해줘.

Parent Task 목록을 보여준 다음
내가 Go라고 응답할 때까지 기다려줘.


AI가 생성하는 Parent Task의 예시는 다음과 같습니다.
# Tasks: Todo List

```markdown
## Tasks

- [ ] 0.0 Create feature branch
  - [ ] 0.1 Create and checkout a new branch

- [ ] 1.0 프로젝트 기본 구조 구성

- [ ] 2.0 할일 등록 기능 구현

- [ ] 3.0 할일 목록 조회 기능 구현

- [ ] 4.0 할일 완료 및 삭제 기능 구현

- [ ] 5.0 데이터 저장 기능 구현

- [ ] 6.0 필터링 기능 구현

- [ ] 7.0 테스트 및 최종 검증


```
위 내용은 생성 결과의 예시입니다.

실제 Parent Task는 PRD와 기존 프로젝트 구조를 분석하여 결정해야 합니다.
### 6.4 Parent Task 검토
다음 사항을 확인합니다.
- [ ] PRD의 모든 기능이 포함되었는가?
- [ ] 작업 순서가 적절한가?
- [ ] 누락된 작업이 없는가?
- [ ] 불필요한 작업이 포함되지 않았는가?
- [ ] 기존 프로젝트 구조와 충돌하지 않는가?
- [ ] 작업 범위가 명확한가?
수정할 사항이 있다면 AI에게 수정 요청을 합니다.

Parent Task가 적절하다면 다음과 같이 응답합니다.
Go

Parent Task 구성이 적절해.

각 Parent Task를 실제 구현 가능한
Subtask로 세분화해줘.

각 Subtask는 작은 구현 단위로 작성하고,
관련 파일과 테스트 방법도 고려해줘.


### 6.5 Subtask 생성
AI는 승인된 Parent Task를 기준으로 Subtask를 생성합니다.

예시:
# Tasks: Todo List

## Relevant Files

- app/page.tsx
  - Todo 메인 화면

- components/todo-form.tsx
  - Todo 입력 컴포넌트

- components/todo-list.tsx
  - Todo 목록 컴포넌트

- components/todo-item.tsx
  - Todo 항목 컴포넌트

- lib/types.ts
  - Todo 데이터 타입

- lib/storage.ts
  - localStorage 관리

```markdown
## Tasks

- [ ] 0.0 Create feature branch
  - [ ] 0.1 Create and checkout a new branch

- [ ] 1.0 프로젝트 기본 구조 구성
  - [ ] 1.1 기존 프로젝트 구조 확인
  - [ ] 1.2 Todo 데이터 타입 정의
  - [ ] 1.3 기본 컴포넌트 구조 구성

- [ ] 2.0 할일 등록 기능 구현
  - [ ] 2.1 할일 입력 컴포넌트 생성
  - [ ] 2.2 할일 등록 이벤트 구현
  - [ ] 2.3 입력값 유효성 검사 구현
  - [ ] 2.4 할일 등록 테스트 작성

- [ ] 3.0 할일 목록 조회 기능 구현
  - [ ] 3.1 할일 목록 컴포넌트 생성
  - [ ] 3.2 할일 항목 컴포넌트 생성
  - [ ] 3.3 목록 데이터 연동
  - [ ] 3.4 목록 조회 테스트 작성

- [ ] 4.0 할일 완료 및 삭제 기능 구현
  - [ ] 4.1 완료 상태 변경 구현
  - [ ] 4.2 할일 삭제 기능 구현
  - [ ] 4.3 완료 및 삭제 테스트 작성

- [ ] 5.0 데이터 저장 기능 구현
  - [ ] 5.1 localStorage 저장 기능 구현
  - [ ] 5.2 저장 데이터 복원 구현
  - [ ] 5.3 새로고침 후 데이터 유지 확인

- [ ] 6.0 필터링 기능 구현
  - [ ] 6.1 전체 목록 필터 구현
  - [ ] 6.2 진행 중 목록 필터 구현
  - [ ] 6.3 완료 목록 필터 구현
  - [ ] 6.4 필터링 테스트 작성

- [ ] 7.0 테스트 및 최종 검증
  - [ ] 7.1 전체 테스트 실행
  - [ ] 7.2 기능별 수동 테스트
  - [ ] 7.3 빌드 및 최종 검증

```

위 작업 목록은 예시입니다.

실제 파일과 테스트 환경은 프로젝트를 확인한 후 작성해야 합니다.
### 6.6 TASKS 문서 검토
다음 파일이 생성되었는지 확인합니다.
tasks/tasks-todo-list.md


다음 항목을 검토합니다.
- [ ] Parent Task가 모두 정의되었는가?
- [ ] 각 Parent Task에 적절한 Subtask가 존재하는가?
- [ ] Subtask의 작업 범위가 명확한가?
- [ ] Relevant Files가 실제 프로젝트 구조와 일치하는가?
- [ ] 선행 작업이 고려되었는가?
- [ ] 테스트 방법이 정의되었는가?
- [ ] PRD의 모든 요구사항이 반영되었는가?
#### 실습 완료 조건
- [ ] Parent Task 생성 (Epic이 아닌 상위 작업 단위)
- [ ] Parent Task 검토 및 승인
- [ ] Go 응답
- [ ] Subtask 생성
- [ ] TASKS 문서 검토
- [ ] TASKS 최종 승인
## 7. 세 번째 파일: process-task-list.prompt.md
### 7.1 작업 실행 프롬프트의 목적
세 번째 파일은 실제 코드 구현을 담당합니다.

앞서 생성한 PRD와 TASKS 문서를 기준으로 Subtask를 하나씩 실행합니다.

가장 중요한 원칙은 다음과 같습니다.

한 번에 하나의 Subtask만 구현하고, 구현 결과를 사용자가 검토한 후 다음 작업을 진행합니다.

작업을 작게 나누면 다음과 같은 장점이 있습니다.
- 오류가 발생한 작업을 쉽게 찾을 수 있습니다.
- 수정 범위를 제한할 수 있습니다.
- 기존 기능에 미치는 영향을 줄일 수 있습니다.
- 구현 결과를 단계별로 확인할 수 있습니다.
- 작업 진행 상태를 명확하게 관리할 수 있습니다.
### 7.2 프롬프트 파일 작성
.github/prompts/process-task-list.prompt.md 파일에 다음 내용을 입력합니다. Copilot harness를 사용하는 경우에는 같은 본문을 `.github/skills/process-task-list/SKILL.md`의 Frontmatter 아래에도 넣습니다. 두 파일의 지침 내용이 달라지지 않도록 함께 관리합니다.

```markdown
---
name: process-task-list
description: Task List를 기반으로 Subtask를 하나씩 구현하고 검증한다.
agent: agent
---

# Task List 처리 지침

당신은 숙련된 Software Engineer입니다.

PRD와 TASKS 문서를 기준으로
Subtask를 하나씩 구현하고 검증해야 합니다.

1. 기본 원칙

- 반드시 PRD와 TASKS 문서를 확인합니다.
- 기존 프로젝트 구조와 코딩 스타일을 유지합니다.
- 기존 기능에 영향을 주지 않도록 합니다.
- 한 번에 하나의 Subtask만 수행합니다.
- 사용자의 승인 없이 다음 Subtask로 넘어가지 않습니다.
- 구현 결과를 테스트하고 검증합니다.
- 실제로 완료한 작업만 완료 처리합니다.

2. 작업 시작 전 확인

작업을 시작하기 전에 다음을 확인합니다.

1. PRD 파일 확인
2. TASKS 파일 확인
3. 현재 Git 상태 확인
4. 실행할 Subtask 확인
5. 선행 Subtask 완료 여부 확인
6. 관련 파일 확인
7. 기존 코드와 구조 확인

선행 작업이 완료되지 않았다면 사용자에게 알립니다.

3. Subtask 구현 절차

각 Subtask는 다음 순서로 실행합니다.

### Step 1. 작업 내용 확인

- Subtask ID
- 작업명
- 작업 목적
- 구현 범위
- 관련 파일
- 선행 작업
- 완료 기준

### Step 2. 구현 계획 수립

실제 코드 수정 전에 구현 계획을 간략히 설명합니다.

필요한 파일과 변경 범위를 정리합니다.

### Step 3. 코드 구현

현재 Subtask에 필요한 코드만 작성합니다.

- 기존 코드 재사용
- 기존 코딩 규칙 준수
- 불필요한 파일 수정 금지
- 요구사항 외 기능 추가 금지
- 예외 상황 고려

### Step 4. 테스트 및 검증

작업에 적합한 검증을 수행합니다.

- 관련 단위 테스트
- 타입 검사
- 린트 검사
- 기존 기능 영향 여부

프로젝트에 존재하지 않는 테스트 명령이나
패키지를 임의로 추가하지 않습니다.

실행하지 못한 테스트는 실행하지 못했다고 명시합니다.

### Step 5. 결과 보고

다음 내용을 보고합니다.

- 완료한 Subtask
- 구현 내용
- 생성 또는 수정한 파일
- 테스트 결과
- 확인된 문제
- 미완료 사항

### Step 6. 사용자 승인 대기

작업이 끝나면 반드시 중단합니다.

사용자에게 구현 결과를 검토해 달라고 요청합니다.

사용자가 승인하기 전까지 다음 Subtask를 실행하지 않습니다.

4. 사용자 승인 처리

사용자가 승인하면 다음 작업을 진행합니다.

승인 예시:

- yes
- y
- 승인
- 다음 작업 진행

수정 요청이 있으면 현재 Subtask만 수정합니다.

수정 요청이 완료되면 다시 검토를 요청합니다.

5. 작업 완료 처리

사용자가 구현 결과를 승인하면 다음을 수행합니다.

1. TASKS 문서에서 해당 Subtask를 완료 처리합니다.
2. Relevant Files를 업데이트합니다.
3. 변경된 파일 목록을 확인합니다.
4. 해당 Parent Task의 모든 Subtask가 완료되었는지 확인합니다.
5. 모든 Subtask가 완료되었을 때만 Parent Task를 완료 처리합니다.

체크박스 예시:

- [ ] 2.1 할일 입력 컴포넌트 생성

승인 후:

- [x] 2.1 할일 입력 컴포넌트 생성

Parent Task의 모든 Subtask가 완료되었을 때
Parent Task도 완료 처리합니다.

6. 예외 상황 처리

다음 상황에서는 임의로 다음 작업을 진행하지 않습니다.

- 테스트 실패
- 타입 오류
- 기존 기능 오류
- 선행 작업 미완료
- PRD와 TASKS 간 내용 불일치
- 예상하지 못한 프로젝트 구조 발견

문제와 해결 방안을 사용자에게 보고하고 승인을 기다립니다.

7. 작업 제한

한 번의 실행에서는 지정된 Subtask 하나만 수행합니다.

다음 Subtask를 자동으로 실행하지 않습니다.

사용자 승인 없이 Parent Task 전체를 구현하지 않습니다.

8. 완료 보고 형식

다음 형식으로 보고합니다.

# Subtask 실행 결과

- Subtask ID:
- 작업명:
- 작업 상태:

## 구현 내용
- 구현한 기능

## 변경 파일
- 생성 파일
- 수정 파일

## 테스트 결과
- 실행한 테스트
- 통과 여부
- 미실행 항목

## 확인 사항
- 기존 기능 영향
- 추가 확인이 필요한 내용

## 다음 단계
- 다음 Subtask ID

구현 결과를 사용자에게 검토받고 승인을 기다립니다.


```
### 7.3 첫 번째 Subtask 실행
GitHub Copilot Chat에서 다음 명령을 실행합니다.
```powershell
/process-task-list
```

PRD 파일:
tasks/prd-todo-list.md

TASKS 파일:
tasks/tasks-todo-list.md

첫 번째 미완료 Subtask를 확인하고 실행해줘.

한 번에 하나의 Subtask만 수행하고
구현 후에는 반드시 검토를 요청해줘.


AI는 다음 과정을 수행해야 합니다.
1. PRD 확인
2. TASKS 확인
3. 현재 미완료 Subtask 확인
4. 선행 작업 확인
5. 관련 코드 확인
6. 구현 계획 제시
7. 코드 구현
8. 테스트 및 검증
9. 결과 보고
10. 사용자 승인 대기
### 7.4 구현 결과 검토
예를 들어 다음과 같은 결과가 보고될 수 있습니다.
# Subtask 실행 결과

Subtask ID:
1.2

작업명:
Todo 데이터 타입 정의

작업 상태:
구현 완료 - 검토 대기

## 구현 내용

Todo 데이터 관리를 위한 TypeScript 타입을 정의했습니다.

## 변경 파일

- lib/types.ts

## 테스트 결과

- TypeScript 타입 검사: 통과
- 관련 테스트: 해당 없음

## 다음 단계

1.3 기본 컴포넌트 구조 구성

구현 결과를 검토하고 승인해 주세요.


위 내용은 보고 형식의 예시입니다.

실제 구현 결과와 테스트 결과가 일치하는지 확인해야 합니다.
### 7.5 사용자 승인 및 다음 작업
구현 결과가 적절하다면 다음과 같이 응답합니다.
승인. 다음 Subtask를 진행해줘.


수정이 필요하다면 다음과 같이 요청합니다.
수정이 필요해.

Todo 데이터 타입에 완료 여부를 나타내는
completed 속성이 포함되어야 해.

현재 Subtask의 내용을 수정하고
다시 검토를 요청해줘.


AI는 현재 Subtask만 수정해야 합니다.
### 7.6 Subtask 완료 상태 관리
사용자가 승인한 후 AI가 TASKS 문서를 업데이트했는지 확인합니다.

수정 전:
- [ ] 1.0 프로젝트 기본 구조 구성
  - [x] 1.1 기존 프로젝트 구조 확인
  - [ ] 1.2 Todo 데이터 타입 정의
  - [ ] 1.3 기본 컴포넌트 구조 구성


수정 후:
- [ ] 1.0 프로젝트 기본 구조 구성
  - [x] 1.1 기존 프로젝트 구조 확인
  - [x] 1.2 Todo 데이터 타입 정의
  - [ ] 1.3 기본 컴포넌트 구조 구성


모든 Subtask가 완료되었다면 Parent Task도 완료 처리합니다.
- [x] 1.0 프로젝트 기본 구조 구성
  - [x] 1.1 기존 프로젝트 구조 확인
  - [x] 1.2 Todo 데이터 타입 정의
  - [x] 1.3 기본 컴포넌트 구조 구성


#### 실습 완료 조건
- [ ] process-task-list 프롬프트 작성
- [ ] 첫 번째 Subtask 실행
- [ ] 구현 결과 검토
- [ ] 수정 요청 및 재검증 경험
- [ ] 사용자 승인 후 완료 처리
- [ ] 다음 Subtask 진행
## 8. Todo List 앱 전체 구현
### 8.1 실습 목표
앞서 학습한 세 가지 프롬프트를 활용하여 Todo List 앱을 완성합니다.

이번 실습에서는 복잡한 서비스를 구현하기보다는, 작은 기능들을 단계별로 개발하면서 3-File System의 전체 흐름을 경험하는 데 집중합니다.
### 8.2 구현 대상 기능

이번 실습에서는 다음 기능을 갖춘 개인용 Todo List MVP를 만듭니다.

| 기능 ID | 기능 | 상세 요구사항 | 우선순위 |
| --- | --- | --- | --- |
| FR-01 | 할일 추가 | 제목 필수, 설명 선택 입력 | 높음 |
| FR-02 | 할일 목록 | 등록된 할일의 제목, 설명, 상태 표시 | 높음 |
| FR-03 | 완료/미완료 | 체크박스로 완료 상태 전환 | 높음 |
| FR-04 | 할일 삭제 | 선택한 할일 삭제 | 높음 |
| FR-05 | 필터링 | 전체, 진행중, 완료 보기 | 중간 |
| FR-06 | 자동 저장 | localStorage 저장 및 새로고침 후 복원 | 높음 |
| FR-07 | 다크모드 | 라이트/다크 테마 전환 및 선택 상태 유지 여부 정의 | 중간 |
| FR-08 | 반응형 디자인 | 모바일과 데스크톱 화면 대응 | 중간 |

**MVP 범위에서 제외하는 기능**
- 회원가입 및 로그인
- 서버 데이터베이스 및 서버 동기화
- 다중 사용자 협업 및 공유
- 할일 마감일, 알림, 반복 일정
- 외부 API 연동
- 복잡한 권한 관리

개발 기간 목표는 2일입니다. 기간은 작업 우선순위를 정하는 기준이며, 테스트나 품질 기준을 생략해도 된다는 의미는 아닙니다.

### 8.3 Parent Task와 Subtask를 이용한 구현 순서

이 실습은 Epic 단위를 사용하지 않습니다. 3-File System의 원래 작업 구조인 **Parent Task → Subtask**를 그대로 사용합니다. Parent Task는 기능 영역을 묶는 상위 작업이고, 실제 구현과 검증은 그 아래 Subtask 하나씩 진행합니다.

아래는 `tasks/tasks-todo-list.md`에 생성될 수 있는 작업 구조 예시입니다. 실제 작업 목록은 승인된 PRD와 프로젝트 구조를 기준으로 `/generate-tasks`가 생성하도록 합니다.

```markdown
## Tasks

- [ ] 0.0 실습 브랜치 및 프로젝트 준비
  - [ ] 0.1 현재 Git 상태와 기존 변경사항 확인
  - [ ] 0.2 실습용 브랜치 생성 또는 확인
  - [ ] 0.3 기존 프로젝트 실행 및 구조 확인

- [ ] 1.0 Todo 기본 구조 구성
  - [ ] 1.1 Todo 데이터 타입 정의 (id, title, description, completed, createdAt 등)
  - [ ] 1.2 Todo 화면의 기본 컴포넌트 구조 구성
  - [ ] 1.3 기본 레이아웃과 접근 가능한 UI 골격 구현

- [ ] 2.0 할일 추가 및 목록 표시
  - [ ] 2.1 제목 및 설명 입력 UI 구현
  - [ ] 2.2 제목 필수값 및 공백 입력 검증
  - [ ] 2.3 할일 등록 처리 구현
  - [ ] 2.4 등록된 할일 목록 표시
  - [ ] 2.5 추가 및 목록 표시 테스트 작성

- [ ] 3.0 할일 완료 및 삭제
  - [ ] 3.1 완료/미완료 상태 전환 구현
  - [ ] 3.2 완료 상태 시각적 표시
  - [ ] 3.3 할일 삭제 구현
  - [ ] 3.4 완료 및 삭제 테스트 작성

- [ ] 4.0 필터링
  - [ ] 4.1 전체 보기 구현
  - [ ] 4.2 진행중 보기 구현
  - [ ] 4.3 완료 보기 구현
  - [ ] 4.4 필터 상태 및 결과 테스트 작성

- [ ] 5.0 localStorage 데이터 저장
  - [ ] 5.1 초기 데이터 읽기 및 SSR 안전성 처리
  - [ ] 5.2 Todo 변경 시 localStorage 자동 저장
  - [ ] 5.3 새로고침 후 데이터 복원 확인
  - [ ] 5.4 저장 및 복원 테스트 작성

- [ ] 6.0 다크모드 지원
  - [ ] 6.1 테마 상태 및 기본 테마 정책 정의
  - [ ] 6.2 라이트/다크 테마 전환 UI 구현
  - [ ] 6.3 주요 컴포넌트의 다크 테마 스타일 적용
  - [ ] 6.4 테마 전환 테스트 및 시각 확인

- [ ] 7.0 반응형 디자인
  - [ ] 7.1 모바일 레이아웃 적용
  - [ ] 7.2 태블릿 및 데스크톱 레이아웃 적용
  - [ ] 7.3 입력, 버튼, 목록의 작은 화면 사용성 확인

- [ ] 8.0 통합 테스트 및 최종 검증
  - [ ] 8.1 핵심 기능 통합 테스트
  - [ ] 8.2 주요 사용자 시나리오 E2E 테스트 (환경이 구성된 경우)
  - [ ] 8.3 타입 검사, 린트, 빌드 수행
  - [ ] 8.4 모바일/데스크톱 수동 검증
  - [ ] 8.5 PRD 수용 기준 및 DoD 최종 확인

- [ ] 9.0 문서화 및 마무리
  - [ ] 9.1 README 실행 방법 및 기능 설명 업데이트
  - [ ] 9.2 필요 시 CHANGELOG 작성
  - [ ] 9.3 최종 Git diff 검토 및 커밋
```

번호는 Parent Task와 그 하위 Subtask를 식별하기 위한 번호입니다. `1.0`, `2.0` 등이 Epic을 의미하는 것은 아닙니다. `1.1`, `1.2`처럼 하위에 속한 작업이 실제 실행 단위입니다.

#### Subtask 실행 실습 방법

1. Copilot Chat에서 `/process-task-list`를 실행합니다.
2. `tasks/prd-todo-list.md`와 `tasks/tasks-todo-list.md`를 기준으로 첫 번째 미완료 Subtask를 찾도록 합니다.
3. AI가 제시한 작업 범위와 수정 예정 파일을 확인합니다.
4. 해당 Subtask 하나만 구현하도록 합니다.
5. 관련 테스트, 타입 검사, 린트 등 가능한 검증을 수행하게 합니다.
6. 변경 파일과 테스트 결과를 직접 검토합니다.
7. 문제가 있으면 현재 Subtask만 수정하도록 요청합니다.
8. 승인한 뒤에만 Subtask 체크박스를 `[x]`로 바꾸고 다음 Subtask로 이동합니다.

다음 Subtask를 지정하고 싶으면 같은 `/process-task-list` Skill에 다음과 같이 요청할 수 있습니다.

```text
다음 미완료 Subtask인 2.1을 진행해줘.
이번에는 2.1 작업만 수행하고, 다른 Subtask는 실행하지 마.
구현 전에 관련 파일과 완료 기준을 설명하고, 구현 및 검증 후 결과를 보고하고 승인을 기다려줘.
```

#### 2일 MVP 작업 우선순위 예시

| 구간 | 우선 작업 | 완료 목표 |
| --- | --- | --- |
| 1일차 전반 | 프로젝트 확인, Todo 타입, 추가/목록/완료/삭제 | 핵심 CRUD 동작 |
| 1일차 후반 | 필터링, localStorage 저장/복원 | 새로고침 후 데이터 유지 |
| 2일차 전반 | 다크모드, 반응형 레이아웃 | 주요 화면 대응 |
| 2일차 후반 | 테스트, 접근성 및 예외 확인, 문서화, 빌드 | MVP 검증 및 마무리 |

위 일정은 예시이며, 실제 진행은 생성된 Subtask 크기와 프로젝트 상태에 맞춰 조정합니다.

### 8.4 구현 시 주의사항
1. 기존 프로젝트 구조 유지

기존 Next.js 프로젝트의 디렉터리 구조와 코딩 스타일을 확인한 후 구현합니다.

2. localStorage 사용 시 SSR 고려

Next.js는 서버 렌더링을 사용할 수 있으므로 브라우저 전용 API인 localStorage를 서버에서 직접 호출하지 않도록 합니다.

필요하다면 Client Component와 useEffect 등을 활용하여 브라우저에서 데이터를 읽고 저장합니다.

3. 기능별 테스트 수행

각 기능을 구현할 때 관련 테스트를 작성하고 검증합니다.

4. 한 번에 하나의 Subtask만 실행

여러 Subtask를 한 번에 요청하지 않습니다.

5. 사용자 검토 및 승인

구현 결과를 확인한 후 다음 작업을 승인합니다.
## 8.5 Todo List 구현 단계별 실습 가이드

이 절은 PRD 승인과 Subtask 생성이 끝난 뒤 실제 앱을 구현하는 실습 지침입니다. 아래 단계는 Parent Task와 Subtask의 작업 순서를 설명하기 위한 것이며, 별도의 Epic이나 `/execute-task`, `/run-epic` 명령을 추가하는 것이 아닙니다. 이 실습에서 실행하는 Skill 명령은 `/process-task-list`입니다.

### Step 1. PRD와 TASKS 최종 확인

다음 파일을 열어 내용과 경로를 확인합니다.

- `tasks/prd-todo-list.md`
- `tasks/tasks-todo-list.md`

PRD에 제목/설명, 완료/미완료, 삭제, 전체/진행중/완료 필터, localStorage, 다크모드, 반응형 요구사항이 포함되어 있는지 확인합니다. TASKS에는 각 요구사항을 구현하고 검증할 Subtask가 있는지 확인합니다.

### Step 2. 첫 번째 Subtask 실행

Copilot Chat에서 다음 명령을 실행합니다.

```text
/process-task-list
```

요청 예시:

```text
PRD와 TASKS 파일을 읽고 첫 번째 미완료 Subtask를 확인해줘.
작업 범위, 선행 작업, 수정할 파일, 완료 기준을 먼저 설명해줘.
승인 없이 여러 Subtask를 한꺼번에 수행하지 말고, 이번에는 첫 번째 Subtask 하나만 진행해줘.
```

첫 번째 Subtask가 브랜치 생성이나 프로젝트 확인이라면 코드 작성이 없는 것이 정상일 수 있습니다. 실제 수행한 작업에 맞게 검증 결과를 보고하도록 합니다.

### Step 3. 할일 추가 및 목록 표시 구현

관련 Subtask를 순서대로 실행하면서 다음 동작을 확인합니다.

- 제목을 입력하고 할일을 추가할 수 있는가?
- 설명은 선택적으로 입력할 수 있는가?
- 제목이 비어 있거나 공백만 입력되면 등록이 거부되는가?
- 등록한 할일이 목록에 나타나는가?
- 여러 할일을 연속해서 추가할 수 있는가?

각 Subtask마다 `/process-task-list`를 사용하고, 한 번에 하나씩 구현 및 검증합니다.

### Step 4. 완료/미완료 및 삭제 구현

- 체크박스를 선택하면 완료 상태로 바뀌는가?
- 다시 선택 해제하면 진행중 상태로 돌아오는가?
- 완료된 항목이 시각적으로 구분되는가?
- 삭제한 항목이 목록에서 사라지는가?
- 다른 할일의 상태나 내용이 잘못 변경되지 않는가?

### Step 5. 필터링 구현

다음 세 가지 필터를 확인합니다.

| 필터 | 기대 결과 |
| --- | --- |
| 전체 | 완료 여부와 관계없이 모든 할일 표시 |
| 진행중 | 완료되지 않은 할일만 표시 |
| 완료 | 완료된 할일만 표시 |

필터를 변경해도 원본 할일 데이터가 삭제되거나 변경되지 않아야 합니다. 표시 목록만 필터링되는지 확인합니다.

### Step 6. localStorage 자동 저장

- 할일 추가, 완료 상태 변경, 삭제 후 저장 데이터가 갱신되는가?
- 페이지를 새로고침해도 데이터가 복원되는가?
- 저장된 데이터가 없거나 손상된 경우 앱이 오류로 중단되지 않는가?
- Next.js 환경에서 `window` 또는 `localStorage`를 서버 렌더링 중 직접 참조하지 않는가?

브라우저 저장소는 사용자 브라우저에만 저장됩니다. 다른 기기나 브라우저와 자동 동기화되는 기능은 이번 MVP 범위가 아닙니다.

### Step 7. 다크모드 구현

- 라이트/다크 모드 전환 컨트롤이 있는가?
- 배경, 텍스트, 입력창, 버튼, 카드 등 주요 UI에 테마가 일관되게 적용되는가?
- 두 테마 모두에서 텍스트 대비와 가독성이 확보되는가?
- 테마 선택 상태를 새로고침 후에도 유지할지 PRD에 정의되어 있는가? 정의된 정책대로 동작하는가?

### Step 8. 반응형 디자인 구현

브라우저 개발자 도구의 Device Toolbar 또는 실제 기기를 이용해 확인합니다.

- 모바일 폭에서 가로 스크롤이 불필요하게 발생하지 않는가?
- 입력창과 버튼을 터치하기 쉬운가?
- 긴 제목이나 설명이 레이아웃을 깨뜨리지 않는가?
- 태블릿 및 데스크톱에서 콘텐츠 폭과 여백이 적절한가?
- 화면 크기가 바뀌어도 주요 기능을 모두 사용할 수 있는가?

### Step 9. 최종 테스트 및 문서화

프로젝트에 실제로 설정된 스크립트를 확인한 뒤 실행합니다.

```powershell
npm test
npm run test:e2e
npm run lint
npm run build
```

위 명령은 프로젝트에 해당 스크립트가 구성된 경우에만 실행합니다. 스크립트가 없다면 임의로 성공 처리하지 말고, 사용 가능한 대체 검증 방법 또는 미실행 사유를 기록합니다.

마지막으로 README에 설치 및 실행 방법, 주요 기능, 기술 스택, 테스트 방법을 기록합니다. 필요하면 CHANGELOG에 MVP 주요 변경사항을 정리합니다.

### Step 10. 완료 보고 및 Git 커밋

모든 Subtask가 실제로 완료되고 검증되었는지 확인한 뒤 `git status`와 `git diff`로 변경사항을 검토합니다. 사용자가 승인한 변경사항만 커밋합니다.

## 9. Definition of Done 및 품질 검증
### 9.1 Subtask 완료 기준
각 Subtask를 완료 처리하기 전에 다음 항목을 확인합니다.
| 검증 항목 | 확인 내용 |
| --- | --- |
| 구현 | 요구한 기능이 구현되었는가? |
| 코드 품질 | 기존 코드 규칙을 준수하는가? |
| 타입 검사 | TypeScript 오류가 없는가? |
| 테스트 | 관련 테스트가 통과했는가? |
| 영향도 | 기존 기능에 문제가 없는가? |
| 검토 | 사용자가 구현 결과를 승인했는가? |
해당되지 않는 항목은 N/A로 표시하고 그 이유를 기록합니다.
### 9.2 프로젝트 검증 명령
실제 package.json에 등록된 명령을 확인하고 실행합니다.

TypeScript 검사가 가능하다면 다음 명령을 사용할 수 있습니다.
```powershell
npx tsc --noEmit
```


프로젝트에 해당 스크립트가 존재한다면 다음을 실행할 수 있습니다.
```powershell
npm run lint
```
npm test
```powershell
npm run build
```


테스트 커버리지나 E2E 테스트는 관련 패키지와 스크립트가 구성되어 있을 때만 실행합니다.
주의: 위 명령이 모두 실행 가능한 것은 아닙니다. 설치된 패키지와 package.json에 등록된 스크립트를 확인한 후 실행합니다. 테스트 환경이 구성되지 않았다면 테스트를 실행한 것처럼 보고하지 말고, 미실행 사유를 명시합니다.

### 9.3 검증 실패 시 처리
테스트가 실패하거나 오류가 발생한 경우 다음 절차를 따릅니다.
1. 실패 원인 확인
2. 관련 코드 분석
3. 현재 Subtask 수정
4. 재검증
5. 결과 보고
6. 사용자 승인 대기
검증되지 않은 작업을 완료 처리하지 않습니다.
## 10. 최종 통합 테스트
### 10.1 전체 기능 확인
Todo List 앱의 모든 기능이 정상적으로 동작하는지 확인합니다.
- [ ] 할일 등록
- [ ] 할일 목록 조회
- [ ] 할일 완료 처리
- [ ] 할일 미완료 처리
- [ ] 할일 삭제
- [ ] 전체 목록 필터링
- [ ] 진행 중 목록 필터링
- [ ] 완료 목록 필터링
- [ ] 브라우저 새로고침 후 데이터 유지
- [ ] 모바일 화면 확인
- [ ] 데스크톱 화면 확인
### 10.2 PRD 수용 기준 확인
tasks/prd-todo-list.md에 작성된 요구사항과 성공 기준을 다시 확인합니다.

모든 요구사항이 구현되었는지 확인하고, 누락된 요구사항이 있다면 추가 작업을 정의합니다.
### 10.3 TASKS 최종 상태 확인
tasks/tasks-todo-list.md를 열어 모든 작업의 완료 상태를 확인합니다.

예시:
# Tasks: Todo List

```markdown
## Tasks

- [x] 0.0 Create feature branch
  - [x] 0.1 Create and checkout a new branch

- [x] 1.0 프로젝트 기본 구조 구성
  - [x] 1.1 기존 프로젝트 구조 확인
  - [x] 1.2 Todo 데이터 타입 정의
  - [x] 1.3 기본 컴포넌트 구조 구성

- [x] 2.0 할일 등록 기능 구현
  - [x] 2.1 할일 입력 컴포넌트 생성
  - [x] 2.2 할일 등록 이벤트 구현
  - [x] 2.3 입력값 유효성 검사 구현
  - [x] 2.4 할일 등록 테스트 작성


```
실제 완료 여부와 일치하는지 확인해야 합니다.
## 11. Git 변경사항 관리
### 11.1 변경사항 확인
```powershell
git status
```


### 11.2 변경된 코드 확인
```powershell
git diff
```


### 11.3 Git 커밋
코드와 테스트를 검토한 후 커밋합니다. `app/page.tsx`는 예시 경로이므로 실제로 검토한 파일 경로로 바꿉니다.
```powershell
git add app/page.tsx
```
```powershell
git commit -m "feat: implement todo list with 3-file system"
```


커밋 메시지는 실제 구현 내용에 맞게 작성합니다.
### 11.4 변경 이력 관리
필요하다면 CHANGELOG.md에 주요 변경사항을 기록합니다.

예시:
# Changelog

## [1.0.0]

### Added
- Todo 등록 기능
- Todo 목록 조회 기능
- 완료 및 삭제 기능
- 상태별 필터링
- localStorage 데이터 저장

### Tests
- 기능별 테스트 수행
- 전체 기능 검증


## 12. 실습 최종 체크리스트
### 12.1 3-File System 구성
- [ ] `.github/copilot-instructions.md` 작성 및 공통 지침 확인
- [ ] create-prd.prompt.md 작성
- [ ] generate-tasks.prompt.md 작성
- [ ] process-task-list.prompt.md 작성
- [ ] 세 가지 Prompt Files 원본 작성
- [ ] 세 가지 Agent Skills 생성 및 본문 복사
- [ ] Copilot Chat에서 `/create-prd`, `/generate-tasks`, `/process-task-list` 인식 확인
- [ ] Copilot 공통 지침이 새 대화에 적용되는지 확인
### 12.2 PRD 작성
- [ ] Todo List 요구사항 입력
- [ ] AI 명확화 질문에 답변
- [ ] PRD 생성
- [ ] PRD 검토 및 승인
### 12.3 작업 분해
- [ ] Parent Task 생성
- [ ] Parent Task 검토
- [ ] Parent Task 승인
- [ ] Go 응답
- [ ] Subtask 생성
- [ ] Subtask 검토
- [ ] TASKS 최종 승인
### 12.4 AI 구현
- [ ] 첫 번째 Subtask 구현
- [ ] 구현 결과 검토
- [ ] 수정 요청 경험
- [ ] 사용자 승인
- [ ] Subtask 완료 처리
- [ ] 다음 Subtask 진행
- [ ] 전체 작업 완료
### 12.5 최종 검증
- [ ] PRD 수용 기준 확인
- [ ] 전체 기능 테스트
- [ ] 테스트 결과 확인
- [ ] Git 변경사항 확인
- [ ] Git 커밋
## 13. 실습 후 학습 정리
### 13.1 이번 실습에서 배운 내용
1. 요구사항 정의
- PRD를 통해 개발 목표와 범위를 명확하게 정의
- AI가 요구사항을 이해하도록 명확화 질문 수행
2. 작업 분해
- PRD를 Parent Task로 분해
- Parent Task를 Subtask로 세분화
- 구현 순서와 작업 의존성 관리
3. 점진적 AI 구현
- 한 번에 하나의 Subtask 실행
- 구현 결과 검증
- 사용자 승인 후 다음 작업 진행
4. 품질 관리
- Definition of Done 적용
- 테스트 기반 검증
- 실제 완료된 작업만 체크
5. 개발 이력 관리
- TASKS 문서 업데이트
- Git을 활용한 변경사항 관리
### 13.2 3-File System의 핵심 원칙
| 원칙 | 설명 |
| --- | --- |
| 먼저 정의 | 코드를 작성하기 전에 PRD 작성 |
| 먼저 계획 | PRD를 기반으로 작업 목록 작성 |
| 작게 분해 | Parent Task를 Subtask로 분해 |
| 하나씩 구현 | 한 번에 하나의 Subtask만 수행 |
| 검증 후 승인 | 구현 결과를 확인한 후 다음 작업 진행 |
| 상태 관리 | 완료된 Subtask를 즉시 표시 |
### 13.3 학생 토론 및 복습 질문
다음 질문에 답변해 봅니다.

질문 1. AI에게 기능을 한 번에 구현하도록 요청하는 것과 3-File System을 사용하는 것의 차이는 무엇인가?

질문 2. PRD를 먼저 작성해야 하는 이유는 무엇인가?

질문 3. Parent Task와 Subtask를 구분하는 이유는 무엇인가?

질문 4. Subtask 하나씩 구현하는 것이 어떤 장점이 있는가?

질문 5. AI가 작업을 완료했다고 보고했을 때 사용자가 검토해야 하는 이유는 무엇인가?

질문 6. 테스트가 실패했는데도 Subtask를 완료 처리하면 어떤 문제가 발생할 수 있는가?

질문 7. 3-File System을 실제 프로젝트에 적용할 때 가장 중요하게 고려해야 할 사항은 무엇인가?
## 14. 다음 학습 단계
이번 실습에서는 프롬프트 파일 세 개를 활용하여 AI 개발 과정을 구조화하는 방법을 학습했습니다.

다음 단계에서는 보다 체계적인 Spec-Driven Development 도구를 학습합니다.
### 14.1 GitHub Spec Kit
GitHub Spec Kit은 명세 중심의 개발 프로세스를 지원하는 도구입니다.

주요 학습 내용은 다음과 같습니다.
- 프로젝트 Constitution 정의
- 기능 Specification 작성
- Implementation Plan 생성
- Task 생성
- Task 기반 구현
참고: GitHub Spec Kit 공식 저장소
### 14.2 OpenSpec
OpenSpec은 기존 프로젝트의 변경사항을 명세와 제안 중심으로 관리하는 도구입니다.

주요 학습 내용은 다음과 같습니다.
- 기존 프로젝트의 변경사항 분석
- 변경 제안 및 명세 작성
- 설계와 작업 계획 관리
- 변경사항 검토 및 적용
참고: OpenSpec 공식 저장소
## 15. 참고 자료
- [snarktank/ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)
- [ThomasRohde/ai-dev-tasks](https://github.com/ThomasRohde/ai-dev-tasks)
- [VS Code Prompt Files 문서](https://code.visualstudio.com/docs/agent-customization/prompt-files)
- [VS Code Agent Skills 문서](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [VS Code custom instructions 문서](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [GitHub Copilot Prompt Files 문서](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files)
- [GitHub Copilot 저장소 지침 문서](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [Next.js 문서](https://nextjs.org/docs)
- [Vitest 문서](https://vitest.dev/guide/)
- [Playwright 문서](https://playwright.dev/docs/intro)
## 실습 핵심 요약
3-File System

1. create-prd
   요구사항을 정의한다.

2. generate-tasks
   Parent Task와 Subtask를 생성한다.

3. process-task-list
   Subtask를 하나씩 구현하고 검증한다.

실습에서 사용하는 명령어는 다음 세 가지입니다.

- `/create-prd`: PRD 작성
- `/generate-tasks`: Parent Task와 Subtask 생성
- `/process-task-list`: 미완료 Subtask 하나씩 구현 및 검증

이 실습은 Epic 기반 실행을 사용하지 않습니다. `/execute-task` 또는 `/run-epic`은 이 문서에서 정의한 Skill 명령이 아니므로 실행 명령으로 사용하지 않습니다.

핵심 원칙:

AI에게 모든 기능을 한 번에 구현하도록 맡기지 않는다.

요구사항을 먼저 정의하고,
작업을 작은 단위로 분해하고,
하나씩 구현하고,
검토와 승인을 거쳐 다음 작업을 진행한다.
