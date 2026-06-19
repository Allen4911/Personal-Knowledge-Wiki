---
title: AI Automation
tags:
  - AI
  - Automation
  - RPA
draft: false
---

# AI Automation

> [[LLM]]과 에이전트 기술을 활용해 반복적·규칙적 작업을 자동화하는 패러다임. 기존 RPA(스크립트 기반)와 달리 비정형 입력·예외 처리·자연어 이해가 가능하다.

관련 개념: [[LLM]] · [[AI Agent Framework]] · [[Multi Agent System]] · [[MCP (Model Context Protocol)]] · [[RAG]] · [[Agentic AI]]

---

## 1. RPA vs AI Automation

| 항목 | RPA | AI Automation |
|------|-----|---------------|
| 입력 | 정형 데이터 | 비정형·자연어 |
| 예외 처리 | 규칙 기반 | LLM 판단 |
| 유지보수 | UI 변경 시 취약 | 의미 이해로 적응 |
| 복잡도 | 단순 반복 | 다단계 추론 가능 |
| 학습 | 불필요 | 파인튜닝·프롬프트 최적화 |

---

## 2. 주요 활용 패턴

- **문서 처리**: 계약서·이메일·보고서 자동 분류·추출·요약
- **코드 자동화**: 테스트 생성, 코드 리뷰, 버그 수정 자동화
- **데이터 파이프라인**: [[RAG]] 인덱싱, ETL 자동화
- **워크플로 오케스트레이션**: [[Multi Agent System]]으로 복합 업무 처리
- **모니터링·알림**: 로그 분석, 이상 탐지, 자동 보고

---

## 3. 구현 스택

[[AI Agent Framework]] + [[MCP (Model Context Protocol)]] 서버 조합이 표준적 구현 패턴:

```
트리거(이벤트/스케줄)
  → 에이전트 (LLM 판단)
  → 도구 실행 (MCP 서버)
  → 결과 저장/전달
  → 다음 트리거 or 완료
```

---

## 4. 자동화 성숙도 모델

```
Level 0: 수동 작업
Level 1: 스크립트 자동화 (RPA)
Level 2: 조건 분기 + 예외 처리 (AI 보조)
Level 3: 자율 판단 + 도구 사용 (AI Agent)
Level 4: 멀티에이전트 자율 협업 (MAS)
```

---

## 5. 한계와 위험

- **할루시네이션**: 잘못된 판단으로 작업 실패
- **감독 부재**: 완전 자율화 시 오류 전파 위험
- **감사 가능성**: 에이전트 결정 추적 및 설명 필요
- **비용**: 토큰 사용량과 API 비용 모니터링 필수

---

## 참고

- [[LLM]] — 자동화의 추론 엔진
- [[AI Agent Framework]] — 자동화 에이전트 구현
- [[Multi Agent System]] — 복합 자동화 오케스트레이션
- [[MCP (Model Context Protocol)]] — 도구 연결 표준
- [[RAG]] — 자동화에 필요한 지식 검색
- [[Agentic AI]] — 자율 에이전트 아키텍처
