---
title: Gemini
tags:
  - AI
  - LLM
  - Company
draft: false
---

# Gemini

> Google DeepMind의 멀티모달 LLM 시리즈 — 1M 토큰 컨텍스트와 네이티브 멀티모달이 핵심 강점.

관련 개념: [[LLM]] · [[RAG]] · [[Prompt Engineering]] · [[AI Agent Framework]]

---

## 1. 정의 및 개요

**Gemini**는 Google DeepMind가 개발한 멀티모달 [[LLM]] 시리즈다. 2023년 말 Bard를 대체하며 등장. 텍스트·이미지·오디오·비디오·코드를 **사전 학습 단계부터 통합 처리**하는 네이티브 멀티모달 모델이 특징이다.

Google 검색·Workspace·Cloud와 깊이 통합돼, AI 기능을 기존 Google 생태계 전반에 주입하고 있다.

---

## 2. 모델 계열

| 모델 | 특징 |
|------|------|
| Gemini 1.5 Pro | 1M 토큰 컨텍스트, 멀티모달, 고성능 |
| Gemini 1.5 Flash | 빠르고 효율적, 멀티모달 |
| Gemini 2.0 Flash | 최신 경량·고성능 |
| Gemini Nano | 온디바이스(Android), 경량 추론 |

**1M 토큰 컨텍스트**: 긴 문서·동영상 전체를 한 번에 처리 가능 → [[LLM]]의 컨텍스트 한계를 획기적으로 확장한 사례.

---

## 3. 핵심 특성

### 3.1 네이티브 멀티모달

- 텍스트·이미지·오디오·비디오를 단일 모델로 처리
- 사전 학습부터 멀티모달 통합 (GPT-4V 등 비전 모듈 추가 방식과 구별)
- 이미지 분석·영상 요약·음성 이해를 단일 API로

### 3.2 Google 생태계 통합

- **Workspace**: Docs·Gmail·Sheets·Slides AI 기능 내장
- **Google 검색**: AI Overviews로 Gemini 답변 통합
- **Vertex AI**: 기업용 Gemini API, 보안·규정 준수

### 3.3 코드 및 수학

- AlphaCode 계보의 코딩 능력
- 수학·과학 추론 강화 (수능·경쟁 수학 벤치마크 우수)

---

## 4. API 및 개발

### 4.1 Google AI Studio / Gemini API
- 무료 티어 제공, 빠른 프로토타이핑
- Function Calling 지원 → [[AI Agent Framework]]와 통합
- **Grounding**: Google 검색 실시간 연동으로 최신 정보 접근

### 4.2 [[RAG]] 활용
- `text-embedding-004` 모델로 문서 벡터화
- Vertex AI Search로 엔터프라이즈 [[RAG]] 구성
- 1M 컨텍스트로 소규모 문서는 검색 없이 직접 처리 가능

---

## 5. [[Prompt Engineering]] 관점

- System instruction으로 역할·제약 정의
- Gemini 1.5 Pro: 긴 컨텍스트 + CoT로 복잡한 추론 지원
- 멀티모달 프롬프트: 이미지+텍스트 조합 지시 가능
- Temperature·Top-p·Top-k 샘플링 파라미터 조정

→ [[Prompt Engineering]] 기법 참고

---

## 6. OpenAI(GPT) 대비 비교

| 항목 | Gemini | GPT |
|------|--------|-----|
| 컨텍스트 | 1M 토큰 | 128K 토큰 |
| 멀티모달 | 네이티브 통합 | 별도 비전 모델 |
| 검색 통합 | Google 검색 Grounding | Bing(일부) |
| 생태계 | Google Cloud·Workspace | Microsoft Azure |
| 온디바이스 | Gemini Nano (Android) | 제한적 |

---

## 7. [[AI Agent Framework]] 활용

- Gemini API + Function Calling으로 에이전트 구축
- LangChain·LangGraph에서 Gemini 모델 지원
- Google AgentSpace: 엔터프라이즈 에이전트 플랫폼

→ [[AI Agent Framework]] 참고

---

## 참고

- [[LLM]] — 트랜스포머 기반 언어 모델
- [[RAG]] — 외부 지식 검색 통합
- [[Prompt Engineering]] — Gemini 출력 제어
- [[AI Agent Framework]] — Gemini 기반 에이전트 구축
