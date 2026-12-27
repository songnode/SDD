# 5강. OpenSpec 2.x Skills 기반 변경 중심 Spec-Driven Development

> **강의 위치**: Spec-Driven Development 과정 5강  
> **학습 주제**: OpenSpec 2.x의 Skills 기반 워크플로, 변경 명세, 설계, 구현 및 기준 명세 관리  
> **자료 기준일**: 2026년 12월 28일  
> **공식 저장소**: https://github.com/Fission-AI/OpenSpec  
> **공식 문서**: https://openspec.dev/docs

---

## 강의 소개

4강에서는 GitHub Spec Kit을 사용하여 Todo List 프로젝트의 요구사항을 정의하고, 설계와 작업 계획을 만든 뒤 AI 코딩 에이전트로 구현하는 방법을 학습했습니다.

5강에서는 이미 만들어진 Todo List를 계속 발전시키는 방법을 학습합니다.

실제 소프트웨어는 한 번 개발하고 끝나지 않습니다. 마감일을 추가하거나, 우선순위를 변경하거나, 사용하지 않는 기능을 제거하는 등 지속적인 변경이 발생합니다. 이때 코드만 수정하면 기존 요구사항과 실제 동작 사이에 차이가 생길 수 있습니다.

**OpenSpec은 변경 요청을 별도의 Change로 관리하고, 변경할 동작을 명세한 다음, 설계·작업 계획·구현·검증·기준 명세 반영까지 연결하는 도구입니다.**

이번 강의는 OpenSpec 2.x의 중요한 변화인 **Skills 기반 워크플로**를 기준으로 설명합니다.

> **핵심 메시지**  
> Spec Kit으로 처음 만들 기능을 명세하고 구현했다면, OpenSpec으로는 이미 만들어진 시스템의 변경을 명세하고 관리할 수 있습니다.

### 목차

1. 학습 목표와 4강의 연결
2. OpenSpec이란?
3. Spec Kit과 OpenSpec 비교
4. OpenSpec 2.x의 핵심 변화: Skills 기반 워크플로
5. 핵심 개념과 산출물
6. 설치와 프로젝트 초기화
7. 폴더 구조 이해
8. OpenSpec 2.x 전체 워크플로
9. 핵심 Skill과 CLI 명령어
10. 실습 준비: 기존 Todo List 분석
11. 실습 1: 마감일 기능 변경 제안
12. Delta Spec 이해하기
13. 실습 2: Design 작성하기
14. 실습 3: Tasks 작성 및 검토
15. 실습 4: 코드 구현과 테스트
16. 기준 명세 동기화와 Archive
17. 자주 발생하는 혼동과 해결 방법
18. 팀 협업과 변경 관리 원칙
19. 핵심 정리 및 명령어 요약
20. 실습 체크리스트
21. 참고 자료

---

## 1. 학습 목표와 4강의 연결

### 1.1 학습 목표

| 영역 | 학습 목표 |
|---|---|
| 개념 | OpenSpec이 해결하려는 문제와 변경 중심 SDD를 설명할 수 있습니다. |
| 버전 이해 | OpenSpec 2.x에서 Skills 기반으로 동작하는 방식을 이해할 수 있습니다. |
| 구조 | `specs/`, `changes/`, `archive/`의 역할을 구분할 수 있습니다. |
| 명세 | Proposal과 Delta Spec을 작성하고 변경 범위를 설명할 수 있습니다. |
| 설계 | 기존 코드 구조를 분석하여 `design.md`를 작성할 수 있습니다. |
| 계획 | 설계를 실행 가능한 `tasks.md`로 분해할 수 있습니다. |
| 구현 | 검토한 작업 목록을 바탕으로 AI 코딩 에이전트가 구현하도록 할 수 있습니다. |
| 관리 | 구현된 변경을 기준 명세에 반영하고 Archive할 수 있습니다. |

### 1.2 4강과 5강의 연결

| 구분 | 4강: GitHub Spec Kit | 5강: OpenSpec |
|---|---|---|
| 중심 질문 | 무엇을 만들 것인가? | 이미 있는 시스템을 어떻게 바꿀 것인가? |
| 주요 관점 | 신규 프로젝트 또는 기능의 명세와 구현 | 기존 시스템의 변경 제안과 이력 관리 |
| 주요 산출물 | Constitution, Spec, Plan, Tasks 등 | Proposal, Delta Spec, Design, Tasks |
| 관리 단위 | 프로젝트와 기능 개발 흐름 | Change 단위의 변경 흐름 |
| 결과 | 명세를 바탕으로 만들어진 기능 | 변경 내용이 반영된 최신 기준 명세 |

두 도구의 활용 범위가 완전히 나뉘는 것은 아닙니다. Spec Kit도 기존 프로젝트의 기능 개발에 사용할 수 있고, OpenSpec도 새로운 기능을 다룰 수 있습니다. 교육에서는 다음과 같이 구분하면 이해하기 쉽습니다.

- **Spec Kit**: 명세를 바탕으로 프로젝트나 기능을 개발하는 흐름을 학습합니다.
- **OpenSpec**: 이미 존재하는 기능을 기준으로 변경 내용을 분리하고 추적하는 흐름을 학습합니다.

### 1.3 4강에서 만든 Todo List를 이어서 사용하기

이번 강의에서는 4강에서 Spec Kit으로 개발한 Todo List 프로젝트를 그대로 사용합니다.

```text
[4강: 신규 기능 개발]
요구사항 정의
    |
    v
Spec Kit으로 명세와 계획 작성
    |
    v
Todo List 구현
    |
    v
기존 프로젝트 완성
    |
    v
[5강: 변경 중심 개발]
기존 프로젝트와 현재 동작 확인
    |
    v
OpenSpec 초기화 및 기준 명세 준비
    |
    v
변경 제안(Proposal)
    |
    v
변경 명세(Delta Spec)
    |
    v
기술 설계(Design)
    |
    v
작업 목록(Tasks)
    |
    v
구현 및 테스트
    |
    v
기준 명세 동기화 및 Archive
```

**강의 포인트**

새로운 Todo List를 다시 만드는 것이 아닙니다. 4강의 결과물을 출발점으로 삼아, 기존 기능에 새로운 요구사항을 추가하는 과정을 학습합니다.

---

## 2. OpenSpec이란?

### 2.1 정의

**OpenSpec은 AI 코딩 에이전트와 개발자가 코드 변경 전에 변경 내용을 명세로 정리하고, 그 명세를 바탕으로 구현 및 변경 이력을 관리하도록 돕는 오픈 소스 도구입니다.**

예를 들어 기존 Todo List에 다음 기능을 추가한다고 가정하겠습니다.

> 할 일에 마감일과 우선순위를 추가하고, 마감일이 지난 항목을 구분해서 보여 주세요.

AI에게 곧바로 코드를 수정하라고 요청하면 다음과 같은 문제가 생길 수 있습니다.

- 마감일을 필수로 할지 선택으로 할지 정해지지 않았습니다.
- 우선순위의 종류와 기본값이 정해지지 않았습니다.
- 기존 데이터에 신규 필드가 없는 경우를 놓칠 수 있습니다.
- 정렬과 필터 기능에 미치는 영향이 빠질 수 있습니다.
- 구현은 완료됐지만 명세에는 변경 내용이 반영되지 않을 수 있습니다.

OpenSpec은 변경을 먼저 문서화하고 검토하도록 하여 이러한 문제를 줄이는 데 도움을 줍니다.

### 2.2 일반적인 AI 코딩과 OpenSpec 활용 비교

```text
[일반적인 AI 코딩]
자연어 변경 요청
       |
       v
AI가 코드 수정
       |
       v
개발자가 결과 확인
       |
       v
변경 범위나 기존 기능 영향이 누락될 수 있음
```

```text
[OpenSpec 기반 변경 중심 개발]
변경 요청
   |
   v
Proposal: 왜 바꾸는가?
   |
   v
Delta Spec: 동작이 어떻게 달라지는가?
   |
   v
Design: 기술적으로 어떻게 구현하는가?
   |
   v
Tasks: 어떤 순서로 작업하는가?
   |
   v
사람이 검토하고 승인
   |
   v
AI가 코드 구현 및 테스트
   |
   v
기준 명세 반영 및 변경 이력 보관
```

### 2.3 OpenSpec의 핵심 가치

