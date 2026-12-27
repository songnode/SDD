# 실습 사전 준비: 개발 환경 설치 및 확인

이 문서는 **3-Files, GitHub Spec Kit, OpenSpec 등의 실습을 시작하기 전에** Windows PC에 필요한 개발 도구를 설치하고, 실습 프로젝트가 정상적으로 실행되는지 확인하기 위한 안내서입니다.

처음 설치하는 학습자도 따라 할 수 있도록 설치 목적, 실행 방법, 확인 명령을 함께 정리했습니다.

> **대상 환경**
> - 운영체제: Windows 10/11
> - 터미널: Windows PowerShell
> - 편집기: Visual Studio Code
> - JavaScript 런타임: Node.js 24 LTS
> - Python 도구 관리: uv
> - 명세 기반 개발 도구: GitHub Spec Kit

---

## 0. 준비할 도구와 설치 순서

아래 도구들은 실습에서 서로 다른 역할을 담당합니다.

| 도구 | 역할 | 실습에서 사용하는 이유 |
|---|---|---|
| PowerShell | Windows 명령 실행 환경 | 도구 설치 및 프로젝트 명령 실행 |
| Visual Studio Code (VS Code) | 코드 편집기 | 소스 코드와 명세 문서 작성 |
| Node.js / npm | JavaScript 실행 환경 및 패키지 관리자 | Next.js 프로젝트 생성 및 실행 |
| Git | 버전 관리 도구 | 프로젝트 변경 이력 관리 및 GitHub 연동 |
| uv | Python 및 Python CLI 도구 관리자 | Spec Kit CLI 설치 및 실행 |
| GitHub Spec Kit | Spec-Driven Development 도구 | 명세를 작성하고 명세를 바탕으로 개발 진행 |
| Codex CLI | OpenAI 터미널 기반 AI Agent | Spec Kit에서 Codex를 선택할 때 필요 |
| GitHub Copilot CLI | GitHub 터미널 기반 AI Agent | 터미널에서 Copilot을 사용할 때 선택적으로 설치 |
| VS Code 확장 | 편집기 기능 확장 | 코드 품질 확인, Tailwind 자동완성, 문서 검색 지원 |

**권장 설치 순서**

1. PowerShell 실행 정책 확인
2. VS Code 설치
3. Node.js 설치
4. Git 설치
5. uv 설치
6. Codex CLI 또는 GitHub Copilot CLI 설치(사용할 AI Agent에 따라 선택)
7. GitHub Spec Kit 설치
8. VS Code 확장 설치
9. Next.js 실습 프로젝트 생성 및 실행
10. GitHub Spec Kit 초기화

> **중요:** 이미 설치되어 있는 도구는 먼저 버전을 확인하세요. 정상적으로 설치되어 있다면 무조건 삭제하고 재설치할 필요는 없습니다. 강의에서 지정한 버전과 다르거나 설치가 손상된 경우에만 재설치를 진행합니다.

---

## 1. PowerShell 실행 정책 설정

### 1-1. PowerShell이란?

PowerShell은 Windows에서 명령어를 실행하고 시스템 작업을 처리하는 터미널입니다. 이 실습에서는 프로그램 설치, 프로젝트 생성, 개발 서버 실행 등에 사용합니다.

Windows의 PowerShell은 보안상 스크립트 실행을 제한할 수 있습니다. 일부 설치 명령이나 개발 도구가 PowerShell 스크립트를 실행해야 하므로 현재 사용자 계정에 적용되는 실행 정책을 설정합니다.

### 1-2. 실행 정책 변경

1. Windows 검색창에서 **PowerShell**을 검색해 실행합니다.
2. 아래 명령어를 입력합니다.

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

3. 정책 변경 여부를 묻는 메시지가 나타나면 안내에 따라 변경을 승인합니다.
4. 설정 결과를 확인합니다.

```powershell
Get-ExecutionPolicy -Scope CurrentUser
```

출력 결과가 다음과 같으면 설정이 적용된 것입니다.

```text
RemoteSigned
```

**RemoteSigned란?**

- 내 PC에서 작성한 로컬 스크립트는 실행할 수 있습니다.
- 인터넷에서 내려받은 스크립트는 서명 여부 등 Windows 보안 정책의 적용을 받습니다.
- `CurrentUser` 옵션은 현재 로그인한 사용자에게만 적용되므로 시스템 전체 정책을 변경하지 않습니다.

> **주의:** 실행 정책을 `Unrestricted` 또는 `Bypass`로 무조건 낮추지 마세요. 이 실습에서는 `RemoteSigned`를 사용합니다. 회사나 학교 PC에서 정책 변경이 차단되어 있다면 관리자에게 문의하세요.

<img width="651" height="170" alt="image" src="https://github.com/user-attachments/assets/f4c4a7e1-d346-4420-9e31-724f47dd361e" />


---

## 2. Visual Studio Code 설치

### 2-1. VS Code란?

**Visual Studio Code(VS Code)**는 소스 코드와 문서 파일을 작성하고 관리하는 편집기입니다.

이번 실습에서는 다음 작업에 사용합니다.

- Next.js 프로젝트의 소스 코드 작성
- `spec.md`, `plan.md`, `tasks.md` 등의 명세 문서 작성 및 확인
- Git 변경 사항 확인
- 터미널에서 개발 명령 실행
- ESLint, Tailwind CSS IntelliSense, Context7 등의 확장 기능 사용

### 2-2. 설치 여부 확인

PowerShell에서 다음 명령을 실행합니다.

```powershell
code --version
```

버전 정보가 출력되면 VS Code가 설치되어 있고 명령어 경로도 등록된 상태입니다.

명령을 찾을 수 없다는 메시지가 나오면 VS Code를 설치하거나, 설치 후 터미널을 새로 열어 다시 확인합니다.

### 2-3. VS Code 설치

1. 공식 다운로드 페이지에 접속합니다.
   - https://code.visualstudio.com/download
2. **Windows** 설치 파일을 내려받습니다.
3. 설치 프로그램을 실행하고 안내에 따라 설치합니다.
4. 설치가 끝나면 VS Code를 실행합니다.
<img width="1327" height="772" alt="image" src="https://github.com/user-attachments/assets/75af6744-b0ef-4d16-a4f2-52bcd8331000" />


### 2-4. 기존 VS Code 설정을 초기화해야 하는 경우

이전에 VS Code를 사용했고 확장이나 설정이 꼬여 **완전히 초기화해야 할 때만** 아래 단계를 진행합니다.

> **주의:** 다음 명령은 기존 확장 프로그램과 사용자 설정을 삭제할 수 있습니다. 기존 설정을 유지하고 싶다면 실행하지 마세요. 단순히 VS Code를 새로 설치하는 경우에도 일반적으로 이 단계는 필요하지 않습니다.

먼저 VS Code를 완전히 종료한 뒤 PowerShell에서 실행합니다.

```powershell
# 설치된 확장 프로그램 폴더 삭제
if (Test-Path "$HOME\.vscode") {
    Remove-Item "$HOME\.vscode" -Recurse -Force
}

# VS Code 사용자 설정 및 상태 데이터 삭제
if (Test-Path "$env:APPDATA\Code") {
    Remove-Item "$env:APPDATA\Code" -Recurse -Force
}
```

이 작업은 되돌리기 어려울 수 있으므로 필요한 설정과 확장 목록을 미리 백업하세요.

---

## 3. Node.js 설치

### 3-1. Node.js란?

**Node.js**는 브라우저 밖에서도 JavaScript를 실행할 수 있게 해 주는 실행 환경입니다.

Next.js와 같은 웹 개발 프레임워크를 실행하려면 Node.js가 필요합니다. Node.js를 설치하면 일반적으로 패키지 관리자 **npm**도 함께 설치됩니다.

- `node`: JavaScript 실행 환경
- `npm`: 프로젝트에서 사용하는 라이브러리와 패키지를 설치하고 관리하는 도구
- `npx`: 패키지를 일회성으로 실행할 때 사용하는 도구

### 3-2. 설치

1. 공식 다운로드 페이지에 접속합니다.
   - https://nodejs.org/ko/download
2. 강의 기준 버전인 **Node.js 24 LTS**를 선택합니다.
3. **Windows Installer (.msi)** 파일을 내려받습니다.
4. 설치 프로그램의 기본 옵션을 유지해 설치를 완료합니다.
5. 설치가 끝나면 PowerShell을 새로 열어 아래 명령을 실행합니다.

<img width="1086" height="608" alt="image" src="https://github.com/user-attachments/assets/2349ccf5-598b-40b5-b669-873c96d0e3b5" />


```powershell
node --version
npm --version
npx --version
```

각 명령에서 버전 정보가 출력되면 정상적으로 설치된 것입니다.

예시:

```text
v24.x.x
10.x.x
10.x.x
```

> 버전 번호는 설치 시점에 따라 달라질 수 있습니다. 실습에서는 강의에서 지정한 Node.js 메이저 버전(24)을 사용합니다.

**설치 확인이 안 될 때**

- 설치 직후라면 PowerShell 또는 VS Code를 완전히 종료한 뒤 다시 실행합니다.
- `node` 명령을 찾을 수 없다면 Node.js가 정상 설치되었는지, PATH 환경 변수에 등록되었는지 확인합니다.

