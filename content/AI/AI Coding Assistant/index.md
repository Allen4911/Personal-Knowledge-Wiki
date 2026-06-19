---
title: AI Coding Assistant
tags:
  - AI
  - CodingAssistant
  - DeveloperTools
draft: false
---

# AI Coding Assistant

> [[LLM]]을 기반으로 코드 작성·리뷰·디버깅·리팩터링을 지원하는 개발자 도구. 단순 자동완성을 넘어 컨텍스트 전체를 이해하고 자율적으로 작업을 완수하는 에이전틱 코딩 에이전트로 진화 중이다.

관련 개념: [[LLM]] · [[MCP (Model Context Protocol)]] · [[Claude Code]] · [[AI Agent Framework]] · [[AI Automation]] · [[Agentic AI]]

---

## 1. 세대별 진화

| 세대 | 예시 | 능력 |
|------|------|------|
| **자동완성** | Copilot (초기), Tabnine | 라인/블록 완성 |
| **챗 통합** | Copilot Chat, Cursor | 코드 설명·생성·질문 |
| **에이전틱** | [[Claude Code]], Cursor Agent, Devin | 멀티파일 편집·테스트·커밋 자율 수행 |

---

## 2. 핵심 기능

- **코드 생성**: 자연어 명세 → 구현 코드
- **인라인 완성**: 커서 위치 기반 문맥적 자동완성
- **리뷰·리팩터링**: 품질 개선 제안, 패턴 적용
- **디버깅**: 오류 원인 분석 및 수정 제안
- **테스트 생성**: 함수/모듈 단위 테스트 자동 작성
- **문서화**: docstring·README 자동 생성

---

## 3. 에이전틱 코딩 흐름

[[Claude Code]] 같은 에이전틱 어시스턴트는 [[AI Agent Framework]]의 구성요소를 활용한다:

```
코드 요청
  → 계획 수립
  → 파일 읽기 (MCP 파일시스템)
  → 코드 편집
  → 테스트 실행 (MCP 셸)
  → 실패 시 재시도
  → 커밋
```

[[MCP (Model Context Protocol)]]를 통해 파일시스템·셸·브라우저에 접근하며, 위험 작업 전 사용자 확인을 원칙으로 한다.

---

## 4. 주요 도구 비교

| 도구 | 방식 | 특징 |
|------|------|------|
| **GitHub Copilot** | IDE 플러그인 | 자동완성, PR 리뷰 특화 |
| **Cursor** | AI-first IDE | 전체 컨텍스트, 에이전트 모드 |
| **[[Claude Code]]** | CLI | 터미널·git·MCP 통합, 에이전틱 |
| **Devin** | 클라우드 에이전트 | 완전 자율 소프트웨어 엔지니어 |
| **Aider** | CLI | git 통합, 오픈소스 |

---

## 5. 한계와 주의사항

- **환각(Hallucination)**: 없는 API·함수 생성 → 반드시 검증 필요
- **컨텍스트 한계**: 대형 코드베이스에서 맥락 유실 가능
- **보안**: 민감 정보 포함 코드 생성 위험
- **과의존**: 이해 없이 생성된 코드 복붙 → 기술 부채

---

## 참고

- [[LLM]] — 코드 이해·생성의 기반 모델
- [[Claude Code]] — Anthropic의 에이전틱 CLI 코딩 어시스턴트
- [[MCP (Model Context Protocol)]] — 에디터·파일시스템 도구 연결
- [[AI Agent Framework]] — 에이전틱 코딩 구현 기반
- [[AI Automation]] — 코드 자동화 파이프라인
- [[Agentic AI]] — 자율 에이전트 루프 아키텍처