| 핵심 가치 | 설명 |
|---|---|
| 변경 범위 명확화 | 추가·수정·삭제할 기능을 구분합니다. |
| 변경 이력 관리 | 변경의 이유, 명세, 설계, 작업 결과를 Change 단위로 보관합니다. |
| 기존 기능 보호 | 변경 전 동작을 기준으로 영향 범위를 검토합니다. |
| 사람과 AI의 협업 | 코드 작성 전에 요구사항과 설계를 검토할 수 있습니다. |
| 명세 최신화 | 구현된 변경을 기준 명세에 반영할 수 있습니다. |

> **강의 포인트**  
> OpenSpec의 목적은 문서를 많이 만드는 것이 아닙니다. 무엇을 바꿀지 먼저 합의하고, 구현 결과가 명세와 일치하도록 관리하는 것입니다.



### 2.4 생성형 AI 시대에 변경 관리가 더 중요해진 이유

AI 코딩 도구를 사용하면 코드 작성 속도는 빨라집니다. 하지만 **코드를 빨리 바꾸는 것과 시스템을 안전하게 바꾸는 것은 서로 다른 문제**입니다.

예를 들어 “Todo에 마감일을 추가해 줘”라고 요청하면 AI는 입력 화면과 데이터 필드를 만들 수 있습니다. 그러나 다음과 같은 질문에 대한 답이 정해져 있지 않으면 구현 결과가 개발자의 의도와 달라질 수 있습니다.

- 마감일은 반드시 입력해야 할까요, 아니면 선택 사항일까요?
- 마감일을 입력하지 않은 기존 데이터는 어떻게 처리할까요?
- API의 등록·조회·수정 요청과 응답은 어떻게 달라질까요?
- 마감일을 기준으로 정렬할 때 마감일이 없는 항목은 어디에 표시할까요?
- 새 기능을 추가한 뒤 기존 등록·수정·삭제 기능은 계속 정상 동작할까요?

변경 내용을 정리하지 않고 곧바로 코드를 수정하면 다음과 같은 위험이 생깁니다.

| 위험 | 실제로 발생할 수 있는 문제 |
|---|---|
| 요구사항 해석 차이 | 개발자와 AI가 ‘마감일 추가’의 의미를 다르게 이해 |
| 기존 기능과 충돌 | 새 기능을 추가하면서 기존 등록·수정 기능이 깨짐 |
| 데이터 호환성 문제 | 새 필드가 없는 기존 데이터에서 오류 발생 |
| 영향 범위 누락 | 화면만 수정하고 API나 테스트는 수정하지 않음 |
| 명세와 코드의 불일치 | 코드는 바뀌었지만 기준 명세는 예전 상태로 남음 |

변경 중심 SDD는 이 문제를 줄이기 위해 구현 전에 변경 의도를 명확하게 만들고, 영향 범위와 검증 방법을 합의하는 접근입니다.

```text
일반적인 AI 코딩
요청 → 코드 수정 → 결과 확인
  └─ 변경 이유·영향·검증 기준이 빠질 수 있음

OpenSpec을 활용한 변경 중심 개발
요청 → 변경 제안 → 변경 명세 → 기술 설계 → 작업 계획
    → 사람의 검토 → 코드 구현 → 테스트 → 기준 명세 갱신
```

**강의에서 강조할 점:** OpenSpec은 AI가 코드를 더 많이 생성하게 하는 도구가 아닙니다. AI가 무엇을, 왜, 어디까지 변경해야 하는지 이해하도록 돕고, 사람이 그 계획을 검토할 수 있게 하는 변경 관리 체계입니다.

---

## 3. Spec Kit과 OpenSpec 비교

### 3.1 역할 비교

| 구분 | GitHub Spec Kit | OpenSpec |
|---|---|---|
| 시작점 | 프로젝트 원칙과 요구사항 | 현재 시스템의 기준 명세와 변경 요청 |
| 주요 목적 | 명세 중심 개발 | 변경 중심 개발 |
| 주요 산출물 | Constitution, Spec, Plan, Tasks 등 | Proposal, Delta Spec, Design, Tasks |
| 변경 처리 | 관련 명세와 계획을 수정하고 개발 | Change로 변경을 분리하고 구현 후 기준 명세에 반영 |
| 이력 관리 | 명세 및 Git 이력 | Change 폴더와 Archive |
| 교육 포인트 | 요구사항에서 구현까지 | 변경 제안에서 구현·동기화까지 |

### 3.2 비유로 이해하기

건물을 짓는 과정에 비유하면 다음과 같습니다.

- **Spec Kit**은 건물을 처음 설계하고 시공하기 위한 설계도와 작업 계획을 만드는 과정에 가깝습니다.
- **OpenSpec**은 이미 사용 중인 건물에 엘리베이터를 추가하거나 출입구를 변경할 때, 변경 계획을 작성하고 검토·시공·기록하는 과정에 가깝습니다.

### 3.3 함께 사용할 수 있을까요?

네. 두 도구를 다음과 같이 함께 사용할 수 있습니다.

```text
신규 프로젝트 또는 주요 기능 개발
             |
             v
       GitHub Spec Kit
             |
             v
       초기 기능 구현
             |
             v
       서비스 운영 시작
             |
             v
       기능 변경 요청 발생
             |
             v
          OpenSpec
             |
             v
      변경 명세와 구현 관리
```

---

## 4. OpenSpec 2.x의 핵심 변화: Skills 기반 워크플로

이 장은 이번 강의에서 특히 중요합니다.

### 4.1 OpenSpec 1.x와 2.x의 차이

OpenSpec 2.x에서는 기존의 명령 파일 중심 방식에서 **Skills 중심 방식**으로 전환되었습니다.

| 구분 | OpenSpec 1.x에서 보던 방식 | OpenSpec 2.x |
|---|---|---|
| 워크플로 제공 방식 | Skill과 `/opsx:...` 명령 파일을 함께 사용하던 구성 | Skills 중심 |
| 대표 호출 예시 | `/opsx:propose` | `/openspec-propose` |
| Codex 호출 예시 | 도구별 구성에 따름 | `$openspec-propose` |
| 설치 구조 | 도구별 명령 파일과 Skill | 공통 Skill을 도구가 읽는 구조 |
| 선택 기능 | 설치 구성에 따라 다름 | Core와 Optional Skill로 구분 |

따라서 OpenSpec 2.x를 사용하는 수업에서는 예전 자료에 등장하는 `/opsx:propose`, `/opsx:apply`를 기본 명령어처럼 안내하지 않습니다.

AI 도구에 따라 호출 표기는 달라질 수 있습니다.

- Claude Code 등 일부 도구: `/openspec-propose`
- Codex: `$openspec-propose`
- 일부 환경: Skill 이름을 자연어로 요청하거나 OpenSpec 라우터를 통해 요청

**실제 환경에 설치된 Skill 이름과 호출 방식이 최우선입니다.**

### 4.2 Skill이란?

Skill은 AI 코딩 에이전트가 특정 작업을 수행할 때 참고하는 작업 지침입니다.

예를 들어 `openspec-apply-change` Skill에는 다음과 같은 작업 지침이 포함됩니다.

- 어떤 Change를 대상으로 할지 확인합니다.
- 변경의 `tasks.md`를 읽습니다.
- 작업을 순서대로 구현합니다.
- 완료한 작업을 체크합니다.
- 막히는 부분이 있으면 사용자에게 확인합니다.

즉, Skill은 단순한 명령어가 아니라 **AI가 특정 작업을 어떤 절차와 규칙으로 수행해야 하는지 알려주는 지침**입니다.

### 4.3 Core Skill과 Optional Skill

OpenSpec 2.x는 Skill을 기본 제공(Core)과 선택 설치(Optional)로 구분합니다.

#### Core Skill

| Skill 이름 | 역할 |
|---|---|
| `openspec` | OpenSpec 요청을 해석하고 적절한 Skill로 연결하는 라우터 |
| `openspec-explore` | 변경 아이디어 탐색 |
| `openspec-propose` | 변경 제안과 계획 산출물 생성 |
| `openspec-apply-change` | Tasks에 따른 실제 코드 구현 |
| `openspec-update-change` | 기존 변경 계획 문서 수정 및 일관성 검토 |
| `openspec-sync-specs` | Delta Spec을 기준 명세에 반영 |
| `openspec-archive-change` | 완료된 변경을 Archive로 이동 |

#### Optional Skill

