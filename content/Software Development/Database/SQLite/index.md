---
title: SQLite
tags:
  - Database
  - RDBMS
  - SQL
  - Embedded
  - SQLite
draft: false
---

# SQLite

> 서버 없이 단일 파일에 데이터를 저장하는 내장형 관계형 데이터베이스. 세계에서 가장 널리 배포된 데이터베이스로, 모바일 앱·브라우저·IoT 기기부터 개발 환경 로컬 DB까지 광범위하게 사용된다.

관련 개념: [[PostgreSQL]] · [[MySQL]] · [[MongoDB]] · [[Redis]] · [[Software Architecture]]

---

## 1. 개요

- **개발**: 2000년 D. Richard Hipp이 미 해군 함정 프로그램용으로 개발
- **라이선스**: Public Domain — 저작권 제약 전혀 없음
- **아키텍처**: 서버리스(serverless). 라이브러리로 애플리케이션에 직접 링크
- **파일 형식**: 단일 `.db` 파일 (또는 `:memory:` 로 인메모리 사용)
- **배포 규모**: Android, iOS, Firefox, Chrome, Python 표준 라이브러리 등에 내장

---

## 2. 구조적 특징

### 서버리스 내장형
```
[기존 RDBMS]
App → 네트워크 → DB Server → 파일시스템

[SQLite]
App → SQLite 라이브러리 → 단일 .db 파일
```

- 별도 프로세스·데몬 불필요
- 설치·설정 없이 파일 하나로 배포
- 네트워크 레이턴시 제로 — 같은 프로세스 내 함수 호출

### 동적 타입 (Type Affinity)
```sql
-- SQLite는 값 자체에 타입이 붙음 (컬럼 타입은 힌트)
CREATE TABLE demo (
    id   INTEGER PRIMARY KEY,  -- 실제로 어떤 값이든 저장 가능
    val  TEXT
);
INSERT INTO demo VALUES (1, 42);      -- TEXT 컬럼에 정수 저장 가능
INSERT INTO demo VALUES (2, 3.14);    -- TEXT 컬럼에 실수 저장 가능
```

| 저장 클래스 | 설명 |
|------------|------|
| NULL | NULL 값 |
| INTEGER | 부호 있는 정수 (1~8바이트) |
| REAL | 8바이트 IEEE 부동소수점 |
| TEXT | UTF-8/UTF-16 문자열 |
| BLOB | 원시 바이너리 데이터 |

---

## 3. 주요 SQL 예시

```sql
-- 테이블 생성
CREATE TABLE IF NOT EXISTS notes (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    title      TEXT    NOT NULL,
    body       TEXT,
    created_at TEXT    DEFAULT (datetime('now')),
    is_pinned  INTEGER DEFAULT 0  -- SQLite에는 BOOLEAN 없음, 0/1 사용
);

-- 삽입
INSERT INTO notes (title, body) VALUES ('SQLite 기초', '서버리스 DB');

-- 조건 조회
SELECT id, title, created_at
FROM notes
WHERE is_pinned = 1
ORDER BY created_at DESC;

-- JSON 지원 (SQLite 3.38+)
SELECT json_extract(metadata, '$.author') AS author
FROM articles;

-- 전문 검색 (FTS5)
CREATE VIRTUAL TABLE notes_fts USING fts5(title, body, content=notes);
SELECT * FROM notes_fts WHERE notes_fts MATCH '검색어';

-- 트랜잭션
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;
```

---

## 4. 동시성 모델과 잠금

```
WAL 모드 (Write-Ahead Logging)  ←  운영 환경 권장
├─ 읽기: 무제한 동시 접근 가능
├─ 쓰기: 동시에 1개만 가능 (직렬화)
└─ 읽기-쓰기 비블로킹 (WAL 덕분)

Journal 모드 (기본값)
└─ 쓰기 시 데이터베이스 전체 잠금
```

```sql
-- WAL 모드 활성화 (세션마다 또는 DB 생성 시)
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;  -- WAL과 함께 성능·안전 균형
```

---

## 5. 주요 PRAGMA 설정

| PRAGMA | 권장값 | 설명 |
|--------|--------|------|
| `journal_mode` | WAL | 동시성·성능 향상 |
| `synchronous` | NORMAL | WAL 모드에서 안전·빠름 |
| `foreign_keys` | ON | 외래키 제약 적용 (기본 OFF) |
| `cache_size` | -32000 | 페이지 캐시 (32MB) |
| `temp_store` | MEMORY | 임시 테이블 메모리 사용 |
| `mmap_size` | 268435456 | 메모리 맵 I/O 크기 (256MB) |

---

## 6. 인덱스 및 쿼리 최적화

```sql
-- 복합 인덱스
CREATE INDEX idx_notes_user_date ON notes (user_id, created_at DESC);

-- EXPLAIN QUERY PLAN으로 실행 계획 확인
EXPLAIN QUERY PLAN
SELECT * FROM notes WHERE user_id = 1 ORDER BY created_at DESC;

-- 부분 인덱스
CREATE INDEX idx_pinned ON notes (created_at) WHERE is_pinned = 1;
```

---

## 7. 고급 기능

### FTS5 (전문 검색)
```sql
CREATE VIRTUAL TABLE docs_fts USING fts5(title, content);
INSERT INTO docs_fts VALUES ('SQLite 가이드', '내장형 데이터베이스 설명');
SELECT * FROM docs_fts WHERE docs_fts MATCH 'SQLite AND 내장형';
```

### JSON 함수 (3.38+)
```sql
SELECT json_object('name', '민준', 'age', 29);
SELECT json_array(1, 2, 3);
SELECT json_extract('{"a": {"b": 1}}', '$.a.b');  -- → 1
```

### 가상 테이블
- **FTS3/FTS5**: 전문 검색
- **R*Tree**: 공간 인덱싱 (사각형 범위)
- **CSV**: CSV 파일을 테이블처럼 쿼리

---

## 8. SQLite vs 서버형 RDBMS

| 항목 | SQLite | PostgreSQL / MySQL |
|------|--------|-------------------|
| 배포 | 파일 하나 | 서버 설치·설정 필요 |
| 동시 쓰기 | 직렬화 (1개) | 고동시성 지원 |
| 최대 크기 | 281TB (이론) / 실용 수십 GB | 사실상 무제한 |
| 네트워크 | 불가 (로컬만) | 원격 접속 지원 |
| 사용자 관리 | 없음 | 계정·권한 시스템 |
| 적합 규모 | 소규모·단일 앱 | 멀티유저·대용량 |

---

## 9. 주요 사용 사례

- **모바일 앱**: Android·iOS의 로컬 데이터 저장 (SQLite가 기본 내장)
- **데스크톱 앱**: Electron, Qt 기반 애플리케이션 설정·데이터 관리
- **브라우저**: Firefox 북마크·쿠키·히스토리, Chrome 여러 내부 DB
- **개발·테스트**: 빠른 로컬 개발 환경. 운영에서는 [[PostgreSQL]] / [[MySQL]] 전환
- **임베디드·IoT**: 라즈베리파이, 센서 데이터 로컬 수집
- **데이터 분석**: 단일 파일로 데이터셋 배포 → DuckDB와 함께 경량 분석

---

## 참고

- [[PostgreSQL]] — 멀티유저·고동시성·대용량으로 확장할 때
- [[MySQL]] — 웹 서버 환경으로 전환할 때
- [[MongoDB]] — 스키마리스 문서 저장이 필요할 때
- [[Redis]] — 캐싱·세션처럼 휘발성 고속 저장이 필요할 때
