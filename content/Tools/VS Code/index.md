---
title: VS Code
tags:
  - Tool
  - Editor
  - DevTool
draft: false
---

# VS Code

> Microsoft가 개발한 오픈소스 코드 에디터. 가볍고 빠르면서도 풍부한 확장 생태계로 사실상 표준 개발 환경이 된 범용 에디터.

관련 개념: [[Git]] · [[GitHub]] · [[AI Coding Assistant]] · [[Cursor]]

---

## 1. 정의 및 개념

**Visual Studio Code(VS Code)**는 2015년 Microsoft가 오픈소스로 출시한 코드 에디터다. Electron 기반으로 크로스 플랫폼(Windows·macOS·Linux)을 지원하며, 전통적인 IDE의 무거움 없이 **가볍고 확장 가능한** 개발 환경을 제공한다.

- 약 7,800만 명의 월간 사용자 (2024 기준)
- 오픈소스(MIT 라이선스), 무료 제공
- 40,000개 이상의 확장 프로그램 마켓플레이스
- Remote 개발 지원 (SSH, WSL, Dev Containers)

---

## 2. 핵심 기능

### 2.1 IntelliSense

타입·함수·변수를 문맥에 맞게 자동완성하는 기능. Language Server Protocol(LSP)을 사용해 언어별 확장에서 제공한다.

- 자동완성(Completion)
- 파라미터 힌트(Parameter Hints)
- 호버 정보(Hover Info)
- 정의로 이동(Go to Definition)
- 참조 찾기(Find References)

### 2.2 통합 터미널

에디터 하단에 터미널을 내장하여 [[Git]] 명령어, 빌드, 테스트 실행을 전환 없이 수행한다.

```bash
# 단축키
Ctrl+`  : 터미널 토글
Ctrl+Shift+`  : 새 터미널 열기
```

### 2.3 디버거

중단점(Breakpoint) 설정, 변수 감시, 호출 스택 탐색을 GUI로 지원. `launch.json`으로 다양한 디버그 설정 관리.

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: 현재 파일",
      "type": "python",
      "request": "launch",
      "program": "${file}"
    }
  ]
}
```

### 2.4 Git 통합

[[Git]]의 기본 기능을 Source Control 패널에서 GUI로 사용 가능. 변경 파일 비교(diff), 스테이징, 커밋, 브랜치 전환.

### 2.5 멀티커서·코드 리팩터

- `Alt+Click`: 멀티커서 추가
- `Ctrl+D`: 같은 단어 순차 선택
- `F2`: 심볼 이름 일괄 변경(Rename Symbol)
- `Ctrl+.`: 빠른 수정(Quick Fix)

---

## 3. 주요 단축키

| 기능 | Windows/Linux | macOS |
|------|---------------|-------|
| 커맨드 팔레트 | `Ctrl+Shift+P` | `⌘+Shift+P` |
| 파일 검색 | `Ctrl+P` | `⌘+P` |
| 전체 검색 | `Ctrl+Shift+F` | `⌘+Shift+F` |
| 터미널 토글 | `Ctrl+\`` | `Ctrl+\`` |
| 사이드바 토글 | `Ctrl+B` | `⌘+B` |
| 분할 편집기 | `Ctrl+\` | `⌘+\` |
| 줄 이동 | `Alt+↑/↓` | `Option+↑/↓` |
| 줄 복사 | `Alt+Shift+↑/↓` | `Option+Shift+↑/↓` |
| 정의로 이동 | `F12` | `F12` |

---

## 4. 필수 확장 프로그램

### 4.1 언어 지원

| 확장 | 언어 | 기능 |
|------|------|------|
| **Python** (ms-python) | Python | IntelliSense, 디버거, 린터 |
| **Pylance** | Python | 타입 추론, 빠른 IntelliSense |
| **ESLint** | JS/TS | 코드 품질 검사 |
| **Prettier** | 다수 | 코드 포맷터 |
| **C/C++** (ms-vscode) | C/C++ | 디버거, IntelliSense |
| **Rust Analyzer** | Rust | 고급 언어 서버 |

### 4.2 AI 코딩 도구

| 확장 | 제공사 | 기능 |
|------|--------|------|
| **GitHub Copilot** | GitHub | 인라인 자동완성, 채팅 |
| **Claude for VS Code** | Anthropic | [[AI Coding Assistant]] |

### 4.3 생산성 도구

| 확장 | 기능 |
|------|------|
| **GitLens** | [[Git]] blame, 이력 탐색 강화 |
| **Error Lens** | 오류를 인라인으로 표시 |
| **Path Intellisense** | 파일 경로 자동완성 |
| **Todo Tree** | TODO 주석 수집·표시 |
| **Remote - SSH** | 원격 서버 직접 편집 |
| **Dev Containers** | Docker 컨테이너 내 개발 |

---

## 5. 설정 및 커스터마이징

### 5.1 settings.json

```json
// .vscode/settings.json (프로젝트별)
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "python.defaultInterpreterPath": ".venv/bin/python",
  "files.trimTrailingWhitespace": true
}
```

### 5.2 tasks.json

빌드·테스트·배포 명령어를 태스크로 등록해 단축키 실행.

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "테스트 실행",
      "type": "shell",
      "command": "pytest",
      "group": "test"
    }
  ]
}
```

---

## 6. Remote 개발

VS Code의 강점 중 하나는 **로컬 에디터로 원격 환경에서 직접 개발**하는 것이다.

| 확장 | 용도 |
|------|------|
| **Remote - SSH** | Linux 서버에 SSH 연결해 편집 |
| **WSL** | Windows에서 Linux 환경 사용 |
| **Dev Containers** | Docker 컨테이너 내 격리된 개발 환경 |
| **GitHub Codespaces** | 브라우저에서 VS Code 환경 실행 |

---

## 7. VS Code vs 유사 도구

| 도구 | 특징 | 적합 상황 |
|------|------|-----------|
| **VS Code** | 범용, 확장성, 경량 | 웹·백엔드·스크립트 등 전반 |
| **[[Cursor]]** | AI-first 포크, 에이전트 모드 | AI 페어프로그래밍 중심 |
| **JetBrains IDEs** | 언어별 전문 IDE | Java·Kotlin·Python 전문 개발 |
| **Vim/Neovim** | 터미널 기반, 최경량 | 서버 작업, 키보드 중심 |

---

## 참고

- [[Git]] — VS Code에서 직접 사용하는 버전 관리
- [[GitHub]] — GitHub PR·이슈 연동 (GitLens, GitHub Pull Requests 확장)
- [[AI Coding Assistant]] — GitHub Copilot 등 AI 도구 통합
- [[Cursor]] — VS Code 기반 AI-first 에디터 포크