| Skill 이름 | 역할 |
|---|---|
| `openspec-new-change` | 빈 Change 골격 생성 |
| `openspec-continue-change` | 다음 계획 Artifact를 하나씩 생성 |
| `openspec-ff-change` | 구현에 필요한 계획 Artifact를 한 번에 생성 |
| `openspec-verify-change` | 구현 결과와 계획 문서의 일치 여부 검증 |
| `openspec-bulk-archive-change` | 여러 Change를 한 번에 Archive |
| `openspec-onboard` | 실제 변경을 수행하며 OpenSpec 흐름 학습 |

Optional Skill은 기본 설치에 포함되지 않을 수 있습니다. 따라서 강의 중 특정 Skill을 호출했는데 찾을 수 없다면, 먼저 설치 여부를 확인해야 합니다.

### 4.4 OpenSpec 라우터

`openspec`은 모든 프로필에 포함되는 라우터 Skill입니다.

어떤 Skill을 사용해야 할지 모를 때 OpenSpec 라우터에 자연어로 요청할 수 있습니다.

예시:

```text
OpenSpec에서 현재 진행 중인 add-due-date 변경의 상태를 확인하고,
다음에 작성해야 할 Artifact가 무엇인지 알려 주세요.
```

라우터는 프로젝트 상태를 확인하고 적절한 Skill로 연결하거나 다음 단계를 안내합니다.

### 4.5 Skills 설치 위치

OpenSpec 2.x는 기본적으로 사용자 환경에 공통 Skill을 설치할 수 있으며, 프로젝트 내부에 설치하도록 선택할 수도 있습니다.

대표적인 프로젝트 설치 구조는 다음과 같습니다.

```text
todo-list/
├── .agents/
│   └── skills/
│       ├── openspec/
│       │   └── SKILL.md
│       ├── openspec-propose/
│       │   └── SKILL.md
│       ├── openspec-apply-change/
│       │   └── SKILL.md
│       ├── openspec-update-change/
│       │   └── SKILL.md
│       └── ...
│
└── openspec/
    ├── config.yaml
    ├── specs/
    └── changes/
```

모든 도구가 동일한 폴더 구조를 직접 읽는 것은 아닙니다. 일부 도구는 `.agents/skills/`의 Skill을 자체 Skill 폴더에서 참조하도록 연결합니다.

**강의 포인트**

명령어가 보이지 않는다고 해서 OpenSpec 전체가 잘못 설치된 것은 아닙니다. 해당 Skill이 Optional인지, 사용 중인 AI 도구가 어떤 호출 방식을 지원하는지 먼저 확인해야 합니다.

---

## 5. 핵심 개념과 산출물

### 5.1 Spec

Spec은 시스템이 현재 제공해야 하는 기능과 동작을 설명하는 기준 명세입니다.

예를 들어 Todo List의 기준 명세에는 다음 내용이 있을 수 있습니다.

- 사용자는 할 일을 등록할 수 있습니다.
- 사용자는 할 일의 제목을 수정할 수 있습니다.
- 사용자는 할 일을 완료 처리할 수 있습니다.
- 사용자는 할 일을 삭제할 수 있습니다.

일반적으로 다음 경로에서 관리합니다.

```text
openspec/specs/<capability>/spec.md
```

### 5.2 Change

Change는 하나의 변경 요청을 관리하는 단위입니다.

예를 들어 다음과 같이 기능별로 분리할 수 있습니다.

```text
add-due-date
add-todo-priority
add-todo-search
```

각 Change에는 변경 목적, 변경 명세, 설계, 작업 목록 등이 포함됩니다.

### 5.3 Proposal

Proposal은 **왜 변경이 필요한지, 무엇을 변경할 것인지** 설명합니다.

대표 항목:

- Why: 변경이 필요한 이유
- What Changes: 변경 내용
- Capabilities: 영향을 받는 기능 명세
- Impact: 영향을 받는 코드, API, 시스템 등

### 5.4 Delta Spec

Delta Spec은 기존 기준 명세와 비교하여 **무엇이 추가되고, 수정되고, 삭제되는지** 표현합니다.

주요 구분은 다음과 같습니다.

| 구분 | 의미 | 사용 예 |
|---|---|---|
| ADDED | 신규 요구사항 추가 | Todo에 마감일 입력 기능 추가 |
| MODIFIED | 기존 요구사항 변경 | Todo 정렬 규칙 변경 |
| REMOVED | 기존 요구사항 제거 | 사용하지 않는 기능 제거 |
| RENAMED | 요구사항 이름 변경 | 기존 요구사항 이름 변경 |

Delta Spec은 코드 구현 방법이 아니라 시스템이 어떻게 동작해야 하는지를 설명합니다.

### 5.5 Design

Design은 **변경 요구사항을 기존 기술 구조 안에서 어떻게 구현할 것인지** 설명합니다.

예시:

- 데이터 모델 변경
- API 요청과 응답 변경
- Frontend 화면 변경
- 기존 데이터 호환성
- 정렬 및 처리 로직
- 테스트 전략
- 기술적 제약과 대안

### 5.6 Tasks

Tasks는 Design을 실제 개발 작업으로 나눈 체크리스트입니다.

예시:

```markdown
## 1. 데이터 모델 변경
- [ ] Todo 모델에 dueDate 필드 추가
- [ ] Todo 모델에 priority 필드 추가
- [ ] 기존 데이터 기본값 처리

## 2. API 변경
- [ ] Todo 생성 API 수정
- [ ] Todo 수정 API 수정
- [ ] 응답 데이터 검증

## 3. Frontend 변경
- [ ] 마감일 입력 UI 추가
- [ ] 우선순위 선택 UI 추가
- [ ] 목록 정렬 기능 반영

## 4. 테스트
- [ ] 신규 필드 테스트
- [ ] 정렬 테스트
- [ ] 기존 CRUD 회귀 테스트
```

### 5.7 Archive

Archive는 완료된 Change를 보관하는 단계입니다.

완료된 변경은 변경 이력으로 남고, Delta Spec의 내용은 기준 명세에 반영됩니다.

> **핵심 구분**
>
> - Proposal: 왜 변경하는가?
> - Delta Spec: 무엇이 달라지는가?
> - Design: 어떻게 구현하는가?
> - Tasks: 어떤 순서로 작업하는가?
> - Apply: 실제로 구현하는 단계
> - Sync: 기준 명세에 변경을 반영하는 단계
> - Archive: 완료된 변경을 보관하는 단계

---

## 6. 설치와 프로젝트 초기화

### 6.1 사전 준비

- Node.js 및 npm
- Git
- AI 코딩 도구(Codex, Claude Code 등)
- 4강에서 개발한 Todo List 프로젝트

OpenSpec 설치 시점의 공식 설치 안내에서 요구하는 Node.js 버전을 확인합니다. 버전 조건은 배포 버전에 따라 달라질 수 있으므로 공식 설치 문서를 기준으로 합니다.

### 6.2 OpenSpec CLI 설치

터미널에서 실행합니다.

```bash
npm install -g @fission-ai/openspec@latest
```

설치 확인:

```bash
openspec --version
```

도움말 확인:

```bash
openspec --help
```

### 6.3 프로젝트로 이동

```bash
cd todo-list
```

프로젝트 루트인지 확인합니다.

```bash
git status
```

### 6.4 OpenSpec 초기화

```bash
openspec init
```

초기화 과정에서 사용할 AI 코딩 도구를 선택합니다.

초기화 결과로 다음과 같은 항목이 구성됩니다.

- 프로젝트의 `openspec/` 디렉터리
- `openspec/config.yaml`
- 기준 명세와 변경 작업을 관리할 폴더
- 선택한 AI 도구에서 사용할 OpenSpec Skills

설치 후 IDE 또는 AI 코딩 도구를 재시작해야 Skill이 인식되는 환경도 있습니다.

### 6.5 설치된 Skill 갱신

```bash
openspec update
```

이 명령은 기존 Change 문서를 수정하는 명령이 아닙니다.

**CLI 버전에 맞게 설치된 OpenSpec Skill 및 도구 설정 파일을 갱신하는 명령**입니다.

변경 전 확인이 필요하면 다음을 사용할 수 있습니다.

```bash
openspec update --dry-run
```

---

## 7. 폴더 구조 이해

OpenSpec 프로젝트의 기본적인 구조는 다음과 같습니다.

