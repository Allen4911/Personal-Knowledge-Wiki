---
title: Microservice Architecture (MSA)
tags:
  - SoftwareArchitecture
  - MSA
  - Microservice
  - DistributedSystem
draft: false
---

# Microservice Architecture (MSA)

> 하나의 애플리케이션을 **독립적으로 배포 가능한 작은 서비스의 집합**으로 구성하는 아키텍처 스타일. 각 서비스는 단일 비즈니스 기능을 담당하며, 경량 프로토콜([[REST API]]·gRPC·메시지 큐)로 통신한다.

관련 개념: [[REST API]] · [[System Design]] · [[Clean Architecture]] · [[Design Pattern]] · [[Redis]] · [[PostgreSQL]]

---

## 1. MSA vs 모놀리스 비교

| 항목 | 모놀리스 | MSA |
|------|----------|-----|
| **배포 단위** | 전체 애플리케이션 1개 | 서비스별 독립 배포 |
| **확장성** | 전체 스케일아웃 | 서비스별 독립 스케일아웃 |
| **장애 격리** | 부분 장애 → 전체 영향 | 서비스 단위 격리 |
| **기술 스택** | 단일 스택 강제 | 서비스별 최적 스택 선택 가능 |
| **팀 구조** | 기능별 팀 (수직) | 서비스별 팀 (수평, Conway's Law) |
| **개발 복잡도** | 낮음 (초기) | 높음 (분산 시스템 운영 필요) |
| **네트워크 비용** | 없음 (프로세스 내 호출) | 서비스 간 네트워크 홉 발생 |

---

## 2. 핵심 특징

### 2-1. 서비스 독립성
각 서비스는 **독립된 프로세스**로 실행되며, 자체 데이터베이스를 소유한다(Database per Service 패턴). 서비스 간 직접 DB 접근은 금지되며, API를 통해서만 데이터를 교환한다.

### 2-2. 경량 통신
- **동기**: [[REST API]], gRPC (요청-응답)
- **비동기**: Kafka, RabbitMQ, AWS SQS (이벤트 드리븐)
- **서비스 디스커버리**: Consul, Eureka를 통해 동적으로 엔드포인트 탐색

### 2-3. 분산 데이터 관리
서비스별 전용 DB를 사용하므로 트랜잭션 일관성 유지가 어렵다. **Saga 패턴**(보상 트랜잭션)이나 **이벤트 소싱**으로 최종 일관성(Eventual Consistency)을 달성한다.

---

## 3. 주요 패턴

| 패턴 | 역할 | 예시 |
|------|------|------|
| **API Gateway** | 클라이언트 단일 진입점, 인증·라우팅·로드밸런싱 | Kong, AWS API Gateway, Nginx |
| **Sidecar** | 서비스 옆에 프록시 컨테이너 배치 (Logging, mTLS) | Envoy, Linkerd |
| **Circuit Breaker** | 장애 서비스 호출 차단, 폴백 처리 | Resilience4j, Hystrix |
| **Saga** | 분산 트랜잭션을 이벤트 체인으로 처리 | Choreography / Orchestration |
| **CQRS** | 읽기/쓰기 모델 분리, 성능 최적화 | Event Store + Read Replica |
| **Strangler Fig** | 모놀리스 → MSA 점진적 전환 | 기존 모놀리스 앞에 Proxy 배치 |

---

## 4. 장점

- **독립 배포**: 서비스별 CI/CD 파이프라인으로 빈번한 릴리스 가능
- **기술 이종성**: 서비스마다 최적 언어·DB 선택 (폴리글랏)
- **탄력적 확장**: 트래픽이 집중된 서비스만 스케일아웃
- **장애 격리**: 결제 서비스 장애가 상품 조회에 영향 없음
- **팀 자율성**: Conway's Law 활용, 작은 팀이 서비스 전체 책임

---

## 5. 단점 및 주의사항

- **운영 복잡도 폭증**: 수십 개 서비스의 로깅·트레이싱·모니터링 필요 (분산 추적: Jaeger, Zipkin)
- **네트워크 레이턴시**: 동기 호출 체인이 길어질수록 P99 레이턴시 누적
- **분산 트랜잭션**: ACID 보장 어렵고 Saga 설계가 복잡
- **데이터 중복**: 서비스 간 데이터 동기화 시 중복 저장 발생
- **서비스 폭발(Service Proliferation)**: 너무 잘게 쪼개면 오히려 관리 비용 증가

---

## 6. 도입 적합 시점

MSA는 팀이 작거나 초기 단계일 때는 오버엔지니어링이다. 아래 기준을 충족할 때 전환을 고려한다:

- 단일 팀이 전체 코드베이스를 이해하기 어려워진 시점
- 특정 기능의 배포가 다른 기능의 배포를 막는 상황
- 일부 기능만 집중적으로 스케일이 필요한 상황
- 팀별 독립적인 기술 스택을 허용해야 하는 조직 구조

---

## 참고

- [[System Design]] — 분산 시스템 설계 원칙, 확장성·가용성
- [[REST API]] — 서비스 간 동기 통신 표준
- [[Clean Architecture]] — 서비스 내부 레이어 구조 설계
- [[Design Pattern]] — Saga·CQRS 등 분산 패턴의 이론적 기반
- [[Redis]] — 서비스 간 캐시·세션 공유, 분산 락
- [[PostgreSQL]] — Database per Service 패턴의 개별 DB 예시
