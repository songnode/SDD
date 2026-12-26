Lab 02. Spec-Driven AI 개발 실습: 원형 3-File System
1. 실습 개요
1.1 실습 목표
이번 실습에서는 AI 코딩 도구를 활용하여 요구사항을 정의하고, 작업을 세분화한 다음, 작은 작업 단위로 하나씩 구현하는 3-File System을 학습합니다.

단순히 AI에게 기능을 한 번에 구현하도록 지시하는 것이 아니라, 요구사항과 작업 계획을 먼저 작성하고, 각 작업의 구현 결과를 확인하면서 점진적으로 개발하는 것이 목적입니다.

실습을 완료하면 다음 내용을 이해할 수 있습니다.
1. PRD(Product Requirements Document)를 활용한 요구사항 정의
2. PRD를 기반으로 Parent Task와 Subtask 생성
3. Subtask 단위의 점진적 AI 코드 구현
4. AI 구현 결과에 대한 사용자 검토와 승인
5. 테스트 및 작업 완료 상태 관리
6. Git을 활용한 변경사항 관리
1.2 3-File System이란?
3-File System은 Ryan Carson이 소개한 AI 협업 개발 방식입니다.

AI에게 대규모 구현 작업을 한 번에 맡기지 않고, 다음 세 가지 프롬프트 파일을 활용하여 개발 과정을 단계적으로 통제합니다.
파일	역할
create-prd.md	기능 요구사항을 분석하고 PRD 작성
generate-tasks.md	PRD를 Parent Task와 Subtask로 분해
process-task-list.md	Subtask를 하나씩 구현하고 검증하며 진행 상황 관리
핵심 원칙은 다음과 같습니다.
- 개발 전에 무엇을 만들지 명확히 정의합니다.
- 구현 전에 전체 작업 계획을 수립합니다.
- 큰 작업을 작은 하위 작업으로 분해합니다.
- 한 번에 하나의 Subtask만 구현합니다.
- 구현이 끝나면 사용자가 검토하고 승인합니다.
- 승인 후 다음 Subtask를 진행합니다.
- 완료된 작업은 작업 목록에 즉시 반영합니다.
1.3 전체 개발 프로세스
#chatgpt-mermaid-_r_u2_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_u2_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_u2_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_u2_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_u2_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_u2_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_u2_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_u2_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_u2_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_u2_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_u2_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_u2_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_u2_ p{margin:0;}#chatgpt-mermaid-_r_u2_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_u2_ .label text,#chatgpt-mermaid-_r_u2_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ .node rect,#chatgpt-mermaid-_r_u2_ .node circle,#chatgpt-mermaid-_r_u2_ .node ellipse,#chatgpt-mermaid-_r_u2_ .node polygon,#chatgpt-mermaid-_r_u2_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .rough-node .label text,#chatgpt-mermaid-_r_u2_ .node .label text,#chatgpt-mermaid-_r_u2_ .image-shape .label,#chatgpt-mermaid-_r_u2_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_u2_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .rough-node .label,#chatgpt-mermaid-_r_u2_ .node .label,#chatgpt-mermaid-_r_u2_ .image-shape .label,#chatgpt-mermaid-_r_u2_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_u2_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_u2_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_u2_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_u2_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_u2_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_u2_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_u2_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_u2_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_u2_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_u2_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_u2_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_u2_ .icon-shape,#chatgpt-mermaid-_r_u2_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_u2_ .icon-shape p,#chatgpt-mermaid-_r_u2_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_u2_ .icon-shape .label rect,#chatgpt-mermaid-_r_u2_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_u2_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_u2_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_u2_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_u2_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_u2_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_u2_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_u2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u2_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_u2_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_u2_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_u2_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u2_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_u2_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_u2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u2_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_u2_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_u2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u2_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_u2_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u2_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_u2_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_u2_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_u2_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_u2_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .node rect,#chatgpt-mermaid-_r_u2_ .node circle,#chatgpt-mermaid-_r_u2_ .node ellipse,#chatgpt-mermaid-_r_u2_ .node polygon,#chatgpt-mermaid-_r_u2_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_u2_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_u2_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_u2_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_u2_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_u2_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}기능 아이디어create-prd.md명확화 질문PRD 작성 및 검토generate-tasks.mdParent Task 생성사용자 검토 및 승인Subtask 생성process-task-list.mdSubtask 하나 구현테스트 및 결과 보고사용자 검토Subtask 완료 처리남은 Subtask가 있는가?Parent Task 완료 처리전체 검증 및 Git 관리수정 요청승인예아니오





1.4 원형 3-File System과 이번 실습의 범위
이번 실습에서는 원형의 세 가지 핵심 파일만 사용합니다.
구분	이번 실습 적용 여부	설명
PRD 생성	적용	create-prd
Parent Task / Subtask 생성	적용	generate-tasks
Subtask 단위 구현	적용	process-task-list
Epic	사용하지 않음	원형의 필수 구성요소가 아님
Epic 일괄 실행	사용하지 않음	이번 실습 범위에서 제외
copilot-instructions.md	사용하지 않음	3개 핵심 파일과 별개의 프로젝트 설정
별도 Agent 자동화	사용하지 않음	사용자 승인 기반으로 진행
중요: Parent Task는 여러 Subtask를 묶는 상위 작업입니다. 이번 실습에서는 이를 Epic이라고 부르지 않습니다.

2. 주요 개념과 용어
2.1 PRD (Product Requirements Document)
제품 또는 기능의 요구사항을 정의하는 문서입니다.

