# OpenSpec 실습: 기존 프로젝트의 기능 변경 및 확장 관리

## 1. 실습 개요

### 1.1 실습 목표

앞선 실습에서는 다음과 같은 과정을 진행했습니다.

1. 3-File System을 활용한 요구사항 및 개발 계획 작성
2. GitHub Spec Kit을 활용한 프로젝트 원본 명세 작성
3. 작성된 명세를 기반으로 Todo List 애플리케이션 최초 구현
4. AI가 작성한 코드 및 테스트 결과 검증

이번 실습에서는 이미 개발이 완료된 Todo List 애플리케이션에 새로운 기능을 추가합니다.

이때 기존 코드를 바로 수정하는 것이 아니라 **OpenSpec을 활용하여 변경 사항을 먼저 명세로 정의하고, 이를 기반으로 AI가 코드를 수정하도록 진행합니다.**

이번 실습의 핵심은 기존 프로젝트의 기준 명세를 이해하고, 변경 사항을 체계적으로 관리하는 방법을 익히는 것입니다.

### 1.2 실습을 통해 이해할 내용

1. OpenSpec의 목적과 SDD에서의 역할
2. 기존 프로젝트와 명세 분석 방법
3. OpenSpec의 Proposal 작성
4. Delta Spec을 활용한 요구사항 변경 관리
5. Design 및 Tasks를 통한 구현 계획 수립
6. 변경 명세 검토 및 승인
7. AI Agent를 활용한 기능 구현
8. 테스트 및 기존 기능의 회귀 검증
9. Archive를 통한 변경 이력 및 기준 명세 관리

### 1.3 전체 교육 과정에서의 위치

이번 실습은 앞선 3-File System 및 GitHub Spec Kit 실습 이후에 진행합니다.

| 단계 | 활용 도구 | 주요 목적 |
|---|---|---|
| 1단계 | 3-File System | 요구사항, 설계, 작업 목록 작성 |
| 2단계 | GitHub Spec Kit | 최초 프로젝트 명세 및 구현 |
| 3단계 | OpenSpec | 기존 프로젝트의 기능 변경 및 확장 |
| 4단계 | AI Agent | 명세 기반 코드 구현 및 검증 |

전체적인 개발 흐름은 다음과 같습니다.

```text
[3-File System]
       |
       v
[GitHub Spec Kit]
       |
       v
[원본 명세 작성]
       |
       v
[최초 Todo List 구현]
       |
       v
[테스트 및 검증]
       |
       v
[OpenSpec 실습 시작]
       |
       v
[기존 프로젝트 및 명세 분석]
       |
       v
[변경 요청 정의]
       |
       v
[Proposal 작성]
       |
       v
[Delta Specs 작성]
       |
       v
[Design 및 Tasks 작성]
       |
       v
[변경 명세 검토 및 승인]
       |
       v
[AI 기반 기능 추가]
       |
       v
[테스트 및 회귀 검증]
       |
       v
[Archive]
       |
       v
[최종 명세 및 코드 정합성 확인]
```

---

## 2. OpenSpec 이해하기

### 2.1 OpenSpec이란?

OpenSpec은 기존 소프트웨어 프로젝트에 새로운 기능을 추가하거나 기존 기능을 변경할 때, 변경 내용을 명세 중심으로 관리할 수 있도록 지원하는 도구입니다.

일반적으로 AI에게 기능 추가를 요청하면 기존 코드의 구조와 동작을 충분히 검토하지 않은 채 수정이 진행될 수 있습니다.

이러한 방식은 다음과 같은 문제를 발생시킬 수 있습니다.

- 기존 기능이 의도하지 않게 변경될 수 있습니다.
- 새로운 기능과 기존 기능의 충돌이 발생할 수 있습니다.
- 요구사항과 실제 구현 내용이 달라질 수 있습니다.
- 변경 사항을 나중에 추적하기 어렵습니다.
- 테스트해야 할 항목을 놓칠 수 있습니다.

OpenSpec은 이러한 문제를 줄이기 위해 코드 수정에 앞서 변경 목적, 요구사항, 설계 및 작업 목록을 명세로 작성하도록 지원합니다.

쉽게 말하면 다음과 같습니다.

> 기존 프로그램을 수정하기 전에 무엇을 왜 변경할 것인지 먼저 정의하고, 승인된 변경 명세를 기준으로 개발하는 방식입니다.

### 2.2 OpenSpec의 주요 구성 요소

OpenSpec의 기본 변경 관리 구조는 다음과 같습니다.

| 구성 요소 | 역할 | 핵심 질문 |
|---|---|---|
| Proposal | 변경 목적과 범위 정의 | 무엇을 왜 변경하는가? |
| Specs | 변경되는 기능의 요구사항 정의 | 어떤 동작을 보장해야 하는가? |
| Design | 기술적인 구현 방향과 설계 결정 | 어떻게 구현할 것인가? |
| Tasks | 실제 개발 작업 목록 | 어떤 작업을 수행해야 하는가? |
| Archive | 완료된 변경 정리 및 기준 명세 반영 | 변경 결과를 어떻게 확정할 것인가? |

각 구성 요소의 역할을 조금 더 살펴보겠습니다.

**1. Proposal**

변경을 시작하는 이유와 변경 범위를 정의합니다.

예를 들어 Todo에 마감일 및 우선순위 기능을 추가하는 이유, 추가할 기능, 기존 기능에 미치는 영향 등을 작성합니다.

**2. Specs**

실제 기능의 동작 조건을 정의합니다.

OpenSpec에서는 기존 요구사항을 무조건 다시 작성하지 않고 변경 유형에 따라 다음과 같이 구분합니다.

- ADDED: 새로운 요구사항 추가
- MODIFIED: 기존 요구사항 변경
- REMOVED: 기존 요구사항 제거

이처럼 변경되는 부분을 중심으로 명세를 작성하는 것을 Delta Spec이라고 합니다.

**3. Design**

새로운 기능을 어떤 방식으로 구현할지 기술적인 방향을 정의합니다.

데이터 모델 변경, API 수정, 기존 데이터 호환성, 예외 처리 및 기술적인 결정 등을 포함합니다.

**4. Tasks**

실제 구현을 작은 작업 단위로 나눕니다.

각 작업은 완료 여부를 확인할 수 있도록 체크박스로 관리합니다.

**5. Archive**

변경 구현과 검증이 완료되면 변경 내용을 정리하고, 변경 명세를 OpenSpec의 기준 명세에 반영합니다.

완료된 변경은 Archive에 보관하여 변경 이력을 확인할 수 있도록 합니다.

### 2.3 Spec Kit과 OpenSpec의 역할 비교

앞선 실습에서 사용한 GitHub Spec Kit과 OpenSpec의 역할은 다음과 같습니다.

| 비교 항목 | GitHub Spec Kit | OpenSpec |
|---|---|---|
| 주요 목적 | 최초 프로젝트 개발 | 기존 프로젝트 변경 관리 |
| 활용 시점 | 프로젝트 시작 단계 | 기능 추가 및 변경 단계 |
| 주요 관심사 | 무엇을 만들 것인가? | 무엇을 변경할 것인가? |
| 명세 범위 | 프로젝트 전체 | 변경되는 기능 중심 |
| 주요 산출물 | Constitution, Spec, Plan, Tasks | Proposal, Delta Specs, Design, Tasks |
| 검증 대상 | 최초 요구사항과 구현 계획 | 변경 요구사항과 기존 기능의 일관성 |

**핵심 개념**

- Spec Kit으로 최초 프로젝트의 기준을 정의합니다.
- OpenSpec으로 기존 기준을 유지하면서 변경 사항을 관리합니다.
- AI Agent는 승인된 명세를 기반으로 코드를 구현합니다.
- 개발자는 변경 범위와 구현 결과를 검토하고 승인합니다.

---

## 3. 실습 프로젝트 소개

### 3.1 프로젝트 주제

**Todo List 관리 애플리케이션 기능 확장**

앞선 GitHub Spec Kit 실습에서 개발한 Todo List 애플리케이션을 그대로 사용합니다.

이번 실습에서는 최초 개발을 반복하지 않습니다.

이미 구현된 프로젝트에 새로운 요구사항이 발생했다고 가정하고, OpenSpec을 활용해 기능을 추가합니다.

### 3.2 기존 프로젝트 기능

현재 Todo List에는 다음 기능이 구현되어 있습니다.

| 기능 | 설명 |
|---|---|
| Todo 등록 | 새로운 할 일 추가 |
| Todo 조회 | 전체 할 일 목록 조회 |
| Todo 수정 | 제목 및 상세 내용 수정 |
| Todo 삭제 | 등록된 할 일 삭제 |
| 상태 관리 | 완료 및 미완료 상태 변경 |

