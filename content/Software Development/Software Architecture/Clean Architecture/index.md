---
title: Clean Architecture
tags:
  - SoftwareArchitecture
  - CleanArchitecture
  - SOLID
  - LayeredArchitecture
draft: false
---

# Clean Architecture

> Robert C. Martin(Uncle Bob)이 제안한 **레이어드 아키텍처**. 의존성 방향을 항상 안쪽(비즈니스 규칙)으로 고정함으로써 프레임워크·DB·UI 등 외부 요소로부터 핵심 비즈니스 로직을 완전히 독립시킨다.

관련 개념: [[Design Pattern]] · [[Microservice]] · [[System Design]] · [[Spring Boot]] · [[FastAPI]] · [[REST API]]

---

## 1. 동심원 레이어 구조

Clean Architecture는 4개의 동심원으로 표현된다. **의존성 규칙(Dependency Rule)**: 소스 코드 의존성은 반드시 안쪽(상위 레벨)을 향해야 한다.

```
┌─────────────────────────────────────┐
│  Frameworks & Drivers (외부)          │  ← DB, Web, UI, 외부 API
│  ┌─────────────────────────────────┐ │
│  │  Interface Adapters              │ │  ← Controller, Presenter, Repository 구현체
│  │  ┌─────────────────────────────┐│ │
│  │  │  Application Business Rules  ││ │  ← Use Cases (애플리케이션 로직)
│  │  │  ┌─────────────────────────┐││ │
│  │  │  │  Enterprise Business    │││ │  ← Entities (핵심 비즈니스 규칙)
│  │  │  │  Rules (Entities)       │││ │
│  │  │  └─────────────────────────┘││ │
│  │  └─────────────────────────────┘│ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
         의존성 방향: 항상 →안쪽←
```

---

## 2. 레이어별 책임

### Entities (엔터티)
가장 핵심. 비즈니스 규칙 그 자체를 표현. 외부 변화(DB 교체, 프레임워크 변경)에 절대 영향받지 않는다.
- **예시**: `User`, `Order`, `Money` 도메인 객체와 그 규칙 (이메일 형식 검증, 금액 계산)

### Use Cases (유스케이스)
애플리케이션 고유의 비즈니스 로직. 엔터티를 조합해 시스템이 수행하는 행위를 표현.
- **예시**: `CreateOrderUseCase`, `ProcessPaymentUseCase`
- 프레임워크나 DB를 직접 알지 못하며, 인터페이스(Port)를 통해서만 외부와 소통.

### Interface Adapters (인터페이스 어댑터)
유스케이스와 외부 세계 사이를 변환(translate)하는 레이어.
- **Controller**: HTTP 요청 → UseCase 입력 DTO 변환
- **Presenter/ViewModel**: UseCase 출력 → HTTP 응답 DTO 변환
- **Repository 구현체**: UseCase의 `IUserRepository` 인터페이스를 실제 DB 쿼리로 구현

### Frameworks & Drivers
DB 드라이버, 웹 프레임워크([[Spring Boot]], [[FastAPI]]), UI 라이브러리. 가장 변화가 잦고, 교체 가능해야 한다.

---

## 3. 의존성 역전 (Dependency Inversion)

안쪽 레이어가 바깥쪽 레이어의 구체 구현을 모르는 것이 핵심. **Port & Adapter(Hexagonal Architecture)** 패턴으로 구현한다:

- **Port(인터페이스)**: 내부에서 정의, 외부에 요구하는 계약
  - `IUserRepository`, `IEmailService`, `IPaymentGateway`
- **Adapter(구현체)**: 외부 레이어에서 Port를 구현
  - `PostgresUserRepository implements IUserRepository`
  - `SendGridEmailService implements IEmailService`

덕분에 DB를 MySQL→PostgreSQL로 교체해도 유스케이스 코드는 전혀 변경되지 않는다.

---

## 4. SOLID 원칙과의 관계

| SOLID | Clean Architecture 적용 |
|-------|------------------------|
| **S** (단일 책임) | 레이어별 단 하나의 변경 이유 |
| **O** (개방-폐쇄) | 새 기능 = 새 유스케이스 추가, 기존 코드 수정 최소화 |
| **L** (리스코프 치환) | Repository 구현체 교체 가능 |
| **I** (인터페이스 분리) | 용도별 Port 인터페이스 세분화 |
| **D** (의존성 역전) | 고수준 정책이 저수준 세부사항에 의존하지 않음 |

---

## 5. 장점

- **테스트 용이성**: 유스케이스를 DB·프레임워크 없이 순수 단위 테스트 가능
- **프레임워크 독립성**: [[Spring Boot]]를 [[FastAPI]]로 교체해도 비즈니스 로직 무변경
- **DB 독립성**: ORM·DB 엔진 교체가 어댑터 레이어 수정으로 국한
- **변경 영향 최소화**: UI 변경이 도메인 로직에 전파되지 않음

---

## 6. 단점 및 현실적 고려사항

- **초기 보일러플레이트**: DTO 변환, 인터페이스 선언 등 코드량 증가
- **단순 CRUD에 과잉**: 간단한 관리자 화면에 4레이어는 오버엔지니어링
- **팀 학습 비용**: 레이어 경계 원칙을 팀 전체가 일관되게 지켜야 효과
- **패키지 구조 설계**: 레이어 기준 vs 기능(feature) 기준 패키지 구성에 대한 논쟁 존재

---

## 7. 유사 아키텍처 비교

| 아키텍처 | 핵심 아이디어 | Clean Architecture와의 관계 |
|----------|-------------|---------------------------|
| **Hexagonal (Ports & Adapters)** | 포트-어댑터로 외부 격리 | Clean Architecture의 선행 모델, 개념 거의 동일 |
| **Onion Architecture** | 도메인 중심 동심원 | Clean Architecture와 매우 유사, 용어 차이 |
| **DDD (Domain-Driven Design)** | 도메인 모델 중심 설계 | Entities·Use Cases와 도메인 레이어 개념 겹침 |
| **레이어드 아키텍처** | Presentation→Business→Data | 의존성 방향 규칙이 없어 오염되기 쉬움 |

---

## 참고

- [[Design Pattern]] — Adapter·Repository 패턴이 Clean Architecture 구현의 기반
- [[Microservice]] — 서비스 내부 구조로 Clean Architecture 적용
- [[System Design]] — 대규모 시스템에서 레이어 구조의 확장 전략
- [[Spring Boot]] — Java 생태계의 Clean Architecture 구현 예시 (Layered 패키지)
- [[FastAPI]] — Python 생태계의 Clean Architecture 구현 예시 (Domain-driven 구조)
- [[REST API]] — Interface Adapter 레이어에서 HTTP 요청을 UseCase 입력으로 변환