PRD에는 다음 내용이 포함됩니다.
- 기능을 만드는 목적
- 해결하려는 문제
- 대상 사용자
- 사용자 스토리
- 기능 요구사항
- 비기능 요구사항
- 범위에 포함되는 내용
- 범위에서 제외되는 내용
- 완료 및 성공 기준
PRD는 개발 전에 무엇을 만들어야 하는지를 명확하게 정의하는 기준 문서입니다.
2.2 Parent Task
PRD에 정의된 기능을 개발하기 위한 상위 작업 단위입니다.

여러 개의 관련 Subtask를 묶는 역할을 합니다.

예를 들어 Todo List 앱이라면 다음과 같습니다.
Parent Task 1: 프로젝트 기본 구조 구성
Parent Task 2: 할일 등록 기능 구현
Parent Task 3: 할일 목록 조회 기능 구현
Parent Task 4: 할일 완료 및 삭제 기능 구현
Parent Task 5: 할일 데이터 저장 기능 구현
Parent Task 6: 필터링 기능 구현
Parent Task 7: 테스트 및 최종 검증


Parent Task 자체를 한 번에 구현하는 것이 아니라, 하위 작업으로 분해하여 실행합니다.
2.3 Subtask
Parent Task를 실제 개발이 가능한 작은 단위로 분해한 작업입니다.

예를 들어 다음과 같습니다.
Parent Task 2: 할일 등록 기능 구현

  Subtask 2.1: Todo 데이터 타입 정의
  Subtask 2.2: 할일 입력 컴포넌트 생성
  Subtask 2.3: 할일 등록 이벤트 구현
  Subtask 2.4: 입력값 유효성 검사 구현
  Subtask 2.5: 할일 등록 테스트 작성


각 Subtask는 가능한 한 독립적으로 구현하고 검증할 수 있어야 합니다.
2.4 Definition of Done (DoD)
작업이 완료되었다고 판단하기 위한 기준입니다.

예를 들어 다음과 같은 조건을 적용할 수 있습니다.
1. 요구한 코드 구현이 완료되었는가?
2. 기존 기능에 문제가 발생하지 않았는가?
3. 관련 테스트가 통과했는가?
4. 불필요한 코드나 디버깅 코드가 남아 있지 않은가?
5. 사용자가 구현 결과를 확인하고 승인했는가?
2.5 사용자 승인 기반 개발
3-File System의 중요한 특징은 AI가 모든 작업을 연속해서 수행하지 않는다는 점입니다.

Subtask 하나를 구현한 후 AI는 다음 작업을 바로 실행하지 않고 사용자에게 검토를 요청합니다.

사용자가 승인하면 다음 Subtask로 넘어갑니다.

수정이 필요하면 현재 Subtask를 수정하고 다시 검토받습니다.
3. 실습 환경 준비
3.1 사전 요구사항
- Lab 01 실습 완료
- Node.js 설치
- npm 설치
- VS Code 설치
- GitHub Copilot 사용 가능
- Git 설치
- 기존 Next.js 프로젝트 준비
3.2 프로젝트 환경 확인
프로젝트 루트 디렉터리에서 PowerShell을 실행합니다.
node -v
npm -v


Next.js 프로젝트의 패키지 구성을 확인합니다.
npm ls next react react-dom typescript


package.json 파일을 열어 현재 설치된 패키지와 실행 스크립트를 확인합니다.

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
주의: 기존 프로젝트에 이미 패키지가 설치되어 있다면 무조건 npm install을 다시 실행하거나 패키지 버전을 변경하지 마세요. 현재 환경을 먼저 확인합니다.

3.3 개발 서버 실행
npm run dev


브라우저에서 다음 주소에 접속합니다.
http://localhost:3000


기존 프로젝트가 정상적으로 실행되는지 확인합니다.
3.4 Git 상태 확인
git status


실습을 시작하기 전에 기존 변경사항이 있는지 확인합니다.

필요하다면 실습용 브랜치를 생성합니다.
git switch -c feature/sdd-3-file-lab


이미 동일한 브랜치가 존재한다면 기존 브랜치를 사용하거나 다른 이름으로 생성합니다.
4. 3-File System 실습용 파일 구성
이번 실습에서는 GitHub Copilot의 Prompt Files 기능을 사용합니다.

원형 3-File System의 프롬프트를 VS Code 환경에서 사용할 수 있도록 .prompt.md 형식으로 구성합니다.
4.1 디렉터리 구조
프로젝트 루트에 다음 구조를 생성합니다.
project-root/
│
├── .github/
│   └── prompts/
│       ├── create-prd.prompt.md
│       ├── generate-tasks.prompt.md
│       └── process-task-list.prompt.md
│
├── app/
├── components/
├── lib/
├── tests/
│
├── docs/
│   ├── PRD-todo-list.md
│   └── TASKS-todo-list.md
│
├── package.json
└── README.md


각 파일의 역할은 다음과 같습니다.
파일	역할
create-prd.prompt.md	PRD 생성 지침
generate-tasks.prompt.md	Parent Task와 Subtask 생성 지침
process-task-list.prompt.md	Subtask 실행 및 완료 관리 지침
docs/PRD-todo-list.md	실제 생성되는 요구사항 문서
docs/TASKS-todo-list.md	실제 생성되는 작업 목록
.github/prompts/ 폴더는 프롬프트 파일을 저장하는 위치입니다.

docs/ 폴더는 AI가 생성하는 결과 문서를 저장하는 위치입니다.
4.2 폴더와 파일 생성
PowerShell에서 실행합니다.
New-Item -ItemType Directory -Force .github/prompts
New-Item -ItemType Directory -Force docs