기존 Todo 데이터 구조는 다음과 같습니다.

| 필드 | 설명 |
|---|---|
| id | Todo 고유 식별자 |
| title | 할 일 제목 |
| description | 상세 내용 |
| completed | 완료 여부 |
| createdAt | 등록 일시 |
| updatedAt | 수정 일시 |

### 3.3 새로운 변경 요청

기존 프로그램을 사용하던 사용자가 다음과 같이 요청했다고 가정합니다.

**사용자 요청**

"Todo를 관리할 때 마감일과 우선순위를 설정할 수 있으면 좋겠습니다. 마감일이 가까운 업무와 중요한 업무를 먼저 확인하고 싶습니다."

이를 구체적인 기능으로 정리하면 다음과 같습니다.

| 기능 | 상세 내용 |
|---|---|
| 마감일 설정 | Todo별 마감일 지정 |
| 우선순위 설정 | 높음, 보통, 낮음 지정 |
| 마감일 정렬 | 마감일이 빠른 순서로 정렬 |
| 우선순위 정렬 | 높은 우선순위부터 정렬 |

새롭게 추가되는 데이터 필드는 다음과 같습니다.

| 필드 | 설명 | 예시 |
|---|---|---|
| dueDate | 마감일 | 2027-01-10 |
| priority | 우선순위 | HIGH, MEDIUM, LOW |

기존 데이터와의 호환성을 위해 다음 사항도 고려해야 합니다.

- 기존 Todo 데이터에 마감일이 없어도 정상적으로 조회되어야 합니다.
- 기존 Todo 데이터에 우선순위가 없어도 정상적으로 조회되어야 합니다.
- 신규 Todo에는 우선순위 기본값을 적용할 수 있어야 합니다.
- 마감일이 없는 Todo도 기존처럼 관리할 수 있어야 합니다.

### 3.4 이번 실습에서 완성할 기능

최종적으로 다음 기능을 갖춘 Todo List를 완성합니다.

| 구분 | 기능 |
|---|---|
| 기존 기능 | 등록, 조회, 수정, 삭제, 상태 변경 |
| 신규 기능 | 마감일 설정 |
| 신규 기능 | 우선순위 설정 |
| 신규 기능 | 마감일 기준 정렬 |
| 신규 기능 | 우선순위 기준 정렬 |

---

## 4. 실습 환경 준비

### 4.1 사전 준비 사항

다음 개발 환경을 준비합니다.

- Git
- GitHub 계정
- Node.js 및 npm
- VS Code 또는 Cursor
- Codex 등 AI 코딩 에이전트
- GitHub Spec Kit으로 최초 개발이 완료된 Todo List 프로젝트

### 4.2 OpenSpec 설치

OpenSpec 공식 저장소:

https://github.com/Fission-AI/OpenSpec

터미널에서 다음 명령어를 실행합니다.

```bash
npm install -g @fission-ai/openspec@latest
```

설치 여부를 확인합니다.

```bash
openspec --version
```



### 4.3 기존 프로젝트에서 OpenSpec 초기화

최초 개발이 완료된 Todo List 프로젝트에 OpenSpec을 도입하여 기존 프로젝트의 기능을 분석하고, 이후 발생하는 변경 사항을 명세 기반으로 관리할 수 있도록 초기화합니다.

#### 1) 프로젝트 디렉터리 이동

최초 개발이 완료된 Todo List 프로젝트 디렉터리로 이동합니다.

```powershell
cd todo-list
```

#### 2) Git 상태 확인

OpenSpec을 초기화하기 전에 현재 프로젝트의 Git 상태를 확인합니다.

```powershell
git status
```

변경되지 않은 기준 상태를 확인하고, 필요한 경우 현재 상태를 커밋합니다.

```powershell
git add .
git commit -m "Initial Todo List project"
```

이를 통해 OpenSpec 초기화 이후 발생하는 파일 변경 사항을 기존 프로젝트 상태와 구분할 수 있습니다.

#### 3) OpenSpec 초기화 및 AI Agent 지정

프로젝트 루트 디렉터리에서 다음 명령어를 실행합니다.

```powershell
openspec init
```

OpenSpec은 초기화 과정에서 대화형 도구 선택 화면(Interactive Tool Picker)을 제공합니다.

이 화면에서 사용할 AI 코딩 에이전트를 선택할 수 있습니다.

대표적으로 다음과 같은 AI 코딩 에이전트를 지원합니다.

- GitHub Copilot
- OpenAI Codex
- Claude Code
- Cursor
- Gemini CLI

선택한 AI Agent가 인식할 수 있도록 OpenSpec Skill 및 관련 연동 파일을 설치합니다.

**① 대화형 방식으로 AI Agent 선택**

```powershell
openspec init
```

실행 후 표시되는 도구 선택 화면에서 사용할 AI Agent를 선택합니다.

**② 명령어 옵션으로 AI Agent 직접 지정**

대화형 선택 화면을 사용하지 않고 `--tools` 옵션으로 AI Agent를 직접 지정할 수도 있습니다.

GitHub Copilot 지정:

```powershell
openspec init --tools github-copilot
```

OpenAI Codex 지정:

```powershell
openspec init --tools codex
```

GitHub Copilot과 OpenAI Codex 동시 지정:

```powershell
openspec init --tools github-copilot,codex
```

여러 AI Agent를 동시에 지정하면 각 도구가 인식할 수 있는 형태로 Skill 및 연동 파일을 구성합니다.

**③ OpenSpec Skill 설치 위치 지정**

OpenSpec은 Skill을 사용자 PC에 전역으로 설치하거나 프로젝트 내부에 설치할 수 있습니다.

프로젝트 내부에 설치하려면 다음과 같이 실행합니다.

```powershell
openspec init --scope project --tools github-copilot,codex
```

사용자 PC에 전역으로 설치하려면 다음과 같이 실행합니다.

```powershell
openspec init --scope global --tools github-copilot,codex
```

두 방식의 차이는 다음과 같습니다.

| 구분 | project | global |
|---|---|---|
| 설치 위치 | 프로젝트 내부 | 사용자 홈 디렉터리 |
| 다른 프로젝트에서 사용 | 프로젝트별 설치 필요 | 공통으로 사용 가능 |
| Git 관리 | 저장소에 포함 가능 | 저장소에 포함되지 않음 |
| 팀원과 공유 | Git을 통해 공유 가능 | 각자 설치 필요 |
| 권장 사용 | 팀 공통 환경 구성 | 개인 개발 환경 구성 |

※ 일반적으로 개인 개발 환경에서는 global 방식을 사용할 수 있으며, GitHub 저장소에 Skill을 포함하여 팀원과 공유하려면 project 방식을 사용할 수 있습니다.

초기화가 완료되면 다음과 같은 메시지를 확인할 수 있습니다.

```text
OpenSpec structure created

OpenSpec Setup Complete

7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)

Getting started:
  Start your first change: /openspec-propose "your idea"
```

여기서 주요 메시지는 다음과 같습니다.

- OpenSpec structure created: 프로젝트에 OpenSpec 디렉터리 구조가 생성되었다는 의미입니다.
- 7 skills in ~/.agents/skills/: AI 코딩 에이전트가 사용할 7개의 Skill이 사용자 홈 디렉터리에 전역 설치되었다는 의미입니다.
- Config: openspec/config.yaml: OpenSpec 프로젝트 설정 파일이 생성되었다는 의미입니다.
- /openspec-propose: 새로운 변경 작업을 시작할 때 사용하는 Skill 호출 명령어입니다.

※ 7개의 Skill이 설치되었다는 메시지만으로 모든 AI Agent가 설정되었다고 판단해서는 안 됩니다. 실제로 사용할 AI Agent를 `--tools` 옵션 또는 대화형 선택 화면에서 지정해야 합니다.

#### 4) OpenSpec 디렉터리 구조 확인

초기화가 완료되면 프로젝트에 생성된 OpenSpec 디렉터리와 설정 파일을 확인합니다.

```text
todo-list/
│
├── .specify/
│   └── memory/
│       └── constitution.md
│
├── specs/
│   └── 001-todo-basic/
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
│
├── openspec/
│   ├── specs/
│   ├── changes/
│   └── config.yaml
│
├── src/
├── tests/
├── package.json
└── README.md
```

※ 위 구조는 Spec Kit과 OpenSpec을 함께 사용하는 프로젝트를 설명하기 위한 예시입니다. 실제 디렉터리와 파일 구성은 도구의 버전, 초기화 방식 및 프로젝트 설정에 따라 달라질 수 있습니다.

