---
title: GitHub
tags:
  - Tool
  - VersionControl
  - Collaboration
  - DevTool
draft: false
---

# GitHub

> Microsoft가 운영하는 [[Git]] 저장소 호스팅 플랫폼. 코드 협업·이슈 추적·CI/CD·패키지 배포까지 통합하는 개발자 생태계의 중심.

관련 개념: [[Git]] · [[AI Coding Assistant]] · [[Claude Code]] · [[AI Automation]]

---

## 1. 정의 및 개념

**GitHub**는 [[Git]] 저장소를 인터넷에서 호스팅하고, 팀 협업을 위한 다양한 기능을 제공하는 플랫폼이다. 2018년 Microsoft에 인수되었으며, 전 세계 1억 명 이상의 개발자가 사용하는 오픈소스 개발의 중심지다.

- 원격 [[Git]] 저장소를 웹 UI로 관리
- Pull Request 기반의 코드 리뷰 워크플로우
- Issues·Projects로 작업 추적
- GitHub Actions로 CI/CD 자동화
- GitHub Pages로 정적 사이트 호스팅

---

## 2. 핵심 기능

### 2.1 Repository (저장소)

**Public vs Private**:

| 유형 | 접근 | 용도 |
|------|------|------|
| Public | 누구나 열람 가능 | 오픈소스, 포트폴리오 |
| Private | 초대된 사람만 | 상업 프로젝트, 개인 작업 |

저장소 내 기본 구성:
- `README.md` — 프로젝트 소개 문서
- `.gitignore` — 버전 관리 제외 목록
- `LICENSE` — 오픈소스 라이선스
- `CONTRIBUTING.md` — 기여 가이드

### 2.2 Pull Request (PR)

PR은 브랜치의 변경사항을 다른 브랜치에 병합하기 위한 **코드 리뷰 요청**이다. GitHub 협업의 핵심 메커니즘.

PR 워크플로우:
```
feature 브랜치 → Push → PR 생성
→ 코드 리뷰 (Review·Approve·Request Changes)
→ CI 통과 확인
→ Merge (Squash / Rebase / Merge Commit)
```

PR 작성 시 포함 요소:
- 변경 목적 및 배경
- 테스트 방법
- 스크린샷 (UI 변경 시)
- 관련 이슈 링크 (`Closes #123`)

### 2.3 Issues

버그 리포트·기능 요청·작업 항목을 추적하는 티켓 시스템.

- **Labels**: `bug`, `enhancement`, `documentation` 등 분류
- **Assignees**: 담당자 지정
- **Milestones**: 릴리즈 단위 목표 관리
- **Templates**: 이슈 제출 양식 표준화

### 2.4 GitHub Actions (CI/CD)

저장소 이벤트(push, PR, schedule 등)에 반응하는 **워크플로우 자동화 플랫폼**.

```yaml
# .github/workflows/test.yml
name: Test

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
```

주요 활용:
- 테스트 자동 실행 (Push/PR 시)
- 빌드 및 배포 자동화
- 코드 품질 검사 (linting, type check)
- 릴리즈 노트 생성

### 2.5 GitHub Pages

저장소의 정적 파일을 무료로 호스팅하는 서비스. 포트폴리오, 문서, 위키 사이트에 활용.

---

## 3. 협업 모델

### 3.1 Fork & PR 모델 (오픈소스)

```
원본 저장소 Fork → 내 계정에 복제본 생성
→ 로컬 클론 → 수정 → Push → 원본에 PR 제출
→ 메인테이너 리뷰 → 병합
```

### 3.2 Branch 기반 협업 (팀 프로젝트)

팀원 모두가 같은 저장소에 접근 권한을 가지며, 브랜치로 작업을 분리한다.

```
main ← 보호된 브랜치 (직접 Push 제한)
  └─ feature/A (팀원 A)
  └─ feature/B (팀원 B)
  └─ fix/bug-123 (팀원 C)
```

---

## 4. 주요 기능 더 보기

### 4.1 GitHub Copilot

[[AI Coding Assistant]]의 대표 도구. 코드 자동완성, PR 요약, 채팅 기반 코딩 지원을 VS Code·JetBrains에 제공한다.

### 4.2 GitHub Packages

npm, Docker, Maven 등 패키지를 저장소와 연동하여 배포·관리하는 레지스트리.

### 4.3 GitHub Projects

칸반 보드·로드맵 형식의 프로젝트 관리 도구. 이슈·PR을 자동으로 연동한다.

### 4.4 Dependabot

의존성 보안 취약점을 자동으로 탐지하고 패치 PR을 생성하는 봇.

---

## 5. CLI 활용 (`gh`)

GitHub 공식 CLI 도구로 터미널에서 GitHub 작업을 수행.

```bash
gh repo create my-project --public  # 저장소 생성
gh pr create --title "feat: 로그인" --body "..." # PR 생성
gh pr list                          # PR 목록
gh pr review 42 --approve           # PR 승인
gh issue create --title "버그 발생" # 이슈 생성
gh issue list --label bug           # 이슈 필터
gh workflow run deploy.yml          # Actions 수동 실행
gh release create v1.0.0            # 릴리즈 생성
```

[[Claude Code]]·[[AI Automation]] 파이프라인에서 `gh` CLI를 통해 PR·이슈·릴리즈를 자동화한다.

---

## 6. GitHub과 AI 워크플로우

[[AI Coding Assistant]]와 [[AI Automation]] 도구들은 GitHub API를 통해:
- PR 자동 생성 및 설명 작성
- 이슈 자동 분류 및 라벨링
- 코드 리뷰 코멘트 자동화
- Release Note 자동 생성
- Actions 워크플로우 생성

---

## 참고

- [[Git]] — GitHub의 기반 버전 관리 시스템
- [[AI Coding Assistant]] — GitHub Copilot 포함 AI 개발 도구
- [[Claude Code]] — GitHub을 직접 조작하는 AI 에이전트
- [[AI Automation]] — GitHub Actions 기반 자동화 파이프라인
