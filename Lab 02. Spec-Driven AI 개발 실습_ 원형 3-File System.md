Lab 02. Spec-Driven AI 개발 실습: 원형 3-File System
1. 실습 개요
1.1 실습 목표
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
1.2 3-File System이란?
3-File System은 Ryan Carson이 소개한 AI 협업 개발 방식입니다.

핵심은 세 개의 Markdown 프롬프트 파일을 이용하여 AI 개발 과정을 구조화하는 것입니다.
파일	주요 역할
create-prd.md	사용자 아이디어를 분석하여 PRD 작성
generate-tasks.md	PRD를 Parent Task와 Subtask로 분해
process-task-list.md	작업 목록을 기준으로 Subtask를 하나씩 구현하고 검토
각 파일은 독립적인 문서가 아니라 하나의 개발 프로세스로 연결됩니다.

중요한 용어 구분
- Parent Task: 여러 Subtask를 포함하는 상위 작업 단위
- Subtask: 실제 구현할 수 있도록 세분화한 하위 작업
- Epic: 이번 실습에서 사용하지 않는 별도의 작업 관리 용어
Parent Task를 Epic이라고 부르지 않습니다.
1.3 원본 자료와 현재 저장소 버전의 차이
이번 실습은 Ryan Carson이 소개한 초기 3-File 방식의 개발 절차를 학습하는 것을 목표로 합니다.

다만 원본 GitHub 저장소의 최신 버전에는 process-task-list.md가 더 이상 포함되어 있지 않습니다. 저장소 관리자는 최신 AI 모델에서는 별도 실행 지침 파일이 필요하지 않다고 설명했습니다.

따라서 이번 실습에서는 다음과 같이 구분합니다.
구분	내용
초기 3-File 방식	PRD 생성 → Task 생성 → 작업별 실행 및 검토
현재 원본 저장소	PRD 생성 → Task 생성
이번 교육 실습	초기 3-File 방식의 세 단계 모두 실습
실습 환경	VS Code + GitHub Copilot Prompt Files
참고:
- Ryan Carson 원본 저장소
- 원본 저장소의 최신 README
- process-task-list.md 제거 관련 설명
1.4 전체 개발 프로세스
#chatgpt-mermaid-_r_19j_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_19j_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_19j_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_19j_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_19j_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_19j_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_19j_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_19j_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_19j_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_19j_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_19j_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_19j_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_19j_ p{margin:0;}#chatgpt-mermaid-_r_19j_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_19j_ .label text,#chatgpt-mermaid-_r_19j_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ .node rect,#chatgpt-mermaid-_r_19j_ .node circle,#chatgpt-mermaid-_r_19j_ .node ellipse,#chatgpt-mermaid-_r_19j_ .node polygon,#chatgpt-mermaid-_r_19j_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .rough-node .label text,#chatgpt-mermaid-_r_19j_ .node .label text,#chatgpt-mermaid-_r_19j_ .image-shape .label,#chatgpt-mermaid-_r_19j_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_19j_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .rough-node .label,#chatgpt-mermaid-_r_19j_ .node .label,#chatgpt-mermaid-_r_19j_ .image-shape .label,#chatgpt-mermaid-_r_19j_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_19j_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_19j_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_19j_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_19j_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_19j_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_19j_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_19j_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_19j_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_19j_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_19j_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_19j_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_19j_ .icon-shape,#chatgpt-mermaid-_r_19j_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_19j_ .icon-shape p,#chatgpt-mermaid-_r_19j_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_19j_ .icon-shape .label rect,#chatgpt-mermaid-_r_19j_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_19j_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_19j_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_19j_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_19j_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_19j_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_19j_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_19j_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_19j_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_19j_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_19j_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_19j_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_19j_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_19j_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_19j_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_19j_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_19j_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_19j_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_19j_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_19j_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_19j_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_19j_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_19j_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_19j_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_19j_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .node rect,#chatgpt-mermaid-_r_19j_ .node circle,#chatgpt-mermaid-_r_19j_ .node ellipse,#chatgpt-mermaid-_r_19j_ .node polygon,#chatgpt-mermaid-_r_19j_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_19j_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_19j_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_19j_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_19j_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_19j_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}기능 아이디어create-prd.md명확화 질문PRD 작성 및 검토generate-tasks.mdParent Task 생성사용자 검토 및 승인Go 입력Subtask 생성process-task-list.mdSubtask 하나 구현테스트 및 결과 보고사용자 검토Subtask 완료 처리남은 Subtask가 있는가?전체 검증Git 변경사항 관리수정 요청승인예아니오