특히 다음 두 도구의 디렉터리 구조를 구분해야 합니다.

- Spec Kit: `.specify/`, `specs/` 등의 디렉터리를 사용합니다.
- OpenSpec: `openspec/` 디렉터리 아래에 `specs/`, `changes/`, `config.yaml` 등을 관리합니다.

두 도구를 함께 사용하면 기존 Spec Kit 산출물을 유지하면서 OpenSpec의 변경 관리 체계를 추가할 수 있습니다.

#### 5) OpenSpec Skill 설치 위치 확인

OpenSpec에서 사용하는 `/openspec-propose` 등의 명령어는 일반적인 PowerShell 명령어가 아닙니다.

OpenSpec 초기화 과정에서 설치되는 AI 에이전트용 Skill을 통해 실행됩니다.

초기화 메시지에 다음과 같이 표시되어 있습니다.

```text
7 skills in ~/.agents/skills/ for every project on this machine
```

이는 프로젝트 내부가 아니라 사용자 홈 디렉터리에 Skill이 설치되었다는 의미입니다.

Windows 환경에서는 일반적으로 다음 위치에서 확인할 수 있습니다.

```text
C:\Users\사용자명\.agents\skills\
```

Skill 디렉터리는 다음과 같은 형태로 구성됩니다.

```text
.agents/
└── skills/
    ├── openspec-propose/
    │   └── SKILL.md
    ├── openspec-explore/
    │   └── SKILL.md
    ├── openspec-apply-change/
    │   └── SKILL.md
    ├── openspec-update/
    │   └── SKILL.md
    ├── openspec-sync/
    │   └── SKILL.md
    └── openspec-archive/
        └── SKILL.md
```

각 Skill 디렉터리의 `SKILL.md` 파일에는 AI 에이전트가 수행해야 할 작업 절차와 지침이 정의되어 있습니다.

여기서 중요한 점은 Skill 파일이 AI Agent에 작업 방법을 알려주는 지침 파일이라는 것입니다.

예를 들어 `openspec-propose/SKILL.md`에는 새로운 기능을 제안할 때 필요한 변경 제안서 작성 절차가 정의되어 있습니다.

#### 6) Windows PowerShell에서 Skill 확인하기

OpenSpec 초기화 과정에서 설치된 Skill을 Windows PowerShell에서 직접 확인할 수 있습니다.

**① 설치된 Skill 목록 확인**

```powershell
Get-ChildItem "$HOME\.agents\skills"
```

**② openspec-propose 폴더 확인**

```powershell
Get-ChildItem "$HOME\.agents\skills\openspec-propose"
```

**③ 명령어의 실제 지침 확인**

```powershell
Get-Content "$HOME\.agents\skills\openspec-propose\SKILL.md"
```

이 파일을 열어보면 AI 에이전트가 새로운 변경 제안(Proposal)을 작성할 때 수행하는 작업 절차와 지침을 확인할 수 있습니다.

**④ Skill 파일의 전체 내용 확인**

```powershell
Get-Content "$HOME\.agents\skills\openspec-propose\SKILL.md" -Raw
```

※ 위 경로는 global 방식으로 설치한 경우입니다. project 방식으로 설치했다면 프로젝트 내부의 `.agents/skills/` 디렉터리에서 확인합니다.

#### 7) OpenSpec 명령어 실행 방식 이해하기

OpenSpec에서 사용하는 명령어는 크게 CLI 명령어와 AI 에이전트용 Skill 호출 명령어로 구분됩니다.

**① OpenSpec CLI 명령어**

PowerShell이나 터미널에서 직접 실행하는 명령어입니다.

| 명령어 | 역할 |
|---|---|
| `openspec init` | OpenSpec 초기화 |
| `openspec list` | 변경 작업 목록 확인 |
| `openspec show` | 변경 사항 또는 명세 확인 |
| `openspec validate` | 명세 및 변경 사항 검증 |
| `openspec archive` | 완료된 변경 사항 보관 |
| `openspec update` | 설치된 OpenSpec 지침 파일 업데이트 |

**② AI Agent Skill 호출 명령어**

AI 코딩 에이전트의 채팅창에서 실행하는 명령어입니다.

| Skill | 역할 |
|---|---|
| `openspec-propose` | 새로운 변경 제안 작성 |
| `openspec-explore` | 요구사항 및 해결 방법 탐색 |
| `openspec-apply-change` | 변경 사항 구현 |
| `openspec-update` | 변경 사항에 맞춰 산출물 업데이트 |
| `openspec-sync` | 변경 명세와 기본 명세 동기화 |
| `openspec-archive` | 완료된 변경 작업 보관 |

여기서 중요한 점은 CLI 명령어와 Skill 호출 명령어가 서로 다른 방식으로 동작한다는 것입니다.

- CLI 명령어는 PowerShell이나 터미널에서 직접 실행합니다.
- Skill 호출 명령어는 GitHub Copilot, OpenAI Codex 등의 AI 코딩 에이전트가 인식하고 실행합니다.

#### 8) GitHub Copilot과 OpenAI Codex의 Skill 호출 방식

동일한 OpenSpec Skill이라도 사용하는 AI Agent에 따라 호출 문법이 다릅니다.

**① GitHub Copilot**

GitHub Copilot의 채팅창에서 `/`를 입력하면 사용 가능한 명령어 또는 Skill을 확인할 수 있습니다.

예를 들어 Todo List 검색 기능을 추가하려면 다음과 같이 입력합니다.

```text
/openspec-propose Todo List에 할 일 검색 기능 추가
```

**② OpenAI Codex**

OpenAI Codex에서는 `$`를 사용하여 Skill을 호출합니다.

```text
$openspec-propose Todo List에 할 일 검색 기능 추가
```

또는 Codex에서 다음 명령어를 입력하여 사용 가능한 Skill 목록을 확인할 수 있습니다.

```text
/skills
```

목록에서 원하는 OpenSpec Skill을 선택하여 실행할 수도 있습니다.

**③ AI Agent별 Skill 호출 방식 비교**

| 작업 | GitHub Copilot | OpenAI Codex |
|---|---|---|
| 변경 제안 | `/openspec-propose` | `$openspec-propose` |
| 탐색 | `/openspec-explore` | `$openspec-explore` |
| 구현 | `/openspec-apply-change` | `$openspec-apply-change` |
| 명세 업데이트 | `/openspec-update` | `$openspec-update` |
| 명세 동기화 | `/openspec-sync` | `$openspec-sync` |
| 변경 사항 보관 | `/openspec-archive` | `$openspec-archive` |

※ 실제 Skill 호출 방식과 지원 여부는 사용하는 AI 코딩 에이전트 및 버전에 따라 달라질 수 있습니다. Copilot에서 Skill이 검색되지 않는 경우 IDE를 재시작하거나 `/skills reload`를 실행하여 다시 검색할 수 있습니다.

#### 9) 첫 번째 변경 제안 실행

OpenSpec 초기화와 Skill 설치가 완료되었다면 AI 코딩 에이전트의 채팅창에서 첫 번째 변경 제안을 요청합니다.

예를 들어 Todo List 프로젝트에 검색 기능을 추가하려면 다음과 같이 입력합니다.

GitHub Copilot:

```text
/openspec-propose Todo List에 할 일 검색 기능 추가
```

OpenAI Codex:

```text
$openspec-propose Todo List에 할 일 검색 기능 추가
```

AI 에이전트는 OpenSpec Skill에 정의된 지침에 따라 변경 제안서를 작성하고, 관련 명세 및 설계 문서와 작업 목록을 준비합니다.

일반적으로 변경 작업은 다음과 같은 구조로 관리됩니다.

```text
openspec/
│
├── specs/
│   └── ...
│
├── changes/
│   └── add-todo-search/
│       ├── proposal.md
│       ├── tasks.md
│       ├── design.md
│       └── specs/
│           └── ...
│
└── config.yaml
```

※ 변경 작업의 실제 파일 구성은 OpenSpec 스키마와 변경 내용에 따라 달라질 수 있습니다. 모든 변경 작업에 `design.md`가 반드시 생성되는 것은 아닙니다.

이후 변경 제안 검토, 구현, 검증 및 보관 과정을 진행하면서 기존 프로젝트의 기능을 명세 기반으로 확장할 수 있습니다.

#### 10) OpenSpec 초기화 및 실행 과정 정리

OpenSpec은 기존 프로젝트에 초기화 명령어를 실행하는 것만으로 모든 기능이 자동 구현되는 도구가 아닙니다.

