---
draft: false
tags:
  - knowledge-management
  - knowledge-graph
  - graph-database
  - PKM
---

# Knowledge Graph

Knowledge Graph(지식 그래프)는 개념(노드)과 개념 간의 관계(엣지)를 그래프 구조로 표현하는 지식 표현 방식이다. 계층적 폴더 구조와 달리 망(network) 형태로 아이디어를 연결해, 맥락과 관계를 통해 지식을 탐색할 수 있다.

## 구조

- **노드(Node)**: 개념, 엔티티, 문서
- **엣지(Edge)**: 관계의 종류와 방향
- **속성(Property)**: 노드·엣지에 부여된 메타데이터

### 관계의 유형 예시

| 관계 | 예시 |
|---|---|
| is-a | LLM is-a AI 모델 |
| part-of | Transformer is part-of GPT |
| used-by | RAG is used-by 챗봇 |
| related-to | Zettelkasten related-to PKM |
| derived-from | GPT-4 derived-from GPT-3 |

## 대표적인 Knowledge Graph

### 글로벌 규모

- **Google Knowledge Graph**: 검색 결과 우측에 표시되는 엔티티 정보 패널의 기반
- **Wikidata**: 위키피디아의 구조화 데이터 계층
- **DBpedia**: 위키피디아를 RDF 트리플로 변환한 링크드 데이터

### 기업 내부

- **Facebook TAO**: 소셜 그래프 저장소
- **LinkedIn Economic Graph**: 직업·기술·기업 관계 그래프
- **Amazon Product Graph**: 상품 속성과 관계 그래프

### AI 연구

- **ConceptNet**: 상식 지식 그래프. 자연어 추론에 활용
- **WordNet**: 영어 어휘 의미 관계 온톨로지

## 개인 지식 관리에서의 Knowledge Graph

[[Obsidian]]의 Graph View가 대표적 구현이다. 위키링크(`[[노트이름]]`)로 연결된 노트들이 자동으로 그래프를 형성한다.

### [[Zettelkasten]]과의 관계

Zettelkasten 방법론은 각 노트(Zettel)를 ID로 연결하는 수동 링크 기반 지식 그래프다. 디지털 도구([[Obsidian]])가 이를 시각적 그래프로 렌더링한다.

### 클러스터 분석

그래프에서 연결이 많은 노트를 **허브(Hub)** 또는 **MOC(Map of Content)**라 부른다. 허브는 지식 구조의 핵심 개념을 드러낸다.

## 기술 기반

### RDF (Resource Description Framework)

W3C 표준. 모든 지식을 **주어-서술어-목적어(Triple)** 형식으로 표현한다.

```
<LLM> <is-a> <AI_Model>
<GPT-4> <developed-by> <OpenAI>
```

### SPARQL

RDF 그래프를 쿼리하는 언어. SQL과 유사한 문법으로 지식 그래프를 탐색한다.

```sparql
SELECT ?model WHERE {
  ?model <is-a> <LLM> .
  ?model <developed-by> <OpenAI> .
}
```

### Property Graph

Neo4j 등 그래프 데이터베이스가 사용하는 모델. 노드와 엣지 모두 속성(key-value)을 가질 수 있어 RDF보다 표현이 유연하다.

## AI와의 결합

Knowledge Graph는 [[LLM]]의 한계를 보완하는 데 자주 활용된다.

### GraphRAG

[[RAG]](Retrieval-Augmented Generation)에 그래프 구조를 결합한 방식이다:

1. 문서에서 엔티티·관계를 추출해 그래프 구성
2. 질의 시 관련 서브그래프를 검색
3. 서브그래프를 컨텍스트로 LLM에 전달

단순 벡터 검색보다 다단계 추론(multi-hop reasoning)이 필요한 질문에 강하다.

### Knowledge Graph Embedding

그래프의 노드·엣지를 벡터로 임베딩해 유사도 계산·링크 예측에 활용한다. TransE, RotatE, DistMult 등이 대표 알고리즘이다.

## 지식 그래프 구축 과정

1. **정보 추출**: 비정형 텍스트에서 엔티티·관계 추출 (NER, RE)
2. **지식 통합**: 중복 엔티티 병합 (Entity Resolution)
3. **온톨로지 설계**: 관계 유형·계층 정의
4. **품질 관리**: 오류·불일치 탐지
5. **지속적 업데이트**: 새 정보 반영

## 활용 사례

| 도메인 | 활용 |
|---|---|
| 검색 엔진 | 질의 확장, 엔티티 인식, 답변 생성 |
| 추천 시스템 | 콘텐츠·사용자 관계 기반 추천 |
| 의료 | 질병-증상-치료 관계 탐색 |
| 금융 | 기업 관계·리스크 전파 분석 |
| 개인 PKM | 아이디어 연결, 맹점 발견 |

## 관련 개념

- [[Information Architecture]] — 계층적 정보 구조. 그래프와 상호보완
- [[Zettelkasten]] — 개인 지식 그래프의 아날로그 선구자
- [[PKM Workflow]] — 지식 그래프를 일상에 통합하는 실천 방법
- [[RAG]] — Knowledge Graph를 검색 소스로 활용하는 AI 기법
- [[LLM]] — 그래프 기반 외부 지식으로 환각을 줄이는 파트너
- [[Obsidian]] — 개인 Knowledge Graph 도구의 대표 주자
