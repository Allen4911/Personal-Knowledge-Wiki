---
draft: false
tags:
  - knowledge-management
  - information-architecture
  - PKM
---

# Information Architecture

Information Architecture(정보 아키텍처, IA)는 정보를 체계적으로 구조화·조직화·레이블링하여 사람들이 원하는 정보를 쉽게 찾고 이해할 수 있도록 설계하는 학문이다. 웹사이트, 앱, 지식 베이스, 개인 위키 등 모든 정보 시스템에 적용된다.

## 핵심 개념

### 조직화 체계 (Organization Systems)

정보를 분류하고 묶는 방식이다.

- **계층형(Hierarchical)**: 트리 구조. 상위→하위 관계. 폴더 시스템이 대표적 예
- **순차형(Sequential)**: 단계별 흐름. 튜토리얼·온보딩 플로우에 적합
- **매트릭스형(Matrix)**: 여러 기준으로 교차 분류. 태그 시스템과 유사
- **분류형(Categorical)**: 주제·속성 기준 그룹핑. 백과사전식 구성

### 레이블링 체계 (Labeling Systems)

정보에 이름을 붙이는 방식. 일관된 어휘(controlled vocabulary)를 사용해야 검색·탐색이 용이해진다.

- 명확하고 예측 가능한 용어 선택
- 사용자의 멘탈 모델에 맞는 언어 사용
- 동의어·약어 처리 (예: AI = 인공지능 = Artificial Intelligence)

### 네비게이션 체계 (Navigation Systems)

사용자가 정보 공간 안에서 이동하는 방법이다.

- **글로벌 내비게이션**: 전체 사이트 공통 메뉴
- **로컬 내비게이션**: 현재 섹션 내 이동
- **맥락 내비게이션**: 관련 링크, 위키링크([[Zettelkasten]]의 백링크 등)
- **검색**: 풀텍스트 탐색

### 검색 체계 (Search Systems)

사용자가 능동적으로 정보를 쿼리하는 수단이다. 메타데이터·태그·전문 검색(full-text search)이 핵심이다.

## IA의 4가지 구성 요소 (Morville & Rosenfeld)

| 구성 요소 | 설명 | 예시 |
|---|---|---|
| 콘텐츠 | 관리할 정보 자체 | 노트, 문서, 이미지 |
| 맥락 | 사용 환경·목적 | 개인 학습 vs. 팀 협업 |
| 사용자 | 정보를 찾는 사람 | 개발자, 연구자, 학생 |
| 구조 | 위 세 요소를 연결하는 설계 | 폴더 체계, 태그, 링크 |

## 개인 지식 관리에서의 IA

[[PKM Workflow]]를 설계할 때 IA는 뼈대 역할을 한다.

### LATCH 분류법

Richard Saul Wurman이 제안한 5가지 정보 분류 원칙:

- **Location(위치)**: 지역·공간 기준
- **Alphabet(알파벳)**: 사전식 정렬
- **Time(시간)**: 연대순·일정 기준
- **Category(범주)**: 주제별 그룹
- **Hierarchy(계층)**: 크기·중요도 순

### 폴더 vs. 태그

| 방식 | 장점 | 단점 |
|---|---|---|
| 폴더 | 명확한 계층, 직관적 | 단일 분류만 가능 |
| 태그 | 다차원 분류, 유연 | 관리 없이 증식 위험 |
| 혼합 | 구조+유연성 | 설계 비용 |

[[Obsidian]]에서는 폴더(계층)와 태그(다차원)를 조합해 IA를 구현하고, [[Quartz]]로 퍼블리싱할 때 계층 구조가 URL 경로로 반영된다.

## 좋은 IA 설계 원칙

1. **사용자 중심**: 내 멘탈 모델이 아닌 미래의 나(또는 독자)가 찾을 방식으로 구성
2. **확장 가능성**: 노트가 1,000개가 돼도 구조가 무너지지 않아야 함
3. **일관성**: 같은 유형의 정보는 같은 위치·형식
4. **검색 가능성**: 어디 있는지 모를 때도 찾을 수 있어야 함
5. **느슨한 결합**: 구조 변경 시 영향 범위 최소화

## 실제 적용 예시

이 위키([[Personal Wiki]])의 구조도 IA의 산물이다:

```
content/
├── AI/               # 도메인별 최상위 분류
│   ├── LLM/
│   └── RAG/
├── Knowledge Management/   # 주제 묶음
│   ├── Information Architecture/
│   └── PKM Workflow/
└── Tools/            # 도구 카테고리
    ├── Obsidian/
    └── Quartz/
```

## 관련 개념

- [[Knowledge Graph]] — 계층 대신 망(network) 구조로 정보를 연결
- [[Second Brain]] — IA를 실천하는 대표적 PKM 프레임워크
- [[Zettelkasten]] — 링크 기반 IA의 고전적 구현
- [[Note Taking]] — IA가 적용되는 일상적 행위