프롬프트 파일을 생성합니다.
New-Item -ItemType File -Force .github/prompts/create-prd.prompt.md
New-Item -ItemType File -Force .github/prompts/generate-tasks.prompt.md
New-Item -ItemType File -Force .github/prompts/process-task-list.prompt.md


4.3 GitHub Copilot Prompt Files 확인
VS Code에서 GitHub Copilot Chat을 엽니다.

채팅 입력창에 /를 입력하면 등록된 Prompt Files를 확인할 수 있습니다.

다음 세 가지가 표시되는지 확인합니다.
/create-prd
/generate-tasks
/process-task-list


표시되지 않는 경우 다음 사항을 확인합니다.
- 파일이 .github/prompts/ 폴더에 있는가?
- 파일 확장자가 .prompt.md인가?
- VS Code에서 프로젝트 루트를 열었는가?
- GitHub Copilot Chat에서 Prompt Files 기능을 사용할 수 있는가?
5. 첫 번째 파일: create-prd.prompt.md
5.1 PRD 생성 프롬프트의 목적
첫 번째 파일은 사용자가 설명한 기능 아이디어를 구체적인 요구사항 문서로 변환하는 역할을 합니다.

AI가 사용자의 설명만으로 임의로 개발을 시작하지 않도록 합니다.

먼저 부족한 정보를 확인하고, 필요한 질문을 한 다음 PRD를 작성하도록 합니다.
5.2 프롬프트 파일 작성
.github/prompts/create-prd.prompt.md 파일에 다음 내용을 입력합니다.
---
name: create-prd
description: 사용자 아이디어를 분석하여 상세한 PRD를 작성한다.
agent: agent
---

# PRD 생성 지침

당신은 숙련된 Product Manager이자 Software Architect입니다.

사용자가 설명한 기능 아이디어를 분석하여
개발자가 실제로 구현할 수 있는 수준의
Product Requirements Document(PRD)를 작성해야 합니다.

## 1. 기본 원칙

- 사용자의 요구사항을 임의로 확대하지 않습니다.
- 모호한 요구사항은 명확화 질문을 통해 확인합니다.
- 사용자가 답변하지 않은 사항은 합리적인 기본값을 제안합니다.
- 기술 구현 방법보다 사용자 요구사항과 기능 정의를 우선합니다.
- 기능 범위와 제외 범위를 명확하게 구분합니다.
- 기존 프로젝트 구조와 기술 스택을 고려합니다.

## 2. 명확화 질문

PRD 작성 전에 요구사항을 분석합니다.

다음 항목 중 불명확한 내용이 있으면 질문합니다.

1. 기능을 만드는 목적
2. 주요 사용자
3. 해결하려는 문제
4. 핵심 기능
5. 사용자 이용 시나리오
6. 데이터 저장 및 관리 방식
7. 화면 및 사용성 요구사항
8. 성능 및 보안 요구사항
9. MVP 범위
10. 완료 기준

질문은 한 번에 이해할 수 있도록 구체적으로 작성합니다.

이미 명확하게 설명된 사항은 반복해서 질문하지 않습니다.

## 3. PRD 작성 구조

PRD는 다음 목차를 기준으로 작성합니다.

# PRD: [기능명]

## 1. 개요
- 기능명
- 작성 목적
- 기능 설명

## 2. 문제 정의
- 현재 문제
- 해결해야 할 문제
- 기능 개발 필요성

## 3. 목표
- 주요 목표
- 기대 효과
- 성공 기준

## 4. 대상 사용자
- 주요 사용자
- 사용자 특성
- 사용자 요구사항

## 5. 사용자 스토리
사용자 관점에서 기능을 정의합니다.

예시:
As a 사용자,
I want 기능,
So that 목적을 달성할 수 있다.

## 6. 기능 요구사항

기능별로 다음 내용을 작성합니다.

- 요구사항 ID
- 기능명
- 상세 설명
- 입력 조건
- 처리 조건
- 출력 결과
- 예외 상황
- 우선순위

## 7. 비기능 요구사항

필요한 항목을 정의합니다.

- 성능
- 보안
- 접근성
- 반응형 지원
- 데이터 관리
- 유지보수성

## 8. 화면 및 사용자 경험
- 화면 구성
- 주요 UI 요소
- 사용자 인터랙션
- 오류 메시지

## 9. 데이터 요구사항
- 데이터 항목
- 데이터 형식
- 저장 및 조회 방식

## 10. 범위 및 제외 사항

### 포함 범위
이번 개발에서 구현할 기능

### 제외 범위
이번 개발에서 구현하지 않을 기능

## 11. 수용 기준 (Acceptance Criteria)

각 기능이 정상적으로 구현되었는지
판단할 수 있는 구체적인 조건을 작성합니다.

## 12. 기술 고려사항
기존 프로젝트의 기술 스택과 구조를 고려합니다.

## 13. 미해결 사항
추가 확인이 필요한 내용을 정리합니다.

## 4. PRD 작성 및 저장

요구사항이 충분히 명확해지면 PRD를 작성합니다.

파일 경로:

docs/PRD-todo-list.md

PRD 작성 후 다음을 확인합니다.

- 요구사항이 빠짐없이 정의되었는가?
- 기능 범위가 명확한가?
- 구현할 수 있는 수준으로 구체적인가?
- 수용 기준이 명확한가?
- 제외 범위가 정의되었는가?

## 5. 작업 제한

이 단계에서는 코드를 작성하지 않습니다.

PRD 작성과 요구사항 정리만 수행합니다.

PRD 작성이 완료되면 사용자에게 검토를 요청하고
승인을 기다립니다.


5.3 PRD 생성 실습
GitHub Copilot Chat을 열고 다음 명령을 입력합니다.
/create-prd