```text
todo-list/
├── src/
│   └── ...                         # 실제 애플리케이션 코드
│
├── openspec/
│   ├── config.yaml                 # 프로젝트 OpenSpec 설정
│   │
│   ├── specs/                      # 현재 기준 명세
│   │   └── todo-management/
│   │       └── spec.md
│   │
│   └── changes/                    # 진행 중인 변경
│       ├── add-due-date/
│       │   ├── .openspec.yaml
│       │   ├── proposal.md
│       │   ├── specs/
│       │   │   └── todo-management/
│       │   │       └── spec.md    # Delta Spec
│       │   ├── design.md
│       │   └── tasks.md
│       │
│       └── archive/                # 완료된 변경 이력
│           └── ...
│
└── ...
```

| 경로 | 역할 |
|---|---|
| `openspec/config.yaml` | 프로젝트의 OpenSpec 설정 |
| `openspec/specs/` | 현재 시스템의 기준 명세 |
| `openspec/changes/` | 진행 중인 변경 제안 |
| `openspec/changes/<name>/proposal.md` | 변경 목적과 범위 |
| `openspec/changes/<name>/specs/` | 변경 요구사항(Delta Spec) |
| `openspec/changes/<name>/design.md` | 기술 설계 |
| `openspec/changes/<name>/tasks.md` | 구현 작업 목록 |
| `openspec/changes/archive/` | 완료된 변경 기록 |

**중요한 점**

`openspec/specs/`는 현재 시스템의 기준 명세이고, `openspec/changes/` 안의 Delta Spec은 아직 기준 명세에 반영되지 않은 변경 내용을 나타냅니다.

---

## 8. OpenSpec 2.x 전체 워크플로

### 8.1 기본 흐름

OpenSpec 2.x의 기본 Core 흐름은 다음과 같습니다.

```text
Explore (선택)
    |
    v
Propose
    |
    v
Delta Spec + Design
    |
    v
Tasks
    |
    v
검토 및 승인
    |
    v
Apply
    |
    v
테스트 및 검증
    |
    v
Sync / Archive
```

기본 `spec-driven` 스키마에서는 Proposal을 먼저 작성하고, Delta Spec과 Design을 작성한 뒤 Tasks를 작성합니다. Delta Spec과 Design은 서로 선후 관계가 고정되어 있지 않지만, Tasks는 두 산출물을 바탕으로 작성됩니다.

### 8.2 단계별 목적

| 단계 | 핵심 질문 | 산출물 또는 결과 |
|---|---|---|
| Explore | 무엇을 바꾸면 좋을까? | 아이디어와 검토 사항 |
| Propose | 왜 바꾸고 무엇을 바꿀까? | Proposal |
| Delta Spec | 기존 동작에서 무엇이 달라질까? | Delta Spec |
| Design | 기술적으로 어떻게 구현할까? | Design |
| Tasks | 어떤 작업을 수행할까? | Tasks |
| Apply | 실제 코드를 어떻게 바꿀까? | 소스 코드 및 작업 상태 |
| Verify | 구현이 명세와 계획에 맞는가? | 검증 결과 |
| Sync | 기준 명세에 변경을 반영할까? | 갱신된 기준 Spec |
| Archive | 완료된 변경을 어떻게 보관할까? | Archive 기록 |

Verify Skill은 Optional일 수 있습니다. 설치되어 있지 않으면 테스트 결과와 변경 명세를 직접 비교하거나 별도 검토 절차를 수행합니다.

### 8.3 기본 Core Skill만 설치된 경우

기본 Core 프로필에는 `openspec-continue-change`가 포함되지 않을 수 있습니다.

따라서 Proposal과 Delta Spec을 작성한 다음 Design을 한 단계씩 만들고 싶어도, `openspec-continue-change`가 자동으로 제공된다고 가정하면 안 됩니다.

이 경우에는 다음 방법을 사용할 수 있습니다.

1. `openspec status`로 다음에 작성할 Artifact를 확인합니다.
2. `openspec instructions`로 해당 Artifact의 작성 지침과 템플릿을 확인합니다.
3. AI 에이전트에게 해당 지침에 따라 `design.md`를 작성하도록 요청합니다.
4. `tasks.md`도 동일한 방식으로 작성합니다.

Optional Skill인 Continue를 사용하려면 프로필 설정에서 확장 워크플로를 선택한 뒤 Skill을 갱신할 수 있습니다.

```bash
openspec config profile
openspec update
```

---

## 9. 핵심 Skill과 CLI 명령어

OpenSpec을 사용할 때는 **AI 에이전트가 실행하는 Skill**과 **터미널에서 실행하는 CLI**를 구분해야 합니다.

### 9.1 Skill과 CLI의 차이

| 구분 | 실행 위치 | 예시 |
|---|---|---|
| Skill | AI 코딩 도구의 대화창 | `/openspec-propose`, `$openspec-propose` |
| CLI | 터미널 | `openspec status`, `openspec validate` |

AI 도구별 호출 표기는 다릅니다. 아래의 `/openspec-...` 표기는 일부 도구에서 사용하는 예시이며, Codex에서는 `$openspec-...` 형식으로 호출할 수 있습니다.

### 9.2 자주 사용하는 Core Skill

| Skill | 역할 |
|---|---|
| `openspec-explore` | 변경 아이디어 탐색 |
| `openspec-propose` | Change와 계획 산출물 생성 |
| `openspec-apply-change` | 실제 코드 구현 |
| `openspec-update-change` | 기존 계획 문서 수정 |
| `openspec-sync-specs` | Delta Spec을 기준 명세에 반영 |
| `openspec-archive-change` | 완료된 변경 보관 |

### 9.3 Explore

변경 아이디어를 구체화하고 기존 코드와 명세를 탐색합니다.

도구별 호출 예시:

```text
/openspec-explore
```

요청 예시:

```text
기존 Todo List 프로젝트를 분석해 주세요.
마감일과 우선순위 기능을 추가하려고 합니다.
현재 데이터 모델, 화면 구성, API 구조와
변경 시 고려해야 할 사항을 조사해 주세요.
아직 파일이나 코드는 수정하지 마세요.
```

### 9.4 Propose

변경 제안을 생성합니다.

```text
/openspec-propose
```

요청 예시:

```text
기존 Todo List에 마감일 기능을 추가하는 변경을 제안해 주세요.
기존 프로젝트의 동작과 기준 명세를 확인하고
변경 Proposal과 Delta Spec을 작성해 주세요.
```

기본 `spec-driven` 스키마에서는 Propose가 Proposal, Delta Spec, Design, Tasks 등 필요한 계획 산출물을 한 번에 생성할 수 있습니다. 단, 실제 생성 범위는 프로젝트 스키마와 Skill 구성에 따라 달라질 수 있습니다.

### 9.5 Apply Change

Tasks에 정의된 작업을 실제 코드로 구현합니다.

```text
/openspec-apply-change
```

Codex에서는 다음과 같은 형식으로 호출할 수 있습니다.

```text
$openspec-apply-change
```

**주의:** Apply는 실제 소스 코드를 변경하는 단계입니다. Proposal, Delta Spec, Design, Tasks 검토가 끝나기 전에 실행하지 않습니다.

### 9.6 Update Change

기존 Change의 계획 문서를 수정하고 문서 간 일관성을 검토합니다.

```text
/openspec-update-change
```

예시:

```text
현재 add-due-date 변경의 Proposal, Delta Spec, Design, Tasks를
서로 비교해 모순이나 누락이 있는지 검토해 주세요.
기존 산출물의 수정이 필요하면 변경안을 먼저 제시하고
승인받은 뒤 문서를 수정해 주세요.
코드는 수정하지 마세요.
```

**중요:** Update Change는 이미 존재하는 Artifact를 수정하는 Skill입니다. 아직 존재하지 않는 `design.md`를 처음부터 생성하는 전용 Skill은 아닙니다.

### 9.7 Sync Specs

Delta Spec의 변경 내용을 기준 명세인 `openspec/specs/`에 반영합니다.

```text
/openspec-sync-specs
```

**중요:** Sync는 Design을 작성하는 명령이 아닙니다. Delta Spec을 기준 명세에 반영하는 작업입니다. 일반적으로 구현 결과를 확인한 뒤 수행합니다.

### 9.8 Archive Change

완료된 Change를 보관합니다.

```text
/openspec-archive-change
```

Archive 과정에서는 완료된 변경을 보관하고 Delta Spec의 기준 명세 반영을 처리합니다. 실행 전에 구현과 검증이 완료되었는지 확인해야 합니다.

### 9.9 자주 사용하는 CLI

터미널에서 실행합니다.