OpenSpec CLI가 프로젝트 설정과 디렉터리 구조를 준비하고, AI 코딩 에이전트가 Skill에 정의된 지침을 활용하여 변경 제안, 명세 작성, 구현 및 검증 작업을 수행하는 구조입니다.

전체적인 진행 과정은 다음과 같습니다.

```text
기존 Todo List 프로젝트
        |
        v
Git 상태 확인 및 기준 커밋
        |
        v
openspec init
        |
        v
AI Agent 선택
(Copilot / Codex 등)
        |
        v
OpenSpec 디렉터리 및 설정 생성
        |
        v
AI Agent용 Skill 설치
        |
        v
/openspec-propose 또는
$openspec-propose
        |
        v
변경 제안 및 명세 작성
        |
        v
변경 사항 구현
        |
        v
테스트 및 검증
        |
        v
변경 작업 보관(Archive)
```

**핵심 정리**

1. OpenSpec은 특정 AI Agent에 종속되지 않습니다.
2. `openspec init`에서 사용할 AI Agent를 선택하거나 `--tools` 옵션으로 직접 지정할 수 있습니다.
3. Copilot과 Codex를 동시에 지정하여 동일한 OpenSpec 명세를 공유할 수 있습니다.
4. Skill은 사용자 PC에 전역 설치하거나 프로젝트 내부에 설치할 수 있습니다.
5. `SKILL.md`에는 AI Agent가 수행해야 할 작업 절차와 지침이 정의되어 있습니다.
6. AI Agent는 해당 Skill을 활용하여 변경 제안부터 구현, 검증 및 보관까지의 작업을 수행합니다.

따라서 OpenSpec은 AI Agent가 달라지더라도 동일한 명세와 변경 관리 체계를 유지할 수 있도록 지원하는 도구입니다.

**참고 자료**

- OpenSpec 공식 홈페이지: https://openspec.dev/
- OpenSpec CLI 문서: https://openspec.dev/docs/cli
- OpenSpec 프로젝트 설정: https://openspec.dev/docs/setup
- OpenSpec 지원 AI 도구: https://openspec.dev/docs/supported-tools
- OpenSpec GitHub 저장소: https://github.com/Fission-AI/OpenSpec



### 4.4 명령어 실행 위치 구분

OpenSpec에는 실행 위치가 다른 두 종류의 명령어가 있습니다.

| 구분 | 실행 위치 | 예시 |
|---|---|---|
| CLI 명령어 | 터미널 | `openspec init` |
| AI 명령어 | AI Agent 채팅창 | `/openspec-propose` |

Codex에서는 OpenSpec이 설치한 Skill에 따라 `$openspec-propose` 형태를 사용할 수 있습니다.

따라서 초기화 이후 OpenSpec이 안내하는 실제 명령어를 확인하고 사용합니다.

중요한 점은 AI 명령어를 터미널에 입력하는 것이 아니라 AI 코딩 에이전트의 대화창에 입력한다는 것입니다.

---

## 5. 실습 1단계: 기존 프로젝트 및 명세 분석

OpenSpec을 활용하기 전에 가장 먼저 해야 할 일은 기존 프로젝트를 이해하는 것입니다.

새로운 기능을 추가하기 위해서는 현재 프로그램이 어떤 구조로 동작하고 있는지 알아야 합니다.

### Step 1. 기존 프로젝트 구조 확인

터미널에서 다음 명령어를 실행합니다.

```bash
tree /A
```

주요 확인 대상은 다음과 같습니다.

- 프로젝트 디렉터리 구조
- 기존 데이터 모델
- API 및 서비스 로직
- 화면 컴포넌트
- 테스트 코드
- Spec Kit 원본 명세

### Step 2. 기존 명세 분석

AI Agent에 다음과 같이 요청합니다.

**실습 프롬프트**

```text
현재 프로젝트는 GitHub Spec Kit을 활용하여
최초 개발이 완료된 Todo List 애플리케이션입니다.

이번에는 OpenSpec을 활용하여 새로운 기능을
추가하고자 합니다.

먼저 기존 프로젝트의 명세와 코드를 분석해 주세요.

다음 항목을 확인해 주세요.

1. 프로젝트 개발 원칙(Constitution)
2. 기존 Todo 기능 명세(Specify)
3. 기술 구현 계획(Plan)
4. 기존 데이터 모델
5. API 및 주요 컴포넌트
6. 기존 테스트 코드 및 테스트 결과

각 명세에 정의된 내용과 실제 구현된 코드가
일치하는지도 확인해 주세요.

분석 결과는 다음과 같이 구분해 주세요.

- 명세와 코드가 일치하는 항목
- 명세에는 있지만 구현되지 않은 항목
- 코드에는 있지만 명세에 없는 항목
- 추가적인 확인이 필요한 항목

아직 코드는 수정하지 마세요.
OpenSpec 변경 명세도 작성하지 마세요.

먼저 현재 프로젝트의 상태를 분석하고
보고해 주세요.
```

### Step 3. 분석 결과 검토

다음 항목을 확인합니다.

- [ ] 기존 기능이 정상적으로 구현되어 있는가?
- [ ] 기존 명세와 실제 코드가 일치하는가?
- [ ] 기존 데이터 모델을 이해했는가?
- [ ] 기존 테스트 코드가 존재하는가?
- [ ] 신규 기능이 영향을 미칠 영역을 파악했는가?

**학습 포인트**

기존 시스템을 이해하지 않고 새로운 기능을 추가하면 예상하지 못한 문제가 발생할 수 있습니다.

OpenSpec을 사용하기 전에 기존 프로젝트의 기준 상태를 확인하는 것이 중요합니다.

---

## 6. 실습 2단계: OpenSpec 기준 명세 구성

### 6.1 OpenSpec의 기준 명세란?

OpenSpec은 기존 시스템의 기능을 기준 명세로 관리하고, 이후 발생하는 변경 사항을 Delta Spec으로 표현합니다.

기준 명세는 현재 시스템이 어떤 기능을 제공하는지 설명하는 문서입니다.

예를 들어 다음과 같은 내용이 포함됩니다.

- Todo 등록
- Todo 조회
- Todo 수정
- Todo 삭제
- 완료 및 미완료 상태 변경

이번 실습에서는 기존 프로젝트의 실제 동작을 기준으로 OpenSpec의 `specs/`를 구성합니다.

### 6.2 기존 Spec Kit 명세와의 관계

Spec Kit으로 작성한 원본 명세와 OpenSpec의 기준 명세는 서로 자동으로 동기화되는 것이 아닙니다.

따라서 기존 명세를 확인한 후 OpenSpec의 기준 명세를 별도로 구성해야 합니다.

AI Agent에 다음과 같이 요청합니다.

**실습 프롬프트**

```text
기존 프로젝트의 Spec Kit 명세와 실제 구현 코드를
분석한 결과를 기반으로 OpenSpec의 기준 명세를
구성해 주세요.

기존 Todo List에서 현재 제공하는 기능을
중심으로 작성해 주세요.

다음 기능을 포함합니다.

1. Todo 등록
2. Todo 조회
3. Todo 수정
4. Todo 삭제
5. Todo 완료 및 미완료 상태 변경

각 기능은 검증 가능한 요구사항과
사용자 시나리오로 작성해 주세요.

다음 사항을 준수해 주세요.

1. 실제 구현된 기능을 기준으로 작성합니다.
2. 구현되지 않은 기능을 임의로 추가하지 않습니다.
3. 기존 데이터 구조를 반영합니다.
4. 기존 기능의 동작 조건을 구체적으로 정의합니다.
5. 기존 명세와 구현 결과가 다른 부분은 별도로 보고합니다.

아직 애플리케이션 코드는 수정하지 마세요.
```

### 6.3 기준 명세 확인

OpenSpec의 기준 명세는 일반적으로 다음 위치에서 확인합니다.

```text
openspec/
└── specs/
    └── todo/
        └── spec.md
```

실제 파일명과 디렉터리 구성은 설정에 따라 달라질 수 있습니다.

확인 사항:

- [ ] 기존 Todo 기능이 모두 포함되었는가?
- [ ] 현재 구현 상태를 정확하게 반영했는가?
- [ ] 기능별 요구사항이 명확한가?
- [ ] 이후 변경 사항을 비교할 수 있는 기준이 마련되었는가?

**중요: 명세의 기준을 명확하게 정하기**

이번 교육에서는 다음과 같이 역할을 구분합니다.

| 구분 | 역할 |
|---|---|
| Spec Kit 명세 | 최초 개발 당시의 요구사항 및 설계 기록 |
| OpenSpec 기준 명세 | 현재 시스템의 기능을 관리하는 기준 |
| OpenSpec 변경 명세 | 새롭게 추가하거나 수정할 기능의 기록 |