1.5 3-File System의 핵심 원칙
원칙	설명
먼저 정의	코드를 작성하기 전에 PRD 작성
먼저 계획	PRD를 기반으로 전체 작업 목록 작성
작게 분해	Parent Task를 Subtask로 분해
하나씩 구현	한 번에 하나의 Subtask만 실행
검토 후 진행	구현 결과를 사용자가 확인
상태 관리	완료된 Subtask를 작업 목록에 표시
2. 주요 개념과 용어
2.1 PRD (Product Requirements Document)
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
2.2 Parent Task
Parent Task는 PRD에 정의된 기능을 구현하기 위한 상위 작업입니다.

여러 개의 관련 Subtask를 포함합니다.

예를 들어 Todo List 앱을 개발한다면 다음과 같이 구성할 수 있습니다.
1.0 프로젝트 기본 구조 구성
2.0 할일 등록 기능 구현
3.0 할일 목록 조회 기능 구현
4.0 할일 완료 및 삭제 기능 구현
5.0 데이터 저장 기능 구현
6.0 필터링 기능 구현
7.0 테스트 및 최종 검증


Parent Task는 전체 개발 작업의 큰 단위를 나타냅니다.
2.3 Subtask
Subtask는 Parent Task를 실제 구현 가능한 작은 작업으로 세분화한 것입니다.

예를 들어 다음과 같습니다.
2.0 할일 등록 기능 구현
    2.1 Todo 데이터 타입 정의
    2.2 할일 입력 컴포넌트 생성
    2.3 할일 등록 이벤트 구현
    2.4 입력값 유효성 검사 구현
    2.5 할일 등록 테스트 작성


Subtask는 가능한 한 독립적으로 구현하고 검증할 수 있는 크기로 작성합니다.
2.4 Task List
Task List는 개발에 필요한 Parent Task와 Subtask를 정리한 작업 목록입니다.

작업별 진행 상태를 Markdown 체크박스로 관리합니다.
## Tasks

- [ ] 0.0 Create feature branch
  - [ ] 0.1 Create and checkout a new branch

- [ ] 1.0 프로젝트 기본 구조 구성
  - [ ] 1.1 기존 프로젝트 구조 확인
  - [ ] 1.2 Todo 데이터 타입 정의
  - [ ] 1.3 기본 컴포넌트 구조 구성


작업이 완료되면 다음과 같이 변경합니다.
- [x] 1.1 기존 프로젝트 구조 확인


2.5 Definition of Done (DoD)
DoD는 작업이 완료되었다고 판단하기 위한 기준입니다.

예를 들어 다음 조건을 확인합니다.
1. 요구한 기능이 구현되었는가?
2. 코드가 기존 프로젝트 구조와 규칙을 준수하는가?
3. 관련 테스트가 통과했는가?
4. 기존 기능에 문제가 발생하지 않았는가?
5. 구현 결과를 사용자가 확인하고 승인했는가?
2.6 사용자 승인 기반 개발
AI가 코드를 작성했다고 해서 작업이 완료된 것은 아닙니다.

Subtask 하나를 구현한 후 AI는 결과를 보고하고 사용자의 검토를 기다립니다.
- 승인: 현재 Subtask를 완료 처리하고 다음 작업으로 이동합니다.
- 수정 요청: 현재 Subtask만 수정하고 다시 검토를 요청합니다.
- 테스트 실패: 실패 원인을 분석하고 해결한 후 재검증합니다.
이 과정을 통해 개발자가 AI의 구현 결과를 지속적으로 통제할 수 있습니다.
3. 실습 환경 준비
3.1 사전 요구사항
항목	준비 내용
Lab 01	SDD 기본 개념 학습 완료
Node.js	설치 및 실행 가능
npm	설치 및 실행 가능
VS Code	설치
GitHub 계정	로그인
GitHub Copilot	Copilot Chat 및 Agent 기능 사용 가능
Git	설치
실습 프로젝트	기존 Next.js 프로젝트
3.2 프로젝트 환경 확인
프로젝트 루트 디렉터리에서 PowerShell을 실행합니다.
node -v
npm -v


Next.js 프로젝트의 패키지 구성을 확인합니다.
npm ls next react react-dom typescript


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