---

## 4. Git 설치

### 4-1. Git이란?

**Git**은 소스 코드와 문서의 변경 이력을 기록하고 관리하는 버전 관리 도구입니다.

예를 들어 실습 중 파일을 수정하거나 기능을 추가하면 Git으로 변경 내용을 기록할 수 있습니다. GitHub는 Git 저장소를 온라인에서 공유하고 협업할 수 있도록 해 주는 서비스입니다.

이번 실습에서는 Git을 이용해 프로젝트 변경 이력을 관리하고, 이후 GitHub 저장소와 연동하는 방법을 익힙니다.

### 4-2. 설치 여부 확인

```powershell
git --version
```

버전 정보가 출력되면 Git이 설치된 것입니다.

### 4-3. Git 설치

1. 공식 설치 페이지에 접속합니다.
   - https://git-scm.com/install/windows
2. Windows 설치 파일을 내려받습니다.
3. 설치 프로그램을 실행합니다.
4. 설치 옵션 중 다음 항목을 강의 기준에 맞게 선택합니다.

<img width="917" height="651" alt="image" src="https://github.com/user-attachments/assets/c1b2eb02-e30a-4005-9461-8deca8fb18c3" />


**① Git 기본 에디터**

기본 에디터 선택 화면에서 **Visual Studio Code**를 선택합니다.

Git이 편집기를 열어야 하는 상황에서 VS Code를 사용하게 됩니다.

<img width="786" height="592" alt="image" src="https://github.com/user-attachments/assets/0e56f097-23a4-433d-9ad9-765a1daa3a75" />


**② 새 저장소의 기본 브랜치 이름**

새 저장소의 기본 브랜치 이름을 설정하는 화면에서 **main**을 선택합니다.

브랜치는 소스 코드의 작업 흐름을 분리하는 기능이며, `main`은 일반적으로 기본 브랜치에 사용하는 이름입니다.

<img width="788" height="603" alt="image" src="https://github.com/user-attachments/assets/b01816c2-6821-409d-9c1f-11a1f7730ef3" />


5. 그 외 옵션은 별도 안내가 없다면 기본값을 유지하고 설치를 완료합니다.
<img width="787" height="601" alt="image" src="https://github.com/user-attachments/assets/74919c1d-c343-4c5a-9e25-11434c3cb2c6" />

6. PowerShell을 새로 열어 설치를 확인합니다.

```powershell
git --version
```

### 4-4. Git 사용자 정보 설정

Git으로 커밋을 만들기 전에 작성자 정보를 설정합니다. 아래 값은 본인의 이름과 이메일 주소로 바꿔 입력하세요.

```powershell
git config --global user.name "본인 이름"
git config --global user.email "본인 이메일 주소"
```

설정 결과를 확인합니다.

```powershell
git config --global --list
```

> **참고:** Git 사용자 정보는 커밋에 기록되는 작성자 정보입니다. GitHub 로그인이나 인증 설정과는 별개입니다.

---

## 5. uv 설치

### 5-1. uv란?

**uv**는 Python 버전과 Python 패키지, Python 기반 CLI 도구 등을 빠르게 설치하고 관리할 수 있는 도구입니다.

이번 실습에서는 GitHub Spec Kit의 명령줄 도구인 `specify-cli`를 설치하는 데 사용합니다.

즉, 이번 과정에서 uv는 Python 애플리케이션을 직접 개발하기 위한 목적보다는 **Spec Kit 설치 및 실행을 관리하기 위한 도구**로 사용합니다.

### 5-2. 설치 여부 확인

```powershell
uv --version
```

버전 정보가 출력되면 uv가 설치된 것입니다. 명령을 찾을 수 없다면 아래 설치 단계를 진행합니다.

### 5-3. uv 설치

1. 공식 설치 문서를 엽니다.
   - https://docs.astral.sh/uv/getting-started/installation/
2. **Windows** 항목의 PowerShell 설치 명령을 복사합니다.
3. PowerShell에서 실행합니다.

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
<img width="770" height="550" alt="image" src="https://github.com/user-attachments/assets/2f418620-b4b5-43fd-8bb7-5129a0e90673" />


4. 설치가 끝나면 PowerShell을 새로 열고 확인합니다.

```powershell
uv --version
```

> **참고:** 설치 프로그램이 PATH 변경을 안내하거나 새 터미널 실행을 요구할 수 있습니다. 설치 직후 `uv` 명령을 찾지 못하면 PowerShell을 새로 열어 다시 확인하세요.

### 5-4. 기존 uv를 제거하고 다시 설치해야 하는 경우

uv가 이미 설치되어 있지만 손상되었거나, 강의 환경을 깨끗하게 다시 구성해야 하는 경우에만 제거를 진행합니다.

먼저 Spec Kit CLI만 제거하려면 다음 명령을 사용합니다.

```powershell
uv tool uninstall specify-cli
```

uv 자체와 uv가 관리하는 Python 및 도구 디렉터리까지 초기화하는 작업은 기존 환경에 영향을 줄 수 있습니다. 특히 `uv python dir` 및 `uv tool dir`이 가리키는 폴더를 삭제하면 uv로 설치한 Python과 도구가 함께 삭제될 수 있습니다.

따라서 다음 명령들은 **uv 환경 전체를 초기화해야 한다는 점을 확인한 경우에만** 실행하세요.

```powershell
uv cache clean
Remove-Item -Recurse -Force "$(uv python dir)"
Remove-Item -Recurse -Force "$(uv tool dir)"
Remove-Item -Force "$HOME\.local\bin\uv.exe" -ErrorAction SilentlyContinue
Remove-Item -Force "$HOME\.local\bin\uvx.exe" -ErrorAction SilentlyContinue
Remove-Item -Force "$HOME\.local\bin\uvw.exe" -ErrorAction SilentlyContinue
```

> **주의:** 위 명령은 캐시, uv가 관리하는 Python 및 도구를 삭제합니다. 기존 프로젝트나 다른 실습에서 uv를 사용 중이라면 전체 초기화를 하지 말고 필요한 도구만 제거하세요.

---

## 6. AI Agent 실행 환경 준비: Codex CLI와 GitHub Copilot CLI

GitHub Spec Kit은 명세 작성과 구현을 도와줄 AI Agent와 연결해서 사용합니다. 이번 실습에서는 **OpenAI Codex** 또는 **GitHub Copilot**을 선택할 수 있습니다.

두 도구는 설치 방식이 다릅니다. 특히 Spec Kit에서 `codex`를 선택하면 Codex CLI가 필요합니다. VS Code에 Codex 확장만 설치한 상태와 Codex CLI가 설치된 상태는 서로 다릅니다.

### 6-1. 어떤 도구를 설치해야 할까요?

| 실습에서 사용할 AI Agent | 필요한 설치 | CLI 설치 여부 |
|---|---|---|
| Codex (터미널/CLI 기반) | OpenAI Codex CLI | **필수** |
| GitHub Copilot (VS Code 채팅/IDE 기반) | VS Code GitHub Copilot 확장 및 로그인 | Copilot CLI는 필수 아님 |
| GitHub Copilot CLI (터미널 기반) | GitHub Copilot CLI | **필수** |

> **중요:** Spec Kit의 `copilot` 통합은 VS Code의 GitHub Copilot과 연결하는 IDE 방식도 지원합니다. 따라서 Copilot을 선택했다고 해서 모든 학생이 Copilot CLI를 설치해야 하는 것은 아닙니다. 반면 `codex` 통합은 Codex CLI 설치가 필요합니다.

### 6-2. OpenAI Codex CLI 설치하기

Codex CLI는 터미널에서 실행하는 OpenAI의 코딩 에이전트입니다. 프로젝트 파일을 읽고, 코드를 작성·수정하고, 테스트 명령을 실행할 수 있습니다.

**① 설치 여부 확인**

```powershell
codex --version
```

버전이 출력되면 설치된 상태입니다. 명령을 찾을 수 없다는 오류가 나오면 설치가 필요합니다.

**② Codex CLI 설치**

PowerShell에서 아래 명령을 실행합니다.

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

공식 설치 안내: https://github.com/openai/codex

**③ 설치 확인**

설치가 끝나면 PowerShell 또는 VS Code 터미널을 완전히 종료하고 새로 엽니다. 그런 다음 실행합니다.

```powershell
codex --version
```

버전 정보가 출력되면 설치가 완료된 것입니다.

**④ Codex 최초 실행 및 로그인**

```powershell
codex
```

최초 실행 화면에서 안내에 따라 인증합니다. ChatGPT 계정으로 이용하는 경우 **Sign in with ChatGPT**를 선택하고 브라우저에서 로그인을 완료합니다. 사용 가능한 계정/요금제 및 조직 정책에 따라 이용 조건이 다를 수 있습니다.

**⑤ 프로젝트 폴더에서 실행 확인**

```powershell
cd 경로\to\todolist-app
codex
```

Codex가 실행되면 프로젝트에 대한 간단한 질문을 입력해 응답이 오는지 확인합니다.

### 6-3. GitHub Copilot CLI 설치하기(선택)

