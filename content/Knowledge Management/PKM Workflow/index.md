---
draft: false
tags:
  - knowledge-management
  - PKM
  - workflow
  - second-brain
---

# PKM Workflow

PKM(Personal Knowledge Management) Workflow는 정보를 수집·처리·연결·활용·공유하는 개인 지식 관리의 전체 순환 과정이다. 좋은 PKM 워크플로우는 정보의 홍수 속에서 통찰을 쌓고, 필요할 때 꺼내 쓸 수 있는 외부 두뇌를 구축한다.

## 핵심 단계

대부분의 PKM 프레임워크는 다음 5단계를 공유한다:

### 1. 수집 (Capture)

정보를 처음 만나는 순간 놓치지 않고 임시 저장한다.

- 웹 클리퍼 (Readwise, Obsidian Web Clipper)
- 모바일 빠른 메모 (iOS 단축어, Telegram Saved Messages)
- 음성 메모 → 텍스트 변환
- 책 밑줄·하이라이트 → Readwise 연동
- **원칙**: 나중에 정리할 것을 믿고 일단 저장. 완벽한 포맷 불필요

### 2. 구성 (Organize)

수집한 정보를 의미 있는 구조에 배치한다.

**PARA 방법론** (Tiago Forte):
- **P**rojects: 현재 진행 중인 목표 기반 작업
- **A**reas: 지속 관리할 책임 영역 (건강, 재정, 커리어)
- **R**esources: 미래에 유용할 주제별 레퍼런스
- **A**rchive: 완료·휴면·비활성 항목

**Johnny.Decimal**:
숫자 코드로 영역(Area)과 카테고리(Category)를 부여해 폴더 위치를 예측 가능하게 만드는 시스템.

### 3. 정제 (Distill)

정보의 핵심만 남긴다. Tiago Forte의 **Progressive Summarization**:

- **레이어 1**: 원문 저장
- **레이어 2**: 중요 부분 굵게 표시
- **레이어 3**: 굵은 부분 중 핵심만 형광펜
- **레이어 4**: 나만의 요약 작성
- **레이어 5**: 재구성된 새 노트 생성

### 4. 표현 (Express)

정제한 지식을 외부에 내보낸다:

- 블로그 포스트·뉴스레터 작성
- 발표 자료 제작
- [[Personal Wiki]] 퍼블리싱 ([[Quartz]] 활용)
- 코드·프로젝트 산출물

### 5. 연결 (Link)

새 노트를 기존 지식과 연결한다. [[Knowledge Graph]]가 성장하는 단계:

- 위키링크(`[[관련 개념]]`) 추가
- 태그·메타데이터 부여
- 백링크 확인으로 예상치 못한 연결 발견

## 주요 PKM 프레임워크

### Second Brain (BASB)

Tiago Forte의 "Building a Second Brain". [[Second Brain]] 참조.
핵심: **CODE** (Capture → Organize → Distill → Express) + PARA 구조.

### Zettelkasten

Niklas Luhmann의 슬립박스 방법. [[Zettelkasten]] 참조.
핵심: 원자적 노트 + 링크 네트워크. 구조보다 연결이 우선.

### GTD + PKM 혼합

David Allen의 GTD(Getting Things Done)를 PKM에 통합:
- Inbox → 처리 → Projects/Areas/Someday
- 매주 Weekly Review로 시스템 유지

## 일일 워크플로우 예시

```
[아침]
- Readwise Daily Review (어제 수집한 하이라이트 복습)
- Daily Note 생성 (날짜 기반 로그)

[작업 중]
- 빠른 캡처: 모바일 단축어 또는 [[Obsidian]] Quick Add
- 링크 저장: 클리퍼로 즉시 수집

[저녁 처리 (15-30분)]
- Inbox 비우기: Fleeting Note → Permanent Note
- 새 노트에 링크 추가
- 완료 항목 Archive

[주간]
- Weekly Review: 프로젝트 진척, 새 연결 발견
- 오래된 노트 Progressive Summarization
```

## PKM 도구 스택 예시

| 역할 | 도구 |
|---|---|
| 빠른 캡처 | 모바일 메모앱, Telegram |
| 웹 클리핑 | Obsidian Web Clipper, Readwise |
| 메인 노트 | [[Obsidian]] |
| 퍼블리싱 | [[Quartz]] |
| 플래시카드 | Anki (Spaced Repetition) |
| 태스크 관리 | Things 3, Notion |

## PKM 워크플로우 설계 원칙

1. **마찰 최소화**: 캡처 단계는 0초 이내. 복잡하면 안 쓴다
2. **신뢰할 수 있는 시스템**: 머릿속에서 꺼낼 수 있다는 확신이 불안을 제거
3. **Use-case 우선**: "언제 이 노트가 필요한가?"를 먼저 정의
4. **정기 유지보수**: 주간 리뷰 없이는 시스템이 쓰레기통이 됨
5. **출력 지향**: 쌓기만 하면 의미없다. 표현(Express)까지 순환해야 함

## [[Information Architecture]]와의 관계

PKM 워크플로우는 **과정**이고, [[Information Architecture]]는 **구조**다. IA가 폴더·태그·링크의 설계를 담당하고, PKM 워크플로우는 그 구조 안에서 정보가 이동하는 흐름을 정의한다.

## AI와 PKM

[[LLM]] 기반 도구가 PKM 워크플로우를 변화시키고 있다:

- **자동 태깅·분류**: 노트 내용 분석해 태그 추천
- **자동 링크 제안**: 새 노트와 유사한 기존 노트 연결 추천
- **질의응답**: 노트 전체를 컨텍스트로 [[RAG]] 기반 검색
- **요약 생성**: 긴 자료의 Progressive Summarization 자동화
- **[[AI Coding Assistant]]**: 코드 관련 노트·레퍼런스를 컨텍스트로 활용

## 흔한 실수

| 실수 | 결과 | 해결 |
|---|---|---|
| 도구 셋업에 집착 | 정작 노트를 안 씀 | 도구보다 습관 먼저 |
| 완벽한 분류 추구 | 캡처 마찰 증가 | 일단 Inbox, 나중에 정리 |
| 읽기만 저장 | 정제·연결 없어 활용 불가 | Express 단계까지 순환 |
| 시스템 과설계 | 유지비가 산출물을 초과 | 단순하게 시작 |

## 관련 개념

- [[Note Taking]] — PKM 워크플로우의 핵심 입력 행위
- [[Information Architecture]] — 워크플로우가 작동하는 구조 설계
- [[Knowledge Graph]] — 연결 단계에서 만들어지는 결과물
- [[Second Brain]] — 가장 체계화된 PKM 프레임워크
- [[Zettelkasten]] — 연결 중심 PKM의 고전
- [[Obsidian]] — PKM 워크플로우 구현의 주력 도구
- [[Quartz]] — Express 단계: PKM 결과물을 웹으로 발행
