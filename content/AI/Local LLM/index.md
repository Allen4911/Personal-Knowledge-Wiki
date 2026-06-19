---
title: Local LLM
tags:
  - AI
  - LLM
  - Privacy
  - LocalAI
draft: false
---

# Local LLM

> 클라우드 API 없이 로컬 하드웨어(CPU/GPU)에서 직접 실행하는 [[LLM]]. 데이터 프라이버시·오프라인 사용·반복 비용 절감이 핵심 가치이며, 양자화(quantization) 기술로 소비자급 하드웨어에서도 구동 가능하다.

관련 개념: [[LLM]] · [[RAG]] · [[Agentic AI]] · [[AI Agent Framework]] · [[AI Coding Assistant]]

---

## 1. 클라우드 LLM vs 로컬 LLM

| 항목 | 클라우드 LLM | 로컬 LLM |
|------|-------------|---------|
| 프라이버시 | 데이터 외부 전송 | 완전 로컬 처리 |
| 성능 | 최고 수준 | 모델 크기 제한 |
| 비용 | 토큰당 과금 | 초기 하드웨어 비용 |
| 지연 | 네트워크 의존 | 하드웨어 의존 |
| 오프라인 | 불가 | 가능 |
| 커스터마이징 | 제한적 | 파인튜닝 자유 |

---

## 2. 주요 모델 (로컬 실행 특화)

| 모델 | 개발사 | 특징 |
|------|--------|------|
| **Llama 3** | Meta | 오픈소스, 강력한 성능 |
| **Mistral / Mixtral** | Mistral AI | 소형 고성능, MoE 아키텍처 |
| **Gemma 2** | Google | 경량, 모바일 가능 |
| **Phi-3** | Microsoft | 소형 모델 최적화 |
| **Qwen 2.5** | Alibaba | 코드·다국어 특화 |
| **DeepSeek-R1** | DeepSeek | 추론 특화 오픈소스 |

---

## 3. 실행 스택

### 추론 엔진

| 도구 | 특징 |
|------|------|
| **Ollama** | macOS/Linux/Windows, API 서버 내장 |
| **llama.cpp** | CPU 최적화, 크로스플랫폼 |
| **LM Studio** | GUI, 초보자 친화 |
| **vLLM** | GPU 서버급, 높은 처리량 |

### 양자화 (Quantization)

메모리 절감을 위해 파라미터 정밀도를 낮추는 기술:

```
FP32 (전체) → FP16 → Q8 → Q4 → Q2
성능: 약간 감소 / VRAM: 크게 절감
```

GGUF 포맷이 표준화된 로컬 LLM 배포 포맷.

---

## 4. [[RAG]]와의 결합

로컬 LLM + [[RAG]] = **완전 오프라인 지식 검색 시스템**

```
문서 → 임베딩 (로컬)
     → 벡터 DB (로컬)
     → 쿼리 + LLM 응답 (로컬)
```

기업 내부 문서·의료·법률 등 외부 유출 불가 도메인에서 핵심 패턴.

---

## 5. [[AI Agent Framework]]와의 통합

Ollama API는 OpenAI 호환 인터페이스를 제공하여 LangChain·LlamaIndex 등과 즉시 연동 가능. 완전한 오프라인 [[Agentic AI]] 스택 구성이 가능하다.

---

## 참고

- [[LLM]] — 로컬 실행의 대상 기반 모델
- [[RAG]] — 로컬 LLM의 지식 확장 패턴
- [[Agentic AI]] — 로컬 LLM 기반 자율 에이전트
- [[AI Agent Framework]] — 로컬 LLM 통합 에이전트 프레임워크
- [[AI Coding Assistant]] — 로컬 코딩 어시스턴트 활용