```bash
# 설치 버전 확인
openspec --version

# 프로젝트 변경 목록 확인
openspec list

# 현재 진행 중인 변경 상태 확인
openspec status --change add-due-date

# 변경 상태를 JSON으로 확인
openspec status --change add-due-date --json

# 특정 변경 내용 확인
openspec show add-due-date

# 명세 검증
openspec validate add-due-date

# 전체 명세 검증 옵션 확인
openspec validate --help

# Artifact 작성 지침 확인
openspec instructions design --change add-due-date --json

# CLI 도움말
openspec --help
```

CLI 옵션은 설치된 버전에 따라 달라질 수 있으므로 `--help`로 확인합니다.

---

## 10. 실습 준비: 기존 Todo List 분석

### 10.1 실습 목표

4강에서 만든 Todo List에 다음 기능을 추가합니다.

- Todo 마감일(dueDate)
- Todo 우선순위(priority)
- 마감일 기준 정렬
- 우선순위 기준 정렬
- 기존 데이터와 기존 CRUD 기능의 호환성 유지

### 10.2 실습 전 확인 사항

AI에게 기존 프로젝트를 분석하도록 요청합니다.

```text
현재 Todo List 프로젝트의 기술 구조를 분석해 주세요.

다음 항목을 확인해 주세요.

1. 사용 중인 Frontend 기술
2. Backend 구성 여부와 API 구조
3. Todo 데이터 모델
4. 데이터 저장 방식
5. Todo 생성·조회·수정·삭제 흐름
6. 현재 정렬 및 필터 기능
7. 테스트 코드와 실행 방법

실제 파일과 코드를 근거로 설명해 주세요.
확인할 수 없는 내용은 추측하지 말고 미확인으로 표시해 주세요.
아직 코드는 수정하지 마세요.
```

### 10.3 기준 명세 준비

OpenSpec을 초기화한 직후에는 프로젝트의 기준 명세가 충분하지 않을 수 있습니다.

이때 AI에게 기존 코드를 조사하게 하여 현재 구현된 기능을 기준으로 `openspec/specs/`를 작성하도록 합니다.

요청 예시:

```text
현재 Todo List의 실제 소스 코드를 분석하여
현재 구현되어 있는 기능을 기준으로 OpenSpec의 기준 명세를 작성해 주세요.

주의 사항:
- 구현되지 않은 기능을 추측해서 추가하지 마세요.
- 실제 코드와 동작을 근거로 작성해 주세요.
- 기존 기능을 누락하지 않도록 확인해 주세요.
- 기준 명세 작성 후 실제 코드와 명세의 차이를 요약해 주세요.
- 아직 소스 코드는 수정하지 마세요.
```

**강의 포인트**

기준 명세는 앞으로 변경 사항을 비교할 출발점입니다. 현재 구현과 다른 내용을 기준 명세에 기록하면 이후 Delta Spec의 정확성이 떨어집니다.

---

## 11. 실습 1: 마감일 기능 변경 제안

### 11.1 변경 요구사항

다음 요구사항을 기준으로 변경을 제안합니다.

> Todo를 등록하거나 수정할 때 마감일을 선택할 수 있어야 합니다. 마감일이 지난 미완료 Todo는 사용자가 쉽게 구분할 수 있어야 합니다. 기존 Todo 데이터와 기존 기능은 그대로 유지해야 합니다.

### 11.2 Propose 요청

AI 코딩 도구에서 설치된 Propose Skill을 실행합니다.

예시:

```text
/openspec-propose
```

요청 내용:

```text
기존 Todo List에 마감일 기능을 추가하는 Change를 생성해 주세요.

변경 요구사항:
1. Todo에 마감일(dueDate)을 선택적으로 설정할 수 있습니다.
2. 마감일은 Todo 등록과 수정 화면에서 입력할 수 있습니다.
3. 마감일이 지난 미완료 Todo는 화면에서 구분할 수 있어야 합니다.
4. 완료된 Todo는 마감일이 지났더라도 미완료 지연 상태로 표시하지 않습니다.
5. 마감일이 없는 기존 Todo도 정상적으로 동작해야 합니다.
6. 기존 Todo CRUD 기능은 유지해야 합니다.

작업 원칙:
- 먼저 기존 기준 명세와 코드를 확인해 주세요.
- Proposal과 Delta Spec을 작성해 주세요.
- 기술 구조를 임의로 변경하지 마세요.
- 아직 코드는 수정하지 마세요.
```

### 11.3 생성 결과 확인

다음과 같은 Change 폴더가 생성될 수 있습니다.

```text
openspec/changes/add-due-date/
├── .openspec.yaml
├── proposal.md
├── specs/
│   └── todo-management/
│       └── spec.md
├── design.md
└── tasks.md
```

기본 `spec-driven` 스키마와 Propose Skill은 모든 계획 Artifact를 한 번에 생성할 수 있습니다. 실습에서 일부 Artifact만 생성되었다면 다음 장의 상태 확인 절차를 따릅니다.



### 11.4 선택 실습: 우선순위(Priority) 기능까지 확장하기

기본 실습에서는 마감일 기능을 중심으로 Change를 작성합니다. 수강생의 이해도가 높거나 시간이 충분하다면 같은 Change 또는 별도의 Change로 우선순위 기능을 추가해 볼 수 있습니다.

우선순위 기능의 교육용 요구사항 예시는 다음과 같습니다.

| 항목 | 예시 요구사항 |
|---|---|
| 필드 | `priority` |
| 허용 값 | `low`, `medium`, `high` |
| 기본값 | `medium` |
| 입력 | Todo 등록·수정 화면에서 선택 |
| 표시 | Todo 목록에서 우선순위 표시 |
| 기존 데이터 | 필드가 없으면 `medium`으로 간주 |
| 검증 | 허용되지 않은 값은 저장하지 않음 |

이 요구사항은 예시입니다. 실제 프로젝트의 데이터 모델, 저장 방식, 기존 API 규칙을 먼저 확인한 뒤 확정해야 합니다.

**수강생에게 생각해 보게 할 질문**

1. 우선순위를 입력하지 않으면 어떤 값으로 저장할까요?
2. 이미 저장된 Todo에 `priority` 값이 없다면 어떻게 처리할까요?
3. 우선순위가 높은 항목을 먼저 보여 주는 정렬 기능도 이번 변경에 포함할까요?
4. 우선순위 값이 `urgent`처럼 허용 목록에 없는 값으로 전달되면 어떻게 할까요?
5. 프론트엔드뿐 아니라 서버에서도 값의 유효성을 검사해야 할까요?

이 질문에 대한 답을 먼저 합의한 뒤 Proposal, Delta Spec, Design, Tasks에 반영합니다. 이렇게 하면 하나의 기능 요청이 여러 산출물에서 서로 다른 의미로 해석되는 것을 방지할 수 있습니다.

---

## 12. Delta Spec 이해하기

### 12.1 Delta Spec이란?

Delta Spec은 현재 기준 명세와 비교하여 변경할 요구사항만 표현하는 문서입니다.

기준 명세 전체를 다시 작성하는 것이 아니라, 변경되는 부분을 구분하여 기록합니다.

### 12.2 ADDED

새로운 요구사항을 추가할 때 사용합니다.

```markdown
## ADDED Requirements

### Requirement: Todo 마감일 설정

사용자는 Todo에 마감일을 선택적으로 설정할 수 있어야 한다.

#### Scenario: 마감일이 있는 Todo 등록
- **WHEN** 사용자가 마감일을 선택하여 Todo를 등록하면
- **THEN** 시스템은 해당 마감일을 Todo에 저장해야 한다.

#### Scenario: 마감일이 없는 Todo 등록
- **WHEN** 사용자가 마감일을 입력하지 않고 Todo를 등록하면
- **THEN** 시스템은 마감일 없이 Todo를 저장해야 한다.
```

### 12.3 MODIFIED

기존 요구사항의 동작을 변경할 때 사용합니다.

```markdown
## MODIFIED Requirements

### Requirement: Todo 목록 조회

시스템은 Todo 목록을 조회할 때 마감일 정보를 함께 제공해야 한다.

#### Scenario: 마감일 정보 표시
- **WHEN** 사용자가 Todo 목록을 조회하면
- **THEN** 시스템은 각 Todo의 마감일 정보를 제공해야 한다.
```

MODIFIED를 작성할 때는 기존 요구사항의 의미와 기존 Scenario를 확인해야 합니다. 변경하지 않는 기존 동작을 실수로 제거하지 않도록 주의합니다.

### 12.4 REMOVED

기존 요구사항을 제거할 때 사용합니다.

```markdown
## REMOVED Requirements

### Requirement: 더 이상 사용하지 않는 기능
```