3.3 개발 서버 실행
프로젝트에 dev 스크립트가 있는지 확인한 후 실행합니다.
npm run dev


브라우저에서 다음 주소에 접속합니다.
http://localhost:3000


기존 프로젝트가 정상적으로 실행되는지 확인합니다.
3.4 Git 상태 확인
먼저 Git 저장소인지 확인합니다.
git status


실습 시작 전에 기존 변경사항이 있는지 확인합니다.

실습용 브랜치를 생성할 경우 다음 명령을 사용합니다.
git switch -c feature/sdd-3-file-lab


이미 동일한 브랜치가 존재한다면 기존 브랜치를 사용하거나 다른 이름으로 생성합니다.

기존 작업 중인 파일이 있다면 커밋하거나 별도로 보관한 후 진행합니다.
4. 3-File System 실습용 파일 구성
4.1 실습 파일 구조
이번 실습에서는 GitHub Copilot의 Prompt Files 기능을 활용합니다.

원형 3-File System의 세 가지 프롬프트를 VS Code 환경에서 사용할 수 있도록 .prompt.md 형식으로 구성합니다.

프로젝트 루트에 다음 구조를 생성합니다.
project-root/
│
├── .github/
│   └── prompts/
│       ├── create-prd.prompt.md
│       ├── generate-tasks.prompt.md
│       └── process-task-list.prompt.md
│
├── tasks/
│   ├── prd-todo-list.md
│   └── tasks-todo-list.md
│
├── app/
├── package.json
└── README.md


위 구조에서 app/ 등 기존 프로젝트 디렉터리는 예시입니다. 실제 프로젝트의 구조를 그대로 유지합니다.
파일	역할
create-prd.prompt.md	PRD 생성 지침
generate-tasks.prompt.md	Parent Task와 Subtask 생성 지침
process-task-list.prompt.md	Subtask 실행 및 검토 지침
tasks/prd-todo-list.md	생성된 PRD
tasks/tasks-todo-list.md	생성된 Task List
.github/prompts/는 프롬프트 파일을 저장하는 디렉터리입니다.

tasks/는 실제 생성되는 PRD와 Task List를 저장하는 디렉터리입니다.
4.2 폴더와 파일 생성
PowerShell에서 프로젝트 루트 기준으로 실행합니다.
New-Item -ItemType Directory -Force .github/prompts
New-Item -ItemType Directory -Force tasks


프롬프트 파일을 생성합니다.
New-Item -ItemType File .github/prompts/create-prd.prompt.md
New-Item -ItemType File .github/prompts/generate-tasks.prompt.md
New-Item -ItemType File .github/prompts/process-task-list.prompt.md


이미 파일이 존재한다면 새로 만들지 말고 기존 파일을 편집합니다.
4.3 GitHub Copilot Prompt Files 확인
VS Code에서 GitHub Copilot Chat을 엽니다.

채팅 입력창에 /를 입력하면 등록된 Prompt Files를 확인할 수 있습니다.

다음 세 가지가 표시되는지 확인합니다.
/create-prd
/generate-tasks
/process-task-list


표시되지 않는 경우 다음 사항을 확인합니다.
- [ ] 파일이 .github/prompts/ 폴더에 있는가?
- [ ] 파일 확장자가 .prompt.md인가?
- [ ] VS Code에서 프로젝트 루트를 열었는가?
- [ ] GitHub Copilot Chat을 사용할 수 있는가?
- [ ] Prompt Files 기능을 사용할 수 있는 환경인가?
참고: VS Code Prompt Files 공식 문서
5. 첫 번째 파일: create-prd.prompt.md
5.1 PRD 생성 프롬프트의 목적
첫 번째 파일은 사용자가 설명한 기능 아이디어를 구체적인 PRD로 변환하는 역할을 합니다.

AI가 사용자의 설명만으로 임의로 개발을 시작하지 않도록 합니다.

먼저 요구사항을 분석하고, 불명확한 부분에 대해서만 명확화 질문을 수행합니다.

원형의 PRD 작성 방식에서는 질문을 지나치게 많이 하지 않고 핵심적인 질문 3~5개 정도로 제한합니다.
5.2 프롬프트 파일 작성
.github/prompts/create-prd.prompt.md 파일에 다음 내용을 입력합니다.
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

## 1. 기본 원칙

