---
title: OpenAI
tags:
  - AI
  - LLM
  - Company
draft: false
---

# OpenAI

> 2015년 설립된 AI 연구·상용화 기업 — GPT 시리즈와 ChatGPT로 생성형 AI를 대중화.

관련 개념: [[LLM]] · [[RAG]] · [[Prompt Engineering]] · [[AI Agent Framework]] · [[MCP (Model Context Protocol)]]

---

## 1. 정의 및 개요

**OpenAI**는 Sam Altman 등이 설립한 AI 연구 기업으로, [[LLM]] 분야의 선도 주자다. GPT 시리즈를 통해 대규모 언어 모델의 상용화를 이끌었으며, ChatGPT(2022년)로 생성형 AI 붐의 도화선이 됐다. Microsoft와 전략적 파트너십(대규모 투자·Azure 통합)을 맺고 있다.

---

## 2. 주요 모델

| 모델 | 특징 |
|------|------|
| GPT-4o | 멀티모달(텍스트·이미지·음성), 빠른 추론 |
| GPT-4 Turbo | 128K 컨텍스트, 고성능 |
| o1 / o3 | 확장 추론(Chain-of-Thought 내장), 수학·코딩 특화 |
| GPT-3.5 Turbo | 경량·저비용, 빠른 응답 |

모든 모델이 트랜스포머 기반 → [[LLM]] 아키텍처 참고.

---

## 3. 핵심 제품

### 3.1 ChatGPT
- 웹·앱 인터페이스의 범용 대화형 AI 서비스
- GPT-4o 기반, GPTs(커스텀 챗봇) 생태계 운영
- 이미지 생성(DALL-E), 음성 대화 내장

### 3.2 API
- REST API로 GPT 모델 직접 호출
- **Function Calling**: [[LLM]]이 외부 함수를 선택·파라미터 생성 (→ [[MCP (Model Context Protocol)]] 표준화 이전 방식)
- **Assistants API**: 스레드·파일·코드 실행 내장 에이전트

### 3.3 Embeddings API
- 텍스트 → 벡터 변환 (`text-embedding-3-small/large`)
- [[RAG]] 파이프라인의 임베딩 단계에서 핵심 활용

---

## 4. Function Calling vs [[MCP (Model Context Protocol)]]

| 항목 | Function Calling | [[MCP (Model Context Protocol)]] |
|------|-----------------|---------|
| 범위 | OpenAI 전용 포맷 | 개방형 표준 프로토콜 |
| 재사용성 | 모델마다 재구현 필요 | 서버 한 번 = 모든 호환 앱 |
| 생태계 | GPT 중심 | 다중 LLM 지원 |

---

## 5. [[Prompt Engineering]] 관점

- System message로 역할·제약 정의
- Few-shot 예시를 messages 배열에 포함
- o1/o3 계열은 CoT 내장 → 단순 지시만으로 깊은 추론 확보
- Temperature·Top-p로 출력 다양성 제어

→ [[Prompt Engineering]] 기법 참고

---

## 6. [[RAG]] 통합

- Embeddings API → 문서 벡터화
- GPT 모델 → 생성 단계 [[LLM]]
- Assistants API 파일 검색 기능으로 RAG 내장 구현 가능

→ [[RAG]] 파이프라인 참고

---

## 7. [[AI Agent Framework]] 활용

- **OpenAI Assistants API**: Function Calling + Thread + Code Interpreter
- **AutoGen**: Microsoft가 GPT 기반으로 개발한 멀티에이전트 프레임워크
- o1 모델의 확장 추론 → 복잡한 에이전트 계획 수립에 적합

→ [[AI Agent Framework]] 참고

---

## 참고

- [[LLM]] — GPT 모델의 기반 아키텍처
- [[Prompt Engineering]] — GPT 출력 제어 기법
- [[RAG]] — 외부 지식 통합 파이프라인
- [[AI Agent Framework]] — GPT 기반 에이전트 구축
- [[MCP (Model Context Protocol)]] — 도구 연결 표준
