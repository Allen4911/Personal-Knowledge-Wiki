---
title: English
date: 2026-06-15
draft: false
tags:
  - learning
  - english
  - language
---

# English

영어 학습 시스템·전략·자료를 정리하는 허브. 기술 문서 독해, 회의 영어, 작문 3축으로 관리한다.

---

## 현재 수준 진단 (2026-06 기준)

| 영역 | 수준 | 목표 |
|------|------|------|
| 독해 (기술 문서) | B2 | C1 |
| 청취 (회의·강의) | B1+ | B2 |
| 말하기 (기술 토론) | B1 | B2 |
| 작문 (이메일·PR 설명) | B2 | C1 |
| 어휘 (기술 도메인) | B2 | C1 |

**단기 목표 (2026-12)**: 영어 기술 프레젠테이션 20분 이상 즉흥 진행 가능

---

## 학습 시스템

### 일일 루틴 (45분)

| 시간 | 활동 | 목적 |
|------|------|------|
| 아침 15분 | Anki 어휘 복습 | 어휘 유지 (SR) |
| 점심 15분 | 기술 영어 유튜브 1편 | 청취 + 표현 흡수 |
| 저녁 15분 | 섀도잉 또는 작문 1단락 | 출력 훈련 |

### 주간 루틴

- **월/수/금**: 기술 문서 1편 정독 + 핵심 표현 5개 추출
- **화/목**: 영어 회의 시뮬레이션 (AI 상대 또는 언어 교환 파트너)
- **토**: 주간 어휘 총복습 + 작문 1편 완성

---

## 어휘 시스템

### 기술 도메인 핵심 어휘

**AI / ML 분야**

| 단어·구문 | 뜻 | 예문 |
|-----------|-----|------|
| inference latency | 추론 지연시간 | *The model's inference latency dropped to 12ms after quantization.* |
| fine-tune | 미세조정하다 | *We fine-tuned the base model on domain-specific data.* |
| hallucinate | 환각을 일으키다 (AI 맥락) | *The model hallucinated a non-existent citation.* |
| throughput | 처리량 | *Throughput is measured in tokens per second.* |
| grounding | 근거 기반 응답 | *RAG improves grounding by retrieving relevant documents.* |
| context window | 컨텍스트 창 | *The 200K context window allows processing entire codebases.* |

**임베디드 시스템 분야**

| 단어·구문 | 뜻 | 예문 |
|-----------|-----|------|
| preemption | 선점 | *The RTOS supports task preemption at every tick.* |
| footprint | (메모리) 점유량 | *The bare-metal firmware has a 32KB memory footprint.* |
| peripheral | 주변 장치 | *The DMA controller offloads data movement from peripherals.* |
| register map | 레지스터 맵 | *Refer to the register map in the datasheet for offset values.* |
| bitfield | 비트 필드 | *Use bitfield manipulation to set the interrupt enable flag.* |

### Anki 덱 관리 규칙

- 새 카드: 하루 20개 상한 (과부하 방지)
- 복습 목표: 매일 95% 이상 정답률 유지
- 카드 형식: 앞면 = 문맥 속 단어, 뒷면 = 정의 + 예문 2개 + 한국어 동의어

---

## 청취 전략

### 추천 자료

**기술 강의 (B2 목표)**
- Lex Fridman Podcast — AI 연구자 심층 인터뷰, 느린 발화
- Andrej Karpathy YouTube — 명확한 기술 설명, 자막 있음
- MIT OpenCourseWare 강의 — 학술 영어 청취 훈련

**뉴스·시사 (B1+ → B2)**
- BBC Learning English (6 Minute English) — 스크립트 제공
- NPR Technology News — 자연스러운 구어체

### 섀도잉 방법

1. 구간(5~15초) 선택
2. 스크립트 없이 3회 청취 → 내용 파악
3. 스크립트 보면서 1회 청취
4. 스크립트 없이 따라 말하기 5회 반복
5. 녹음 후 원본과 비교

---

## 작문 전략

### 기술 이메일 구조

```
제목: [Action Required / FYI / Question] — 핵심 내용 한 줄

본문:
1. Context (1~2줄): 배경 설명
2. Issue / Request (1~3줄): 핵심 요청
3. Details (필요시): 근거·데이터
4. Next Steps: 상대방 액션 + 데드라인
```

**유용한 표현 스톡**

- *I wanted to follow up on ...* — 후속 확인
- *Could you clarify ...?* — 명확화 요청 (부드러운 어조)
- *Please let me know if you have any concerns.* — 마무리 표현
- *I'll take care of this by EOD.* — 데드라인 약속
- *Just to make sure we're on the same page, ...* — 상호 이해 확인

### PR 설명 작성 패턴

```
## What
Brief description of what changed.

## Why
The motivation: bug report / feature request / performance issue.

## How
Key implementation decisions and trade-offs.

## Testing
What was tested and how to verify.
```

---

## 말하기 전략

### 기술 회의 필수 표현

**의견 제시**
- *My concern is that ...* — 우려 표현
- *One thing worth noting is ...* — 추가 정보 제공
- *I think the trade-off here is ...* — 트레이드오프 설명

**질문·명확화**
- *Could you walk me through ...?* — 설명 요청
- *What's the rationale behind ...?* — 이유 질문
- *To clarify, are you saying that ...?* — 재확인

**동의·반론**
- *That makes sense. Additionally, ...* — 동의 + 추가
- *I see your point, but have you considered ...?* — 부드러운 반론
- *I'm not sure I agree with that because ...* — 직접적 반론

### 말하기 훈련 방법

1. **AI 대화 파트너**: ChatGPT/Claude와 기술 주제 10분 영어 토론
2. **기술 발표 연습**: 새로 배운 개념을 영어로 3분 설명 녹음 → 자기 평가
3. **언어 교환**: HelloTalk 앱으로 영어 원어민과 기술 주제 교환 (주 2회)

---

## 월간 진도 기록

### 2026-06
- 완료: MIT 18.06 Ch.3 수강 중 영어 노트 작성
- 섀도잉: Andrej Karpathy "Let's build GPT" 2회 완주
- 어휘: 새 카드 180개 추가, 총 Anki 덱 1,240개
- 작문: 기술 블로그 초고 1편 (LLM 추론 최적화) 영어 작성

### 목표 설정 (2026-07)
- 섀도잉 주 5회 → 주 7회로 상향
- Lex Fridman Podcast 에피소드 2편 완청
- 영어 PR 코멘트 10개 이상 실제 오픈소스에 작성

---

## 참고 자료

| 자료 | 유형 | 링크 여부 |
|------|------|---------|
| 영어 Anki 덱 (기술 어휘) | 로컬 파일 | — |
| BBC Learning English | 웹사이트 | 외부 |
| Lex Fridman Podcast | 팟캐스트 | 외부 |
| Andrej Karpathy YouTube | 영상 | 외부 |

---

## 연관 노트

- [[Note Taking]] — 영어 강의 노트 전략
- [[Second Brain]] — 영어 어휘와 표현을 지식 시스템에 통합하는 방법
- [[PKM Workflow]] — 학습 사이클과 연결
- [[AI Coding Assistant]] — 영어 코딩 질문·답변 작성에 활용