- 사용자의 요구사항을 임의로 확대하지 않습니다.
- 모호한 요구사항은 명확화 질문을 통해 확인합니다.
- 질문은 가장 중요한 내용 3~5개로 제한합니다.
- 이미 명확하게 설명된 내용은 반복해서 질문하지 않습니다.
- 기술 구현 방법보다 기능의 목적과 요구사항을 우선합니다.
- 요구사항의 포함 범위와 제외 범위를 명확히 구분합니다.
- PRD는 개발자가 이해하기 쉬운 수준으로 작성합니다.

## 2. 명확화 질문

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

## 3. PRD 작성 구조

PRD는 다음 목차를 기준으로 작성합니다.

# PRD: [기능명]

## 1. 개요
- 기능명
- 기능 설명
- 개발 목적

## 2. 목표
- 주요 목표
- 기대 효과
- 성공 기준

## 3. 사용자 스토리

사용자 관점에서 기능을 정의합니다.

예시:

As a 사용자,
I want 기능,
So that 목적을 달성할 수 있다.

## 4. 기능 요구사항

기능별로 다음 내용을 작성합니다.

- 요구사항 ID
- 기능명
- 상세 설명
- 입력 조건
- 처리 조건
- 출력 결과
- 예외 상황

## 5. 비기능 요구사항

필요한 항목을 정의합니다.

- 성능
- 보안
- 접근성
- 반응형 지원
- 유지보수성

## 6. 제외 범위 (Non-Goals)

이번 개발에서 구현하지 않을 기능을 정의합니다.

## 7. 디자인 고려사항

- 화면 구성
- UI/UX 요구사항
- 디자인 제약사항

## 8. 기술 고려사항

기존 프로젝트의 기술 스택과 구조를 고려합니다.

## 9. 성공 기준

기능의 성공 여부를 판단할 수 있는 조건을 작성합니다.

## 10. 미해결 사항

추가 확인이 필요한 내용을 정리합니다.

## 4. PRD 저장

요구사항이 충분히 명확해지면 PRD를 작성합니다.

파일 경로:

tasks/prd-todo-list.md

PRD 작성 후 다음을 확인합니다.

- 요구사항이 명확하게 정의되었는가?
- 기능 범위가 적절한가?
- 제외 범위가 정의되었는가?
- 개발자가 이해할 수 있는 수준인가?
- 성공 기준이 구체적인가?

## 5. 작업 제한

이 단계에서는 코드를 작성하지 않습니다.

PRD 작성과 요구사항 정리만 수행합니다.

PRD 작성이 완료되면 사용자에게 검토를 요청합니다.

사용자가 승인하기 전까지 다음 단계로 진행하지 않습니다.


5.3 PRD 생성 실습
GitHub Copilot Chat을 열고 다음 명령을 실행합니다.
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
부족한 내용이 있으면 핵심 질문을 해줘.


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


위 답변은 실습 예시입니다. 실제로는 AI가 제시한 질문에 맞춰 답변합니다.
5.5 생성된 PRD 검토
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

실습 완료 조건
- [ ] PRD 생성 프롬프트 작성
- [ ] AI 명확화 질문에 답변
- [ ] PRD 파일 생성
- [ ] PRD 내용 검토
- [ ] PRD 최종 승인
6. 두 번째 파일: generate-tasks.prompt.md
6.1 작업 분해 프롬프트의 목적
두 번째 파일은 PRD를 기반으로 실제 개발에 필요한 작업 목록을 생성합니다.

원형 방식에서는 작업을 두 단계로 나누어 생성합니다.

1단계: Parent Task 생성

PRD를 분석하여 전체 개발에 필요한 상위 작업을 생성합니다.

이 단계에서는 Subtask를 생성하지 않습니다.

Parent Task 목록을 사용자에게 보여주고 검토를 받습니다.

2단계: Subtask 생성

사용자가 Go라고 응답하면 각 Parent Task를 실제 구현 가능한 Subtask로 세분화합니다.

이 과정을 통해 작업 계획을 먼저 검토한 후 상세 구현 계획을 확정할 수 있습니다.
6.2 프롬프트 파일 작성
.github/prompts/generate-tasks.prompt.md 파일에 다음 내용을 입력합니다.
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

## 1. 기본 원칙

