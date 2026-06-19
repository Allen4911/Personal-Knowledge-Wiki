---
title: Agentic AI
tags:
  - AI
  - Agent
  - LLM
  - Architecture
draft: false
---

# Agentic AI

> AI 시스템이 목표를 자율적으로 분해하고, 도구를 호출하며, 결과를 반성해 다음 행동을 스스로 결정하는 패러다임.

관련 개념: [[LLM]] · [[AI Agent Framework]] · [[Multi Agent System]] · [[MCP (Model Context Protocol)]] · [[Prompt Engineering]]

---

## 1. 정의 및 개념

**Agentic AI**란 단순한 입력→출력 변환을 넘어, **다단계 추론(multi-step reasoning)** 과 **외부 환경과의 상호작용**을 반복하며 목표를 달성하는 AI 시스템을 가리킨다.

- 기존 LLM: 단일 프롬프트 → 단일 응답 (stateless)
- Agentic AI: 목표 → 계획 → 실행 → 관찰 → 재계획 (stateful loop)

핵심 특성:
- **자율성(Autonomy)**: 사람 개입 없이 하위 작업 결정
- **반응성(Reactivity)**: 환경 변화에 즉시 대응
- **목표 지향성(Goal-directedness)**: 최종 목표 달성을 위해 경로 수정
- **도구 사용(Tool use)**: 코드 실행, 검색, API 호출 등 외부 기능 활용

---

## 2. 자율성(Agency) 레벨

| 레벨 | 명칭 | 설명 | 예시 |
|------|------|------|------|
| 0 | 단순 LLM | 1턴 응답, 외부 도구 없음 | 기본 챗봇 |
| 1 | 도구 호출 | 함수/API 1회 호출 | ChatGPT + 검색 |
| 2 | 단일 루프 에이전트 | 계획→실행→관찰 반복 | ReAct 에이전트 |
| 3 | 멀티스텝 에이전트 | 장기 계획, 체크포인트 | Plan-and-Execute |
| 4 | 멀티에이전트 시스템 | 에이전트 간 협업·위임 | [[Multi Agent System]] |
| 5 | 자율 에이전트 | 완전 자기지시, 자원 관리 | 연구 단계 |

실용 수준(2026 기준): 레벨 2~4가 프로덕션 적용 주류.

---

## 3. 핵심 구성 요소

```
┌─────────────────────────────────────────────┐
│                  Agentic Loop               │
│                                             │
│  Goal → [Planning] → [Tool Use] → [Memory] │
│              ↑                    ↓         │
│          [Reflection] ←──────────┘          │
└─────────────────────────────────────────────┘
```

> ![[agentic-ai-loop-architecture.png]]

### 3.1 계획 (Planning)

- **단계 분해(Task Decomposition)**: 목표를 실행 가능한 하위 작업으로 분리
- **의존성 분석**: 병렬 실행 가능한 작업 vs 순차 실행 필요 작업 구분
- [[Prompt Engineering]] 의 Chain-of-Thought, Tree-of-Thought 기법 활용

### 3.2 도구 사용 (Tool Use)

- **함수 호출(Function Calling)**: LLM이 JSON 스키마로 도구를 선택·파라미터 생성
- **프로토콜 표준화**: [[MCP (Model Context Protocol)]] 로 도구 인터페이스 통일
- 도구 종류: 코드 실행, 웹 검색, DB 쿼리, 파일 I/O, 외부 API

### 3.3 메모리 (Memory)

| 종류 | 범위 | 구현 방식 |
|------|------|-----------|
| In-context | 현재 세션 | 프롬프트 내 대화 이력 |
| External | 영구 | [[RAG]], 벡터 DB |
| Episodic | 장기 | 과거 실행 요약 저장 |
| Semantic | 지식 | 도메인 지식 베이스 |

### 3.4 반성 (Reflection)

- 실행 결과 자기평가 → 오류 감지 → 전략 수정
- **Self-Critique**: 출력 품질을 별도 LLM 호출로 평가
- **Retry Logic**: 실패 시 다른 도구·접근법 시도

---

## 4. 주요 아키텍처 패턴

### 4.1 ReAct (Reasoning + Acting)

```
Thought → Action → Observation → Thought → ...
```

- 추론과 행동을 인터리빙해 단계별 투명성 확보
- 장점: 디버깅 용이, 중간 상태 추적 가능
- 단점: 긴 추론 체인에서 context 소모 큼

### 4.2 Plan-and-Execute

```
Planner LLM → [Step 1, Step 2, Step 3 ...]
                    ↓
              Executor LLM (단계별 실행)
```

