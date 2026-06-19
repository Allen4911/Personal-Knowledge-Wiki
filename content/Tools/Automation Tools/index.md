---
title: Automation Tools
tags:
  - Tool
  - Automation
  - DevOps
  - Productivity
draft: false
---

# Automation Tools

> 반복적인 개발 작업을 자동화하는 도구 생태계. CI/CD·태스크 러너·스크립트·AI 에이전트까지 아우르는 현대 개발 워크플로우의 핵심.

관련 개념: [[Git]] · [[GitHub]] · [[AI Automation]] · [[Claude Code]] · [[Agentic AI]]

---

## 1. 정의 및 개념

**개발 자동화(Development Automation)**는 코드 빌드·테스트·배포·코드 품질 검사·문서 생성 등 반복적 작업을 사람 대신 도구가 처리하도록 하는 것이다. 자동화는 개발 속도 향상, 인적 오류 감소, 일관성 확보를 목표로 한다.

자동화 도구의 계층:
```
코드 작성 → [빌드] → [테스트] → [분석] → [배포] → [모니터링]
각 단계마다 자동화 도구가 개입
```

---

## 2. 자동화 도구 분류

### 2.1 CI/CD 플랫폼

**CI (Continuous Integration)**: 코드 변경 시 자동으로 빌드·테스트 실행.  
**CD (Continuous Delivery/Deployment)**: 테스트 통과 후 자동으로 배포.

| 도구 | 특징 |
|------|------|
| **GitHub Actions** | [[GitHub]] 내장, YAML 워크플로우, 무료 쿼터 제공 |
| **GitLab CI** | GitLab 내장, 강력한 파이프라인 DSL |
| **Jenkins** | 자체 호스팅, 풍부한 플러그인, 엔터프라이즈 |
| **CircleCI** | 클라우드 기반, 빠른 캐싱, Docker 최적화 |
| **Vercel / Netlify** | 프론트엔드 특화, Push 시 자동 미리보기·배포 |

**GitHub Actions 예시:**
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest --cov
      - run: ruff check .
```

### 2.2 태스크 러너 (Task Runner)

자주 쓰는 명령어를 이름 붙여 단축·조합하는 도구.

| 도구 | 언어 | 특징 |
|------|------|------|
| **Make / Makefile** | 범용 | 유닉스 표준, 의존성 기반 빌드 |
| **npm scripts** | Node.js | `package.json`에 태스크 정의 |
| **Just** | 범용 | Make 대안, 간결한 문법 |
| **Taskfile (go-task)** | 범용 | YAML 기반, 크로스 플랫폼 |
| **Invoke (pyinvoke)** | Python | Python으로 태스크 정의 |

**Makefile 예시:**
```makefile
.PHONY: install test lint build

install:
	pip install -e ".[dev]"

test:
	pytest tests/

lint:
	ruff check . && mypy .

build: lint test
	python -m build
```

### 2.3 코드 품질 자동화

코드 스타일·버그·보안 취약점을 자동으로 검사.

| 도구 | 언어 | 역할 |
|------|------|------|
| **Ruff** | Python | 린터+포맷터 (초고속) |
| **Black** | Python | 코드 포맷터 |
| **mypy** | Python | 정적 타입 검사 |
| **ESLint** | JS/TS | 린터 |
| **Prettier** | JS/TS/CSS | 포맷터 |
| **pre-commit** | 범용 | git commit 전 자동 검사 |

**pre-commit 설정 예시:**
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.0
    hooks:
      - id: ruff
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.9.0
    hooks:
      - id: mypy
```

### 2.4 빌드 도구

소스 코드를 실행 가능한 아티팩트로 변환.

| 도구 | 용도 |
|------|------|
| **Webpack / Vite** | JS/TS 번들링 |
| **esbuild** | 초고속 JS 번들러 |
| **Gradle / Maven** | Java/Kotlin 빌드 |
| **CMake** | C/C++ 크로스 플랫폼 빌드 |
| **Poetry / uv** | Python 패키지 빌드·의존성 관리 |

### 2.5 스크립트 자동화

반복 작업을 쉘 스크립트·Python으로 자동화.

```bash
#!/bin/bash
# 파일 일괄 변환 예시
for f in *.md; do
    pandoc "$f" -o "${f%.md}.pdf"
done
```

```python
# Python으로 파일 처리 자동화
import pathlib

for file in pathlib.Path(".").glob("**/*.log"):
    if file.stat().st_size > 10_000_000:  # 10MB 초과
        file.unlink()
        print(f"삭제: {file}")
```

---

## 3. AI 기반 자동화

[[AI Automation]]과 [[Agentic AI]]의 발전으로 자동화의 범위가 크게 확장되었다.

### 3.1 AI 코드 생성 자동화

[[Claude Code]] 같은 [[Agentic AI]] 도구가 자율적으로:
- 요구사항 분석 → 코드 작성 → 테스트 생성 → 커밋
- PR 설명 작성 → [[GitHub]] Actions로 검증 → 머지

### 3.2 워크플로우 자동화 플랫폼

LLM을 조합해 복잡한 업무 흐름을 자동화.

| 도구 | 특징 |
|------|------|
| **n8n** | 오픈소스, 셀프 호스팅, 시각적 워크플로우 |
| **Zapier** | 노코드, SaaS 연동 특화 |
| **Make (Integromat)** | 복잡한 시나리오, 조건 분기 |
| **LangGraph** | LLM 에이전트 워크플로우 |

---

## 4. 실전 자동화 예시

### 4.1 개발 파이프라인 전체 자동화

```
코드 Push
  → GitHub Actions 트리거
  → 의존성 설치 & 캐시
  → lint + 타입 검사
  → 단위 테스트
  → 통합 테스트
  → Docker 이미지 빌드
  → 스테이징 배포
  → 스모크 테스트
  → 프로덕션 배포 (승인 후)
```

### 4.2 문서 자동화

```bash
# 변경 시 자동 문서 생성
pdoc ./src --html -o docs/
mkdocs build
```

### 4.3 릴리즈 자동화

[[GitHub]] Actions + `semantic-release`로:
- 커밋 메시지 분석 → 버전 결정 (`feat:` → minor, `fix:` → patch)
- CHANGELOG 자동 생성
- GitHub Release 생성
- npm/PyPI 패키지 배포

---

## 5. 자동화 설계 원칙

- **멱등성(Idempotency)**: 여러 번 실행해도 동일한 결과
- **빠른 실패(Fail Fast)**: 오류를 초기에 감지해 빠르게 피드백
- **캐싱**: 불필요한 재실행 방지로 속도 향상
- **가시성**: 로그·알림으로 자동화 상태 모니터링
- **점진적 도입**: 가장 반복적인 작업부터 자동화 시작

---

## 6. 자동화 성숙도

| 수준 | 특징 | 예시 |
|------|------|------|
| **Lv0** | 수동 | 직접 테스트 실행·배포 |
| **Lv1** | 스크립트화 | Makefile, 쉘 스크립트 |
| **Lv2** | CI 통합 | Push 시 자동 테스트 |
| **Lv3** | CD 통합 | 자동 배포 |
| **Lv4** | AI 자동화 | [[Claude Code]]·AI 에이전트 자율 작업 |

---

## 참고

- [[Git]] — 자동화 트리거의 기반 (push, tag, PR)
- [[GitHub]] — GitHub Actions CI/CD 플랫폼
- [[AI Automation]] — LLM 기반 워크플로우 자동화
- [[Claude Code]] — AI 에이전트 기반 개발 자동화
- [[Agentic AI]] — 자율 에이전트 자동화 패턴