- PRD에 정의된 요구사항을 기준으로 작업을 생성합니다.
- PRD에 없는 기능을 임의로 추가하지 않습니다.
- 기존 프로젝트의 기술 스택과 디렉터리 구조를 확인합니다.
- 작업은 구현 가능한 작은 단위로 분해합니다.
- 작업 간 의존성을 고려합니다.
- 각 작업에 명확한 완료 기준을 정의합니다.
- 테스트 및 검증 작업을 포함합니다.
- Parent Task와 Subtask를 구분합니다.

## 2. 작업 생성 절차

다음 두 단계로 작업을 생성합니다.

### Phase 1. Parent Task 생성

PRD를 분석하여 상위 작업 목록을 생성합니다.

이 단계에서는 Subtask를 생성하지 않습니다.

첫 번째 작업은 다음과 같습니다.

0.0 Create feature branch

단, 사용자가 브랜치를 생성하지 않도록 요청한 경우에는 제외합니다.

이후 기능 구현에 필요한 Parent Task를 생성합니다.

Parent Task는 다음 형식으로 작성합니다.

1.0 Parent Task 제목
2.0 Parent Task 제목
3.0 Parent Task 제목

Parent Task를 생성한 후 사용자에게 보여줍니다.

다음 문구로 사용자에게 확인을 요청합니다.

"I have generated the high-level tasks based on your requirements.
Ready to generate the sub-tasks? Respond with 'Go' to proceed."

사용자가 승인하기 전까지 Subtask를 생성하지 않습니다.

### Phase 2. Subtask 생성

사용자가 Go라고 응답하면
각 Parent Task를 작은 Subtask로 분해합니다.

Subtask는 다음 형식으로 작성합니다.

1.1 Subtask 설명
1.2 Subtask 설명
2.1 Subtask 설명
2.2 Subtask 설명

첫 번째 숫자는 Parent Task 번호입니다.

두 번째 숫자는 해당 Parent Task에 속한 Subtask 번호입니다.

Subtask는 실제 개발자가 구현할 수 있는 수준으로 구체적으로 작성합니다.

## 3. 작업 분해 기준

1. 하나의 Subtask는 하나의 명확한 목표를 가집니다.
2. 여러 기능을 하나의 Subtask에 무리하게 묶지 않습니다.
3. 관련 코드 수정 범위를 명확하게 정의합니다.
4. 선행 작업이 있다면 명시합니다.
5. 구현 후 검증할 수 있어야 합니다.
6. 너무 큰 작업은 다시 분해합니다.
7. 테스트가 필요한 작업은 테스트 내용을 포함합니다.

## 4. Relevant Files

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

## 5. Task List 파일 구조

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

## 6. 작업 완료 관리

- Subtask 하나씩 실행합니다.
- 완료된 Subtask는 즉시 체크합니다.
- 완료되지 않은 작업을 임의로 완료 처리하지 않습니다.
- 새로 발견된 작업은 Task List에 추가합니다.
- 관련 파일 목록을 지속적으로 업데이트합니다.
- 사용자가 승인하지 않은 작업은 완료 처리하지 않습니다.

## 7. 작업 생성 제한

이 단계에서는 실제 코드를 구현하지 않습니다.

작업 목록 생성만 수행합니다.

Parent Task 생성 후 사용자의 Go 응답을 기다립니다.

Subtask 생성 후에는 사용자에게 최종 검토와 승인을 요청합니다.


6.3 Parent Task 생성
GitHub Copilot Chat에서 다음 명령을 실행합니다.
/generate-tasks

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


위 내용은 생성 결과의 예시입니다.

실제 Parent Task는 PRD와 기존 프로젝트 구조를 분석하여 결정해야 합니다.
6.4 Parent Task 검토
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


6.5 Subtask 생성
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


위 작업 목록은 예시입니다.

실제 파일과 테스트 환경은 프로젝트를 확인한 후 작성해야 합니다.
6.6 TASKS 문서 검토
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
실습 완료 조건
- [ ] Parent Task 생성
- [ ] Parent Task 검토 및 승인
- [ ] Go 응답
- [ ] Subtask 생성
- [ ] TASKS 문서 검토
- [ ] TASKS 최종 승인
7. 세 번째 파일: process-task-list.prompt.md
7.1 작업 실행 프롬프트의 목적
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
7.2 프롬프트 파일 작성
.github/prompts/process-task-list.prompt.md 파일에 다음 내용을 입력합니다.
---
name: process-task-list
description: Task List를 기반으로 Subtask를 하나씩 구현하고 검증한다.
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