- 계획과 실행을 분리 → 재계획 비용 절감
- 장기 작업(수십 단계)에 적합
- 초기 계획이 부정확하면 오류 누적

### 4.3 Reflection / Critic

```
Generator → Output → Critic → Score → (재생성 or 수락)
```

- 생성-비판 루프로 품질 반복 개선
- Self-Reflection, Constitutional AI 계열
- 수렴 보장 없음 (무한 루프 위험)

### 4.4 Multi-Agent Orchestration

→ [[Multi Agent System]] 항목 참조

```
Orchestrator
├── Subagent A (검색 전문)
├── Subagent B (코드 실행 전문)
└── Subagent C (최종 정리 전문)
```

- 역할 분리로 전문화 및 병렬 처리
- 에이전트 간 신뢰·핸드오프 설계 필요

---

## 5. 대표 프레임워크

→ [[AI Agent Framework]] 항목에서 상세 비교

| 프레임워크 | 특징 | 언어 |
|------------|------|------|
| LangGraph | 상태 그래프 기반, 복잡한 루프 제어 | Python |
| AutoGen | 멀티에이전트 대화, Microsoft | Python |
| CrewAI | 역할 기반 팀 에이전트 | Python |
| Claude Code | 코드 작업 특화 자율 에이전트 | CLI |
| OpenAI Assistants | Function calling + Thread 관리 | REST |

[[Claude Code]] 는 코드베이스 전반을 파악하고 다단계 엔지니어링 작업을 수행하는 Agentic AI의 실용 사례다.

---

## 6. 한계 및 리스크

### 6.1 기술적 한계

- **Context Window 제한**: 긴 루프에서 초기 정보 망각
- **환각(Hallucination) 전파**: 한 단계의 오류가 하위 단계에 누적
- **도구 남용**: 불필요한 도구 호출로 지연·비용 증가
- **계획 불안정성**: 동일 목표도 실행마다 다른 경로

### 6.2 신뢰·안전 리스크

- **Prompt Injection**: 외부 데이터(웹 페이지, 파일)를 통한 명령 삽입
- **권한 범위 초과**: 의도치 않은 파일 삭제, 메일 발송 등
- **확인 부재 루프**: 되돌릴 수 없는 작업을 사용자 확인 없이 실행
- **비용 폭주**: 재귀 루프로 API 비용 무제한 증가

### 6.3 운영 리스크

| 리스크 | 완화 방법 |
|--------|-----------|
| 무한 루프 | 최대 스텝 수 제한 |
| 권한 초과 | Least-privilege 도구 설계 |
| 비용 폭주 | 예산 하드리밋 |
| 불투명한 실행 | 실행 로그 강제 기록 |

---

## 7. 실무 적용 가이드

### 7.1 적합한 작업 유형

- 명확한 최종 결과물이 있는 작업 (보고서, 코드, 데이터 분석)
- 반복적 조회·변환이 필요한 작업 (리서치, ETL)
- 사람이 하기엔 느리지만 규칙화 가능한 작업

### 7.2 부적합한 작업 유형

- 즉각적 응답이 필요한 실시간 서비스 (지연 큼)
- 실패 비용이 극도로 높은 작업 (금융 거래, 의료 처방)
- 결과 검증이 불가능한 작업

### 7.3 설계 원칙

1. **Human-in-the-loop 체크포인트**: 되돌릴 수 없는 작업 전 확인
2. **도구 최소 권한**: 필요한 도구만 노출
3. **관찰 가능성(Observability)**: 매 스텝 로그 + [[RAG]] 기반 기억 외부화
4. **점진적 자율성**: 낮은 레벨부터 시작, 신뢰 쌓인 후 자율도 확대

### 7.4 평가 지표

| 지표 | 측정 방법 |
|------|-----------|
| Task Completion Rate | 목표 달성 성공률 |
| Step Efficiency | 최적 대비 실제 스텝 수 비율 |
| Tool Call Accuracy | 올바른 도구 선택 비율 |
| Cost per Task | 작업당 API 비용 |
| Recovery Rate | 오류 발생 후 자가 복구 비율 |

---

## 참고

- [[AI Agent Framework]] — 프레임워크별 상세 비교
- [[Multi Agent System]] — 에이전트 협업 패턴
- [[LLM]] — 기반 모델 역량 이해
- [[MCP (Model Context Protocol)]] — 도구 연결 표준
- [[RAG]] — 외부 메모리 구현
- [[Prompt Engineering]] — 에이전트 프롬프트 설계
- [[Claude Code]] — Agentic AI 실사용 사례