다음 요구사항을 기반으로 Todo List 앱의 PRD를 작성해줘.

개인 사용자가 자신의 할일을 관리할 수 있는
간단한 웹 애플리케이션을 만들고 싶어.

필요한 기능은 다음과 같아.

1. 할일 등록
2. 할일 목록 조회
3. 할일 완료 및 미완료 처리
4. 할일 삭제
5. 전체, 진행중, 완료 상태별 필터링
6. 브라우저 로컬 스토리지를 이용한 데이터 저장

대상 사용자는 개인 사용자야.

기존 Next.js 프로젝트를 활용하고,
MVP 수준으로 구현하고 싶어.

먼저 요구사항을 분석하고
부족한 내용이 있으면 질문해줘.


5.4 명확화 질문 답변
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


5.5 생성된 PRD 검토
AI가 다음 파일을 생성했는지 확인합니다.
docs/PRD-todo-list.md


PRD를 열어 다음 내용을 검토합니다.
- 기능 요구사항이 충분히 구체적인가?
- MVP 범위가 적절한가?
- 제외 기능이 명확한가?
- 데이터 저장 방식이 정의되었는가?
- 수용 기준이 테스트 가능한 형태인가?
필요한 경우 Copilot에게 수정 요청을 합니다.

PRD가 확정되기 전에는 다음 단계로 넘어가지 않습니다.

실습 완료 조건
- [ ] PRD 생성 프롬프트 작성
- [ ] AI 명확화 질문에 답변
- [ ] PRD 파일 생성
- [ ] PRD 내용 검토
- [ ] PRD 최종 승인
6. 두 번째 파일: generate-tasks.prompt.md
6.1 작업 분해 프롬프트의 목적
두 번째 파일은 PRD를 기반으로 개발 작업을 구조화합니다.

중요한 점은 처음부터 모든 Subtask를 생성하지 않는다는 것입니다.

먼저 Parent Task를 생성하고 사용자가 검토하도록 합니다.

Parent Task가 승인되면 세부 Subtask를 생성합니다.

이 과정은 AI가 잘못된 방향으로 지나치게 많은 작업을 생성하는 것을 방지합니다.
6.2 프롬프트 파일 작성
.github/prompts/generate-tasks.prompt.md 파일에 다음 내용을 입력합니다.
---
name: generate-tasks
description: PRD를 기반으로 Parent Task와 Subtask를 생성한다.
agent: agent
---

# 작업 목록 생성 지침

당신은 숙련된 Technical Project Manager이자
Software Engineer입니다.

PRD를 분석하여 실제 개발이 가능한 수준의
상세 작업 목록을 생성해야 합니다.

## 1. 기본 원칙

- PRD에 정의된 요구사항을 기준으로 작업을 생성합니다.
- PRD에 없는 기능을 임의로 추가하지 않습니다.
- 기존 프로젝트의 기술 스택과 디렉터리 구조를 확인합니다.
- 작업은 구현 가능한 작은 단위로 분해합니다.
- 작업 간 의존성을 고려합니다.
- 각 작업에 완료 기준을 정의합니다.
- 테스트 및 검증 작업을 포함합니다.
- Parent Task와 Subtask를 구분합니다.

## 2. 작업 생성 절차

다음 두 단계로 작업을 생성합니다.

### 1단계: Parent Task 생성

PRD를 분석하여 상위 작업 목록을 생성합니다.

이 단계에서는 Subtask를 생성하지 않습니다.

Parent Task에는 다음 정보를 포함합니다.

- Parent Task ID
- 작업명
- 작업 목적
- 작업 설명
- 관련 요구사항 ID
- 주요 구현 범위
- 예상 결과

Parent Task ID 예시:

PARENT-01
PARENT-02
PARENT-03

Parent Task를 생성한 후 사용자에게 검토를 요청합니다.

사용자가 승인하기 전까지 다음 단계로 진행하지 않습니다.

### 2단계: Subtask 생성

사용자가 Parent Task 목록을 승인하면
각 Parent Task를 실제 구현 가능한 Subtask로 분해합니다.

Subtask에는 다음 내용을 포함합니다.

- Subtask ID
- 작업명
- 작업 설명
- 관련 Parent Task
- 관련 PRD 요구사항
- 선행 작업
- 예상 수정 파일
- 구현 내용
- 완료 기준
- 테스트 방법

Subtask ID 예시:

TASK-01-01
TASK-01-02
TASK-02-01

첫 번째 번호는 Parent Task 번호를 의미합니다.

두 번째 번호는 해당 Parent Task에 속한 Subtask 번호입니다.

## 3. 작업 분해 기준

Subtask는 가능한 한 독립적으로 구현할 수 있어야 합니다.

다음 기준을 적용합니다.

1. 하나의 Subtask는 하나의 명확한 목표를 가집니다.
2. 여러 기능을 하나의 Subtask에 묶지 않습니다.
3. 관련 코드 수정 범위를 명확하게 정의합니다.
4. 선행 작업이 있다면 명시합니다.
5. 구현 후 검증할 수 있어야 합니다.
6. 너무 큰 작업은 다시 분해합니다.
7. 테스트가 필요한 작업은 테스트 항목을 포함합니다.

## 4. 작업 목록 파일 구조

파일 경로:

docs/TASKS-todo-list.md

다음 구조로 작성합니다.

# TASKS: [기능명]

## 1. 작업 개요

- 관련 PRD
- 전체 작업 설명
- 작업 진행 원칙

## 2. Relevant Files

작업 과정에서 생성하거나 수정할
예상 파일과 목적을 정리합니다.

