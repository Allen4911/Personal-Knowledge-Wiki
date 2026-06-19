---
title: Claude Code (도구 사용법)
tags:
  - Tools
  - CLI
  - AI
  - Productivity
draft: false
---

# Claude Code — 도구 사용법

> Claude Code를 매일 쓰는 도구로 다루는 법 — 설치부터 커스터마이징, 멀티 에이전트 팀 운영까지.

> AI 에이전트·개념적 이해는 → [[AI/Claude Code]]

관련 개념: [[Git]] · [[GitHub]] · [[VS Code]] · [[Cursor]] · [[AI Coding Assistant]]

---

## 1. 이 노트의 범위

**[[AI/Claude Code]]** 노트는 Claude Code가 무엇인지, 어떤 AI 패턴을 구현하는지 개념을 다룬다.

이 노트는 **도구 사용자 관점** — Claude Code를 터미널에서 실제로 어떻게 설치하고, 설정하고, 효율적으로 사용하는지에 집중한다.

---

## 2. 설치 및 초기 설정

### 2.1 설치

```bash
# npm으로 전역 설치
npm install -g @anthropic-ai/claude-code

# 버전 확인
claude --version
```

Node.js 18 이상이 필요하다.

### 2.2 API 키 설정

```bash
# 환경 변수로 설정
export ANTHROPIC_API_KEY="sk-ant-..."

# 또는 claude 실행 후 대화형 설정
claude
```

### 2.3 첫 실행

```bash
# 현재 디렉토리에서 Claude Code 시작
claude

# 특정 작업 바로 지시
claude "이 디렉토리의 README.md를 한국어로 번역해줘"

# 파일 지정
claude -f main.py "이 코드에서 버그를 찾아줘"
```

---

## 3. CLAUDE.md — 프로젝트 커스터마이징 핵심

**CLAUDE.md**는 Claude Code가 프로젝트를 시작할 때 자동으로 읽는 지시 파일이다. 프로젝트별 규칙, 컨텍스트, 제약을 주입할 수 있다.

### 위치와 우선순위

```
~/.claude/CLAUDE.md          # 전역 설정 (모든 프로젝트 공통)
/프로젝트루트/CLAUDE.md       # 프로젝트 설정 (우선 적용)
/하위디렉토리/.claude/CLAUDE.md  # 하위 폴더 설정
```

### CLAUDE.md 작성 예시

```markdown
# 프로젝트 컨텍스트

이 저장소는 Quartz 기반 개인 지식 위키다.

## 규칙

- 모든 노트는 한국어로 작성
- frontmatter에 반드시 title, tags, draft 포함
- wikilink는 실재하는 노트만 사용 (존재하지 않는 링크 금지)
- git commit / push는 직접 하지 않음

## 디렉토리 구조

- content/AI/ — AI 관련 노트
- content/Tools/ — 도구 사용법 노트
```

CLAUDE.md가 잘 작성될수록 매번 같은 지시를 반복할 필요가 없다.

---

## 4. 주요 CLI 옵션

```bash
claude [옵션] [프롬프트]

옵션:
  -f, --file <파일>      특정 파일을 컨텍스트로 포함
  -c, --continue         이전 세션 이어서 시작
  --model <모델명>        사용할 모델 지정
  --no-stream            스트리밍 없이 결과 한 번에 출력
  --verbose              상세 로그 출력
  -p, --print            결과를 stdout으로 출력 (파이프 가능)
```

### 파이프 활용

```bash
# 파일 내용을 stdin으로 전달
cat main.py | claude "코드 리뷰해줘"

# 출력을 파일로 저장
claude -p "README 초안 작성" > README.md

# git diff를 리뷰에 활용
git diff | claude "이 변경사항을 리뷰해줘"
```

---

## 5. 세션 관리

Claude Code는 세션 내에서 대화 기록을 유지한다.

```bash
# 새 세션 시작 (기본)
claude

# 직전 세션 이어서 시작
claude -c

# 특정 세션 ID로 재연결 (세션 ID는 대화 중 표시됨)
claude --session-id <id>
```

긴 작업은 세션을 이어서 진행하면 컨텍스트를 유지할 수 있다. 단, 컨텍스트 한계 초과 시 자동 압축이 발생한다.

---

## 6. 모델 선택

