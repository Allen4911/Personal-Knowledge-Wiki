---
title: PostgreSQL
tags:
  - Database
  - RDBMS
  - SQL
  - PostgreSQL
draft: false
---

# PostgreSQL

> 30년 이상 개발된 오픈소스 객체-관계형 데이터베이스(ORDBMS). ACID 완전 준수, 풍부한 데이터 타입, 강력한 확장성이 특징이며 엔터프라이즈급 워크로드에서도 널리 사용된다.

관련 개념: [[MySQL]] · [[SQLite]] · [[MongoDB]] · [[Redis]] · [[Software Architecture]]

---

## 1. 개요

- **개발**: 1986년 UC버클리 POSTGRES 프로젝트에서 시작, 1996년 PostgreSQL로 명칭 변경
- **라이선스**: PostgreSQL License (BSD 계열, 상업적 사용 무제한)
- **아키텍처**: 프로세스 기반(process-per-connection). 연결마다 OS 프로세스 fork
- **MVCC**: Multi-Version Concurrency Control — 읽기와 쓰기가 서로 블로킹하지 않음

---

## 2. 핵심 특징

### ACID 보장
| 속성 | 의미 |
|------|------|
| Atomicity | 트랜잭션 내 모든 연산이 함께 성공하거나 함께 실패 |
| Consistency | 트랜잭션 전후 데이터 무결성 제약 유지 |
| Isolation | 동시 트랜잭션 간 간섭 없음 (격리 수준 설정 가능) |
| Durability | 커밋된 데이터는 장애 후에도 영속 |

### 풍부한 데이터 타입
- 기본형: `INTEGER`, `TEXT`, `BOOLEAN`, `NUMERIC`, `TIMESTAMP WITH TIME ZONE`
- 배열형: `INTEGER[]`, `TEXT[]` 등 모든 타입의 배열
- 반정형: `JSON`, `JSONB` (바이너리 JSON, 인덱스 지원)
- 기하형: `POINT`, `POLYGON`, `CIRCLE`
- 네트워크: `INET`, `CIDR`, `MACADDR`
- 전문 검색: `TSVECTOR`, `TSQUERY`

### 고급 기능
- **CTE (Common Table Expression)**: `WITH` 절로 복잡한 쿼리 분리
- **윈도우 함수**: `ROW_NUMBER()`, `RANK()`, `LAG()`, `LEAD()`
- **파티셔닝**: 범위(Range)·목록(List)·해시(Hash) 파티션
- **논리 복제**: 테이블 단위 선택적 복제 가능
- **외래 데이터 래퍼(FDW)**: 외부 데이터소스(MySQL, S3, Oracle 등)를 테이블처럼 조회

---

## 3. 인덱스 종류

| 인덱스 | 용도 |
|--------|------|
| B-Tree | 기본값. 범위 검색, 정렬 |
| Hash | 동등(=) 검색 전용 |
| GIN | 배열, JSONB, 전문 검색 |
| GiST | 지리 데이터, 범위 타입 |
| BRIN | 대형 순차 테이블 (최소·최대 범위 저장) |
| Partial | 조건부 인덱스 (`WHERE is_active = true`) |

---

## 4. 주요 SQL 예시

```sql
-- 테이블 생성
CREATE TABLE users (
    id          BIGSERIAL PRIMARY KEY,
    email       TEXT NOT NULL UNIQUE,
    profile     JSONB,
    created_at  TIMESTAMPTZ DEFAULT now()
);

-- JSONB 조회
SELECT id, profile->>'name' AS name
FROM users
WHERE profile @> '{"plan": "pro"}';

-- 윈도우 함수
SELECT
    user_id,
    amount,
    SUM(amount) OVER (PARTITION BY user_id ORDER BY created_at) AS running_total
FROM orders;

-- CTE
WITH monthly AS (
    SELECT DATE_TRUNC('month', created_at) AS month, COUNT(*) AS cnt
    FROM orders
    GROUP BY 1
)
SELECT * FROM monthly WHERE cnt > 100;
```

---

## 5. 복제 및 고가용성

```
Primary (읽기·쓰기)
  └─ WAL 스트림
       ├─ Standby 1 (동기 복제, HA 페일오버)
       └─ Standby 2 (비동기 복제, 읽기 부하 분산)
```

- **WAL (Write-Ahead Log)**: 모든 변경을 로그에 먼저 기록 → 복구 및 복제 기반
- **Patroni / pg_auto_failover**: 자동 페일오버 오케스트레이션 도구
- **pgBouncer**: 커넥션 풀링 — 수천 개 동시 연결 처리

---

## 6. 성능 튜닝 핵심 파라미터

| 파라미터 | 설명 | 기본값 |
|----------|------|--------|
| `shared_buffers` | 공유 버퍼 크기 (RAM의 25% 권장) | 128MB |
| `work_mem` | 정렬·해시 작업당 메모리 | 4MB |
| `effective_cache_size` | OS 캐시 추정치 (쿼리 플래너 힌트) | 4GB |
| `max_connections` | 최대 동시 연결 수 | 100 |
| `autovacuum` | 불필요 행 회수 자동화 | on |

---

## 7. PostgreSQL vs MySQL 비교

| 항목 | PostgreSQL | MySQL |
|------|-----------|-------|
| 표준 SQL 준수 | 높음 | 중간 |
| JSON 지원 | JSONB (인덱스, 연산자 풍부) | JSON (기능 제한적) |
| 확장성 | 타입·함수·인덱스 직접 추가 | 제한적 |
| 복제 방식 | 스트리밍·논리 복제 | 바이너리·GTID |
| 라이선스 | PostgreSQL License | GPL / 상용 |

---

## 8. 주요 사용 사례

- **OLTP**: 금융·전자상거래 트랜잭션 처리
- **GIS**: PostGIS 확장으로 지리공간 데이터 분석
- **시계열**: TimescaleDB 확장으로 시계열 처리
- **AI/ML 벡터 검색**: `pgvector` 확장으로 벡터 임베딩 저장·유사도 검색 → [[RAG]] 구현
- **JSON 문서**: JSONB로 반정형 데이터 유연하게 관리

---

## 참고

- [[MySQL]] — 웹 애플리케이션에 폭넓게 사용되는 관계형 DB
- [[MongoDB]] — 스키마 유연성이 필요할 때의 대안
- [[Redis]] — 캐싱 레이어로 PostgreSQL 부하 감소
- [[SQLite]] — 내장형 경량 SQL DB