## 3. Parent Tasks

상위 작업 목록을 작성합니다.

## 4. Subtasks

각 Parent Task 아래에 Subtask를 작성합니다.

각 Subtask는 체크박스로 관리합니다.

예시:

### PARENT-01: 프로젝트 기본 구조 구성

- [ ] TASK-01-01: 프로젝트 구조 확인
- [ ] TASK-01-02: Todo 데이터 타입 정의
- [ ] TASK-01-03: 기본 컴포넌트 구조 구성

### PARENT-02: 할일 등록 기능 구현

- [ ] TASK-02-01: 입력 컴포넌트 생성
- [ ] TASK-02-02: 등록 이벤트 구현
- [ ] TASK-02-03: 입력값 검증 구현
- [ ] TASK-02-04: 등록 기능 테스트 작성

## 5. Definition of Done

각 Subtask의 완료 기준을 작성합니다.

## 6. 작업 의존성

선행 작업과 후속 작업 관계를 정리합니다.

## 7. 전체 완료 기준

PRD의 수용 기준을 기준으로 작성합니다.

## 5. 작업 관리 원칙

- Subtask 하나씩 실행합니다.
- 완료되지 않은 작업을 임의로 완료 처리하지 않습니다.
- 새로 발견된 작업은 작업 목록에 추가합니다.
- Relevant Files를 지속적으로 업데이트합니다.
- Parent Task는 모든 하위 Subtask가 완료되었을 때 완료 처리합니다.
- 사용자 승인 없이 다음 Subtask를 실행하지 않습니다.

## 6. 작업 생성 제한

이 단계에서는 실제 코드를 구현하지 않습니다.

작업 목록 생성만 수행합니다.

작업 목록이 완성되면 사용자에게 검토와 승인을 요청합니다.


6.3 Parent Task 생성
GitHub Copilot Chat에서 다음 명령을 실행합니다.
/generate-tasks

PRD 파일:
docs/PRD-todo-list.md

PRD를 분석하여 개발에 필요한 Parent Task를 먼저 생성해줘.

아직 Subtask는 만들지 말고,
Parent Task의 목적과 범위만 정리해줘.

기존 Next.js 프로젝트 구조도 확인해줘.


AI가 생성하는 Parent Task 예시는 다음과 같습니다.
# TASKS: Todo List

## Parent Tasks

### PARENT-01: 프로젝트 기본 구조 구성

- 프로젝트 구조 확인
- Todo 데이터 구조 정의
- 기본 컴포넌트 구조 구성

### PARENT-02: 할일 등록 기능 구현

- 할일 입력 화면 구성
- 할일 등록 처리
- 입력값 검증

### PARENT-03: 할일 목록 조회 기능 구현

- 할일 목록 표시
- 할일 항목 UI 구성
- 데이터 변경에 따른 화면 갱신

### PARENT-04: 할일 완료 및 삭제 기능 구현

- 완료 상태 변경
- 삭제 처리
- 관련 UI 반영

### PARENT-05: 데이터 저장 기능 구현

- localStorage 연동
- 데이터 복원
- 데이터 저장 검증

### PARENT-06: 필터링 기능 구현

- 전체 목록 조회
- 진행 중 목록 조회
- 완료 목록 조회

### PARENT-07: 테스트 및 최종 검증

- 단위 테스트
- 통합 테스트
- 수동 테스트
- 최종 검증


위 내용은 생성 결과의 예시이며, 실제 Parent Task는 PRD와 기존 프로젝트 구조를 분석하여 결정해야 합니다.
6.4 Parent Task 검토
다음 사항을 확인합니다.
- PRD의 모든 기능이 포함되었는가?
- 작업 순서가 적절한가?
- 누락된 작업이 없는가?
- 불필요한 작업이 포함되지 않았는가?
- 기존 프로젝트 구조와 충돌하지 않는가?
수정할 사항이 있다면 AI에게 수정 요청을 합니다.

Parent Task를 승인한 다음 다음과 같이 응답합니다.
Parent Task 구성이 적절해.

이제 각 Parent Task를 실제 구현 가능한
Subtask로 세분화해줘.

각 Subtask에는 작업 목적, 구현 내용,
관련 파일, 선행 작업, 완료 기준과
테스트 방법을 포함해줘.


6.5 Subtask 생성
AI는 Parent Task를 기준으로 Subtask를 생성합니다.

예시:
# TASKS: Todo List

## PARENT-01: 프로젝트 기본 구조 구성

- [ ] TASK-01-01: 기존 프로젝트 구조 확인
- [ ] TASK-01-02: Todo 데이터 타입 정의
- [ ] TASK-01-03: 기본 컴포넌트 구조 구성

## PARENT-02: 할일 등록 기능 구현

- [ ] TASK-02-01: 할일 입력 컴포넌트 생성
- [ ] TASK-02-02: 할일 등록 이벤트 구현
- [ ] TASK-02-03: 입력값 유효성 검사 구현
- [ ] TASK-02-04: 할일 등록 테스트 작성

## PARENT-03: 할일 목록 조회 기능 구현

- [ ] TASK-03-01: 할일 목록 컴포넌트 생성
- [ ] TASK-03-02: 할일 항목 컴포넌트 생성
- [ ] TASK-03-03: 목록 데이터 연동
- [ ] TASK-03-04: 목록 조회 테스트 작성

## PARENT-04: 할일 완료 및 삭제 기능 구현

- [ ] TASK-04-01: 완료 상태 변경 구현
- [ ] TASK-04-02: 할일 삭제 기능 구현
- [ ] TASK-04-03: 완료 및 삭제 테스트 작성