실제 제거 대상과 영향 범위를 명확하게 확인한 뒤 사용합니다.

### 12.5 RENAMED

요구사항 이름을 변경할 때 사용합니다.

```markdown
## RENAMED Requirements

- FROM: `### Requirement: 기존 이름`
- TO: `### Requirement: 변경된 이름`
```

### 12.6 Delta Spec 작성 시 주의 사항

- 사용자 관점의 동작을 작성합니다.
- 구현 기술이나 파일명 중심으로 요구사항을 작성하지 않습니다.
- WHEN/THEN 형태로 검증 가능한 Scenario를 작성합니다.
- 기존 기능의 요구사항을 불필요하게 제거하지 않습니다.
- 실제 기준 명세의 Capability 경로를 사용합니다.

---

## 13. 실습 2: Design 작성하기

### 13.1 Design의 목적

Delta Spec에서 시스템이 어떻게 동작해야 하는지 정의했다면, Design에서는 그 동작을 **현재 프로젝트의 기술 구조 안에서 어떻게 구현할지** 결정합니다.

예를 들어 Delta Spec에 다음 내용이 있다고 가정하겠습니다.

> Todo에 마감일을 선택적으로 입력할 수 있어야 한다.

Design에서는 다음 질문에 답해야 합니다.

- 현재 Todo 데이터 모델은 어디에 정의되어 있는가?
- 마감일을 어떤 타입으로 저장할 것인가?
- 기존 데이터에는 어떤 기본값을 적용할 것인가?
- API 요청과 응답은 어떻게 변경할 것인가?
- 화면에는 어떤 입력 요소가 필요한가?
- 기존 기능에 영향이 없는가?

### 13.2 현재 단계와 명령어 선택

OpenSpec 2.x에서 `openspec-continue-change`는 Optional Skill입니다.

따라서 설치되어 있지 않다면 다음과 같은 명령을 무조건 실행할 수 없습니다.

```text
/openspec-continue-change
```

또한 `openspec-update-change`는 기존 Artifact를 수정하는 Skill이므로, 아직 없는 Design을 처음부터 만드는 명령으로 사용하면 안 됩니다.

현재 설치된 Core Skill만 사용하는 경우 다음 절차를 권장합니다.

#### 1단계: Change 상태 확인

터미널에서 실행합니다.

```bash
openspec status --change add-due-date --json
```

출력 결과에서 다음 정보를 확인합니다.

- 작성 완료된 Artifact
- 아직 작성되지 않은 Artifact
- 다음 작성 가능 Artifact
- Artifact별 파일 경로

#### 2단계: Design 작성 지침 확인

```bash
openspec instructions design --change add-due-date --json
```

이 명령은 Design Artifact를 작성할 때 필요한 지침과 템플릿을 확인하는 데 사용합니다.

실제 파일을 자동으로 작성하는 명령과는 구분해야 합니다.

#### 3단계: AI에게 Design 작성 요청

AI 코딩 도구에서 다음과 같이 요청합니다.

```text
현재 OpenSpec 변경 작업의 상태를 확인하고,
openspec instructions 명령으로 Design 작성 지침과 템플릿을 확인해 주세요.

작성된 Proposal과 Delta Spec, 기존 프로젝트의 실제 소스 코드를 기반으로
design.md를 작성해 주세요.

기존 프로젝트의 기술 구조를 최대한 유지하고,
불필요한 기술 변경이나 구조 변경은 피해주세요.

아직 코드는 수정하지 마세요.
```

실제 `design.md` 경로는 `openspec status`와 `openspec instructions`의 결과를 기준으로 확인합니다. 기본 스키마에서는 보통 다음 위치입니다.

```text
openspec/changes/add-due-date/design.md
```

### 13.3 Design 상세 작성 지시문

다음은 Todo List의 마감일과 우선순위 기능을 함께 설계하는 경우 사용할 수 있는 상세 요청 예시입니다.

```text
작성된 Proposal과 Delta Spec을 기반으로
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

설계 원칙:
- 기존 프로젝트의 실제 소스 코드를 먼저 분석해 주세요.
- 기존 기술 스택과 아키텍처를 최대한 유지해 주세요.
- 불필요한 기술 변경이나 구조 변경을 피해주세요.
- 기존 코드에 미치는 영향을 최소화해 주세요.
- 여러 구현 대안이 있다면 장단점을 비교해 주세요.
- 요구사항과 기술 설계 사이에 불일치가 없는지 확인해 주세요.
- 확인되지 않은 사항은 임의로 가정하지 말고 미확인 항목으로 표시해 주세요.

작업 제한:
- Proposal과 Delta Spec의 요구사항을 임의로 변경하지 마세요.
- design.md만 작성해 주세요.
- 아직 tasks.md를 작성하거나 소스 코드를 수정하지 마세요.
- 구현이나 테스트를 실행하지 마세요.
```

### 13.4 Design 검토 항목

| 검토 항목 | 확인할 내용 |
|---|---|
| 데이터 모델 | 기존 모델과 신규 필드의 관계가 명확한가? |
| 타입 | 날짜와 우선순위의 타입 및 허용값이 정의되었는가? |
| 기본값 | 기존 데이터와 신규 데이터의 기본값이 정의되었는가? |
| API | 요청·응답 구조와 검증 방식이 정의되었는가? |
| Frontend | 등록·수정·목록 화면 변경이 정의되었는가? |
| 정렬 | 마감일 및 우선순위 정렬 규칙이 명확한가? |
| 호환성 | 기존 데이터와 CRUD 기능에 영향이 없는가? |
| 테스트 | 신규 기능과 회귀 테스트가 포함되었는가? |

**강의 포인트**

Design은 AI가 임의로 기술을 선택하는 문서가 아닙니다. 기존 코드 구조를 확인하고, 요구사항을 만족하는 최소 변경 방식을 설계하는 문서입니다.

---

## 14. 실습 3: Tasks 작성 및 검토

### 14.1 Tasks의 목적

Design이 기술적인 구현 방법을 설명한다면 Tasks는 실제 개발자가 수행할 작업을 작은 단위로 나눕니다.

### 14.2 Design 이후 Tasks 작성

먼저 상태를 확인합니다.

```bash
openspec status --change add-due-date --json
```

다음으로 Tasks 작성 지침을 확인합니다.

```bash
openspec instructions tasks --change add-due-date --json
```

그 결과를 바탕으로 AI에게 `tasks.md` 작성을 요청합니다.

```text
현재 Proposal, Delta Spec, Design을 모두 검토해 주세요.

기술 설계를 실제 구현 가능한 작업 단위로 나누어
tasks.md를 작성해 주세요.

각 작업은 다음 기준을 지켜 주세요.
- 하나의 작업에서 수행할 범위를 명확하게 작성합니다.
- 선행 작업과 후속 작업의 순서를 고려합니다.
- 데이터 모델, API, Frontend, 테스트를 구분합니다.
- 기존 기능에 대한 회귀 테스트를 포함합니다.
- 작업 완료 여부를 확인할 수 있도록 작성합니다.

아직 소스 코드는 수정하지 마세요.
```

### 14.3 Tasks 예시

```markdown
## 1. 데이터 모델
- [ ] Todo 모델에 dueDate 필드 추가
- [ ] Todo 모델에 priority 필드 추가
- [ ] 기존 데이터의 기본값 처리

## 2. API
- [ ] Todo 생성 요청에 신규 필드 반영
- [ ] Todo 수정 요청에 신규 필드 반영
- [ ] 응답 데이터에 신규 필드 포함
- [ ] 입력값 유효성 검증

## 3. Frontend
- [ ] Todo 등록 화면에 마감일 입력 추가
- [ ] Todo 등록 화면에 우선순위 선택 추가
- [ ] Todo 수정 화면 반영
- [ ] 목록에 마감일과 우선순위 표시
- [ ] 정렬 기능 추가