GitHub Copilot CLI는 터미널에서 실행하는 GitHub Copilot 코딩 에이전트입니다. **VS Code의 Copilot 채팅만 사용할 학생은 이 절의 CLI 설치를 건너뛰어도 됩니다.**

**사전 조건**

- Windows 10/11 및 PowerShell
- npm 방식으로 설치하려면 Node.js 22 이상
- GitHub Copilot 사용 권한 및 조직에서 Copilot CLI 사용이 허용되어 있어야 함

**① 설치 여부 확인**

```powershell
copilot --version
```

버전 정보가 출력되면 이미 설치된 상태입니다.

**② Windows 권장 설치: WinGet**

```powershell
winget install GitHub.Copilot
```

**③ 대체 설치 방법: npm**

WinGet을 사용할 수 없거나 npm으로 전역 설치를 관리하는 경우 다음 명령을 사용할 수 있습니다.

```powershell
npm install -g @github/copilot
```

> WinGet과 npm 명령은 둘 중 하나만 선택해서 실행하면 됩니다. 두 방법을 모두 설치할 필요는 없습니다.

**④ 설치 확인**

터미널을 새로 열고 실행합니다.

```powershell
copilot --version
```

**⑤ Copilot CLI 최초 실행 및 로그인**

```powershell
copilot
```

처음 실행할 때 현재 프로젝트 폴더의 파일을 AI 도구가 읽고 수정해도 되는지 확인하는 메시지가 나타날 수 있습니다. 프로젝트 폴더가 맞는지 확인한 뒤 진행합니다.

로그인이 필요하면 Copilot CLI 입력창에서 다음 명령을 실행하고 GitHub 계정으로 인증합니다.

```text
/login
```

공식 설치 및 로그인 안내: https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli

### 6-4. 설치 결과 한 번에 확인하기

아래 명령은 설치한 도구만 확인하면 됩니다. 사용하지 않는 AI Agent의 명령어가 인식되지 않아도 오류가 아닙니다.

```powershell
# Codex를 사용할 학생
codex --version

# Copilot CLI를 사용할 학생(선택)
copilot --version
```

**여기까지 확인한 뒤** 7장의 GitHub Spec Kit 설치와 10장의 Spec Kit 초기화를 진행합니다.

---

## 7. GitHub Spec Kit 설치

### 7-1. GitHub Spec Kit이란?

**GitHub Spec Kit**은 Spec-Driven Development(SDD)를 진행할 때 사용하는 도구입니다.

SDD는 코드를 먼저 작성하는 대신, 만들 기능과 요구사항을 명세(Specification)로 구체화하고 그 명세를 기준으로 계획과 작업 항목을 정리한 뒤 구현하는 개발 방식입니다.

Spec Kit은 이 과정을 진행할 수 있도록 프로젝트에 관련 디렉터리와 명령어 환경을 구성해 줍니다.

### 7-2. 설치 여부 확인

PowerShell에서 다음 명령을 실행합니다.

```powershell
specify --help
```

도움말이 출력되면 Spec Kit CLI를 사용할 수 있는 상태입니다. 명령을 찾을 수 없다면 설치를 진행합니다.

### 7-3. 기존 Spec Kit CLI 제거

이전에 `specify-cli`를 설치한 적이 있고 새로 설치해야 하는 경우에만 실행합니다.

```powershell
uv tool uninstall specify-cli
```

설치되어 있지 않으면 제거 과정에서 오류가 발생할 수 있습니다. 이 경우 이미 제거된 상태인지 확인한 뒤 설치 단계로 넘어가면 됩니다.

### 7-4. Spec Kit CLI 설치

공식 저장소:
- https://github.com/github/spec-kit

PowerShell에서 다음 명령을 실행합니다.

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