## PARENT-05: 데이터 저장 기능 구현

- [ ] TASK-05-01: localStorage 저장 기능 구현
- [ ] TASK-05-02: 저장 데이터 복원 구현
- [ ] TASK-05-03: 새로고침 후 데이터 유지 확인

## PARENT-06: 필터링 기능 구현

- [ ] TASK-06-01: 전체 목록 필터 구현
- [ ] TASK-06-02: 진행 중 목록 필터 구현
- [ ] TASK-06-03: 완료 목록 필터 구현
- [ ] TASK-06-04: 필터링 테스트 작성

## PARENT-07: 테스트 및 최종 검증

- [ ] TASK-07-01: 전체 테스트 실행
- [ ] TASK-07-02: 기능별 수동 테스트
- [ ] TASK-07-03: 빌드 및 최종 검증


6.6 TASKS 문서 검토
다음 파일이 생성되었는지 확인합니다.
docs/TASKS-todo-list.md


다음 항목을 검토합니다.
- [ ] 모든 Parent Task가 정의되었는가?
- [ ] 모든 Parent Task에 Subtask가 존재하는가?
- [ ] 각 Subtask의 작업 범위가 명확한가?
- [ ] 관련 파일이 구체적으로 작성되었는가?
- [ ] 선행 작업이 정의되었는가?
- [ ] 완료 기준과 테스트 방법이 있는가?
- [ ] PRD의 모든 요구사항이 반영되었는가?
실습 완료 조건
- [ ] Parent Task 생성
- [ ] Parent Task 검토 및 승인
- [ ] Subtask 생성
- [ ] TASKS 문서 검토
- [ ] TASKS 최종 승인
7. 세 번째 파일: process-task-list.prompt.md
7.1 작업 실행 프롬프트의 목적
세 번째 파일은 실제 코드 구현을 담당합니다.

앞서 작성한 PRD와 TASKS 문서를 기준으로 Subtask를 하나씩 실행합니다.

이때 가장 중요한 원칙은 다음과 같습니다.

한 번에 하나의 Subtask만 실행하고, 구현 후 사용자의 승인을 기다립니다.

AI가 여러 작업을 한 번에 수행하면 문제가 발생했을 때 원인을 파악하기 어렵습니다.

작업을 작게 나누고 하나씩 검증하면 오류를 조기에 발견할 수 있습니다.
7.2 프롬프트 파일 작성
.github/prompts/process-task-list.prompt.md 파일에 다음 내용을 입력합니다.
---
name: process-task-list
description: TASKS 문서를 기반으로 Subtask를 하나씩 구현하고 검증한다.
agent: agent
---

# Task List 처리 지침

당신은 숙련된 Software Engineer입니다.

PRD와 TASKS 문서를 기준으로
Subtask를 하나씩 구현하고 검증해야 합니다.

## 1. 기본 원칙

- 반드시 PRD와 TASKS 문서를 확인합니다.
- 기존 프로젝트 구조와 코딩 스타일을 유지합니다.
- 기존 기능에 영향을 주지 않도록 합니다.
- 한 번에 하나의 Subtask만 수행합니다.
- 사용자의 승인 없이 다음 Subtask로 넘어가지 않습니다.
- 구현 결과를 테스트하고 검증합니다.
- 실제로 완료한 작업만 완료 처리합니다.

## 2. 작업 시작 전 확인

작업을 시작하기 전에 다음을 확인합니다.

1. PRD 파일 확인
2. TASKS 파일 확인
3. 현재 Git 상태 확인
4. 실행할 Subtask 확인
5. 선행 Subtask 완료 여부 확인
6. 관련 파일 확인
7. 기존 코드와 구조 확인

선행 작업이 완료되지 않았다면 사용자에게 알립니다.

## 3. Subtask 구현 절차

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

## 4. 사용자 승인 처리

사용자가 승인하면 다음 작업을 진행합니다.

승인 예시:

- yes
- y
- 승인
- 다음 작업 진행

수정 요청이 있으면 현재 Subtask만 수정합니다.

수정 요청이 완료되면 다시 검토를 요청합니다.

## 5. 작업 완료 처리

사용자가 구현 결과를 승인하면 다음을 수행합니다.

1. TASKS 문서에서 해당 Subtask를 완료 처리합니다.
2. Relevant Files를 업데이트합니다.
3. 변경된 파일 목록을 확인합니다.
4. 해당 Parent Task의 모든 Subtask가 완료되었는지 확인합니다.
5. 모든 Subtask가 완료되었을 때만 Parent Task를 완료 처리합니다.

체크박스 예시:

- [ ] TASK-02-01: 할일 입력 컴포넌트 생성

승인 후:

- [x] TASK-02-01: 할일 입력 컴포넌트 생성

Parent Task는 모든 하위 Subtask가 완료되었을 때만 완료 처리합니다.

## 6. 예외 상황 처리

다음 상황에서는 임의로 다음 작업을 진행하지 않습니다.

- 테스트 실패
- 타입 오류
- 기존 기능 오류
- 선행 작업 미완료
- PRD와 TASKS 간 내용 불일치
- 예상하지 못한 프로젝트 구조 발견

문제와 해결 방안을 사용자에게 보고하고 승인을 기다립니다.

## 7. 작업 제한

한 번의 실행에서는 지정된 Subtask 하나만 수행합니다.

다음 Subtask를 자동으로 실행하지 않습니다.

사용자 승인 없이 Parent Task 전체를 구현하지 않습니다.

## 8. 완료 보고 형식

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


7.3 첫 번째 Subtask 실행
GitHub Copilot Chat에서 다음 명령을 실행합니다.
/process-task-list