실제 프로젝트에서는 동일한 내용을 두 곳에서 계속 수동으로 관리하면 불일치가 발생할 수 있습니다.

따라서 장기적으로는 OpenSpec의 기준 명세를 지속적인 기능 변경 관리의 기준으로 활용하고, Spec Kit 문서는 최초 개발의 근거 및 설계 기록으로 보존하는 방식을 권장합니다.

이번 실습에서는 최초 명세와 현재 기준 명세의 차이도 확인해 봅니다.

---

## 7. 실습 3단계: 새로운 변경 사항 제안(Proposal)

기존 프로젝트 분석과 기준 명세 구성이 완료되었습니다.

이제 새로운 기능을 추가하기 위한 변경 제안서를 작성합니다.

### Step 1. 변경 요청 정의

사용자의 새로운 요구사항은 다음과 같습니다.

```text
/openspec-explore

Todo를 관리할 때 마감일과 우선순위를 설정할 수 있으면 좋겠습니다.

마감일이 가까운 업무와 중요한 업무를
먼저 확인할 수 있도록 기능을 추가해 주세요.
```

요구사항을 구체적으로 정리합니다.

| 변경 항목 | 상세 내용 |
|---|---|
| 마감일 설정 | Todo별 마감일 입력 |
| 우선순위 설정 | 높음, 보통, 낮음 |
| 마감일 정렬 | 마감일 오름차순 |
| 우선순위 정렬 | 높음 → 보통 → 낮음 |

#### 1. /openspec-explore 명령어 이해하기

`/openspec-explore`는 OpenSpec에서 새로운 기능을 개발하기 전에 아이디어와 요구사항을 탐색하고 구체화하는 명령어입니다.

쉽게 말하면, AI 에이전트에게 코드를 작성시키기 전에 **"무엇을 만들 것인지, 어떤 문제가 있는지, 어떻게 구현할 것인지"**를 함께 검토하는 단계입니다.

#### 1.1. /openspec-explore의 주요 역할

| 역할 | 설명 |
|---|---|
| 요구사항 탐색 | 사용자가 원하는 기능과 목적을 파악합니다. |
| 문제 분석 | 기존 시스템의 구조와 개선이 필요한 부분을 살펴봅니다. |
| 질문 및 검토 | 불명확하거나 빠진 요구사항을 질문합니다. |
| 구현 방향 논의 | 가능한 구현 방법과 대안을 비교합니다. |
| 위험 요소 확인 | 기능 구현 시 고려해야 할 제약이나 예외 상황을 찾습니다. |

### Step 2. Proposal 작성

AI Agent 채팅창에서 다음 명령어를 실행합니다.

```text
/openspec-propose add-due-date-priority
```

Codex에서는 설치된 Skill에 따라 다음과 같이 실행할 수 있습니다.

```text
$openspec-propose
```

※ 실제 명령어는 OpenSpec 초기화 과정에서 안내된 에이전트별 형식을 따릅니다.

### 실습 프롬프트

```text
/openspec-propose add-due-date-priority

기존 Todo List 프로젝트에 다음 기능을 추가하려고 합니다.

1. Todo 마감일 설정
2. Todo 우선순위 설정
3. 마감일 기준 정렬
4. 우선순위 기준 정렬

기존 OpenSpec 기준 명세와 현재 구현 코드를
분석한 결과를 기반으로 변경 제안서를 작성해 주세요.

다음 내용을 포함해 주세요.

1. 변경이 필요한 이유
2. 추가할 기능 및 상세 요구사항
3. 변경 범위
4. 기존 기능에 미치는 영향
5. 데이터 모델 변경 사항
6. 예상되는 기술적 영향
7. 예외 상황 및 제약 사항
8. 테스트 및 검증 방향

추가로 다음 사항을 고려해 주세요.

- 마감일이 설정되지 않은 Todo의 처리 방법
- 우선순위의 기본값 설정
- 마감일이 지난 Todo의 처리 방법
- 마감일과 우선순위가 동일한 경우의 정렬 기준
- 기존 데이터와의 호환성

기존 기능을 불필요하게 수정하지 않도록
변경 범위를 최소화해 주세요.

기존 OpenSpec 명세와 충돌하거나
추가적인 의사결정이 필요한 사항이 있다면
별도로 정리해 주세요.

아직 애플리케이션 코드는 수정하지 마세요.
변경 제안 및 계획 문서만 작성해 주세요.
```


### Step 3. Proposal 검토

AI Agent가 제안서를 작성하면 Proposal에서는 다음 사항을 확인합니다.

| 검토 항목 | 확인 내용 |
|---|---|
| 변경 목적 | 왜 새로운 기능이 필요한가? |
| 변경 범위 | 어떤 기능을 추가하는가? |
| 영향 분석 | 기존 기능에 어떤 영향을 미치는가? |
| 데이터 변경 | 새로운 필드가 필요한가? |
| 호환성 | 기존 데이터는 정상적으로 유지되는가? |

**체크리스트**

- [ ] 변경 목적이 명확한가?
- [ ] 신규 기능이 구체적으로 정의되었는가?
- [ ] 기존 기능에 대한 영향이 분석되었는가?
- [ ] 변경 범위가 적절한가?
- [ ] 구현하지 않을 항목도 구분되어 있는가?

**학습 포인트**

Proposal은 단순한 기능 요청서가 아닙니다.

기존 프로젝트에서 무엇을 왜 변경할 것인지, 변경 범위가 어디까지인지 정의하는 문서입니다.

#### 1. Proposal 실행 후 생성되는 문서

`/openspec-propose add-due-date-priority`를 실행하면 일반적으로 다음과 같은 변경 폴더가 생성됩니다.

```text
openspec/
├── specs/
│   ├── todo/
│   │   └── spec.md
│   └── ...
│
└── changes/
    └── add-due-date-priority/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── todo/
                └── spec.md
```

각 문서의 역할은 다음과 같습니다.

| 문서 | 역할 |
|---|---|
| `proposal.md` | 변경 목적, 배경, 주요 변경 사항 |
| `design.md` | 기술적 설계 및 구현 방향 |
| `tasks.md` | 구현해야 할 작업 목록 |
| `specs/.../spec.md` | 기존 명세에 대한 변경 사항(Delta Spec) |

#### 2. Delta Spec은 무엇인가?

네, 생성됩니다.

Delta Spec은 기존 기준 명세(`openspec/specs/`)를 직접 수정하지 않고, 새롭게 추가하거나 변경하거나 삭제할 요구사항만 별도로 작성한 명세입니다.

Delta Spec은 세 가지 유형으로 구분됩니다.

| 구분 | 의미 | Todo 예시 |
|---|---|---|
| ADDED | 새로운 요구사항 추가 | Todo 마감일 설정 |
| MODIFIED | 기존 요구사항 변경 | Todo 정렬 방식 변경 |
| REMOVED | 기존 요구사항 제거 | 기존 정렬 기능 제거 |

예를 들어 다음과 같은 Delta Spec이 만들어질 수 있습니다.

**파일 경로**

`openspec/changes/add-due-date-priority/specs/todo/spec.md`

```markdown
# Spec Delta

## ADDED Requirements

### Requirement: Todo 마감일 설정

사용자는 Todo에 마감일을 설정할 수 있어야 한다.

#### Scenario: 마감일 설정

- WHEN 사용자가 Todo의 마감일을 입력하면
- THEN 해당 Todo에 마감일이 저장되어야 한다.

### Requirement: Todo 우선순위 설정

사용자는 Todo의 우선순위를 설정할 수 있어야 한다.

#### Scenario: 우선순위 설정

- WHEN 사용자가 우선순위를 선택하면
- THEN 선택한 우선순위가 저장되어야 한다.

### Requirement: Todo 정렬

사용자는 마감일과 우선순위를 기준으로
Todo 목록을 정렬할 수 있어야 한다.
```

※ 실제 명세에서는 동일한 ADDED Requirements 제목을 중복 작성하지 않고 하나의 섹션으로 합치는 것이 좋습니다.

#### 3. 기존 기준 명세는 언제 변경될까?

여기가 가장 중요한 부분입니다.

**Proposal 단계**

```text
openspec/specs/todo/spec.md
기존 기준 명세
현재 시스템의 동작을 정의

변경 제안 및 Delta Spec 작성

openspec/changes/add-due-date-priority/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
    └── todo/
        └── spec.md
변경 제안 문서

구현 및 검증 완료 후 Archive

openspec/specs/todo/spec.md
업데이트된 기준 명세
Delta Spec의 변경 사항이 기존 기준 명세에 반영됨
```

