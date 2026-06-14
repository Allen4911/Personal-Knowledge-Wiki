---
title: Claude Code
tags:
  - AI
  - Tool
  - Agent
  - CLI
draft: false
---

# Claude Code

> Anthropic의 공식 AI 에이전트 CLI — 챗봇이 아닌 파일 시스템에서 직접 작동하는 코딩 에이전트.

관련 개념: [[LLM]] · [[MCP (Model Context Protocol)]] · [[AI Agent Framework]] · [[Prompt Engineering]] · [[Agentic AI]]

---

## 1. 정의 및 개념

**Claude Code**는 Anthropic이 개발한 CLI 기반 AI 코딩 에이전트다. 단순한 질문-답변 챗봇과 달리, **파일 시스템 직접 접근·편집·명령 실행·세션 상태 유지**가 가능한 [[Agentic AI]]의 실용 사례다.

- 터미널에서 `claude` 명령어 하나로 시작
- 코드베이스 전체를 읽고, 수정하고, 테스트를 실행
- CLAUDE.md 파일로 프로젝트별 행동 규칙 주입 가능

---

## 2. 핵심 기능

### 2.1 파일 시스템 에이전트

```
사용자 지시 → Claude Code 분석 → 파일 읽기/편집/실행 → 결과 보고
```

- Read / Edit / Write / Bash 도구 내장
- 멀티스텝 작업을 자율적으로 계획·실행
- 오류 발생 시 스스로 디버깅 후 재시도

### 2.2 [[MCP (Model Context Protocol)]] 통합

[[MCP (Model Context Protocol)]]을 통해 외부 서버·도구와 연결:
- 데이터베이스 조회, 웹 검색, API 호출 등 확장 가능
- 표준 프로토콜로 다양한 MCP 서버 플러그인 연결

### 2.3 모델 선택

| 모델 | 용도 |
|------|------|
| Claude Opus 4.8 | 복잡한 설계·총괄 |
| Claude Sonnet 4.6 | 개발·리뷰 균형 |
| Claude Haiku 4.5 | 경량·빠른 응답 |

---

## 3. Multi-Agent 팀 구성

[[AI Agent Framework]]의 실전 구현 — tmux 다중 pane으로 역할 분담:

| Pane | 이름 | 역할 |
|------|------|------|
| 0 | 쭌 | 팀장 / Orchestrator |
| 1 | 민준 | PM / 아키텍트 |
| 2 | 지훈 | 리서처 |
| 3 | 수아 | 디자이너 |
| 4 | 서연 | 개발자 |
| 5 | 태양 | 리뷰어 |

각 pane이 독립 Claude Code 세션으로 병렬 작업 — [[Agentic AI]] 패턴의 실용 사례.

---

## 4. [[Prompt Engineering]] 활용

- CLAUDE.md = 프로젝트 전용 시스템 프롬프트
- 역할 부여·제약 규칙으로 에이전트 행동 제어
- Few-shot 예시·CoT 지시로 작업 품질 향상

[[Prompt Engineering]] 기법이 Claude Code 활용 수준을 결정한다.

---

## 5. 실전 활용 사례

- **LLM Wiki 자동화**: inbox 처리 → 노트 생성 → 링크 연결 → git commit
- **WordPress SEO 파이프라인**: 글 생성·최적화 자동화
- **코드 리뷰·리팩터**: PR 단위 자동 리뷰·수정
- **Quartz 위키 구축**: 위키 콘텐츠 자동 생성·발행

---

## 6. 장단점

### 장점
- 파일 시스템 직접 조작 → 실제 작업 완료
- CLAUDE.md로 프로젝트 맞춤화
- [[MCP (Model Context Protocol)]] 생태계 확장
- 멀티 에이전트 팀 구성 가능

### 한계
- API 비용 (Opus 모델 고가)
- 컨텍스트 한계 시 자동 압축 → 기억 손실 가능
- 복잡한 GUI 작업은 제한적

---

## 참고

- [[LLM]] — 기반 언어 모델 이해
- [[MCP (Model Context Protocol)]] — 도구 연결 표준
- [[AI Agent Framework]] — 에이전트 패턴 비교
- [[Prompt Engineering]] — 에이전트 행동 제어
- [[Agentic AI]] — 자율 에이전트 개념