## 4. 테스트
- [ ] 마감일 입력 테스트
- [ ] 우선순위 입력 테스트
- [ ] 마감일 정렬 테스트
- [ ] 우선순위 정렬 테스트
- [ ] 기존 CRUD 회귀 테스트
```

### 14.4 구현 전 최종 검토

Apply를 실행하기 전에 다음 사항을 확인합니다.

- Proposal과 Delta Spec이 실제 요구사항을 반영하는가?
- Design이 기존 프로젝트 구조를 기준으로 작성되었는가?
- Tasks가 Design의 내용을 빠짐없이 포함하는가?
- 기존 기능을 깨뜨릴 수 있는 부분이 검토되었는가?
- 테스트 방법과 완료 기준이 명확한가?

---

## 15. 실습 4: 코드 구현과 테스트

### 15.1 Apply 실행

계획 산출물 검토가 끝났다면 Apply Skill을 실행합니다.

```text
/openspec-apply-change
```

Codex에서는 다음과 같이 호출할 수 있습니다.

```text
$openspec-apply-change
```

실제 도구에서 인식하는 Skill 호출 표기를 사용합니다.

### 15.2 Apply가 수행하는 작업

Apply Skill은 Change의 Tasks를 읽고 작업을 순서대로 구현합니다.

일반적인 수행 흐름은 다음과 같습니다.

```text
tasks.md 읽기
    |
    v
미완료 작업 확인
    |
    v
관련 소스 코드 분석
    |
    v
작업 단위 구현
    |
    v
필요한 테스트 실행
    |
    v
완료한 Task 체크
    |
    v
다음 작업 진행
```

Apply는 실제 코드 파일을 변경하는 작업입니다. 작업 중 요구사항이 모호하거나 설계와 실제 코드가 맞지 않으면 AI가 임의로 범위를 확대하지 않도록 확인해야 합니다.

### 15.3 구현 시 주의 사항

- 기존 기술 스택을 유지합니다.
- 설계에 없는 라이브러리나 아키텍처 변경을 임의로 추가하지 않습니다.
- 기존 CRUD 기능을 유지합니다.
- 각 Task의 완료 기준을 확인합니다.
- 테스트 실패를 숨기거나 테스트를 임의로 삭제하지 않습니다.
- 구현 결과와 명세가 달라지면 계획 문서를 먼저 검토합니다.

### 15.4 테스트 전략

| 테스트 구분 | 확인 내용 |
|---|---|
| 단위 테스트 | dueDate와 priority의 값 검증 |
| API 테스트 | 생성·조회·수정 요청과 응답 |
| Frontend 테스트 | 입력·표시·정렬 동작 |
| 통합 테스트 | 데이터 저장부터 화면 표시까지 |
| 회귀 테스트 | 기존 등록·수정·삭제·완료 기능 |
| 예외 테스트 | 마감일 없음, 잘못된 날짜, 우선순위 누락 등 |

**강의 포인트**

AI가 Task를 완료했다고 표시한 것과 실제 기능이 정상 동작하는 것은 다릅니다. 테스트 결과와 실제 동작을 확인해야 합니다.

---

## 16. 기준 명세 동기화와 Archive

### 16.1 Sync Specs

구현과 테스트가 끝났다면 Delta Spec의 내용을 기준 명세에 반영합니다.

```text
/openspec-sync-specs
```

이 Skill은 Delta Spec을 읽고 기준 명세인 `openspec/specs/`에 변경 내용을 반영합니다.

예를 들어 다음과 같은 변화가 생깁니다.

```text
[변경 전 기준 명세]
Todo는 제목과 완료 상태를 관리한다.

[Delta Spec]
Todo에 마감일 설정 기능을 추가한다.

[Sync 후 기준 명세]
Todo는 제목, 완료 상태, 선택적 마감일을 관리한다.
```

Sync는 변경을 Archive하는 것과는 다른 작업입니다. 기준 명세에 변경 내용을 반영하되 Change 기록은 별도로 남아 있을 수 있습니다.

### 16.2 Archive Change

완료된 Change를 보관합니다.

```text
/openspec-archive-change
```

Archive 전에 다음을 확인합니다.

- 모든 Task가 완료되었는가?
- 신규 기능 테스트가 통과했는가?
- 기존 기능 회귀 테스트가 통과했는가?
- Delta Spec이 실제 구현 결과와 일치하는가?
- 기준 명세 반영이 필요한가?

Archive는 단순히 폴더 이름을 바꾸는 작업이 아닙니다. 완료된 변경을 정리하고 이후 변경 작업에서 참조할 수 있도록 이력을 보관하는 단계입니다.

### 16.3 전체 흐름 다시 보기

```text
Proposal
   |
   v
Delta Spec
   |
   v
Design
   |
   v
Tasks
   |
   v
Apply
   |
   v
테스트 및 검증
   |
   v
Sync Specs
   |
   v
Archive Change
```

---

## 17. 자주 발생하는 혼동과 해결 방법

### 17.1 `/openspec-continue-change`가 없어요.

`openspec-continue-change`는 Optional Skill입니다. 기본 Core 프로필에는 설치되지 않을 수 있습니다.

다음 두 가지 방법을 사용할 수 있습니다.

**방법 A. 현재 설치된 CLI 지침으로 다음 Artifact 작성**

```bash
openspec status --change add-due-date --json
openspec instructions design --change add-due-date --json
```

출력된 지침과 템플릿을 AI 에이전트에 전달하여 Design을 작성합니다.

**방법 B. Optional Skill 설치**

```bash
openspec config profile
openspec update
```

프로필 선택 화면에서 Continue 등 필요한 확장 워크플로를 활성화합니다. 실제 프로필 이름과 선택 항목은 CLI 버전에 따라 확인합니다.

### 17.2 `/openspec-update-change`로 Design을 새로 만들 수 있나요?

일반적으로 Update Change는 기존 계획 Artifact를 수정하는 역할입니다.

아직 파일이 없는 Artifact를 무조건 새로 생성하는 용도로 사용하지 않습니다. 먼저 상태와 작성 지침을 확인합니다.

```bash
openspec status --change add-due-date --json
openspec instructions design --change add-due-date --json
```

### 17.3 `/openspec-sync-specs`는 언제 사용하나요?

Delta Spec의 변경 내용을 기준 명세에 반영할 때 사용합니다.

Design 작성이나 코드 구현을 대신하지 않습니다. 일반적으로 구현 결과를 검토한 뒤 수행합니다.

### 17.4 `/openspec-apply-change`를 실행하면 코드가 수정되나요?

네. Apply Change는 Tasks에 정의된 작업을 실제 코드에 반영하는 Skill입니다.

따라서 구현 전 Proposal, Delta Spec, Design, Tasks를 검토해야 합니다.

### 17.5 `openspec update`와 Update Change는 같은 명령인가요?

아닙니다. 이름이 비슷하지만 역할이 다릅니다.

| 명령 | 역할 |
|---|---|
| `openspec update` | 설치된 OpenSpec Skill과 도구 설정 파일 갱신 |
| `openspec-update-change` | 특정 Change의 기존 계획 문서 수정 및 일관성 검토 |

### 17.6 Skill 이름이 자료와 다르게 표시됩니다.

AI 도구와 설치 버전에 따라 Skill 호출 표기가 다를 수 있습니다.

다음 위치에서 설치된 Skill을 확인할 수 있습니다.

```text
.agents/skills/
```

각 Skill 폴더 안의 `SKILL.md`에서 이름과 역할을 확인합니다.

또한 현재 프로젝트에서 사용할 수 있는 OpenSpec 라우터에 다음과 같이 질문할 수 있습니다.

```text
현재 프로젝트에 설치된 OpenSpec Skill 목록과
각 Skill의 역할 및 호출 방법을 알려 주세요.
```

---

## 18. 팀 협업과 변경 관리 원칙

### 18.1 Change 단위로 작업하기

기능 변경을 하나의 Change로 분리하면 변경 목적과 범위를 추적하기 쉽습니다.

예시:

```text
openspec/changes/
├── add-due-date/
├── add-todo-priority/
└── add-todo-search/
```

서로 관련된 기능이라면 하나의 Change로 묶을 수도 있습니다. 다만 변경 목적과 검증 범위가 지나치게 커지지 않도록 합니다.

### 18.2 Git과 함께 사용하기

OpenSpec의 문서도 프로젝트의 중요한 변경 이력입니다.

따라서 다음 파일을 코드와 함께 Git으로 관리하는 방식을 권장합니다.

- `openspec/config.yaml`
- `openspec/specs/`
- `openspec/changes/`
- `openspec/changes/archive/`

### 18.3 사람이 검토해야 하는 이유

AI가 Proposal, Delta Spec, Design, Tasks를 작성했다고 해서 자동으로 올바른 것은 아닙니다.

사람은 다음을 검토해야 합니다.

- 실제 비즈니스 요구사항과 일치하는가?
- 기존 시스템의 동작을 정확히 파악했는가?
- 기술 설계가 불필요하게 복잡하지 않은가?
- 구현 범위가 적절한가?
- 테스트가 충분한가?

> **핵심 원칙**  
> AI가 문서를 만들고 코드를 구현할 수는 있지만, 요구사항과 설계의 승인 및 결과 검증은 개발자와 담당자의 책임입니다.

---

## 19. 핵심 정리 및 명령어 요약

### 19.1 핵심 개념

| 용어 | 기억할 내용 |
|---|---|
| Spec | 현재 시스템이 제공해야 하는 동작 |
| Change | 하나의 변경 요청을 관리하는 단위 |
| Proposal | 변경의 이유와 범위 |
| Delta Spec | 추가·수정·삭제할 동작 |
| Design | 기술적인 구현 방법 |
| Tasks | 실제 구현 작업 목록 |
| Apply | 소스 코드 구현 |
| Sync | Delta Spec을 기준 명세에 반영 |
| Archive | 완료된 변경 보관 |
| Skill | AI 에이전트의 작업 절차와 지침 |

### 19.2 Skill 요약

| Skill | 주요 역할 |
|---|---|
| `openspec` | OpenSpec 라우터 |
| `openspec-explore` | 아이디어 탐색 |
| `openspec-propose` | 변경 제안과 계획 산출물 생성 |
| `openspec-apply-change` | 코드 구현 |
| `openspec-update-change` | 기존 계획 문서 수정 |
| `openspec-sync-specs` | 기준 명세 동기화 |
| `openspec-archive-change` | 변경 보관 |
| `openspec-continue-change` | 다음 Artifact를 하나씩 생성하는 Optional Skill |
| `openspec-verify-change` | 구현 결과 검증을 돕는 Optional Skill |

### 19.3 CLI 요약

```bash
# 버전 확인
openspec --version