즉, Proposal 단계에서는 기존 기준 명세를 직접 변경하지 않습니다.

이후 구현과 검증을 마치고 Archive를 수행하면 Delta Spec의 변경 사항이 기존 기준 명세에 병합됩니다.


Proposal 단계에서는 기존 기준 명세를 수정하지 않습니다. 변경 사항을 Delta Spec으로 별도 작성하고, 구현과 검증이 완료된 후 Archive 단계에서 기존 기준 명세에 반영합니다.


---

## 8. 실습 4단계: Delta Spec 작성 및 검토

### 8.1 Delta Spec이란?

Delta Spec은 기존 기준 명세에서 변경되는 부분만 표현하는 방식입니다.

기존 명세 전체를 다시 작성하는 것이 아니라 새로운 기능의 추가, 기존 기능의 수정 또는 제거 내용을 구분하여 작성합니다.

| 구분 | 의미 | 사용 사례 |
|---|---|---|
| ADDED | 신규 요구사항 추가 | 마감일 설정 기능 |
| MODIFIED | 기존 요구사항 변경 | Todo 등록 시 입력 항목 변경 |
| REMOVED | 기존 요구사항 제거 | 기존 기능 제거 |

이번 실습에서는 주로 ADDED를 사용합니다.

### 8.2 변경 Spec 작성

`/openspec-propose`가 Proposal과 관련 계획 산출물을 함께 작성합니다.

따라서 별도의 `/openspec-propose` 명령이 반드시 필요한 것은 아닙니다.

생성된 변경 문서 중 `specs/`에 해당하는 내용을 확인하고 부족한 부분을 보완합니다.

**실습 프롬프트**

```text
작성된 변경 제안서를 기반으로
마감일 및 우선순위 기능의 상세 요구사항을
Delta Spec 형식으로 작성해 주세요.

다음 요구사항을 포함해 주세요.

[마감일]

1. Todo별 마감일을 지정할 수 있어야 합니다.
2. 마감일은 날짜 형식으로 관리해야 합니다.
3. 마감일은 선택 입력 항목이어야 합니다.
4. 마감일이 없는 Todo도 정상적으로 관리할 수 있어야 합니다.

[우선순위]

5. 우선순위는 높음, 보통, 낮음으로 구분합니다.
6. 신규 Todo의 기본 우선순위는 보통으로 설정합니다.
7. 기존 데이터에 우선순위가 없는 경우에도 정상적으로 조회되어야 합니다.

[정렬]

8. 마감일이 빠른 순서로 정렬할 수 있어야 합니다.
9. 우선순위가 높은 순서로 정렬할 수 있어야 합니다.
10. 마감일이 없는 Todo의 정렬 기준도 명확하게 정의합니다.

[기존 기능 호환성]

11. 기존 Todo 등록 기능이 정상적으로 동작해야 합니다.
12. 기존 Todo 수정 기능이 정상적으로 동작해야 합니다.
13. 기존 Todo 조회 및 삭제 기능을 유지해야 합니다.

각 요구사항을 검증 가능한 시나리오로 작성해 주세요.

기존 기준 명세와 비교하여
ADDED, MODIFIED, REMOVED를 적절하게 구분해 주세요.

아직 애플리케이션 코드는 수정하지 마세요.
```

### 8.3 Delta Spec 검토

다음 사항을 확인합니다.

- [ ] 신규 기능이 ADDED로 구분되었는가?
- [ ] 기존 기능의 변경이 필요한 경우 MODIFIED로 구분되었는가?
- [ ] 변경하지 않는 기존 기능은 불필요하게 수정하지 않았는가?
- [ ] 마감일이 없는 경우의 동작이 정의되었는가?
- [ ] 우선순위 기본값이 정의되었는가?
- [ ] 기존 데이터와의 호환성이 정의되었는가?
- [ ] 테스트 가능한 시나리오가 포함되었는가?

**학습 포인트**

Delta Spec의 핵심은 기존 명세 전체를 다시 작성하지 않는 것입니다.

변경되는 부분을 명확하게 구분하면 기존 기능에 대한 영향과 변경 범위를 쉽게 파악할 수 있습니다.

---

## 9. 실습 5단계: Design 및 Tasks 작성

### 9.1 Design 작성

Delta Spec에서 무엇을 변경할 것인지 정의했다면, 이제 어떻게 구현할 것인지 결정합니다.

Design에는 다음 내용을 포함할 수 있습니다.

- 데이터 모델 변경
- API 변경
- 데이터 저장 방식
- 기존 데이터 호환성
- 정렬 처리 방식
- 화면 컴포넌트 변경
- 테스트 전략

**실습 프롬프트**

```text
작성된 변경 Proposal과 Delta Spec을 기반으로
기술적인 구현 설계(Design)를 작성해 주세요.

다음 내용을 포함해 주세요.

1. 기존 데이터 모델 변경 사항
2. dueDate 필드 추가 방식
3. priority 필드 추가 방식
4. 기존 데이터의 기본값 처리
5. API 변경 사항
6. Frontend 화면 변경 사항
7. 마감일 정렬 로직
8. 우선순위 정렬 로직
9. 기존 기능과의 호환성
10. 신규 기능 및 회귀 테스트 전략

기존 프로젝트의 기술 구조를 최대한 유지해 주세요.

불필요한 기술 변경이나 구조 변경은 피하고
기존 코드에 미치는 영향을 최소화해 주세요.

아직 코드는 수정하지 마세요.
```

### 9.2 Tasks 작성

Design이 완료되면 실제 구현을 위한 작업 목록을 작성합니다.

**실습 프롬프트**

```text
작성된 Proposal, Delta Spec 및 Design을 기반으로
실제 개발 작업 목록을 작성해 주세요.

다음 작업을 고려해 주세요.

1. Todo 데이터 모델 변경
2. dueDate 필드 추가
3. priority 필드 추가
4. 기존 데이터 기본값 처리
5. 데이터 저장 로직 수정
6. Todo 등록 및 수정 기능 변경
7. 마감일 정렬 기능 구현
8. 우선순위 정렬 기능 구현
9. Frontend 입력 화면 수정
10. 기존 기능과의 호환성 확인
11. 신규 기능 단위 테스트
12. 기존 기능 회귀 테스트

작업은 독립적으로 실행하고 검증할 수 있도록
작은 단위로 나눠 주세요.

각 작업에는 체크박스를 포함해 주세요.

각 작업이 어떤 요구사항과 연결되는지도
확인할 수 있도록 작성해 주세요.

아직 실제 코드는 수정하지 마세요.
```

### 9.3 변경 명세 전체 검토

이제 구현에 들어가기 전에 작성된 산출물을 검토합니다.

| 검토 대상 | 주요 확인 내용 |
|---|---|
| Proposal | 변경 목적과 범위가 적절한가? |
| Delta Specs | 신규 및 수정 요구사항이 명확한가? |
| Design | 기술적인 구현 방법이 적절한가? |
| Tasks | 모든 요구사항이 작업 목록에 반영되었는가? |
| 기존 기준 명세 | 기존 기능과 충돌하지 않는가? |
| 데이터 모델 | 기존 데이터 호환성이 확보되는가? |
| 테스트 | 신규 기능과 기존 기능 모두 검증 가능한가? |

최종 체크리스트:

- [ ] 변경 목적과 범위가 명확한가?
- [ ] 요구사항이 구체적으로 작성되었는가?
- [ ] 기술적인 구현 방법이 정의되었는가?
- [ ] 작업 목록이 충분히 구체적인가?
- [ ] 기존 기능에 대한 영향이 검토되었는가?
- [ ] 테스트 기준이 정의되었는가?
- [ ] 구현하지 않을 사항이 명확한가?

**중요**

명세가 작성되었다고 바로 구현을 시작하면 안 됩니다.

개발자가 변경 범위와 요구사항을 검토하고 승인한 후 구현해야 합니다.

---

## 10. 실습 6단계: OpenSpec을 활용한 기능 구현

변경 명세 검토가 완료되었다면 이제 실제 코드를 수정합니다.

### Step 1. 변경 명세 기반 구현

AI Agent 채팅창에서 다음 명령어를 실행합니다.

```text
/openspec-apply-change
```

Codex에서는 설치된 Skill에 맞춰 `$openspec-apply`를 사용할 수 있습니다.

**실습 프롬프트**