- [ ] 2.1 할일 입력 컴포넌트 생성

승인 후:

- [x] 2.1 할일 입력 컴포넌트 생성

Parent Task의 모든 Subtask가 완료되었을 때
Parent Task도 완료 처리합니다.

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
7.4 구현 결과 검토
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

이번 실습에서는 복잡한 서비스를 구현하기보다는, 작은 기능들을 단계별로 개발하면서 3-File System의 전체 흐름을 경험하는 데 집중합니다.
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
tasks/tasks-todo-list.md에 정의된 순서대로 진행합니다.
순서	Parent Task	주요 작업
0.0	Git 브랜치 생성	실습 브랜치 생성
1.0	프로젝트 기본 구조 구성	프로젝트 구조, 데이터 타입
2.0	할일 등록 기능 구현	입력 UI, 등록 처리
3.0	할일 목록 조회 기능 구현	목록 및 항목 UI
4.0	완료 및 삭제 기능 구현	상태 변경, 삭제
5.0	데이터 저장 기능 구현	localStorage 연동
6.0	필터링 기능 구현	전체, 진행중, 완료
7.0	테스트 및 최종 검증	테스트 및 기능 검증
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

TypeScript 검사가 가능하다면 다음 명령을 사용할 수 있습니다.
npx tsc --noEmit


프로젝트에 해당 스크립트가 존재한다면 다음을 실행할 수 있습니다.
npm run lint
npm test
npm run build


테스트 커버리지나 E2E 테스트는 관련 패키지와 스크립트가 구성되어 있을 때만 실행합니다.
주의: 위 명령이 모두 실행 가능한 것은 아닙니다. 설치된 패키지와 package.json에 등록된 스크립트를 확인한 후 실행합니다. 테스트 환경이 구성되지 않았다면 테스트를 실행한 것처럼 보고하지 말고, 미실행 사유를 명시합니다.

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
tasks/prd-todo-list.md에 작성된 요구사항과 성공 기준을 다시 확인합니다.

모든 요구사항이 구현되었는지 확인하고, 누락된 요구사항이 있다면 추가 작업을 정의합니다.
10.3 TASKS 최종 상태 확인
tasks/tasks-todo-list.md를 열어 모든 작업의 완료 상태를 확인합니다.

예시:
# Tasks: Todo List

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
- [ ] Go 응답
- [ ] Subtask 생성
- [ ] Subtask 검토
- [ ] TASKS 최종 승인
12.4 AI 구현
- [ ] 첫 번째 Subtask 구현
- [ ] 구현 결과 검토
- [ ] 수정 요청 경험
- [ ] 사용자 승인
- [ ] Subtask 완료 처리
- [ ] 다음 Subtask 진행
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
14.1 GitHub Spec Kit
GitHub Spec Kit은 명세 중심의 개발 프로세스를 지원하는 도구입니다.

주요 학습 내용은 다음과 같습니다.
- 프로젝트 Constitution 정의
- 기능 Specification 작성
- Implementation Plan 생성
- Task 생성
- Task 기반 구현
참고: GitHub Spec Kit 공식 저장소
14.2 OpenSpec
OpenSpec은 기존 프로젝트의 변경사항을 명세와 제안 중심으로 관리하는 도구입니다.

주요 학습 내용은 다음과 같습니다.
- 기존 프로젝트의 변경사항 분석
- 변경 제안 및 명세 작성
- 설계와 작업 계획 관리
- 변경사항 검토 및 적용
참고: OpenSpec 공식 저장소
15. 참고 자료
1. Ryan Carson, AI Dev Tasks GitHub 저장소
2. Ryan Carson의 3단계 AI 개발 워크플로 소개
3. 원본 generate-tasks.md
4. 원본 create-prd.md
5. VS Code Prompt Files 공식 문서
6. Next.js 공식 문서
7. Vitest 공식 문서
8. Playwright 공식 문서
실습 핵심 요약
3-File System

1. create-prd
   요구사항을 정의한다.

2. generate-tasks
   Parent Task와 Subtask를 생성한다.

3. process-task-list
   Subtask를 하나씩 구현하고 검증한다.

핵심 원칙:

AI에게 모든 기능을 한 번에 구현하도록 맡기지 않는다.

요구사항을 먼저 정의하고,
작업을 작은 단위로 분해하고,
하나씩 구현하고,
검토와 승인을 거쳐 다음 작업을 진행한다.