설치 과정에서 기존 설치와 충돌하거나 최신 소스로 강제 재설치해야 한다는 안내가 있을 때는 다음 명령을 사용할 수 있습니다.

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git --force
```

> 위 두 명령을 모두 실행할 필요는 없습니다. 일반 설치 명령을 먼저 사용하고, 필요한 경우에만 `--force`를 사용하세요.

설치가 끝나면 확인합니다.

```powershell
specify --help
```

도움말이 정상적으로 출력되면 설치 완료입니다.

---

## 8. VS Code 확장 설치

VS Code 확장은 편집기에 기능을 추가하는 프로그램입니다. 이번 실습에서는 코드 검사, CSS 자동완성, 외부 라이브러리 문서 확인을 위해 다음 확장을 설치합니다.

### 8-1. 확장 메뉴 열기

1. VS Code를 실행합니다.
2. 왼쪽 사이드바에서 **Extensions** 아이콘을 클릭합니다.
3. 또는 단축키 `Ctrl + Shift + X`를 누릅니다.
4. 검색창에 설치할 확장 이름을 입력합니다.
5. 게시자(Publisher)가 안내된 곳과 일치하는지 확인하고 **Install**을 클릭합니다.

### 8-2. ESLint 설치

- 확장 이름: `ESLint`
- 게시자: `Microsoft`

**ESLint란?**

JavaScript와 TypeScript 코드에서 잠재적인 오류나 일관되지 않은 코딩 스타일을 찾아주는 정적 분석 도구입니다.

코드를 실행하기 전에 문제를 발견하는 데 도움을 줍니다.

설치 방법:

1. Extensions 검색창에 `ESLint`를 입력합니다.
2. 게시자가 **Microsoft**인지 확인합니다.
3. **Install**을 클릭합니다.

### 8-3. Tailwind CSS IntelliSense 설치

- 확장 이름: `Tailwind CSS IntelliSense`
- 게시자: `Tailwind Labs`

**Tailwind CSS IntelliSense란?**

Tailwind CSS를 사용하는 코드에서 클래스 이름을 자동 완성하고, 관련 정보를 보여주는 확장입니다.

예를 들어 `bg-`, `text-`, `flex` 등을 입력할 때 사용 가능한 클래스 후보를 확인할 수 있습니다.

설치 방법:

1. Extensions 검색창에 `Tailwind CSS IntelliSense`를 입력합니다.
2. 게시자가 **Tailwind Labs**인지 확인합니다.
3. **Install**을 클릭합니다.

### 8-4. Context7 MCP 설치

**Context7이란?**

Context7은 라이브러리와 프레임워크의 문서를 찾아 AI 코딩 도구가 참고할 수 있도록 돕는 서비스입니다. 문서 내용을 바탕으로 API 사용법이나 코드 예제를 확인할 때 활용할 수 있습니다.

MCP(Model Context Protocol)는 AI 도구가 외부 데이터나 기능에 연결할 수 있도록 정한 통신 규약입니다. Context7 MCP를 연결하면 AI 도구가 관련 기술 문서를 참고하는 데 도움을 받을 수 있습니다.

설치 방법:

1. VS Code의 **Extensions** 메뉴를 엽니다.
2. 검색어를 비우고 화면 아래쪽의 **MCP Servers** 항목을 찾습니다.
3. **Enable MCP Servers Marketplace** 버튼을 클릭해 MCP 서버 마켓플레이스를 활성화합니다.
4. 목록에서 `Context7`을 찾습니다.
5. 게시자가 **upstash**인지 확인합니다.
6. **Install**을 클릭합니다.
7. API Key 입력을 요청하는 화면이 나타나면, 강의에서 별도 키를 제공하거나 요구하지 않는 경우 화면의 안내에 따라 진행합니다.

> **참고:** MCP 서버 연결 방식과 인증 화면은 VS Code 및 확장 버전에 따라 달라질 수 있습니다. API Key가 필요한 환경이라면 공식 Context7 안내에 따라 발급 및 등록해야 합니다. API Key를 공개 저장소나 소스 코드에 직접 기록하지 마세요.

---

## 9. 실습 환경 구성: Next.js 프로젝트

이제 설치한 Node.js와 npm을 이용해 실습용 웹 프로젝트를 생성합니다.

### 9-1. Next.js란?

**Next.js**는 React를 기반으로 웹 애플리케이션을 개발하는 프레임워크입니다.

이번 실습에서는 Next.js 프로젝트를 기반으로 기능을 정의하고, 명세를 작성하고, 명세에 따라 코드를 구현하는 과정을 연습합니다.

### 9-2. 프로젝트 생성

1. VS Code를 실행합니다.
2. 터미널을 엽니다.
   - 단축키: `Ctrl + J`
   - 메뉴: **Terminal → New Terminal**
3. 프로젝트를 생성할 상위 폴더로 이동합니다.
4. 다음 명령을 실행합니다.

```powershell
npx create-next-app@latest todolist-app --typescript --eslint --tailwind --app --disable-git
```

명령어의 주요 옵션은 다음과 같습니다.

| 옵션 | 의미 |
|---|---|
| `create-next-app@latest` | 최신 create-next-app 실행 |
| `todolist-app` | 생성할 프로젝트 폴더 이름 |
| `--typescript` | TypeScript 사용 |
| `--eslint` | ESLint 설정 포함 |
| `--tailwind` | Tailwind CSS 설정 포함 |
| `--app` | Next.js App Router 사용 |
| `--disable-git` | 프로젝트 생성 시 Git 저장소를 자동 초기화하지 않음 |

### 9-3. 프로젝트 생성 질문에 답하기

프로젝트 생성 중 추가 설정을 묻는 질문이 나타나면 아래와 같이 선택합니다.

| 질문 | 선택 |
|---|---|
| Would you like to use React Compiler? | **Yes** |
| Would you like your code inside a `src/` directory? | **No** |
| Would you like to customize the import alias (`@/*` by default)? | **No** |

선택 방법은 화면에 표시된 안내를 따릅니다. 일반적으로 방향키 또는 Tab 키로 선택하고 Enter 키로 확정합니다.

### 9-4. 프로젝트 폴더 열기

프로젝트 생성이 완료되면 VS Code에서 `todolist-app` 폴더를 엽니다.

- 메뉴: **File → Open Folder**
- 폴더: `todolist-app`

터미널의 현재 경로도 `todolist-app`인지 확인합니다.

```powershell
Get-Location
```

### 9-5. Next.js 개발 서버 실행

터미널에서 다음 명령을 실행합니다.

```powershell
npm run dev
```

정상적으로 실행되면 터미널에 로컬 접속 주소가 표시됩니다. 기본 주소는 다음과 같습니다.

```text
http://localhost:3000
```

### 9-6. 브라우저에서 실행 확인

다음 두 방법 중 편한 방법으로 확인합니다.

**방법 A. 일반 웹 브라우저 사용**

Chrome, Edge 등의 브라우저 주소창에 아래 주소를 입력합니다.

```text
http://localhost:3000
```

**방법 B. VS Code Simple Browser 사용**

1. `Ctrl + Shift + P`를 눌러 Command Palette를 엽니다.
2. `Simple Browser`를 검색합니다.
3. **Simple Browser: Show**를 선택합니다.
4. URL 입력창에 아래 주소를 입력하고 Enter를 누릅니다.

```text
http://localhost:3000
```

Next.js 기본 시작 화면이 표시되면 프로젝트가 정상적으로 실행된 것입니다.

### 9-7. 개발 서버 종료

실행 확인이 끝나면 다음 순서로 종료합니다.

1. Simple Browser를 닫습니다.
2. 개발 서버가 실행 중인 터미널을 선택합니다.
3. `Ctrl + C`를 눌러 개발 서버를 종료합니다.

> **기억하세요:** `npm run dev`는 개발 서버를 실행하는 명령입니다. 서버가 실행 중인 동안 터미널을 계속 사용하게 되며, 작업을 마치면 `Ctrl + C`로 종료할 수 있습니다.

---

## 10. 실습 환경 구성: GitHub Spec Kit 초기화

Spec Kit CLI 설치가 끝났다면 Next.js 프로젝트에 Spec Kit 작업 환경을 구성합니다.

### 10-1. 프로젝트 폴더 확인

VS Code 터미널에서 현재 위치가 `todolist-app` 프로젝트 폴더인지 확인합니다.

```powershell
Get-Location
```

**중요:** `specify init .` 명령은 현재 폴더(`.`)에 Spec Kit 관련 파일과 디렉터리를 생성합니다. 반드시 `todolist-app` 폴더 안에서 실행하세요.

### 10-2. Spec Kit 초기화

다음 명령을 실행합니다.

```powershell
specify init .
```

진행 중 확인 메시지가 나오면 내용을 확인하고 `y`를 입력합니다.
<img width="1097" height="300" alt="image" src="https://github.com/user-attachments/assets/cc95a5f3-1e89-435b-a6ef-9ca6d241b594" />


### 10-3. AI Assistant 선택

AI Assistant 선택 화면에서 **이번 실습에서 실제로 사용할 도구**를 선택합니다.

- **Codex를 사용할 학생:** 6-2에서 Codex CLI 설치와 `codex --version` 확인을 마친 뒤 `codex`를 선택합니다.
- **VS Code GitHub Copilot을 사용할 학생:** `copilot`을 선택합니다. 이 IDE 연동 방식에서는 Copilot CLI 설치가 필수는 아닙니다.
- **터미널에서 GitHub Copilot CLI를 사용할 학생:** 6-3에서 Copilot CLI 설치와 `copilot --version` 확인을 마친 뒤 `copilot`을 선택합니다.

선택한 AI Agent에 맞는 설치가 완료되지 않았다면 여기서 진행을 멈추고 6장으로 돌아가 설치를 마칩니다.

### copilot 선택 ###
<img width="1116" height="721" alt="image" src="https://github.com/user-attachments/assets/ce837b3f-2e02-4bd1-96bc-627316e981af" />

### codex 선택 ###
<img width="1107" height="607" alt="image" src="https://github.com/user-attachments/assets/4b8e8be5-0267-4b3e-8a27-bc6842cd1a5c" />


### 10-4. `codex not found` 오류가 발생하는 경우

Codex를 선택했을 때 다음과 같은 메시지가 나타날 수 있습니다.

```text
codex not found
Install from: https://github.com/openai/codex
Codex CLI is required to continue with this project type.
```

**원인:** Spec Kit이 Windows에서 `codex` 실행 명령을 찾지 못한 상태입니다. Codex VS Code 확장만 설치했거나, Codex CLI 설치 후 터미널을 다시 열지 않은 경우에도 발생할 수 있습니다.

**해결 방법:**

1. Spec Kit 초기화 화면을 종료하거나 취소합니다.
2. 6-2의 Codex CLI 설치 명령을 실행합니다.
3. PowerShell/VS Code 터미널을 완전히 닫고 새로 엽니다.
4. `codex --version`을 실행해 버전이 출력되는지 확인합니다.
5. `specify init .`을 다시 실행하고 `codex`를 선택합니다.

```powershell
codex --version
specify init .
```

`--ignore-agent-tools`는 CLI 존재 확인을 건너뛰는 옵션일 뿐 Codex CLI를 설치하거나 대신 실행해 주는 옵션이 아닙니다. Codex를 실제 Agent로 사용할 예정이라면 이 옵션으로 우회하지 말고 CLI를 먼저 설치하세요.

### 10-5. Script Type 선택

스크립트 유형을 선택하는 화면에서 **ps**를 선택하고 Enter를 누릅니다.

`ps`는 PowerShell 스크립트 환경을 의미합니다. Windows PowerShell을 사용하는 이번 실습 환경에 맞춰 선택합니다.

### 10-6. 초기화 완료 확인

초기화가 완료되면 프로젝트 안에 Spec Kit이 사용하는 명세 및 작업 관련 파일과 디렉터리가 생성됩니다.

생성된 항목을 VS Code 탐색기에서 확인합니다. 이후 실습에서는 이 구조를 바탕으로 요구사항을 명세하고, 구현 계획과 작업 항목을 정리하게 됩니다.

### 10-7. Spec Kit 초기화 후 디렉터리 구조 확인하기

Spec Kit 초기화가 끝나면 VS Code의 Explorer에서 프로젝트 구조를 확인합니다. Spec Kit은 **공통 개발 문서와 스크립트**를 `.specify/` 및 `specs/`에 두고, **AI Agent별 명령/Skill 파일**은 선택한 통합 방식에 맞는 폴더에 설치합니다.

아래는 이번 Todo List 실습에서 사용하는 프로젝트 구조의 기준 예시입니다. 실제 파일은 실습 진행 단계에 따라 순서대로 생성되므로, 초기화 직후 모든 파일이 존재하지 않아도 정상입니다.

```text
todolist-app/
│
├── AGENTS.md                        # Codex + VS Code Copilot이 함께 사용할 수 있는 공통 Agent 지침
│
├── .github/
│   ├── copilot-instructions.md       # 선택 사항: Copilot 전용 저장소 지침(별도 관리할 때 사용)
│   ├── skills/                       # Copilot 기본 Skills 방식 사용 시 생성
│   │   ├── speckit-constitution/
│   │   │   └── SKILL.md
│   │   ├── speckit-specify/
│   │   │   └── SKILL.md
│   │   ├── speckit-plan/
│   │   │   └── SKILL.md
│   │   ├── speckit-tasks/
│   │   │   └── SKILL.md
│   │   └── speckit-implement/
│   │       └── SKILL.md
│   │
│   ├── agents/                       # Copilot Commands 방식 선택 시 생성
│   │   └── (speckit.*.agent.md 파일들)
│   └── prompts/                      # Copilot Commands 방식 선택 시 생성
│       └── (speckit.*.prompt.md 파일들)
│
├── .agents/
│   └── skills/                       # Codex 통합 선택 시 생성
│       ├── speckit-constitution/
│       │   └── SKILL.md
│       ├── speckit-specify/
│       │   └── SKILL.md
│       ├── speckit-plan/
│       │   └── SKILL.md
│       ├── speckit-tasks/
│       │   └── SKILL.md
│       └── speckit-implement/
│           └── SKILL.md
│
├── .specify/
│   ├── memory/
│   │   └── constitution.md            # 프로젝트 개발 원칙(헌법)
│   ├── scripts/
│   │   └── powershell/                # Windows 실습용 자동화 스크립트
│   ├── templates/                     # Spec, Plan, Tasks 등의 문서 템플릿
│   └── .gitignore                     # 로컬 전용 상태 파일 등의 제외 규칙
│
├── specs/
│   └── 001-todo-list/                 # Todo List 기능 단위 작업 폴더(이름은 생성 결과에 따라 달라짐)
│       ├── spec.md                    # 요구사항 명세
│       ├── plan.md                    # 기술 구현 계획
│       ├── tasks.md                   # 세부 작업 목록
│       ├── research.md                # 기술 조사 결과(필요한 경우)
│       ├── data-model.md              # 데이터 모델(필요한 경우)
│       ├── quickstart.md              # 실행/검증 안내(필요한 경우)
│       ├── contracts/                 # API 또는 인터페이스 계약(필요한 경우)
│       └── checklists/                # 명세 품질 점검표(필요한 경우)
│
├── .vscode/
│   └── settings.json                  # Spec Kit 통합에서 추가/병합할 수 있는 VS Code 설정
│
├── app/                               # Next.js App Router 페이지와 레이아웃
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
│
├── components/                        # 재사용 가능한 React 컴포넌트
├── lib/                               # 공통 함수 및 비즈니스 로직
├── public/                            # 이미지 등 정적 리소스
├── tests/
│   ├── unit/                           # Vitest 단위 테스트
│   ├── integration/                    # 통합 테스트(실습에서 필요할 때 구성)
│   └── e2e/                            # Playwright E2E 테스트
│
├── .env.example
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── postcss.config.mjs
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
├── package.json
└── README.md
```

> **AI Agent 폴더는 선택한 통합 방식에 따라 달라집니다.** Codex를 선택하면 `.agents/skills/`를 확인합니다. GitHub Copilot의 기본 Skills 방식은 `.github/skills/`를 사용합니다. Copilot의 Commands 방식으로 별도 선택한 경우에만 `.github/agents/`와 `.github/prompts/`가 생성됩니다. 세 경로가 모든 프로젝트에 동시에 생성되는 것은 아닙니다.
>
> **`AGENTS.md`와 `.github/copilot-instructions.md`는 둘 다 반드시 만들 필요가 없습니다.** 최신 VS Code의 Copilot Agent는 프로젝트 루트의 `AGENTS.md`를 공통 지침 파일로 사용할 수 있고, Codex도 `AGENTS.md`를 사용합니다. 따라서 이번처럼 Codex와 Copilot을 함께 실습한다면 루트의 `AGENTS.md` 하나에 공통 규칙을 작성하는 구성이 간단합니다. `.github/copilot-instructions.md`는 Copilot 전용 지침을 별도로 관리해야 할 때 추가합니다.

**디렉터리별 역할**

| 디렉터리/파일 | 역할 | 실습에서 확인할 내용 |
|---|---|---|
| `AGENTS.md` | Codex 및 VS Code Copilot Agent가 함께 참고할 수 있는 공통 지침 | 한국어 응답, 기술 스택, 코드 규칙, 테스트 기준 |
| `.github/copilot-instructions.md` | 선택 사항인 Copilot 전용 저장소 지침 | 공통 `AGENTS.md`와 분리해야 하는 Copilot 전용 규칙 |
| `.github/skills/` | Copilot 기본 Skills | `/speckit-specify` 등의 Skill 파일 |
| `.github/agents/`, `.github/prompts/` | Copilot Commands 방식 | Commands 레이아웃을 선택한 경우에만 사용 |
| `.agents/skills/` | Codex Skills | `$speckit-constitution` 등의 Skill 파일 |
| `.specify/memory/constitution.md` | 프로젝트 개발 원칙 | 팀이 합의한 변경 불가/핵심 원칙 |
| `.specify/scripts/` | Spec Kit 자동화 스크립트 | 사전 조건 확인, 기능 폴더 설정 등 |
| `.specify/templates/` | 산출물 템플릿 | Spec, Plan, Tasks 문서 형식 |
| `specs/<기능 폴더>/` | 기능별 명세 산출물 | `spec.md`, `plan.md`, `tasks.md`를 단계별로 작성 |
| `app/`, `components/`, `lib/` | 실제 애플리케이션 코드 | 명세와 작업 목록을 바탕으로 구현 |
| `tests/` | 자동화 테스트 | 기능이 요구사항대로 동작하는지 검증 |

**중요한 구분: `AGENTS.md` / `copilot-instructions.md`와 `constitution.md`는 서로 다른 목적입니다.**

- `AGENTS.md`는 Codex와 이를 지원하는 VS Code Copilot Agent 등 여러 코딩 Agent가 작업할 때 참고할 수 있는 프로젝트 공통 지침입니다. 프로젝트 구조, 사용 기술, 코드 작성 규칙, 테스트 명령 등을 기록합니다.
- `.github/copilot-instructions.md`는 Copilot 전용 저장소 지침 파일입니다. 공통 `AGENTS.md`를 사용하지 않거나 Copilot에만 적용할 규칙을 별도로 관리하고 싶을 때 추가합니다. 두 파일을 함께 사용할 경우 중복되거나 충돌하는 규칙이 없도록 관리합니다.
- `constitution.md`는 Spec Kit 워크플로 전체에서 지켜야 할 프로젝트의 핵심 개발 원칙입니다. 예를 들어 접근성, 테스트 기준, 보안, 유지보수성 등의 원칙을 기록합니다.
- `AGENTS.md` 또는 `copilot-instructions.md`는 Agent에게 작업 맥락과 실행 규칙을 알려주고, `constitution.md`는 프로젝트가 지켜야 할 설계·품질 원칙을 정의합니다. 목적에 맞게 내용을 나누고 같은 내용을 무조건 복사하지 않습니다.

### 10-8. Codex와 Copilot이 함께 사용하는 프로젝트 지침 작성하기

이번 실습에서는 Codex와 GitHub Copilot이 Todo List 프로젝트의 구조와 개발 규칙을 일관되게 이해하도록 프로젝트 지침 파일을 준비합니다. 여기서 중요한 점은 **`AGENTS.md` 하나만으로 두 Agent의 공통 지침을 관리할 수 있다는 것**입니다. 최신 VS Code의 Copilot Agent는 프로젝트 루트의 `AGENTS.md`를 지원하며, Codex도 같은 파일 형식을 사용합니다.

따라서 이번 실습의 권장 방식은 프로젝트 루트의 `AGENTS.md`에 공통 규칙을 작성하는 것입니다. `.github/copilot-instructions.md`는 반드시 필요한 파일이 아닙니다. Copilot 전용 규칙을 공통 규칙과 분리해서 관리하고 싶을 때 선택적으로 추가합니다.

이 지침 파일은 Spec Kit이 생성하는 `spec.md`, `plan.md`, `tasks.md` 및 `.specify/memory/constitution.md`와는 별개입니다. Agent 지침에는 프로젝트 구조와 작업·검증 방법을, Constitution에는 프로젝트가 지켜야 할 핵심 개발 원칙을 기록합니다.

#### ① 권장 방식: 루트의 `AGENTS.md` 사용하기

현재 Explorer에 `AGENTS.md`가 이미 있다면 **새 파일을 만들지 말고 기존 파일을 열어 아래 예시 내용을 추가하거나 통합**합니다. 기존에 작성한 규칙과 중복되거나 충돌하는 부분은 정리합니다.

`AGENTS.md`가 아직 없다면 VS Code Explorer에서 프로젝트 루트에 파일을 생성하거나 PowerShell에서 다음 명령을 실행합니다.

```powershell
New-Item -ItemType File -Path AGENTS.md -Force
```

파일 위치는 다음과 같습니다.

```text
todolist-app/
├── .agents/
├── .specify/
├── specs/
├── app/
├── AGENTS.md
└── package.json
```

#### ② 공통 프로젝트 지침 예시 (`AGENTS.md`)

아래 내용을 기존 `AGENTS.md`의 내용과 비교한 뒤 필요한 항목을 통합합니다. 프로젝트의 실제 `package.json`, 설정 파일, 테스트 폴더와 다른 내용이 있다면 실제 프로젝트를 기준으로 수정합니다.

```markdown
# Agent Instructions - Todo List 프로젝트

## 1. 언어 사용 규칙

- Copilot의 설명, 질문, 작업 계획, 요약, 코드 주석, 문서 및 테스트 설명은 한국어로 작성합니다.
- 변수명, 함수명, 컴포넌트명, 타입명, 파일명 및 폴더명은 프로젝트의 기존 네이밍 규칙을 따릅니다.
- 기술 용어는 필요한 경우 한국어 뒤에 영어 원어를 괄호로 병기합니다.
- 코드나 설정을 변경하기 전에 관련 파일과 기존 구현 패턴을 먼저 확인합니다.

## 2. 프로젝트 개요

- 프로젝트명: Todo List
- 목적: 개인 할 일을 등록하고 관리하는 반응형 웹 애플리케이션
- 프레임워크: Next.js App Router
- 언어: TypeScript
- UI: React
- 스타일링: Tailwind CSS
- 테스트: Vitest, React Testing Library, Playwright
- 데이터 저장: 이번 실습의 기본 범위에서는 브라우저 localStorage 사용

> 실제 설치 버전은 package.json과 lock 파일을 확인합니다. 문서에 적힌 버전을 임의로 업그레이드하지 않습니다.

## 3. 주요 기능 범위

- 할 일 추가
- 할 일 목록 표시
- 할 일 완료 및 미완료 상태 변경
- 할 일 삭제
- 전체/진행 중/완료 필터
- localStorage를 이용한 브라우저 저장 및 새로고침 후 복원
- 다크 모드
- 모바일 및 데스크톱 반응형 화면

기능을 추가하거나 범위를 변경할 때는 먼저 관련 Spec과 Tasks를 확인하고, 명세 변경이 필요한지 사용자에게 설명합니다.

## 4. 디렉터리 및 파일 구성 규칙

- `app/`: 페이지, 레이아웃, 전역 스타일 등 Next.js App Router 코드
- `components/`: 화면에서 재사용하는 React 컴포넌트
- `lib/`: 데이터 처리, 유틸리티, 공통 비즈니스 로직
- `tests/unit/`: Vitest 및 Testing Library 단위 테스트
- `tests/integration/`: 여러 모듈이 함께 동작하는 통합 테스트
- `tests/e2e/`: Playwright 사용자 시나리오 테스트
- `specs/`: Spec Kit 기능별 명세, 계획, 작업 산출물
- `.specify/`: Spec Kit의 Constitution, 템플릿, 자동화 스크립트

새 파일을 만들 때는 기존 구조와 파일 배치를 먼저 확인합니다. 비슷한 역할의 파일을 불필요하게 중복 생성하지 않습니다.

## 5. 코드 작성 규칙

- TypeScript의 strict 설정을 준수하고 가능한 한 명시적인 타입을 사용합니다.
- 컴포넌트 파일명은 기존 프로젝트 규칙에 맞춰 kebab-case를 사용합니다.
- React 컴포넌트명은 PascalCase, 함수와 변수명은 camelCase를 사용합니다.
- Next.js App Router에서는 Server Component를 기본으로 사용합니다.
- 브라우저 이벤트, 상태, localStorage 등 클라이언트 기능이 필요한 컴포넌트에만 `"use client"`를 선언합니다.
- 서버 코드에서 `window`, `document`, `localStorage`를 직접 참조하지 않습니다.
- 컴포넌트는 가능한 한 작고 단일 책임을 갖도록 구성합니다.
- 기존 라이브러리나 유틸리티로 해결할 수 있는 기능을 중복 구현하지 않습니다.
- 의존성 추가가 필요하면 이유와 대안을 먼저 설명하고 사용자 승인을 받습니다.

## 6. Todo 데이터 및 localStorage 규칙

- Todo 데이터의 필수 필드와 타입은 명세 및 실제 구현을 확인해 일관되게 유지합니다.
- 완료 상태는 명확한 boolean 값으로 관리합니다.
- localStorage 접근은 클라이언트 환경에서만 수행합니다.
- 저장 데이터가 없거나 손상된 경우 앱이 중단되지 않도록 기본값과 예외 처리를 제공합니다.
- localStorage는 현재 브라우저/기기에 저장되는 방식이며 서버 백업이나 기기 간 동기화를 제공하지 않습니다.

## 7. 접근성 및 화면 규칙

- 버튼과 입력 요소에는 목적을 알 수 있는 텍스트 또는 접근 가능한 이름을 제공합니다.
- 키보드만으로 주요 기능을 사용할 수 있도록 합니다.
- 색상만으로 완료/오류 상태를 구분하지 않습니다.
- 모바일 화면과 데스크톱 화면에서 레이아웃이 깨지지 않도록 반응형 스타일을 적용합니다.
- 다크 모드에서도 텍스트와 배경의 명도 대비를 확인합니다.

## 8. 테스트 규칙

- 기능을 구현하거나 수정하면 관련 테스트 필요성을 검토합니다.
- 순수 함수와 상태 처리 로직은 Vitest로 검증합니다.
- React 컴포넌트는 React Testing Library로 사용자 관점에서 검증합니다.
- 핵심 사용자 흐름은 Playwright E2E 테스트로 검증합니다.
- 테스트는 구현 세부사항보다 사용자가 관찰할 수 있는 동작을 중심으로 작성합니다.
- 테스트 실패를 숨기거나 테스트를 삭제해 통과시키지 않습니다.
- 실행할 수 없는 테스트는 이유와 미실행 항목을 보고합니다.

## 9. 개발 및 검증 명령

먼저 package.json의 scripts를 확인하고 실제 등록된 명령만 실행합니다.

일반적으로 사용하는 명령 예시는 다음과 같습니다.

- 개발 서버: `npm run dev`
- 단위 테스트: `npm test`
- 테스트 커버리지: `npm run test:coverage`
- E2E 테스트: `npm run test:e2e`
- 린트: `npm run lint`
- 프로덕션 빌드: `npm run build`

package.json에 등록되지 않은 명령을 실행한 것처럼 보고하지 않습니다. TypeScript 검사 명령도 프로젝트 설정을 확인한 후 사용합니다.

## 10. Spec Kit 작업 규칙

- 구현 전에 현재 기능의 `spec.md`, `plan.md`, `tasks.md`를 확인합니다.
- 요구사항이 불명확하거나 서로 충돌하면 임의로 결정하지 말고 사용자에게 질문합니다.
- Spec → Plan → Tasks → Implement 순서를 기본 흐름으로 따릅니다.
- 각 단계가 끝나면 산출물을 사용자에게 요약하고 검토를 요청합니다.
- 명세에 없는 기능을 임의로 추가하지 않습니다.
- 작업을 완료하면 관련 Tasks의 상태를 실제 결과에 맞게 갱신합니다.
- 구현 결과가 명세와 다르면 차이와 이유를 보고합니다.

## 11. 변경 및 보고 규칙

- 변경 전에 수정 대상 파일과 변경 이유를 간단히 설명합니다.
- 요청 범위를 벗어나는 대규모 리팩터링은 하지 않습니다.
- 비밀키, 토큰, 개인 정보 등 민감한 값을 코드나 로그에 기록하지 않습니다.
- 작업 완료 후 변경 파일, 구현 내용, 실행한 테스트, 테스트 결과, 남은 문제를 한국어로 요약합니다.
- Git commit이나 push는 사용자가 요청하거나 명시적으로 승인한 경우에만 수행합니다.

## 12. 커밋 메시지 규칙

커밋 메시지는 다음 형식을 권장합니다.

`type(scope): 한국어 설명`

- type: feat, fix, docs, refactor, test, chore
- scope: spec, plan, task, impl, test, docs 등 변경 목적에 맞게 선택

예시:
- `feat(impl): 할 일 추가 기능 구현`
- `fix(impl): 완료 상태 저장 오류 수정`
- `test(test): 할 일 필터 테스트 추가`
- `docs(spec): Todo 요구사항 명세 보완`
```

#### ③ Codex와 Copilot이 지침을 읽는지 확인하기

1. 프로젝트 루트의 `AGENTS.md`를 저장합니다.
2. VS Code에서 먼저 Copilot Chat을 열고 Agent 모드를 선택합니다.
3. Agent 모드를 사용할 수 있는 경우 Agent 모드로 전환합니다.
4. 다음 확인 프롬프트를 입력합니다.

```text
현재 저장소의 AGENTS.md에 정의된
언어 규칙, 기술 스택, 디렉터리 구조, 테스트 규칙을 요약해 줘.
아직 코드는 수정하지 마.
```

5. Copilot의 답변이 지침과 일치하는지 확인합니다.
6. 지침을 반영하지 못한다면 저장소 루트에서 프로젝트를 열었는지, 파일명이 정확한지 확인하고 새 Agent 세션에서 다시 확인합니다.
7. Codex에서도 새 대화를 열고 동일한 질문을 입력해 `AGENTS.md`의 규칙을 참고하는지 확인합니다.

#### ④ 선택 사항: `.github/copilot-instructions.md`를 별도로 만들기

Copilot에만 적용할 추가 지침을 분리해야 하는 경우에만 다음 파일을 생성합니다. 공통 규칙은 `AGENTS.md`에 유지하고, 이 파일에는 Copilot 전용 규칙만 작성하는 편이 좋습니다.

```powershell
New-Item -ItemType Directory -Path .github -Force
New-Item -ItemType File -Path .github/copilot-instructions.md -Force
```

```text
todolist-app/
├── AGENTS.md
└── .github/
    └── copilot-instructions.md
```

두 파일을 함께 사용할 때는 같은 규칙을 반복해서 작성하지 말고, 서로 다른 지침이 충돌하지 않는지 확인합니다. 이번 Todo List 실습에서는 별도 Copilot 규칙이 없다면 이 파일을 만들지 않아도 됩니다.

#### ⑤ Spec Kit 실습에서 활용하기

Copilot Instructions를 작성한 다음 Spec Kit의 Constitution 단계를 진행합니다.

Copilot Chat 입력창에서 기본 Skills 방식으로 다음 명령을 실행합니다.

```text
/speckit-constitution
```

프로젝트의 실제 구성과 위 지침을 참고해 개발 원칙 초안을 작성하도록 요청합니다.

```text
/speckit-constitution
현재 저장소의 실제 구조와 AGENTS.md에 정의된 프로젝트 맥락을 참고해
Todo List 프로젝트의 개발 원칙을 작성해 줘.
테스트, 접근성, 보안, 유지보수성, 코드 품질을 구체적이고 검증 가능한 원칙으로 정리해 줘.
기존 프로젝트 설정과 다른 내용을 임의로 만들지 말고, 확인이 필요한 사항은 질문해 줘.
```

Copilot이 생성한 `.specify/memory/constitution.md`를 열어 다음을 확인합니다.

- 프로젝트에서 실제로 사용하는 기술과 도구가 반영되었는가?
- 실습 범위와 관계없는 원칙이 과도하게 포함되지 않았는가?
- 테스트 및 품질 기준이 실행 가능한 수준으로 작성되었는가?
- `AGENTS.md`의 프로젝트 규칙과 모순되는 내용이 없는가?

필요한 내용을 수정하고 승인한 후 다음 단계인 Specify로 이동합니다.

> **주의:** `AGENTS.md`는 Codex와 Copilot Agent가 참고하는 작업 지침이고, Constitution은 Spec Kit의 개발 원칙입니다. 두 파일은 서로 보완하지만 같은 문서를 중복 저장하는 용도가 아닙니다.

### 10-9. Copilot과 Codex의 Spec Kit 파일 위치 비교

같은 Spec Kit 프로젝트라도 AI Agent 통합에 따라 명령 파일 위치와 호출 방식이 달라집니다.

| 항목 | GitHub Copilot 기본 Skills | OpenAI Codex Skills |
|---|---|---|
| Skill 폴더 | `.github/skills/` | `.agents/skills/` |
| 예시 파일 | `.github/skills/speckit-constitution/SKILL.md` | `.agents/skills/speckit-constitution/SKILL.md` |
| Constitution 호출 | `/speckit-constitution` | `$speckit-constitution` |
| 프로젝트 공통 지침 | `AGENTS.md`를 지원 | `AGENTS.md` |
| Copilot 전용 지침 | 선택 사항: `.github/copilot-instructions.md` | 해당 없음 |
| CLI 설치 | VS Code IDE 연동은 Copilot CLI 불필요 | Spec Kit의 Codex 통합 선택 시 Codex CLI 필요 |

Copilot에서 `--commands` 레이아웃을 명시적으로 선택한 프로젝트는 `.github/skills/` 대신 `.github/agents/`와 `.github/prompts/`를 사용합니다. 초기화 방식과 설치된 구조를 확인하고 해당 경로를 기준으로 안내합니다.

공식 문서:
- [Spec Kit 디렉터리 및 핵심 산출물](https://github.com/github/spec-kit/blob/main/docs/cheat-sheet.md)
- [GitHub Copilot 통합 및 Skills/Commands 레이아웃](https://github.com/github/spec-kit/blob/main/docs/integrations/copilot.md)
- [Spec Kit Agent별 명령어 호출 방식](https://github.com/github/spec-kit/blob/main/docs/integrations/cli.md)
- [VS Code 공식 문서: Agent별 프로젝트 지침 파일과 `AGENTS.md` 지원](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference)
- [VS Code 공식 문서: Copilot 프로젝트 지침 설정](https://code.visualstudio.com/docs/agents/guides/customize-copilot-guide)

### 10-10. Codex에서 Spec Kit 명령어 실행하기

Codex 통합을 선택한 경우 Spec Kit 명령은 **PowerShell 터미널이 아니라 Codex의 채팅 입력창**에서 실행합니다.

Codex 통합은 Spec Kit 명령을 Agent Skill 형태로 설치합니다. 따라서 Copilot에서 사용하는 `/speckit-constitution` 표기와 달리, Codex에서는 `$`로 시작하는 Skill 이름을 사용합니다.

**① Skill 파일이 설치되었는지 확인하기**

VS Code 탐색기에서 다음 경로를 확인합니다.

```text
.agents/
└── skills/
    ├── speckit-constitution/
    │   └── SKILL.md
    ├── speckit-specify/
    │   └── SKILL.md
    ├── speckit-plan/
    │   └── SKILL.md
    ├── speckit-tasks/
    │   └── SKILL.md
    └── speckit-implement/
        └── SKILL.md
```

특히 아래 파일이 존재하는지 확인합니다.

```text
.agents/skills/speckit-constitution/SKILL.md
```

이 파일은 Codex가 프로젝트 원칙을 작성할 때 참고하는 Skill 안내서입니다. 파일이 존재하면 Codex용 Spec Kit Skill이 프로젝트에 설치된 것입니다.

**② Codex 채팅 입력창 열기**

1. VS Code에서 `todolist-app` 프로젝트를 엽니다.
2. Codex 앱 또는 Codex 확장을 실행합니다.
3. Codex의 채팅 입력창이 열려 있는지 확인합니다.
4. Codex가 다른 폴더가 아닌 현재 `todolist-app` 프로젝트를 대상으로 작업하는지 확인합니다.

> **주의:** 다음 Skill 호출은 PowerShell 터미널에 입력하지 않습니다. Codex와 대화하는 채팅 입력창에 입력해야 합니다.

**③ `$speckit-constitution` 입력하기**

Codex 채팅 입력창에 다음과 같이 입력합니다.

```text
$speckit-constitution
```

입력하는 동안 자동 완성 목록에 `speckit-constitution`이 표시되면 해당 항목을 선택하거나, 전체 명령을 입력한 뒤 Enter를 누릅니다.

Skill을 실행하면서 프로젝트 원칙에 대한 구체적인 요청을 함께 전달할 수도 있습니다.

```text
$speckit-constitution
이 Todo List 프로젝트의 개발 원칙을 작성해 줘.
코드 품질, 접근성, 반응형 UI, 테스트 가능성, 유지보수성을 중요하게 고려해 줘.
```

Codex가 Skill을 인식하면 해당 Skill의 지침을 참고해 프로젝트 원칙 문서를 작성하거나 업데이트합니다. 생성된 파일을 열어 내용을 검토하고, 교육생이 동의한 원칙인지 확인합니다.

**④ 이후 Spec Kit 명령어 실행하기**

Codex 채팅 입력창에서 다음 명령을 순서대로 사용합니다.

| 진행 단계 | Codex 채팅 입력창에 입력할 명령 | 목적 |
|---|---|---|
| 프로젝트 원칙 | `$speckit-constitution` | 프로젝트의 공통 개발 원칙 정의 |
| 요구사항 명세 | `$speckit-specify` | 만들 기능과 사용자 요구사항 작성 |
| 구현 계획 | `$speckit-plan` | 기술 스택과 구현 방법 계획 |
| 작업 목록 | `$speckit-tasks` | 구현 작업을 작은 단위로 분해 |
| 구현 | `$speckit-implement` | 작업 목록을 바탕으로 코드 구현 |

각 단계의 결과물을 확인한 후 다음 Skill을 실행합니다. 한꺼번에 모든 명령을 실행하기보다, 생성된 문서를 검토하고 필요한 내용을 수정한 뒤 다음 단계로 진행하는 것이 좋습니다.

> **명령어 표기 기억하기**
> - Codex Skills: `$speckit-constitution`, `$speckit-specify`처럼 `$` + 하이픈 형식
> - GitHub Copilot 기본 Skills: `/speckit-constitution`, `/speckit-specify`처럼 `/` + 하이픈 형식
> - 문서에서 절차를 설명할 때 사용하는 `/speckit-constitution` 같은 점 표기와 실제 Agent 입력 방식은 다를 수 있습니다. 실제 입력 시에는 해당 Agent의 자동 완성 목록에 표시되는 명령을 우선 사용하세요.

**⑤ Skill 명령어가 자동 완성 목록에 나타나지 않는 경우**

1. Codex가 `todolist-app` 프로젝트 폴더를 열고 있는지 확인합니다.
2. `.agents/skills/speckit-constitution/SKILL.md` 파일이 존재하는지 확인합니다.
3. 파일이 없다면 Spec Kit 초기화가 Codex 통합으로 완료되었는지 확인합니다. 필요하면 프로젝트 폴더에서 다음 명령으로 통합을 다시 설치합니다.

```powershell
specify integration install codex
```

4. Skill 파일이 존재하는데도 보이지 않으면 Codex 대화 세션을 새로 열거나 Codex 앱/확장을 다시 시작합니다.
5. 다시 채팅 입력창에 `$speckit-constitution`을 입력해 자동 완성 목록을 확인합니다.

**Spec Kit 명령어 참고 자료**

- 공식 저장소: https://github.com/github/spec-kit
- 참고 명령어 안내: https://langlabs.io/github/spec-kit

> Spec Kit의 명령어와 초기화 화면은 버전에 따라 변경될 수 있습니다. 실제 실행 화면이 이 문서와 다르면 공식 저장소의 최신 안내를 우선 확인하세요.

---

## 11. 최종 설치 점검

실습을 시작하기 전에 아래 명령을 실행해 주요 도구가 정상적으로 설치되었는지 확인합니다.

| 확인 대상 | 명령어 | 정상 확인 기준 |
|---|---|---|
| PowerShell 실행 정책 | `Get-ExecutionPolicy -Scope CurrentUser` | `RemoteSigned` |
| VS Code | `code --version` | 버전 정보 출력 |
| Node.js | `node --version` | `v24.x.x` |
| npm | `npm --version` | 버전 정보 출력 |
| Git | `git --version` | 버전 정보 출력 |
| uv | `uv --version` | 버전 정보 출력 |
| Spec Kit | `specify --help` | 도움말 출력 |
| Codex CLI (Codex 선택 시) | `codex --version` | 버전 정보 출력 |
| Copilot CLI (터미널 사용 시) | `copilot --version` | 버전 정보 출력 |

다음 항목도 확인합니다.

- [ ] VS Code가 정상적으로 실행된다.
- [ ] VS Code에서 `todolist-app` 폴더를 열 수 있다.
- [ ] ESLint 확장이 설치되어 있다.
- [ ] Tailwind CSS IntelliSense 확장이 설치되어 있다.
- [ ] Context7 MCP 설치 및 연결 상태를 확인했다.
- [ ] `npm run dev` 실행 후 `http://localhost:3000`에서 Next.js 화면이 표시된다.
- [ ] `specify init .` 명령으로 Spec Kit 초기화가 완료되었다.
- [ ] Codex를 선택했다면 `codex --version`이 정상 출력된다.
- [ ] Copilot CLI를 사용할 예정이라면 `copilot --version`이 정상 출력되고 GitHub 계정 로그인을 완료했다.
- [ ] VS Code Copilot IDE 연동만 사용할 경우 Copilot CLI 설치가 필수는 아니라는 점을 확인했다.
- [ ] Codex를 사용하는 경우 `.agents/skills/speckit-constitution/SKILL.md` 파일이 존재한다.
- [ ] Codex 채팅 입력창에서 `$speckit-constitution`이 자동 완성 목록에 표시되는지 확인했다.
- [ ] Copilot을 사용하는 경우 `.github/copilot-instructions.md`를 작성하고 Copilot Chat에서 지침을 확인했다.
- [ ] Spec Kit의 `specs/` 아래에 기능별 명세 폴더가 생성되는 구조를 확인했다.

---

## 12. 자주 발생하는 문제와 해결 방법

### 12-1. `node`, `npm`, `git`, `uv`, `specify` 명령을 찾을 수 없는 경우

**원인:** 설치 직후 터미널이 이전 PATH 정보를 사용하고 있을 수 있습니다.

**해결 방법:**

1. VS Code를 완전히 종료합니다.
2. PowerShell을 새로 실행합니다.
3. 해당 명령을 다시 실행합니다.
4. 그래도 해결되지 않으면 프로그램 설치 여부와 PATH 환경 변수 등록 상태를 확인합니다.

### 12-2. PowerShell에서 스크립트 실행이 차단되는 경우

현재 사용자 실행 정책을 확인합니다.

```powershell
Get-ExecutionPolicy -List
```

`CurrentUser` 정책이 `RemoteSigned`인지 확인합니다. 조직에서 관리하는 PC는 상위 정책이 우선 적용될 수 있으므로 임의로 보안 정책을 변경하지 말고 관리자에게 문의합니다.

### 12-3. `specify` 명령을 찾을 수 없는 경우

먼저 uv가 정상적으로 실행되는지 확인합니다.

```powershell
uv --version
```

그다음 Spec Kit CLI 설치 여부를 확인합니다.

```powershell
uv tool list
```

목록에 `specify-cli`가 없다면 설치 명령을 다시 실행합니다.

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

설치 후에도 명령을 찾을 수 없다면 터미널을 새로 열고 다시 확인합니다.

### 12-4. `localhost:3000`에 접속할 수 없는 경우

- `npm run dev`가 오류 없이 실행 중인지 확인합니다.
- 터미널에 표시된 실제 접속 주소와 포트를 확인합니다.
- 3000번 포트를 다른 프로그램이 사용 중이면 Next.js가 다른 포트를 안내할 수 있습니다.
- 서버가 종료되었다면 프로젝트 폴더에서 `npm run dev`를 다시 실행합니다.

### 12-5. `codex not found` 또는 `copilot not found` 오류가 발생하는 경우

**원인:** 해당 AI Agent의 CLI가 설치되지 않았거나, 설치 폴더가 PATH에 등록되지 않았거나, 설치 후 기존 터미널을 계속 사용하고 있을 수 있습니다.

**해결 순서:**

1. VS Code와 PowerShell 터미널을 완전히 종료합니다.
2. PowerShell을 새로 실행합니다.
3. 사용할 도구의 버전을 확인합니다.

```powershell
codex --version
copilot --version
```

4. 명령이 인식되지 않으면 6장의 설치 절차를 다시 확인합니다.
5. 설치했는데도 인식되지 않으면 명령 경로를 확인합니다.

```powershell
Get-Command codex
Get-Command copilot
```

6. 여전히 찾을 수 없다면 설치 프로그램이 PATH를 등록했는지 확인하고, 설치를 다시 진행하거나 PC를 재시작합니다.

> 두 명령을 모두 사용할 필요는 없습니다. 선택한 AI Agent에 해당하는 명령만 정상적으로 인식되면 됩니다.

### 12-6. Codex 또는 Copilot 로그인에 실패하는 경우

- Codex CLI는 `codex`를 실행한 뒤 로그인 안내에 따라 ChatGPT 계정 인증을 진행합니다.
- Copilot CLI는 `copilot`을 실행한 뒤 `/login`을 입력하고 GitHub 계정 인증을 진행합니다.
- GitHub 조직 계정을 사용하는 경우 조직 관리자가 Copilot CLI 사용을 허용했는지 확인합니다.
- 계정에 해당 제품을 사용할 권한이 있는지도 확인합니다.

### 12-7. Codex에서 `$speckit-constitution` 명령이 보이지 않는 경우

**먼저 확인할 사항**

- 명령을 PowerShell이 아니라 Codex 채팅 입력창에 입력했는지 확인합니다.
- Codex가 현재 실습 프로젝트(`todolist-app`)를 열고 있는지 확인합니다.
- 다음 Skill 파일이 실제로 존재하는지 확인합니다.

```text
.agents/skills/speckit-constitution/SKILL.md
```

**Skill 파일이 없는 경우**

프로젝트 폴더의 PowerShell 터미널에서 다음 명령을 실행합니다.

```powershell
specify integration install codex
```

설치가 완료되면 파일이 생성되었는지 확인하고 Codex를 다시 시작합니다.

**Skill 파일은 있지만 자동 완성 목록에 나오지 않는 경우**

1. Codex 대화 세션을 새로 시작합니다.
2. Codex 앱 또는 VS Code 확장을 다시 시작합니다.
3. 프로젝트 폴더가 올바른지 확인합니다.
4. 채팅 입력창에 `$speckit-constitution`을 다시 입력합니다.

> `$speckit-constitution`은 Codex 채팅 입력창에서 실행하는 Skill 호출입니다. PowerShell에서 실행하는 `specify integration install codex`와는 용도가 다릅니다. 전자는 Skill 실행, 후자는 프로젝트에 Skill을 설치하는 명령입니다.

### 12-8. `specify init .` 실행 위치가 잘못된 경우

현재 위치를 확인합니다.

```powershell
Get-Location
```

프로젝트 폴더가 아니라면 `todolist-app` 폴더로 이동한 뒤 다시 실행합니다.

```powershell
cd 경로\to\todolist-app
specify init .
```

---

## 13. 실습 시작 전 알아둘 점

이번 사전 준비에서는 개발 도구를 설치하고 기본 프로젝트를 실행하는 것까지 진행했습니다.

이후 실습에서는 각 도구를 다음과 같이 활용합니다.

1. **VS Code**에서 프로젝트 코드와 명세 문서를 작성합니다.
2. **Next.js** 프로젝트를 실습 대상 애플리케이션으로 사용합니다.
3. **Git**으로 파일 변경 이력을 관리합니다.
4. **GitHub Spec Kit**으로 요구사항과 구현 계획을 명세 중심으로 정리합니다.
5. **Codex 또는 GitHub Copilot**을 AI Agent로 선택해 명세 기반 작업을 진행합니다.
6. **Context7 MCP**를 통해 필요한 라이브러리 및 프레임워크 문서를 참고합니다.

> **실습의 핵심은 도구 설치 자체가 아닙니다.** 요구사항을 명확한 명세로 만들고, 명세를 기준으로 계획·작업·구현을 연결하는 개발 흐름을 익히는 것입니다.


---

## 14. 공식 참고 자료

- GitHub Spec Kit: https://github.com/github/spec-kit
- Spec Kit Codex 통합 안내: https://github.com/github/spec-kit/blob/main/docs/integrations/codex.md
- Spec Kit 명령어 실행 방식 및 Agent별 표기: https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md
- Spec Kit 통합 CLI 및 명령어 호출 안내: https://github.com/github/spec-kit/blob/main/docs/integrations/cli.md
- Spec Kit GitHub Copilot 통합 안내: https://github.com/github/spec-kit/blob/main/docs/integrations/copilot.md
- OpenAI Codex CLI 설치 안내: https://github.com/openai/codex
- GitHub Copilot CLI 설치 안내: https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli

> **버전 안내:** Spec Kit, Codex CLI, GitHub Copilot CLI의 설치 화면과 명령은 업데이트에 따라 달라질 수 있습니다. 실제 화면이 문서와 다르면 위 공식 문서의 최신 안내를 우선 확인하세요.
