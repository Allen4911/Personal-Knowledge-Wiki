---
title: AI Agent Framework
tags:
  - AI
  - Agent
  - Framework
draft: false
---

# AI Agent Framework

> [[LLM]]에 계획·도구 사용·메모리·반성 루프를 더해 자율적 작업 수행이 가능하게 하는 소프트웨어 프레임워크. [[MCP (Model Context Protocol)]] 등 표준 인터페이스와 결합해 외부 시스템과 연동한다.

관련 개념: [[LLM]] · [[MCP (Model Context Protocol)]] · [[RAG]] · [[Multi Agent System]] · [[AI Automation]] · [[Agentic AI]]

---

## 1. 주요 프레임워크 비교

| 프레임워크 | 특징 | 언어 |
|------------|------|------|
| **LangGraph** | 상태 그래프 기반, 복잡한 루프·분기 제어 | Python |
| **AutoGen** | 멀티에이전트 대화, Microsoft 개발 | Python |
| **CrewAI** | 역할 기반 팀 에이전트 | Python |
| **LlamaIndex** | RAG 특화, 데이터 파이프라인 | Python |
| **Semantic Kernel** | 엔터프라이즈 통합, Microsoft | Python/C# |

---

## 2. 핵심 구성 요소

- **Planner**: 목표를 하위 작업으로 분해
- **Tool Executor**: [[MCP (Model Context Protocol)]] 서버·함수 호출 실행
- **Memory**: 단기(컨텍스트)·장기([[RAG]], 외부 DB)
- **Evaluator**: 결과 품질 평가·재시도 판단
- **Orchestrator**: [[Multi Agent System]] 간 작업 분배

---

## 3. 에이전트 실행 루프

```
목표 수신
  → 계획 수립 (Planner)
  → 도구 선택 (Tool Selector)
  → 도구 실행 (MCP/Function Call)
  → 결과 평가 (Evaluator)
  → 완료 or 재시도
```

[[Agentic AI]]의 핵심 패턴인 Plan-Act-Observe 루프가 모든 프레임워크의 공통 기반이다.

---

## 4. 프레임워크 선택 기준

| 요구사항 | 권장 |
|----------|------|
| 단순 순차 작업 | LangChain (함수 체인) |
| 복잡한 루프·조건 분기 | LangGraph |
| 멀티에이전트 협업 | AutoGen, CrewAI |
| RAG 중심 파이프라인 | LlamaIndex |
| 엔터프라이즈 .NET/Azure | Semantic Kernel |

---

## 5. [[MCP (Model Context Protocol)]]와의 통합

프레임워크 내 Tool Executor가 MCP 서버를 호출함으로써:
- 파일시스템·DB·API 접근을 표준화
- 서버 1회 구현 → 모든 프레임워크에서 재사용
- 에이전트 확장 시 도구 재구현 불필요

---

## 참고

- [[LLM]] — 에이전트의 추론 엔진
- [[MCP (Model Context Protocol)]] — 도구 연결 표준 프로토콜
- [[RAG]] — 외부 지식 검색
- [[Multi Agent System]] — 에이전트 간 협업
- [[AI Automation]] — 에이전트 기반 자동화 적용
- [[Agentic AI]] — 에이전트 아키텍처 개요