```text
/openspec-apply-change

승인된 OpenSpec 변경 명세를 기준으로
Todo 마감일 및 우선순위 기능을 구현해 주세요.

다음 사항을 반드시 준수해 주세요.

1. 기존 Todo 기능을 유지합니다.
2. 변경 명세에 정의된 내용만 구현합니다.
3. 기존 데이터와의 호환성을 유지합니다.
4. Tasks의 작업 순서에 따라 구현합니다.
5. 각 작업 완료 후 체크 상태를 업데이트합니다.
6. 신규 기능에 대한 테스트를 작성합니다.
7. 기존 기능에 대한 회귀 테스트를 수행합니다.
8. 명세와 다른 구현이 필요한 경우 임의로 변경하지 말고 먼저 보고합니다.

구현이 완료되면 다음 내용을 보고해 주세요.

- 변경된 파일 목록
- 신규 구현 기능
- 기존 코드 변경 내용
- 테스트 실행 결과
- 기존 기능 영향 여부
- 해결되지 않은 문제

승인된 변경 범위를 벗어나는 기능은
추가하지 마세요.
```

### Step 2. 구현 과정 확인

AI Agent가 작업을 수행하는 동안 다음 사항을 확인합니다.

- 기존 코드 구조를 유지하고 있는가?
- 변경 명세에 정의된 작업을 수행하고 있는가?
- 불필요한 파일을 수정하지 않는가?
- 기존 데이터에 대한 호환성을 고려하고 있는가?
- 테스트 코드도 함께 작성하고 있는가?

### Step 3. 신규 기능 테스트

다음 테스트를 수행합니다.

| 테스트 항목 | 기대 결과 |
|---|---|
| 마감일 설정 | Todo에 마감일 저장 |
| 우선순위 설정 | 높음, 보통, 낮음 저장 |
| 기본 우선순위 | 보통으로 설정 |
| 마감일 정렬 | 마감일 오름차순 |
| 우선순위 정렬 | 높음 → 보통 → 낮음 |
| 마감일 미설정 | 오류 없이 처리 |
| 기존 Todo 조회 | 기존 데이터 정상 조회 |
| 기존 Todo 수정 | 기존 수정 기능 정상 동작 |
| 기존 Todo 삭제 | 기존 삭제 기능 정상 동작 |
| 완료 상태 변경 | 기존 기능 정상 동작 |

### Step 4. 회귀 테스트

신규 기능만 정상적으로 동작한다고 해서 개발이 완료된 것은 아닙니다.

새로운 기능을 추가하면서 기존 기능이 정상적으로 유지되는지도 확인해야 합니다.

회귀 테스트는 변경으로 인해 기존에 정상적으로 동작하던 기능에 문제가 발생하지 않았는지 검증하는 과정입니다.

다음 항목을 확인합니다.

- [ ] 기존 Todo 등록
- [ ] 기존 Todo 조회
- [ ] 기존 Todo 수정
- [ ] 기존 Todo 삭제
- [ ] 완료 및 미완료 상태 변경
- [ ] 기존 데이터 정상 조회
- [ ] 신규 마감일 기능
- [ ] 신규 우선순위 기능
- [ ] 신규 정렬 기능

**학습 포인트**

AI가 구현을 완료했다고 보고하는 것과 실제 테스트가 통과하는 것은 서로 다른 개념입니다.

개발자는 테스트 결과를 직접 확인하고 구현 내용이 명세에 부합하는지 검증해야 합니다.

---


## 11. 실습 7단계: 변경 사항 검증 및 Archive

### 11.1 구현 결과와 명세 비교

구현이 완료되면 실제 코드가 변경 명세와 일치하는지 확인합니다.

OpenSpec 2.0에서는 `openspec-verify-change` Skill을 활용하여 구현 결과를 검증할 수 있습니다.

**검증 명령어**

특정 변경 사항을 검증하려면 변경 이름을 지정합니다.

```text
/openspec-verify-change add-due-date-priority
```

OpenSpec Verify는 다음 세 가지 관점에서 구현 결과를 검증합니다.

| 검증 항목 | 확인 내용 |
|---|---|
| Completeness (완전성) | Tasks의 모든 작업이 완료되었는가? 모든 Requirement와 Scenario가 구현되었는가? |
| Correctness (정확성) | 실제 구현이 Spec의 요구사항과 일치하는가? 예외 상황도 처리하는가? |
| Coherence (일관성) | Design에 정의된 설계 방향과 실제 코드 구조가 일치하는가? |

검증 결과는 다음과 같이 구분하여 확인합니다.

- CRITICAL: 반드시 해결해야 할 심각한 문제
- WARNING: 추가 확인이나 개선이 필요한 문제
- SUGGESTION: 개선을 권장하는 사항

**실습 프롬프트**

아래 명령어와 프롬프트를 함께 입력하여 실행합니다.

```text
/openspec-verify-change add-due-date-priority

OpenSpec 변경 명세와 실제 구현 결과를 비교해 주세요.

다음 항목을 확인해 주세요.

1. Proposal에 정의된 변경 사항이 구현되었는가?
2. Delta Spec의 모든 요구사항이 구현되었는가?
3. 각 Scenario의 동작 조건과 결과가 구현되었는가?
4. Design에 정의된 구조를 준수했는가?
5. Tasks의 모든 작업이 완료되었는가?
6. 신규 기능 테스트가 통과했는가?
7. 기존 기능의 회귀 테스트가 통과했는가?
8. 기존 데이터와의 호환성이 유지되는가?

검증 결과를 다음과 같이 구분해 주세요.

- 정상 구현
- 일부 구현
- 미구현
- 추가 검증 필요

문제가 있다면 해당 명세와 관련된
파일 및 테스트 결과를 함께 보고해 주세요.

아직 추가 코드를 수정하지 말고
검증 결과만 보고해 주세요.
```

※ `openspec-verify-change`는 확장 워크플로에 포함된 Skill입니다. 기본 프로파일에서 사용할 수 없다면 터미널에서 `openspec config profile`로 확장 워크플로를 활성화한 후 `openspec update`를 실행해야 합니다.

### 11.2 문제 수정

검증 결과 문제가 발견되면 해당 내용을 수정합니다.

수정 범위가 기존 변경 명세와 달라진다면 OpenSpec의 변경 문서를 먼저 업데이트합니다.

OpenSpec 2.0에서는 `openspec-update-change` Skill을 사용합니다.

**실행 명령어**

```text
/openspec-update-change add-due-date-priority
```

**실습 프롬프트**

```text
/openspec-update-change add-due-date-priority

검증 과정에서 발견된 문제를 반영하여
현재 변경 문서를 업데이트해 주세요.

다음 항목을 확인해 주세요.

1. 기존 Proposal의 변경 목적과 범위가 적절한가?
2. Delta Spec에 누락되거나 수정해야 할 요구사항이 있는가?
3. Design에 변경된 구현 방향이 반영되었는가?
4. Tasks에 추가하거나 수정해야 할 작업이 있는가?
5. 각 문서 간 내용이 서로 일치하는가?

기존 변경 목적과 범위를 불필요하게 확대하지 말고,
필요한 부분만 수정해 주세요.

문서 업데이트가 완료되면 변경된 내용을 보고해 주세요.
```

변경 문서를 수정한 후에는 필요한 구현과 테스트를 다시 진행합니다.

### 11.3 Archive 수행

모든 구현과 검증이 완료되면 변경 사항을 Archive합니다.

OpenSpec 2.0에서는 `openspec-archive-change` Skill을 사용합니다.

**실행 명령어**

```text
/openspec-archive-change add-due-date-priority
```

**실습 프롬프트**

아래 명령어와 프롬프트를 함께 입력하여 실행합니다.

```text
/openspec-archive-change add-due-date-priority

add-due-date-priority 변경 사항을 Archive 해 주세요.

다음 항목을 확인하고 진행해 주세요.

1. Proposal, Design, Tasks 문서가 정상적으로 작성되었는가?
2. Tasks의 모든 작업이 완료되었는가?
3. Delta Spec의 모든 요구사항이 구현되었는가?
4. 변경 사항에 대한 검증이 완료되었는가?
5. Delta Spec을 기존 기준 Spec에 반영해야 하는가?

위 항목을 확인한 후 다음 작업을 수행해 주세요.

- Delta Spec의 변경 사항을 기존 기준 Spec에 반영해 주세요.
- 변경 작업을 Archive 디렉터리로 이동해 주세요.
- 기존 변경 문서와 구현 결과가 보존되도록 해 주세요.
- Archive 완료 결과를 보고해 주세요.

필수 검증 항목이 충족되지 않았다면
Archive를 진행하지 말고 문제를 먼저 보고해 주세요.
```

Archive는 완료된 변경을 정리하고 Delta Spec을 OpenSpec의 기준 명세에 반영하는 과정입니다.