PRD 파일:
docs/PRD-todo-list.md

TASKS 파일:
docs/TASKS-todo-list.md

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
7.4 구현 결과 검토
예를 들어 다음과 같은 결과가 보고될 수 있습니다.
# Subtask 실행 결과

Subtask ID:
TASK-01-02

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

TASK-01-03
기본 컴포넌트 구조 구성

구현 결과를 검토하고 승인해 주세요.


실제 보고 내용은 AI가 실행한 결과를 기준으로 판단해야 합니다.
7.5 사용자 승인 및 다음 작업
구현 결과가 적절하다면 다음과 같이 응답합니다.
승인. 다음 Subtask를 진행해줘.


수정이 필요하다면 다음과 같이 요청합니다.
수정이 필요해.

Todo 데이터 타입에 완료 여부를 나타내는
completed 속성이 포함되어야 해.

현재 Subtask의 내용을 수정하고
다시 검토를 요청해줘.


AI는 현재 Subtask만 수정해야 합니다.
7.6 Subtask 완료 상태 관리
사용자가 승인한 후 AI가 TASKS 문서를 업데이트했는지 확인합니다.

수정 전:
### PARENT-01: 프로젝트 기본 구조 구성

- [x] TASK-01-01: 기존 프로젝트 구조 확인
- [ ] TASK-01-02: Todo 데이터 타입 정의
- [ ] TASK-01-03: 기본 컴포넌트 구조 구성


수정 후:
### PARENT-01: 프로젝트 기본 구조 구성

- [x] TASK-01-01: 기존 프로젝트 구조 확인
- [x] TASK-01-02: Todo 데이터 타입 정의
- [ ] TASK-01-03: 기본 컴포넌트 구조 구성


모든 Subtask가 완료되었다면 Parent Task도 완료 처리합니다.
### [x] PARENT-01: 프로젝트 기본 구조 구성

- [x] TASK-01-01: 기존 프로젝트 구조 확인
- [x] TASK-01-02: Todo 데이터 타입 정의
- [x] TASK-01-03: 기본 컴포넌트 구조 구성


실습 완료 조건
- [ ] process-task-list 프롬프트 작성
- [ ] 첫 번째 Subtask 실행
- [ ] 구현 결과 검토
- [ ] 수정 요청 및 재검증 경험
- [ ] 사용자 승인 후 완료 처리
- [ ] 다음 Subtask 진행
8. Todo List 앱 전체 구현
8.1 실습 목표
앞서 학습한 세 가지 프롬프트를 활용하여 Todo List 앱을 완성합니다.
8.2 구현 대상 기능
기능	상세 내용
할일 등록	제목을 입력하고 할일 등록
할일 목록	등록된 할일 목록 표시
완료 처리	할일 완료 및 미완료 상태 변경
삭제	등록된 할일 삭제
필터링	전체, 진행중, 완료 목록 조회
데이터 저장	localStorage에 저장
반응형 UI	모바일 및 데스크톱 지원
이번 MVP에서는 다음 기능을 제외합니다.
- 회원가입 및 로그인
- 서버 데이터베이스
- 사용자별 데이터 관리
- 다중 사용자 협업
- 외부 API 연동
8.3 Parent Task 및 Subtask 실행
docs/TASKS-todo-list.md에 정의된 순서대로 진행합니다.
순서	Parent Task	주요 작업
1	프로젝트 기본 구조 구성	프로젝트 구조, 데이터 타입
2	할일 등록 기능 구현	입력 UI, 등록 처리
3	할일 목록 조회 기능 구현	목록 및 항목 UI
4	완료 및 삭제 기능 구현	상태 변경, 삭제
5	데이터 저장 기능 구현	localStorage 연동
6	필터링 기능 구현	전체, 진행중, 완료
7	테스트 및 최종 검증	테스트 및 기능 검증
각 Parent Task 아래의 Subtask는 반드시 하나씩 실행합니다.
8.4 구현 시 주의사항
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
9. Definition of Done 및 품질 검증
9.1 Subtask 완료 기준
각 Subtask를 완료 처리하기 전에 다음 항목을 확인합니다.
검증 항목	확인 내용
구현	요구한 기능이 구현되었는가?
코드 품질	기존 코드 규칙을 준수하는가?
타입 검사	TypeScript 오류가 없는가?
테스트	관련 테스트가 통과했는가?
영향도	기존 기능에 문제가 없는가?
검토	사용자가 구현 결과를 승인했는가?
해당되지 않는 항목은 N/A로 표시하고 그 이유를 기록합니다.
9.2 프로젝트 검증 명령
실제 package.json에 등록된 명령을 확인하고 실행합니다.

예시:
# TypeScript 검사
npx tsc --noEmit


프로젝트에 해당 스크립트가 존재한다면 다음을 실행할 수 있습니다.
# ESLint
npm run lint

# 테스트
npm test

# 테스트 커버리지
npm run test:coverage

# E2E 테스트
npm run test:e2e

# Next.js 빌드
npm run build


주의: 위 명령이 모두 실행 가능한 것은 아닙니다. 설치된 패키지와 package.json에 등록된 스크립트를 확인한 후 실행합니다.

9.3 검증 실패 시 처리
테스트가 실패하거나 오류가 발생한 경우 다음 절차를 따릅니다.
1. 실패 원인 확인
2. 관련 코드 분석
3. 현재 Subtask 수정
4. 재검증
5. 결과 보고
6. 사용자 승인 대기
검증되지 않은 작업을 완료 처리하지 않습니다.
10. 최종 통합 테스트
10.1 전체 기능 확인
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
10.2 PRD 수용 기준 확인
docs/PRD-todo-list.md에 작성된 수용 기준을 다시 확인합니다.

