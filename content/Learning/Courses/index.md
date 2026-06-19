---
title: Courses
date: 2026-06-15
draft: false
tags:
  - learning
  - courses
  - online-learning
---

# Courses

온라인 강의·수강 기록 허브. 진행 상태, 핵심 takeaway, 실천 액션을 추적한다.

---

## 수강 현황 대시보드

| 상태 | 수 |
|------|---|
| 완료 | 6 |
| 진행 중 | 3 |
| 대기 | 4 |

---

## 완료

### Fast.ai — Practical Deep Learning for Coders (v5)
**플랫폼**: fast.ai (무료)  
**기간**: 2025-09 ~ 2025-12  
**핵심 내용**: 코드 우선(top-down) 접근으로 딥러닝을 가르치는 실전 과정. PyTorch 기반.

**배운 것**
- `DataBlock` API로 다양한 데이터 파이프라인 구성
- 전이학습(Transfer Learning): ResNet 사전학습 → 파인튜닝 3줄 코드
- 학습률 탐색기(LR Finder)와 1사이클 정책으로 빠른 수렴 달성
- ULMFiT 아이디어: NLP 전이학습의 기원

**실천 프로젝트**: Zynq MPSoC 하드웨어 오류 이미지 분류기 (정확도 94.2%)

**연결**: [[LLM]], [[RAG]]

---

### DeepLearning.AI — LangChain for LLM Application Development
**플랫폼**: Coursera / DeepLearning.AI  
**기간**: 2025-10  
**핵심 내용**: Harrison Chase와 Andrew Ng 공동 강의. LangChain의 핵심 추상화를 실습 중심으로 학습.

**배운 것**
- `Chain` 구조: LLMChain → SequentialChain → RouterChain 계층 이해
- 메모리 타입: `ConversationBufferMemory` vs `ConversationSummaryMemory` 트레이드오프
- `VectorstoreIndexCreator`로 PDF 문서 QA 시스템 30분 구현
- 도구 바인딩: Agent + Tool 패턴으로 외부 API 호출 자동화

**연결**: [[RAG]], [[AI Agent Framework]], [[Prompt Engineering]]

---

### MIT OpenCourseWare — 6.006 Introduction to Algorithms
**플랫폼**: MIT OCW (무료)  
**기간**: 2025-01 ~ 2025-06  
**핵심 내용**: 정렬·해싱·그래프·동적 프로그래밍·최단 경로 알고리즘의 수학적 기반.

**배운 것**
- 시간복잡도 증명: O(n log n) 비교 정렬의 하한 (결정 트리 모델)
- 해시 함수: 유니버설 해싱으로 최악의 경우 충돌 확률 1/m 보장
- BFS/DFS로 그래프 문제를 "레이어 구조"로 바라보는 시각
- DP 설계: "선택 → 부분 문제 정의 → 점화식 → 메모이제이션" 4단계
- 다익스트라 vs Bellman-Ford: 음수 간선 유무가 알고리즘 선택 기준

**실천**: 매주 Problem Set를 시험 조건으로 풀고 해설 전 채점

---

### Andrew Ng — Machine Learning Specialization (Coursera)
**플랫폼**: Coursera  
**기간**: 2024-07 ~ 2024-10  
**핵심 내용**: 머신러닝 이론의 표준 커리큘럼. 선형회귀부터 신경망·SVM·비지도학습까지.

**배운 것**
- 경사 하강법의 학습률(α) 튜닝 감각: 발산·진동·수렴 시각 구분
- 편향-분산 트레이드오프: 과소적합(high bias) vs 과적합(high variance) 진단
- 정규화(L1/L2)로 과적합 억제 — L1은 희소 솔루션 유도
- 주성분 분석(PCA): 데이터 압축보다 노이즈 제거·시각화 목적이 더 실용적

---

### Udemy — The Complete Embedded Systems Course
**플랫폼**: Udemy  
**기간**: 2024-01 ~ 2024-04  
**핵심 내용**: ARM Cortex-M 기반 베어메탈 프로그래밍. HAL 없이 레지스터 직접 제어.