# 프로젝트 초기화
openspec init

# Skill 및 도구 설정 갱신
openspec update

# 변경 목록 확인
openspec list

# 변경 상태 확인
openspec status --change <change-name>

# 변경 상태 JSON 확인
openspec status --change <change-name> --json

# Artifact 작성 지침 확인
openspec instructions <artifact-id> --change <change-name> --json

# 변경 명세 확인
openspec show <change-name>

# 명세 검증
openspec validate <change-name>
```

### 19.4 가장 중요한 실행 순서

```text
1. 기존 프로젝트와 기준 명세 확인
2. Proposal 작성
3. Delta Spec 작성
4. Design 작성
5. Tasks 작성
6. 산출물 검토 및 승인
7. Apply로 코드 구현
8. 테스트 및 결과 검증
9. Sync Specs
10. Archive Change
```

---

## 20. 실습 체크리스트

### 실습 환경

- [ ] 4강 Todo List 프로젝트를 준비했습니다.
- [ ] Node.js와 npm이 설치되어 있습니다.
- [ ] OpenSpec CLI를 설치했습니다.
- [ ] `openspec --version`으로 설치를 확인했습니다.
- [ ] `openspec init`으로 프로젝트를 초기화했습니다.
- [ ] AI 코딩 도구에서 OpenSpec Skill을 인식하는지 확인했습니다.

### 변경 명세

- [ ] 기존 Todo List의 실제 구현 구조를 분석했습니다.
- [ ] 현재 기능을 기준으로 기준 명세를 준비했습니다.
- [ ] 마감일 기능의 Proposal을 작성했습니다.
- [ ] Delta Spec의 ADDED/MODIFIED 구분을 이해했습니다.
- [ ] 기존 동작에 대한 영향 범위를 검토했습니다.

### 설계 및 구현

- [ ] Design 작성 지침을 확인했습니다.
- [ ] `design.md`를 작성했습니다.
- [ ] Tasks 작성 지침을 확인했습니다.
- [ ] `tasks.md`를 작성했습니다.
- [ ] 구현 전에 계획 산출물을 검토했습니다.
- [ ] Apply로 코드를 구현했습니다.
- [ ] 신규 기능 테스트를 수행했습니다.
- [ ] 기존 기능 회귀 테스트를 수행했습니다.

### 마무리

- [ ] 구현 결과와 Delta Spec을 비교했습니다.
- [ ] 기준 명세를 동기화했습니다.
- [ ] 완료된 Change를 Archive했습니다.

---

## 21. 참고 자료

- OpenSpec 공식 저장소: https://github.com/Fission-AI/OpenSpec
- OpenSpec 공식 문서: https://openspec.dev/docs
- 설치 및 프로젝트 설정: https://openspec.dev/docs/setup
- Skills 문서: https://openspec.dev/docs/skills
- 지원 도구 및 호출 방식: https://openspec.dev/docs/supported-tools
- 기본 `spec-driven` 스키마: https://openspec.dev/docs/schemas/spec-driven
- OpenSpec 2.0 업그레이드 안내: https://openspec.dev/docs/upgrade-to-2

---



## 강의 보충: 수강생이 반드시 구분해야 할 세 가지 문서와 세 가지 작업

### 문서의 역할을 한 문장으로 기억하기

| 문서 | 쉬운 설명 | 스스로 확인할 질문 |
|---|---|---|
| Proposal | 변경을 제안하는 이유와 범위 | 왜 바꾸며, 무엇을 바꾸는가? |
| Delta Spec | 시스템 동작의 변경 내용 | 사용자가 관찰하는 동작이 어떻게 달라지는가? |
| Design | 변경을 구현할 기술적 방법 | 기존 코드 구조 안에서 어떻게 구현할 것인가? |
| Tasks | 구현을 위한 구체적인 작업 목록 | 누가 무엇을 어떤 순서로 완료할 것인가? |

### 작업 Skill의 역할을 한 문장으로 기억하기

| Skill | 기억할 표현 | 주로 다루는 대상 |
|---|---|---|
| `openspec-update-change` | 계획서를 고친다 | 진행 중인 Change Artifact |
| `openspec-apply-change` | 코드를 바꾼다 | 소스 코드와 구현 작업 |
| `openspec-sync-specs` | 기준 명세를 갱신한다 | `openspec/specs/`의 기준 명세 |
| `openspec-archive-change` | 완료된 변경을 정리해 보관한다 | 완료된 Change와 Archive |

특히 다음 세 가지를 혼동하지 않아야 합니다.

- **Update Change ≠ Apply Change**: 계획 문서를 수정하는 것과 실제 코드를 수정하는 것은 다릅니다.
- **Apply Change ≠ Sync Specs**: 코드를 구현하는 것과 기준 명세를 갱신하는 것은 다릅니다.
- **Sync Specs ≠ Archive Change**: 기준 명세를 반영하는 것과 완료된 변경을 이력으로 보관하는 것은 다릅니다.

### 강의 진행 시 추천 설명 순서

1. Todo List에 마감일을 추가하는 상황을 제시합니다.
2. 곧바로 코딩했을 때 빠뜨릴 수 있는 질문을 수강생에게 먼저 물어봅니다.
3. Proposal에서 변경 이유와 범위를 정리합니다.
4. Delta Spec에서 사용자가 관찰할 동작과 예외 상황을 구체화합니다.
5. Design에서 데이터·API·화면·호환성·테스트 방식을 결정합니다.
6. Tasks를 작은 구현 단위로 나누고 누락 여부를 검토합니다.
7. 검토가 끝난 뒤 Apply로 구현하고 테스트합니다.
8. 구현된 동작을 기준 명세에 반영하고 Archive로 변경 이력을 정리합니다.

**마지막으로 전달할 메시지:** 명세는 구현 전에 한 번 작성하고 버리는 문서가 아닙니다. 변경이 생길 때마다 현재 시스템의 동작을 설명하는 기준을 함께 관리해야 코드와 문서가 같은 방향을 유지할 수 있습니다.

## 강사용 마지막 정리

이번 강의에서 가장 중요한 것은 명령어를 외우는 것이 아닙니다.

기존 시스템을 변경할 때 다음 질문에 순서대로 답하는 습관을 익히는 것입니다.

1. **왜 변경하는가?** — Proposal
2. **무엇이 달라지는가?** — Delta Spec
3. **어떻게 구현할 것인가?** — Design
4. **어떤 작업이 필요한가?** — Tasks
5. **실제 구현이 명세와 일치하는가?** — Apply 및 검증
6. **최신 기준 명세에 반영했는가?** — Sync 및 Archive

OpenSpec은 AI가 코드를 빠르게 만드는 것에만 초점을 두지 않습니다.

**변경의 이유와 범위를 명확히 하고, 설계와 구현을 연결하며, 변경 이후에도 시스템의 기준 명세를 유지하도록 돕는 도구입니다.**