모든 수용 기준이 구현되었는지 확인하고, 누락된 요구사항이 있다면 추가 작업을 정의합니다.
10.3 TASKS 최종 상태 확인
docs/TASKS-todo-list.md를 열어 모든 작업의 완료 상태를 확인합니다.

예시:
# TASKS: Todo List

## PARENT-01: 프로젝트 기본 구조 구성

- [x] TASK-01-01: 기존 프로젝트 구조 확인
- [x] TASK-01-02: Todo 데이터 타입 정의
- [x] TASK-01-03: 기본 컴포넌트 구조 구성

## PARENT-02: 할일 등록 기능 구현

- [x] TASK-02-01: 할일 입력 컴포넌트 생성
- [x] TASK-02-02: 할일 등록 이벤트 구현
- [x] TASK-02-03: 입력값 유효성 검사 구현
- [x] TASK-02-04: 할일 등록 테스트 작성


실제 완료 여부와 일치하는지 확인해야 합니다.
11. Git 변경사항 관리
11.1 변경사항 확인
git status


11.2 변경된 코드 확인
git diff


11.3 Git 커밋
코드와 테스트를 검토한 후 커밋합니다.
git add .
git commit -m "feat: implement todo list with 3-file system"


커밋 메시지는 실제 구현 내용에 맞게 작성합니다.
11.4 변경 이력 관리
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


12. 실습 최종 체크리스트
12.1 3-File System 구성
- [ ] create-prd.prompt.md 작성
- [ ] generate-tasks.prompt.md 작성
- [ ] process-task-list.prompt.md 작성
- [ ] VS Code에서 세 가지 Prompt Files 인식 확인
12.2 PRD 작성
- [ ] Todo List 요구사항 입력
- [ ] AI 명확화 질문에 답변
- [ ] PRD 생성
- [ ] PRD 검토 및 승인
12.3 작업 분해
- [ ] Parent Task 생성
- [ ] Parent Task 검토
- [ ] Parent Task 승인
- [ ] Subtask 생성
- [ ] Subtask 검토
- [ ] TASKS 최종 승인
12.4 AI 구현
- [ ] 첫 번째 Subtask 구현
- [ ] 구현 결과 검토
- [ ] 수정 요청 경험
- [ ] 사용자 승인
- [ ] Subtask 완료 처리
- [ ] 다음 Subtask 실행
- [ ] 전체 작업 완료
12.5 최종 검증
- [ ] PRD 수용 기준 확인
- [ ] 전체 기능 테스트
- [ ] 테스트 결과 확인
- [ ] Git 변경사항 확인
- [ ] Git 커밋
13. 실습 후 학습 정리
13.1 이번 실습에서 배운 내용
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
13.2 3-File System의 핵심 원칙
원칙	설명
먼저 정의	코드를 작성하기 전에 PRD 작성
먼저 계획	PRD를 기반으로 작업 목록 작성
작게 분해	Parent Task를 Subtask로 분해
하나씩 구현	한 번에 하나의 Subtask만 수행
검증 후 승인	구현 결과를 확인한 후 다음 작업 진행
상태 관리	완료된 Subtask를 즉시 표시
13.3 학생 토론 및 복습 질문
다음 질문에 답변해 봅니다.

질문 1. AI에게 기능을 한 번에 구현하도록 요청하는 것과 3-File System을 사용하는 것의 차이는 무엇인가?

질문 2. PRD를 먼저 작성해야 하는 이유는 무엇인가?

질문 3. Parent Task와 Subtask를 구분하는 이유는 무엇인가?

질문 4. Subtask 하나씩 구현하는 것이 어떤 장점이 있는가?

질문 5. AI가 작업을 완료했다고 보고했을 때 사용자가 검토해야 하는 이유는 무엇인가?

질문 6. 테스트가 실패했는데도 Subtask를 완료 처리하면 어떤 문제가 발생할 수 있는가?

질문 7. 3-File System을 실제 프로젝트에 적용할 때 가장 중요하게 고려해야 할 사항은 무엇인가?
14. 다음 학습 단계
이번 실습에서는 프롬프트 파일 세 개를 활용하여 AI 개발 과정을 구조화하는 방법을 학습했습니다.

다음 단계에서는 보다 체계적인 Spec-Driven Development 도구를 학습합니다.
GitHub Spec Kit
- 프로젝트 Constitution 정의
- 기능 Specification 작성
- Implementation Plan 생성
- Task 생성
- Task 기반 구현
참고: GitHub Spec Kit 공식 저장소
OpenSpec
- 기존 프로젝트의 변경사항 분석
- 변경 제안 및 명세 작성
- 설계와 작업 계획 관리
- 변경사항 검토 및 적용
참고: OpenSpec 공식 저장소
15. 참고 자료
1. Ryan Carson, AI Dev Tasks GitHub 저장소
2. Ryan Carson의 3-File System 소개, A 3-step AI coding workflow for solo founders
3. 3-File System 한국어 설명 자료
4. VS Code Prompt Files 공식 문서
5. Next.js 공식 문서
6. Vitest 공식 문서
7. Playwright 공식 문서
실습 핵심 요약
3-File System

1. create-prd
   요구사항을 정의한다.

2. generate-tasks
   Parent Task와 Subtask를 생성한다.

3. process-task-list
   Subtask를 하나씩 구현하고 검증한다.

핵심:
AI가 한 번에 모든 것을 구현하게 하지 않는다.
작은 작업으로 나누고, 검토하고, 승인하면서 진행한다.