### 11.4 Archive 이후 확인

Archive가 완료되면 변경 사항이 기준 명세에 정상적으로 반영되었는지 확인합니다.

**Archive 이후 디렉터리 구조**

일반적인 구조는 다음과 같습니다.

```text
openspec/
│
├── specs/
│   └── todo/
│       └── spec.md
│
└── changes/
    └── archive/
        └── 2026xxxx-add-due-date-priority/
            ├── proposal.md
            ├── design.md
            ├── tasks.md
            └── specs/
                └── todo/
                    └── spec.md
```

※ 실제 구조와 날짜 형식은 OpenSpec 버전 및 설정에 따라 다를 수 있습니다.

**확인 사항**

- [ ] 변경 작업이 Archive되었는가?
- [ ] 변경 명세가 기준 명세에 반영되었는가?
- [ ] 완료된 변경 이력을 확인할 수 있는가?
- [ ] 실제 코드와 최신 기준 명세가 일치하는가?
- [ ] 최종 테스트가 통과했는가?

**학습 포인트**

OpenSpec의 Verify는 구현 결과가 명세와 일치하는지 확인하는 단계이며, Update는 검증 결과에 따라 변경 문서를 수정하는 단계입니다.

Archive는 구현과 검증이 완료된 변경 사항을 정리하고 Delta Spec을 기준 Spec에 반영하는 단계입니다.

따라서 전체 작업 흐름은 다음과 같습니다.

```text
/openspec-apply-change add-due-date-priority
       ↓
/openspec-verify-change add-due-date-priority
       ↓
문제 발견
       ↓
/openspec-update-change add-due-date-priority
       ↓
변경 명세 수정
       ↓
필요한 코드 수정 및 테스트
       ↓
/openspec-verify-change add-due-date-priority
       ↓
/openspec-archive-change add-due-date-priority
       ↓
기준 Spec 및 Archive 결과 확인
```

※ OpenSpec 2.0에서는 기존 `/opsx:*` 명령어 대신 Skill 이름을 사용합니다. Verify는 확장 워크플로에 포함되어 있으므로 사용 전에 설치 및 활성화 여부를 확인해야 합니다.



## 12. 최종 프로젝트 디렉터리 구조

이번 실습이 완료되면 다음과 같은 구조를 갖게 됩니다.

```text
todo-list/
│
├── .specify/
│   └── memory/
│       └── constitution.md
│
├── specs/
│   └── 001-todo-basic/
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
│
├── openspec/
│   │
│   ├── specs/
│   │   └── todo/
│   │       └── spec.md
│   │
│   ├── changes/
│   │   └── archive/
│   │       └── 2026xxxx-add-due-date-priority/
│   │           ├── proposal.md
│   │           ├── design.md
│   │           ├── tasks.md
│   │           └── specs/
│   │               └── todo/
│   │                   └── spec.md
│   │
│   └── config.yaml
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── models/
│
├── tests/
│
├── package.json
└── README.md
```

※ 교육용 예시이며 실제 파일 구조는 프로젝트와 OpenSpec 설정에 따라 달라질 수 있습니다.

---

## 13. 실습 결과 비교

이번 실습을 통해 일반적인 AI 코딩 방식과 OpenSpec을 활용한 SDD 방식의 차이를 확인할 수 있습니다.

| 구분 | 일반적인 AI 코딩 | OpenSpec 활용 |
|---|---|---|
| 변경 요청 | 자연어로 바로 수정 요청 | 변경 목적과 범위 정의 |
| 기존 기능 분석 | AI 대화에 의존할 수 있음 | 기준 명세와 코드 분석 |
| 요구사항 관리 | 대화 내용 중심 | Delta Spec 문서 관리 |
| 구현 계획 | AI가 즉흥적으로 결정할 수 있음 | Design 및 Tasks 작성 |
| 코드 수정 | 바로 구현 | 명세 검토 후 구현 |
| 테스트 | 기능 중심 확인 | 명세 및 회귀 테스트 |
| 변경 이력 | 별도 관리 필요 | Archive로 관리 |
| 기준 명세 | 수동으로 갱신 필요 | 변경 명세를 기준 명세에 반영 |

---

## 14. 교육생 실습 체크리스트

### OpenSpec 환경 구성

- [ ] 기존 Todo List 프로젝트 확인
- [ ] OpenSpec 설치
- [ ] OpenSpec 초기화
- [ ] AI Agent 명령어 확인

### 기존 프로젝트 분석

- [ ] Spec Kit 원본 명세 확인
- [ ] 기존 소스 코드 분석
- [ ] 기존 데이터 모델 확인
- [ ] 기존 테스트 코드 확인
- [ ] OpenSpec 기준 명세 구성

### 변경 명세 작성

- [ ] 변경 요청 정의
- [ ] Proposal 작성
- [ ] Delta Spec 작성
- [ ] Design 작성
- [ ] Tasks 작성
- [ ] 기존 명세와의 일관성 검토
- [ ] 변경 범위 승인

### 기능 구현 및 검증

- [ ] 마감일 기능 구현
- [ ] 우선순위 기능 구현
- [ ] 마감일 정렬 구현
- [ ] 우선순위 정렬 구현
- [ ] 신규 기능 테스트
- [ ] 기존 기능 회귀 테스트
- [ ] 명세와 구현 결과 비교

### 변경 사항 정리

- [ ] 변경 명세 검증
- [ ] OpenSpec Archive
- [ ] 기준 명세 반영 확인
- [ ] 실제 코드와 기준 명세 정합성 확인
- [ ] 최종 테스트 결과 확인

---

## 15. 실습 마무리 및 토론

실습이 끝나면 다음 질문을 생각해 봅시다.

**질문 1.**

기존 프로젝트의 코드를 분석하지 않고 바로 새로운 기능을 추가했다면 어떤 문제가 발생할 수 있을까요?

**질문 2.**

기존 명세 전체를 다시 작성하는 것과 Delta Spec으로 변경 사항만 정의하는 것은 어떤 차이가 있을까요?

**질문 3.**

AI가 Proposal, Specs, Design, Tasks를 작성했다면 개발자는 어떤 내용을 검토해야 할까요?

**질문 4.**

변경 명세를 검토하지 않고 바로 코드를 수정하면 어떤 문제가 발생할 수 있을까요?

**질문 5.**

새로운 기능을 추가한 이후 기존 기능에 대한 회귀 테스트가 필요한 이유는 무엇일까요?

**질문 6.**

Archive 이후 OpenSpec의 기준 명세를 갱신하지 않으면 어떤 문제가 발생할까요?

**질문 7.**

실제 기업 프로젝트에서 OpenSpec을 적용한다면 어떤 업무에 가장 효과적일까요?

---

## 16. 최종 정리

이번 실습에서 가장 중요한 것은 OpenSpec의 명령어를 외우는 것이 아닙니다.

기존 시스템의 기능을 이해하고, 변경 사항을 명세로 정의한 다음, 이를 기반으로 안전하게 소프트웨어를 변경하는 방법을 이해하는 것입니다.

핵심 내용을 정리하면 다음과 같습니다.

- **3-File System**은 요구사항, 설계, 작업 목록을 구조화하는 기본 방법입니다.
- **GitHub Spec Kit**은 최초 프로젝트의 요구사항과 개발 계획을 정의합니다.
- **OpenSpec**은 기존 프로젝트의 기능 변경과 확장을 명세 중심으로 관리합니다.
- **AI Agent**는 승인된 명세를 기반으로 코드를 구현하고 테스트합니다.
- **개발자**는 변경 범위를 결정하고 명세와 구현 결과를 검토합니다.

SDD의 핵심은 AI가 코드를 얼마나 빠르게 작성하는지가 아닙니다.

정의된 명세를 기준으로 소프트웨어를 지속적으로 개발하고, 변경 사항을 추적하며, 기존 기능의 품질을 유지할 수 있는지가 중요합니다.

> 최초 개발은 Spec Kit으로 기준을 만들고, 지속적인 변경은 OpenSpec으로 관리합니다.
>
> 개발자는 무엇을 변경할 것인지 정의하고, AI는 승인된 명세를 기반으로 구현하며, 개발자는 결과가 명세에 부합하는지 검증합니다.

---

## 참고 자료

- GitHub Spec Kit: https://github.com/github/spec-kit
- OpenSpec GitHub: https://github.com/Fission-AI/OpenSpec
- OpenSpec 공식 문서: https://github.com/Fission-AI/OpenSpec/tree/main/docs
- OpenSpec 명령어 안내: https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md
- OpenSpec 작업 흐름: https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md
