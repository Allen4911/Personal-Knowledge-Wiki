---
title: AI Tools & Reviews
tags:
  - AI
  - Tools
  - Review
draft: false
---

# AI Tools & Reviews

> 코딩·글쓰기·리서치·자동화에 활용되는 AI 도구 비교 및 실용 선택 가이드.

관련 개념: [[LLM]] · [[Claude Code]] · [[AI Agent Framework]] · [[Prompt Engineering]] · [[RAG]]

---

## 1. 개요

[[LLM]] 기반 AI 도구가 폭발적으로 증가하면서 목적·비용·성능에 맞는 도구 선택이 중요해졌다. 이 노트는 실무에서 자주 쓰이는 AI 도구를 카테고리별로 정리하고, 선택 기준을 제시한다.

---

## 2. AI 코딩 도구

| 도구 | 기반 모델 | 특징 |
|------|-----------|------|
| [[Claude Code]] | Claude (Anthropic) | CLI 에이전트, 파일시스템 직접 조작, [[MCP (Model Context Protocol)]] 통합 |
| Cursor | GPT-4 / Claude | IDE 통합, Tab 자동완성, Composer 멀티파일 편집 |
| GitHub Copilot | GPT-4o | IDE 플러그인, PR 리뷰, 기업 친화·Azure 통합 |
| Windsurf | Claude / GPT | Agentic 편집, Cascade 자율 작업 |
| Cline | 다중 모델 | VS Code 확장, 오픈소스, 로컬 모델 지원 |

### 선택 기준
- **자율 에이전트 작업(멀티스텝)** → [[Claude Code]]
- **IDE 내 페어 프로그래밍** → Cursor / GitHub Copilot
- **오픈소스·비용 절감** → Cline + 로컬 모델(Ollama 등)

---

## 3. AI 글쓰기·생산성 도구

| 도구 | 특징 |
|------|------|
| ChatGPT | 범용 대화, GPTs 생태계, 이미지 생성 |
| Claude.ai | 긴 문서·분석, 200K 컨텍스트, 안전성 강조 |
| Notion AI | 노트 통합, 요약·번역·초안 생성 |
| Perplexity | 실시간 검색 + [[LLM]] 답변, 인용 제공 |
| Gamma | 슬라이드·프레젠테이션 자동 생성 |

---

## 4. AI 리서치·검색 도구

| 도구 | 특징 |
|------|------|
| Perplexity | 인용 포함 실시간 검색, 딥 리서치 기능 |
| Google AI Overviews | Gemini 기반 검색 요약, Google 생태계 내장 |
| Elicit | 학술 논문 검색·분석·요약 특화 |
| Consensus | 과학적 근거 기반 Q&A |

이 도구들의 핵심은 [[RAG]] — 실시간 검색 결과를 [[LLM]] 생성에 통합.

---

## 5. 도구 선택 프레임워크

```
목적 정의
  ↓
코딩 자동화(멀티스텝)? → Claude Code
  ↓
IDE 내 보조? → Cursor / Copilot
  ↓
글쓰기·분석? → Claude.ai / ChatGPT
  ↓
검색·리서치? → Perplexity / Elicit
  ↓
자동화 파이프라인? → Claude Code + MCP
```

### 비용 고려

| 단계 | 추천 |
|------|------|
| 무료 시작 | ChatGPT Free · Claude Free · Perplexity Free |
| 프로 전환 | 컨텍스트 한계·고급 모델 필요 시 월 $20 전후 |
| API 직접 사용 | 반복 작업 자동화 → [[LLM]] API + [[Prompt Engineering]] |

---

## 6. [[Prompt Engineering]]과 도구 성능

같은 도구라도 [[Prompt Engineering]] 수준에 따라 결과 품질 차이가 크다:

- 역할 부여·CoT·Few-shot 적용으로 출력 일관성 향상
- 구분자(delimiter)·출력 형식 지정으로 파싱 용이
- **도구 선택보다 프롬프트 설계가 더 중요한 경우 많음**

---

## 7. [[AI Agent Framework]]와의 관계

이 도구들을 [[AI Agent Framework]]로 조합하면 자동화 파이프라인 구성 가능:
- [[Claude Code]] + [[MCP (Model Context Protocol)]] → 파일·DB·API 통합 에이전트
- LangChain + OpenAI/Gemini API → RAG 기반 챗봇
- AutoGen + GPT-4 → 멀티에이전트 협업 시스템

---

## 참고

- [[LLM]] — 모든 AI 도구의 기반 모델
- [[Claude Code]] — Agentic 코딩 도구
- [[AI Agent Framework]] — 도구 통합 에이전트 구축
- [[Prompt Engineering]] — 도구 성능 극대화 기법
- [[MCP (Model Context Protocol)]] — 도구 간 연결 표준
- [[RAG]] — 검색 강화 도구의 핵심 기술
