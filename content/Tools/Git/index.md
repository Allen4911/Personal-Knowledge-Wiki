---
title: Git
tags:
  - Tool
  - VersionControl
  - DevTool
draft: false
---

# Git

> 분산 버전 관리 시스템(DVCS). 코드의 변경 이력을 추적하고, 여러 개발자가 동시에 협업할 수 있도록 설계된 오픈소스 도구.

관련 개념: [[GitHub]] · [[AI Coding Assistant]] · [[Claude Code]]

---

## 1. 정의 및 개념

**Git**은 리누스 토르발스가 2005년 Linux 커널 개발을 위해 만든 **분산 버전 관리 시스템(Distributed Version Control System)**이다. 중앙 서버 없이도 각 개발자가 전체 저장소 이력을 로컬에 보유하므로, 오프라인 작업과 빠른 브랜치 생성이 가능하다.

- 모든 파일 변경 이력을 스냅샷(커밋) 단위로 기록
- 병렬 개발을 위한 브랜치·머지 지원
- 원격 저장소([[GitHub]] 등)와 동기화

---

## 2. 핵심 개념

### 2.1 저장소(Repository)

- **Working Directory**: 실제 파일이 있는 작업 공간
- **Staging Area (Index)**: 다음 커밋에 포함할 변경사항을 준비하는 중간 영역
- **Local Repository**: 커밋 이력이 저장된 `.git` 디렉토리
- **Remote Repository**: GitHub 등 원격 서버의 저장소

### 2.2 커밋(Commit)

커밋은 저장소의 **특정 시점 스냅샷**이다. 각 커밋은 고유한 SHA-1 해시로 식별된다.

```bash
git add <파일>          # 스테이징
git commit -m "메시지"  # 커밋 생성
git log --oneline       # 이력 확인
```

### 2.3 브랜치(Branch)

브랜치는 독립적인 개발 흐름을 만드는 포인터다. `main`(또는 `master`)이 기본 브랜치이며, 기능 개발·버그 수정을 별도 브랜치에서 진행한 뒤 병합한다.

```bash
git branch feature/login   # 브랜치 생성
git checkout feature/login # 브랜치 이동
git switch -c feature/login # 생성+이동 (최신 방식)
```

### 2.4 머지(Merge)와 리베이스(Rebase)

| 방식 | 특징 | 이력 형태 |
|------|------|-----------|
| **Merge** | 두 브랜치를 병합, 머지 커밋 생성 | 비선형(분기+합류) |
| **Rebase** | 커밋을 대상 브랜치 위로 재적용 | 선형(깔끔) |
| **Squash** | 여러 커밋을 하나로 합쳐 머지 | 선형, 이력 단순화 |

---

## 3. 주요 명령어

### 3.1 기본 워크플로우

```bash
git init                    # 새 저장소 초기화
git clone <URL>             # 원격 저장소 복제
git status                  # 변경사항 상태 확인
git diff                    # 변경 내용 상세 비교
git add -p                  # 변경사항 선택적 스테이징
git commit -m "feat: 로그인 구현"
git push origin main        # 원격에 푸시
git pull origin main        # 원격에서 풀
```

### 3.2 브랜치 관리

```bash
git branch -a               # 전체 브랜치 목록
git branch -d feature/done  # 브랜치 삭제
git merge feature/login     # 브랜치 병합
git rebase main             # 리베이스
```

### 3.3 이력 탐색 및 되돌리기

```bash
git log --oneline --graph   # 그래프 형태 이력
git show <커밋해시>          # 특정 커밋 내용
git diff main..feature      # 브랜치 간 차이
git reset --soft HEAD~1     # 최근 커밋 취소 (변경사항 유지)
git reset --hard HEAD~1     # 최근 커밋 취소 (변경사항 삭제)
git revert <커밋해시>        # 커밋 되돌리기 (새 커밋 생성)
git stash                   # 작업 임시 저장
git stash pop               # 임시 저장 복원
```

### 3.4 원격 저장소

```bash
git remote add origin <URL> # 원격 저장소 연결
git remote -v               # 원격 목록 확인
git fetch origin            # 원격 변경사항 가져오기 (머지 안 함)
git pull --rebase origin main # 리베이스 방식 풀
```

---

## 4. 협업 워크플로우

### 4.1 GitHub Flow

소규모 팀·지속 배포 환경에서 사용하는 단순한 브랜치 전략:

```
main ──→ feature/A ──→ PR ──→ 코드 리뷰 ──→ merge to main ──→ 배포
```

- `main`은 항상 배포 가능 상태 유지
- 기능별로 브랜치 생성, 완료 시 PR로 병합

### 4.2 Git Flow

대규모 프로젝트·릴리즈 주기가 있는 제품에서 사용:

| 브랜치 | 용도 |
|--------|------|
| `main` | 프로덕션 릴리즈 |
| `develop` | 통합 개발 |
| `feature/*` | 기능 개발 |
| `release/*` | 릴리즈 준비 |
| `hotfix/*` | 긴급 버그 수정 |

---

## 5. .gitignore

버전 관리에서 제외할 파일·디렉토리를 지정하는 파일.

```gitignore
# 환경 변수
.env
.env.local

# 빌드 아티팩트
dist/
build/
*.pyc
__pycache__/

# 의존성
node_modules/
venv/

# IDE 설정
.vscode/settings.json
.idea/
```

---

## 6. Git과 AI 도구 연동

[[AI Coding Assistant]]와 [[Claude Code]] 같은 도구는 Git을 직접 조작한다:

- 커밋 메시지 자동 생성
- PR 설명 작성
- 브랜치 생성·체크아웃 자동화
- 충돌(conflict) 해결 지원

---

## 참고

- [[GitHub]] — Git 저장소 호스팅 및 협업 플랫폼
- [[AI Coding Assistant]] — Git 작업 자동화 지원
- [[Claude Code]] — Git을 직접 조작하는 AI 에이전트