**배운 것**
- 스타트업 코드(startup.s)와 링커 스크립트(.ld)로 메모리 맵 직접 설정
- GPIO·UART·I2C 레지스터 레벨 드라이버 작성
- NVIC 인터럽트 우선순위 설정 및 IRQ 핸들러 구조
- DMA 채널 설정으로 CPU 개입 없는 데이터 전송 구현

**연결**: [[Bare Metal]], [[Interrupt System]], [[DMA]]

---

### Coursera — Financial Markets (Yale, Robert Shiller)
**플랫폼**: Coursera  
**기간**: 2025-03  
**핵심 내용**: 금융 시장의 역사·심리·제도를 노벨상 수상자 관점에서 설명.

**배운 것**
- CAPM: 체계적 위험(베타)만이 보상받는다 — 비체계적 위험은 분산투자로 제거
- 행동 재무학: 과신·손실 회피·군집 행동이 시장 이상 현상을 만든다
- 옵션 기초: 콜·풋 페이오프 다이어그램과 풋-콜 패리티
- 채권 듀레이션: 금리 민감도의 정량적 측정

**연결**: [[Market Analysis]], [[ETF]], [[Portfolio]]

---

## 진행 중

### DeepLearning.AI — Multi AI Agent Systems with crewAI
**플랫폼**: DeepLearning.AI  
**진행률**: 60%  
**예상 완료**: 2026-06-30

**현재 배우는 것**
- 에이전트 역할 설계(Role, Goal, Backstory)가 출력 품질에 미치는 영향
- Task 체인: sequential vs hierarchical 프로세스 비교
- 커스텀 Tool 작성: `@tool` 데코레이터로 Python 함수를 에이전트 도구로 등록

**연결**: [[Multi Agent System]], [[AI Agent Framework]], [[Agentic AI]]

---

### MIT 18.06 — Linear Algebra (Gilbert Strang)
**플랫폼**: MIT OCW (무료)  
**진행률**: 40% (Ch.1-4 완료)  
**예상 완료**: 2026-08

**현재 배우는 것**
- 행렬의 4개 기본 부분 공간: 행공간·열공간·영공간·좌영공간
- LU 분해: 가우스 소거를 행렬 곱으로 추상화
- 다음 목표: 직교성·최소제곱법·고유값

**연결**: [[Mathematics]]

---

### freeCodeCamp — Full Stack Web Development
**플랫폼**: freeCodeCamp (무료)  
**진행률**: 30% (HTML/CSS/JS 완료, React 진행 중)  
**예상 완료**: 2026-09

**현재 배우는 것**
- React Hooks 패턴: `useState`, `useEffect`, `useContext`
- 컴포넌트 설계: 상태 끌어올리기(lifting state up)와 프롭 드릴링 문제
- 다음 목표: Node.js + Express API 서버 구축

---

## 수강 대기열

| 강의 | 플랫폼 | 분야 | 우선순위 |
|------|--------|------|--------|
| Stanford CS231n (CNN) | YouTube | 딥러닝 | ★★★ |
| Andrej Karpathy — Neural Networks: Zero to Hero | YouTube | LLM 이론 | ★★★ |
| Rust Programming Language (공식 book) | self-paced | 시스템 | ★★ |
| AWS Solutions Architect Associate | A Cloud Guru | 클라우드 | ★★ |

---

## 효과적인 수강 방법

내가 검증한 접근법:

1. **2배속 + 일시정지 규칙**: 이해가 안 되는 순간 즉시 정지 → 직접 풀어보고 재개
2. **노트 우선 순서**: 강의 노트 → 24시간 내 자기 언어로 재작성 → [[Second Brain]]에 연결
3. **프로젝트 강제**: 강의 내용을 실제 문제에 적용하는 미니 프로젝트 1개 필수
4. **스터디로그**: 매 세션 시작 전 "오늘 목표", 종료 후 "배운 것·막힌 것·다음 질문" 3줄 기록

---

## 연관 노트

- [[Second Brain]] — 강의 내용을 지식 시스템으로 전환
- [[Note Taking]] — 효율적인 강의 노트 전략
- [[PKM Workflow]] — 학습 → 적용 → 공유 사이클
- [[AI Agent Framework]] — crewAI 과정 연계
- [[RAG]] — LangChain 과정 연계
