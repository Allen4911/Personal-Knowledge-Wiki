---
title: MySQL
tags:
  - Database
  - RDBMS
  - SQL
  - MySQL
draft: false
---

# MySQL

> 세계에서 가장 널리 사용되는 오픈소스 관계형 데이터베이스. LAMP 스택의 핵심 구성 요소로 웹 애플리케이션에 최적화되어 있으며, 빠른 읽기 성능과 간편한 운영이 강점이다.

관련 개념: [[PostgreSQL]] · [[SQLite]] · [[MongoDB]] · [[Redis]] · [[Software Architecture]]

---

## 1. 개요

- **개발**: 1995년 MySQL AB 창립, 2008년 Sun Microsystems 인수, 2010년 Oracle 인수
- **라이선스**: GPL v2 (오픈소스) / 상용 라이선스 (Oracle MySQL Enterprise)
- **스토리지 엔진**: 플러그인 방식으로 교체 가능. 기본값 InnoDB
- **MariaDB**: MySQL 창업자가 Oracle 인수 후 포크한 완전 오픈소스 대안

---

## 2. 스토리지 엔진 비교

| 엔진 | 특징 | 용도 |
|------|------|------|
| **InnoDB** | ACID·트랜잭션·외래키·MVCC | 기본값, OLTP |
| MyISAM | 비트랜잭션, 전문 검색 | 레거시 (비권장) |
| MEMORY | 데이터 메모리 저장 | 임시 테이블, 빠른 조회 |
| Archive | 압축 저장, INSERT/SELECT만 | 로그·감사 데이터 |
| Federated | 원격 MySQL 테이블 접근 | 분산 쿼리 |

---

## 3. InnoDB 핵심 구조

```
InnoDB Architecture
├── Buffer Pool      ← 데이터·인덱스 페이지 캐시 (핵심 성능)
├── Redo Log         ← WAL, 크래시 복구
├── Undo Log         ← MVCC, 롤백
├── Change Buffer    ← 비유니크 인덱스 변경 버퍼링
└── Doublewrite Buffer ← 페이지 손상 방지
```

- **클러스터드 인덱스**: PK 기준으로 데이터가 물리적으로 정렬 → PK 조회 최고 성능
- **MVCC**: Undo 로그 기반 다중 버전 — 읽기가 쓰기를 블로킹하지 않음

---

## 4. 인덱스

```sql
-- 복합 인덱스 (왼쪽 접두사 규칙 적용)
CREATE INDEX idx_user_status ON orders (user_id, status, created_at);

-- 커버링 인덱스: 인덱스만으로 쿼리 해결
SELECT order_id, status FROM orders
WHERE user_id = 1001;  -- idx_user_status 가 커버링 인덱스로 작동

-- 전문 검색 인덱스
CREATE FULLTEXT INDEX idx_ft ON articles (title, body);
SELECT * FROM articles WHERE MATCH(title, body) AGAINST ('MySQL 성능');
```

- **B-Tree**: 모든 일반 인덱스의 기본 구조
- **왼쪽 접두사 규칙**: 복합 인덱스 `(A, B, C)` → `A`, `A+B`, `A+B+C` 조합만 활용 가능

---

## 5. 주요 SQL 예시

```sql
-- 테이블 생성 (InnoDB, utf8mb4)
CREATE TABLE users (
    id         BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email      VARCHAR(255) NOT NULL UNIQUE,
    created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- EXPLAIN으로 실행 계획 확인
EXPLAIN SELECT * FROM users WHERE email = 'test@example.com';

-- 트랜잭션
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
COMMIT;

-- JSON 컬럼 (MySQL 5.7+)
SELECT id, JSON_VALUE(metadata, '$.plan') AS plan
FROM users
WHERE JSON_VALUE(metadata, '$.country') = 'KR';
```

---

## 6. 복제 (Replication)

```
Source (Primary)
  └─ Binary Log (binlog)
       ├─ Replica 1 — 읽기 부하 분산
       └─ Replica 2 — 백업 / 분석 쿼리
```

| 복제 방식 | 설명 |
|----------|------|
| 비동기 | 기본값. Source가 커밋 후 Replica에 전달. 지연 발생 가능 |
| 반동기 | 최소 1개 Replica가 수신 확인 후 Source 커밋 완료 |
| GTID | Global Transaction ID 기반. 페일오버 시 위치 추적 자동화 |
| Group Replication | 멀티 마스터, Paxos 합의. MySQL InnoDB Cluster 기반 |

---

## 7. 성능 튜닝 핵심

| 파라미터 | 권장값 | 설명 |
|----------|--------|------|
| `innodb_buffer_pool_size` | RAM의 70~80% | 가장 중요한 성능 파라미터 |
| `innodb_log_file_size` | 1~4GB | 대용량 쓰기 작업 성능 |
| `max_connections` | 500~1000 | 동시 연결 한계 |
| `query_cache_size` | 0 (비활성화) | MySQL 8.0에서 제거됨 |
| `slow_query_log` | ON | 느린 쿼리 식별 |

---

## 8. MySQL 8.0 주요 변화

- **윈도우 함수**: `ROW_NUMBER()`, `RANK()`, `NTILE()` 등 지원
- **CTE**: `WITH` 절 및 재귀 CTE 지원
- **히스토그램**: 컬럼 데이터 분포 통계 → 쿼리 플래너 최적화
- **쿼리 캐시 제거**: 동시성 병목 원인이었던 쿼리 캐시 완전 삭제
- **JSON 개선**: `JSON_TABLE()`, `->>`(인라인 경로 연산자) 등

---

## 9. 주요 사용 사례

- **웹 서비스**: WordPress, Drupal, 대다수 PHP 기반 CMS
- **전자상거래**: 주문·재고·결제 트랜잭션 처리
- **SaaS 멀티테넌트**: 스키마 분리 또는 테넌트 컬럼 방식
- **읽기 집약 서비스**: Replica 다수 배치 + [[Redis]] 캐싱 조합

---

## 참고

- [[PostgreSQL]] — 표준 SQL 준수·확장성이 더 필요할 때
- [[SQLite]] — 서버 없는 내장형 경량 SQL DB
- [[MongoDB]] — 스키마가 자주 변하는 문서 저장
- [[Redis]] — MySQL 앞단 캐싱, 세션 저장소
