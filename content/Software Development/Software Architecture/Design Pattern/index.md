---
title: Design Pattern
tags:
  - SoftwareArchitecture
  - DesignPattern
  - GoF
  - OOP
draft: false
---

# Design Pattern

> 소프트웨어 설계에서 **반복적으로 등장하는 문제에 대한 재사용 가능한 해결책**. GoF(Gang of Four)가 1994년 『Design Patterns』에서 23가지 패턴을 분류한 것이 기원이며, 오늘날도 객체지향 설계의 공통 언어로 쓰인다.

관련 개념: [[Clean Architecture]] · [[Microservice]] · [[System Design]] · [[REST API]] · [[Spring Boot]] · [[Node.js]]

---

## 1. 패턴의 3가지 분류

| 분류 | 목적 | 대표 패턴 |
|------|------|-----------|
| **생성(Creational)** | 객체 생성 방식 추상화 | Singleton, Factory Method, Builder, Prototype, Abstract Factory |
| **구조(Structural)** | 클래스·객체 조합 방식 | Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight |
| **행동(Behavioral)** | 객체 간 책임 분배·통신 | Observer, Strategy, Command, Iterator, Template Method, Chain of Responsibility |

---

## 2. 생성 패턴 (Creational)

### Singleton
클래스 인스턴스를 하나만 보장하고 전역 접근점 제공. DB 커넥션 풀, 설정 관리자에 사용.
- **주의**: 전역 상태 → 테스트 격리 어려움, 멀티스레드 환경에서 Double-Checked Locking 필요.

### Factory Method
객체 생성을 서브클래스에 위임. 어떤 클래스를 생성할지 런타임에 결정.
- **예시**: `NotificationFactory.create("email")` → `EmailNotification` 반환.

### Builder
복잡한 객체를 단계적으로 조립. 선택적 파라미터가 많은 생성자 대체.
- **예시**: `HttpRequest.newBuilder().uri(...).header(...).GET().build()`

### Abstract Factory
연관된 객체 집합(제품군)을 함께 생성. UI 테마, DB 드라이버 교체 등.

---

## 3. 구조 패턴 (Structural)

### Adapter
호환되지 않는 인터페이스를 연결. 외부 라이브러리를 기존 코드에 통합할 때.
- **예시**: 레거시 결제 API를 새 인터페이스로 감싸기.

### Decorator
객체에 동적으로 기능 추가. 상속 없이 기능 확장.
- **예시**: `LoggingRepository(CachingRepository(PostgresRepository()))` — 레이어 스택.

### Facade
복잡한 서브시스템에 단순한 인터페이스 제공.
- **예시**: 주문 처리 시 재고·결제·배송 서비스 호출을 `OrderFacade.placeOrder()`로 단순화.

### Proxy
실제 객체 접근을 제어. 지연 로딩, 접근 제어, 캐싱에 활용.
- **예시**: Spring AOP의 트랜잭션 프록시, [[Microservice]]의 Sidecar.

---

## 4. 행동 패턴 (Behavioral)

### Observer (발행-구독)
상태 변화를 여러 객체에 자동 알림. 이벤트 드리븐 시스템의 핵심.
- **예시**: DOM 이벤트 리스너, Kafka 컨슈머, [[System Design]]의 이벤트 버스.

### Strategy
알고리즘 군을 캡슐화하고 런타임에 교체.
- **예시**: 결제 수단(카드·페이팔·포인트)을 `PaymentStrategy` 인터페이스로 교체.

### Command
요청을 객체로 캡슐화. 실행 취소(undo), 큐잉, 로깅 지원.
- **예시**: 텍스트 에디터의 Ctrl+Z, [[System Design]]의 CQRS Command 객체.

### Template Method
알고리즘 뼈대를 상위 클래스에 정의, 세부 구현을 서브클래스에 위임.
- **예시**: 데이터 마이그레이션 스크립트의 `connect → extract → transform → load` 구조.

### Chain of Responsibility
요청을 핸들러 체인으로 전달. 각 핸들러가 처리 여부 결정.
- **예시**: HTTP 미들웨어 파이프라인, [[Spring Boot]] Filter 체인.

---

## 5. 현대 아키텍처와의 연계

| 아키텍처 패턴 | 연관 GoF 패턴 |
|---------------|---------------|
| **CQRS** | Command, Mediator |
| **Event Sourcing** | Observer, Memento |
| **API Gateway** | Facade, Proxy |
| **의존성 주입(DI)** | Factory, Abstract Factory |
| **[[Clean Architecture]] 레이어** | Adapter (외부 어댑터), Decorator (유스케이스 데코레이터) |

---

## 6. 패턴 남용 주의사항 (Anti-Pattern)

- **패턴을 위한 패턴**: 단순한 문제에 과도한 추상화 도입 → 코드 가독성 저하
- **Singleton 남용**: 전역 상태 공유로 테스트 어려움, 숨겨진 의존성 발생
- **God Object**: 여러 패턴을 한 클래스에 몰아넣어 결국 모놀리식 클래스 탄생
- **Premature Abstraction**: 요구사항이 확정되지 않은 시점에 인터페이스 과설계

---

## 참고

- [[Clean Architecture]] — 패턴을 레이어 구조에 체계적으로 배치하는 방법론
- [[Microservice]] — Saga·CQRS 같은 분산 패턴의 실전 적용
- [[System Design]] — 대규모 시스템에서 패턴의 실제 활용
- [[Spring Boot]] — DI·AOP·Template Method 패턴을 프레임워크 레벨에서 구현
- [[Node.js]] — Observer·Strategy 패턴의 EventEmitter 기반 구현
