---
title: Cursor
tags:
  - Tools
  - IDE
  - AI
  - Code Editor
draft: false
---

# Cursor

> AI가 내장된 코드 에디터 — VS Code 포크에 GPT/Claude를 통합해 자동완성·채팅·에이전트 기능을 제공한다.

관련 개념: [[VS Code]] · [[AI Coding Assistant]] · [[Claude Code]] · [[GitHub]] · [[Prompt Engineering]]

---

## 1. 개요

**Cursor**는 [[VS Code]]를 포크(fork)해서 만든 AI 통합 코드 에디터다. VS Code의 모든 기능(확장, 단축키, 설정)을 그대로 사용하면서, AI 자동완성·채팅·코드 편집 에이전트 기능이 기본 탑재돼 있다.

- 기반: VS Code (Electron + Monaco Editor)
- AI 모델: Claude Opus/Sonnet, GPT-4o, Gemini 등 선택 가능
- 구독 모델: Free / Pro ($20/월) / Business

[[AI Coding Assistant]] 카테고리에서 GitHub Copilot, Codeium 등과 경쟁하지만, **에디터 자체에 깊이 통합된 에이전트 기능**이 차별점이다.

---

## 2. 핵심 기능

### 2.1 Tab 자동완성 (Cursor Tab)

일반 코드 자동완성을 넘어서 **다음 행동 예측**까지 수행:

- 현재 코드 맥락 기반 멀티라인 자동완성
- 이전 편집 패턴을 학습해 반복 작업 자동화
- `Tab` 한 번으로 제안 수락, `Esc`로 거절

### 2.2 Cmd+K — 인라인 편집

선택한 코드 블록에 자연어로 수정 지시:

```
# 예시 흐름
1. 함수 블록 드래그 선택
2. Cmd+K (또는 Ctrl+K)
3. "이 함수를 async/await 방식으로 바꿔줘"
4. diff 미리보기 확인 → Accept / Reject
```

코드를 직접 수정하지 않고 AI 제안을 검토한 뒤 적용.

### 2.3 Cmd+L — AI 채팅 패널

에디터 옆에 채팅 패널을 열어 코드에 대해 질문:

- `@파일명`으로 특정 파일을 컨텍스트에 추가
- `@코드베이스`로 전체 저장소 검색 후 답변
- `@웹`으로 실시간 웹 검색 결과 포함
- 채팅에서 직접 파일 편집 버튼 클릭 가능

### 2.4 Composer (Agent 모드)

**가장 강력한 기능.** 자연어 지시 하나로 여러 파일을 동시에 생성·편집하는 에이전트 모드:

```
"사용자 인증 모듈을 추가해줘.
JWT 기반으로 하고, login/logout/refresh 엔드포인트를 포함해줘.
테스트 파일도 같이 만들어줘."
```

→ Cursor가 여러 파일을 계획→생성→수정하는 전체 과정을 자율 실행.

---

## 3. 컨텍스트 제어

### @참조 문법

채팅·Composer에서 컨텍스트를 명시적으로 지정:

| 참조 | 설명 |
|------|------|
| `@파일명.py` | 특정 파일 포함 |
| `@폴더/` | 폴더 전체 포함 |
| `@코드베이스` | 저장소 전체 의미 검색 |
| `@웹` | 웹 검색 결과 포함 |
| `@문서` | 연결된 외부 문서 참조 |
| `@Git` | Git 히스토리 참조 |

### .cursorrules

프로젝트 루트에 `.cursorrules` 파일을 만들면 프로젝트 전용 지시가 항상 AI에 주입된다. Claude Code의 `CLAUDE.md`와 동일한 역할.

```
# .cursorrules 예시
이 프로젝트는 TypeScript + Next.js 14 App Router를 사용한다.

규칙:
- 모든 컴포넌트는 함수형으로 작성
- 타입은 interface 대신 type alias 사용
- 테스트 파일은 __tests__/ 폴더에 위치
- console.log 사용 금지 (logger 모듈 사용)
```

---

## 4. 모델 선택

Cursor Pro에서 사용 가능한 주요 모델:

| 모델 | 특징 |
|------|------|
| claude-sonnet-4-6 | 빠른 응답, 코딩 능력 우수 |
| claude-opus-4-8 | 복잡한 설계, 느리지만 강력 |
| gpt-4o | 범용, 빠름 |
| cursor-small | 경량, 빠른 자동완성 전용 |

설정 `Cursor > Models`에서 기능별로 다른 모델 지정 가능.

---

## 5. [[VS Code]]와의 관계

Cursor는 VS Code 포크이므로 VS Code 사용자라면 즉시 적응 가능:

| 항목 | 공통 여부 |
|------|---------|
| 단축키 | 동일 |
| 확장(Extension) | 대부분 호환 |
| settings.json | 거의 동일 |
| 테마·폰트 | 동일 |
| 터미널 | 동일 |

[[VS Code]] 설정을 Cursor로 가져오려면: `Cursor > Import VS Code Settings`.

---

## 6. Claude Code vs Cursor 비교

두 도구는 목적이 다르며 상호보완적이다:

| 항목 | [[Claude Code]] | Cursor |
|------|----------------|--------|
| 인터페이스 | CLI (터미널) | GUI (에디터) |
| 사용 방식 | 명령어·대화 | 클릭·채팅·단축키 |
| 파일 접근 | 직접 파일시스템 | 열린 프로젝트 |
| 자동화 | 스크립트·파이프라인 | 대화형 편집 |
| 멀티 에이전트 | tmux로 병렬 운영 | Composer 단일 에이전트 |
| 비용 | API 종량제 | 구독 (월정액) |

CLI를 선호하거나 자동화 스크립트에 통합할 때는 [[Claude Code]], GUI 기반 편집과 실시간 협업에는 Cursor.

---

## 7. 실전 워크플로

### 새 기능 개발

1. Composer(Cmd+I) 열기
2. 기능 요구사항 자연어로 입력
3. 생성된 파일·코드 diff 검토
4. Accept 후 테스트 실행
5. 실패 시 채팅에서 에러 메시지 붙여넣고 수정 요청

### 기존 코드 리팩터

1. 리팩터 대상 파일 `@참조`로 포함
2. Cmd+L 채팅: "이 파일의 중복 로직을 제거하고 구조를 개선해줘"
3. 제안 검토 후 적용

### 코드 이해

```
@src/auth/middleware.ts
이 미들웨어가 어떻게 동작하는지 단계별로 설명해줘.
특히 JWT 검증 로직과 에러 처리를 중점으로.
```

---

## 8. 단점과 한계

- **구독 비용**: Pro $20/월 (API 비용과 별개)
- **느린 Composer**: 대형 변경사항은 긴 대기시간
- **컨텍스트 한계**: 대규모 코드베이스 전체를 이해하기 어려움
- **오프라인 불가**: 모든 AI 기능이 클라우드 의존
- **VS Code 포크 지연**: VS Code 최신 기능이 Cursor에 늦게 반영

---

## 참고

- [[VS Code]] — Cursor의 기반 에디터
- [[AI Coding Assistant]] — AI 코딩 도구 전체 비교
- [[Claude Code]] — CLI 기반 AI 에이전트 도구 (도구 사용법)
- [[AI/Claude Code]] — Claude Code AI 에이전트 개념
- [[GitHub]] — Cursor와 연동한 PR·코드 리뷰 워크플로
- [[Prompt Engineering]] — .cursorrules 작성·컨텍스트 최적화