```bash
# Opus 4.8 (가장 강력, 복잡한 작업)
claude --model claude-opus-4-8

# Sonnet 4.6 (균형, 기본값)
claude --model claude-sonnet-4-6

# Haiku 4.5 (빠름, 경량 작업)
claude --model claude-haiku-4-5-20251001
```

| 모델 | 적합한 작업 | 비용 |
|------|------------|------|
| Opus 4.8 | 복잡한 설계, 전체 코드베이스 분석 | 높음 |
| Sonnet 4.6 | 일반 코딩, 리뷰, 문서 작성 | 중간 |
| Haiku 4.5 | 짧은 질문, 빠른 수정 | 낮음 |

---

## 7. [[Git]]·[[GitHub]] 연동 워크플로

Claude Code는 [[Git]] 작업을 직접 실행할 수 있다.

```bash
# 변경사항 커밋 요청
claude "변경된 파일을 커밋해줘. 메시지는 컨벤셔널 커밋 형식으로"

# PR 작성 지원
git diff main | claude "이 변경사항으로 GitHub PR 본문 작성해줘"

# 코드 리뷰
git log --oneline -5 | claude "최근 커밋 요약해줘"
```

단, 실제 `git push`나 PR 생성은 위험할 수 있으므로 CLAUDE.md에서 제한하는 것이 좋다.

---

## 8. MCP 서버 연결

MCP(Model Context Protocol) 서버를 연결하면 Claude Code의 기능을 확장할 수 있다. 상세 개념은 [[AI/Claude Code]] 참조.

```bash
# MCP 서버 설정 파일
# ~/.claude/mcp_servers.json 또는 .claude/settings.json

{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    },
    "web-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "..." }
    }
  }
}
```

---

## 9. 멀티 에이전트 팀 운영 (tmux)

복잡한 프로젝트에서 여러 Claude Code 인스턴스를 역할별로 운영하는 방식. 이 위키 프로젝트의 실제 운영 구조:

```bash
# tmux 세션 생성
tmux new-session -s wiki

# Pane 분할 후 각자 역할로 claude 실행
# Pane 0 (쭌): 팀장/오케스트레이터
# Pane 1 (민준): PM/아키텍트
# Pane 2 (지훈): 리서처
# Pane 3 (수아): 디자이너
# Pane 4 (서연): 개발자
```

각 Pane이 독립 CLAUDE.md 또는 시스템 프롬프트로 역할을 부여받아 병렬 작업.

멀티 에이전트 개념적 배경 → [[AI/Claude Code]]

---

## 10. 실용 팁

### 컨텍스트 효율화

```bash
# 관련 파일만 명시적으로 포함
claude -f src/auth.py -f tests/test_auth.py "auth 모듈 리뷰"

# 디렉토리 범위 제한
claude "content/AI/ 아래 노트들의 태그 일관성 확인해줘"
```

### 반복 작업 자동화

```bash
# 셸 스크립트에서 claude 호출
for file in content/**/*.md; do
  claude -p -f "$file" "이 노트의 draft가 false인지 확인하고 아니면 수정해줘" 
done
```

### 출력 형식 지정

프롬프트에서 원하는 출력 형식을 명시하면 파싱·후처리가 쉬워진다:

```
"결과를 JSON 형식으로 반환해줘: {파일명, 문제점, 제안}"
"마크다운 테이블로 정리해줘"
"번호 목록 없이 순수 텍스트로만 답해줘"
```

---

## 11. 비용 관리

- `claude --model haiku` 로 경량 작업 처리
- CLAUDE.md에 불필요한 작업 제한 명시
- `rtk gain` 으로 토큰 절약 현황 추적 (RTK 도구 사용 시)
- 컨텍스트에 관계없는 대형 파일은 포함하지 않도록 지시

---

## 참고

- [[AI/Claude Code]] — Claude Code의 AI 에이전트 개념·패턴 이해
- [[AI Coding Assistant]] — AI 코딩 도구 비교
- [[Cursor]] — GUI 기반 AI 코드 에디터 (Claude Code와 비교)
- [[Git]] — Claude Code와 함께 사용하는 버전 관리
- [[GitHub]] — PR·이슈 연동 워크플로
- [[VS Code]] — 터미널에서 Claude Code와 함께 사용
