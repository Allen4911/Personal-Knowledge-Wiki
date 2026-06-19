---
title: System Design
tags:
  - SoftwareArchitecture
  - SystemDesign
  - Scalability
  - DistributedSystem
draft: false
---

# System Design

> 대규모 소프트웨어 시스템의 **고수준 아키텍처를 설계**하는 과정. 수백만 사용자를 처리하기 위한 확장성(Scalability)·가용성(Availability)·성능(Performance)·일관성(Consistency)의 균형을 결정한다.

관련 개념: [[Microservice]] · [[Clean Architecture]] · [[Design Pattern]] · [[REST API]] · [[Redis]] · [[PostgreSQL]] · [[MySQL]]

---

## 1. 핵심 설계 목표 (요구사항 분석)

시스템 설계는 두 종류의 요구사항을 먼저 명확히 한다:

**기능 요구사항 (Functional)**
- "이 시스템은 무엇을 해야 하는가?"
- URL 단축 서비스: URL 생성, 리다이렉트

**비기능 요구사항 (Non-Functional)**
- DAU(일간 활성 사용자), QPS(초당 쿼리 수), 데이터 규모, 레이턴시 목표
- 가용성 목표: 99.9% (연 8.7시간 다운) vs 99.99% (연 52분 다운)

---

## 2. 확장성 전략

### 수직 확장 (Vertical Scaling, Scale-Up)
단일 서버의 CPU·RAM을 증설. 한계가 명확하고 단일 장애점(SPOF) 존재. 초기 단계에 적합.

### 수평 확장 (Horizontal Scaling, Scale-Out)
동일 서버를 여러 대 추가. **로드밸런서**가 트래픽 분산. 이론적으로 무한 확장 가능.
- [[Microservice]]에서 서비스별 독립 확장의 기반

### 캐싱 (Caching)
읽기 부하를 줄이는 가장 효과적인 방법. [[Redis]]·Memcached를 in-memory 캐시 레이어로 활용.
- **Cache-Aside**: 앱이 캐시 먼저 조회, miss 시 DB 조회 후 캐시 저장
- **Write-Through**: 쓰기 시 캐시·DB 동시 업데이트
- **Cache Invalidation**: TTL, 이벤트 기반 무효화

### CDN (Content Delivery Network)
정적 자산(이미지·JS·CSS)을 엣지 서버에 캐시. 지리적 레이턴시 감소.

---

## 3. 데이터베이스 전략

### SQL vs NoSQL 선택

| 기준 | SQL ([[PostgreSQL]], [[MySQL]]) | NoSQL (MongoDB, Cassandra) |
|------|-------------------------------|---------------------------|
| **데이터 구조** | 스키마 고정, 관계형 | 유연한 스키마 |
| **ACID** | 완전 지원 | 대부분 최종 일관성 |
| **확장 방향** | 수직 확장 (샤딩 복잡) | 수평 확장 설계 |
| **쿼리 복잡도** | 복잡한 Join·집계 가능 | 단순 조회 최적화 |
| **적합 사례** | 금융, 주문, 사용자 데이터 | 소셜 피드, 로그, 실시간 추천 |

### 샤딩 (Sharding)
데이터를 여러 DB 노드에 분산. 샤드 키 선택이 핵심(핫스팟 방지).

### 레플리케이션 (Replication)
Primary-Replica 구조로 읽기 부하 분산·고가용성 확보. 읽기 전용 쿼리는 Replica로 라우팅.

### 벡터 데이터베이스
AI 시대의 신규 요소. 임베딩 벡터의 유사도 검색에 최적화. RAG·추천 시스템에서 활용.

---

## 4. 가용성 패턴

### 로드밸런서
- **L4(전송 계층)**: IP·포트 기반 라우팅 (TCP/UDP), 속도 빠름
- **L7(애플리케이션 계층)**: URL·헤더 기반 라우팅 (HTTP), 콘텐츠 인식 가능
- 알고리즘: Round Robin, Least Connections, IP Hash (세션 고정)

### Circuit Breaker
장애 서비스 호출을 자동 차단. 상태: Closed → Open → Half-Open. → [[Design Pattern]] 참조

### Rate Limiting
API 남용·DDoS 방어. 알고리즘:
- **Token Bucket**: 일정 속도로 토큰 충전, 버스트 허용
- **Sliding Window**: 시간 창 내 요청 카운트 제한
- [[Redis]]를 사용한 분산 Rate Limit 카운터 구현

---

## 5. CAP 정리

분산 시스템은 세 가지 속성 중 **동시에 두 가지만** 보장 가능하다:

| 속성 | 설명 |
|------|------|
| **C** (Consistency) | 모든 노드가 동일한 데이터 반환 |
| **A** (Availability) | 모든 요청에 응답 (오류 없음) |
| **P** (Partition Tolerance) | 네트워크 분할 시에도 동작 |

네트워크 분할(P)은 현실에서 피할 수 없으므로, 실제 선택은 **CP** (은행·결제) vs **AP** (소셜 피드·DNS).

---

## 6. 메시지 큐와 비동기 처리

동기 API 호출 체인의 레이턴시·결합도 문제를 해결.

- **Kafka**: 고처리량 이벤트 스트리밍, 영구 저장·재소비 가능
- **RabbitMQ**: 태스크 큐, 복잡한 라우팅 지원
- **패턴**: [[Design Pattern]]의 Observer 패턴을 인프라 레벨로 구현

사용 사례: 주문 완료 이벤트 → (이메일 발송 서비스) + (재고 차감 서비스) + (포인트 적립 서비스) 비동기 처리

---

## 7. 대표 시스템 설계 예시

| 시스템 | 핵심 결정 |
|--------|----------|
| **URL 단축 (bit.ly)** | Base62 인코딩, Redis 캐시, DB는 단순 KV |
| **소셜 피드 (Twitter)** | Fanout-on-Write vs Fanout-on-Read, 유명인 특별 처리 |
| **파일 스토리지 (Dropbox)** | 청크 분할 업로드, 중복 제거, 메타데이터 DB 분리 |
| **채팅 (WhatsApp)** | WebSocket 롱 커넥션, 메시지 큐, 전달 확인(ACK) |
| **검색 자동완성** | Trie 자료구조, Prefix 기반 캐싱, 다층 캐시 |

---

## 참고

- [[Microservice]] — 시스템을 서비스 단위로 분해하는 실전 아키텍처
- [[Clean Architecture]] — 단일 서비스 내부의 레이어 구조 설계
- [[Design Pattern]] — Circuit Breaker·Observer 등 시스템 설계 패턴의 이론적 기반
- [[Redis]] — 캐싱·세션·분산 락·Rate Limiting의 핵심 인프라
- [[PostgreSQL]] — 관계형 데이터의 기본 스토리지, 레플리케이션·JSONB 지원
- [[MySQL]] — 웹 서비스 전통 RDBMS, 샤딩·레플리케이션 생태계 풍부
- [[REST API]] — 시스템 간 동기 통신 인터페이스 표준
