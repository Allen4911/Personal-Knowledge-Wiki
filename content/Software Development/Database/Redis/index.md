---
title: Redis
tags:
  - Database
  - NoSQL
  - Cache
  - In-Memory
  - Redis
draft: false
---

# Redis

> Remote Dictionary Server. 메모리에 데이터를 저장하는 오픈소스 인메모리 데이터 구조 저장소. 마이크로초 단위 응답 속도와 다양한 자료 구조로 캐시·세션·메시지 큐·실시간 리더보드 등 다양한 역할을 수행한다.

관련 개념: [[PostgreSQL]] · [[MySQL]] · [[MongoDB]] · [[SQLite]] · [[Software Architecture]]

---

## 1. 개요

- **개발**: 2009년 Salvatore Sanfilippo(antirez)가 개인 프로젝트로 시작
- **라이선스**: BSD 3-Clause (Redis 7.2까지) / Redis Source Available License (7.4+)
- **저장 방식**: 기본적으로 인메모리. 선택적 디스크 영속화(RDB·AOF)
- **싱글스레드 이벤트 루프**: 명령 처리는 단일 스레드 → 원자성 보장, Lock 불필요
- **처리 속도**: 초당 수십만~백만 건 이상의 작업 처리

---

## 2. 핵심 자료 구조

### String
```bash
SET key "hello"          # 저장
GET key                  # 조회 → "hello"
SETEX session:abc 3600 "user:1"  # 1시간 TTL
INCR page_views          # 원자적 증가 (카운터)
```

### List (Linked List)
```bash
LPUSH queue task1 task2  # 왼쪽 삽입 (스택·큐)
RPOP queue               # 오른쪽 꺼내기
LRANGE queue 0 -1        # 전체 조회
BLPOP queue 30           # 30초 블로킹 POP (메시지 큐)
```

### Hash (필드-값 맵)
```bash
HSET user:1 name "이민준" age 28 city "서울"
HGET user:1 name         # → "이민준"
HGETALL user:1           # 전체 필드·값
HINCRBY user:1 age 1     # 원자적 필드 증가
```

### Set (중복 없는 집합)
```bash
SADD tags:post:1 "redis" "nosql" "cache"
SMEMBERS tags:post:1
SINTER tags:post:1 tags:post:2  # 교집합 (공통 태그)
SUNION tags:post:1 tags:post:2  # 합집합
```

### Sorted Set (점수 기반 정렬 집합)
```bash
ZADD leaderboard 9800 "alice" 9500 "bob" 9200 "charlie"
ZREVRANK leaderboard "alice"   # → 0 (1위)
ZREVRANGE leaderboard 0 9 WITHSCORES  # 상위 10명
ZINCRBY leaderboard 200 "bob"  # 점수 증가
```

### 그 외 자료 구조
| 구조 | 용도 |
|------|------|
| Bitmap | 비트 단위 플래그 (일별 출석, 기능 활성화) |
| HyperLogLog | 대용량 유니크 카운팅 (정확도 0.81% 오차) |
| Geospatial | 위경도 저장·반경 검색 |
| Stream | 이벤트 로그·메시지 스트림 (Kafka 경량 대안) |

---

## 3. 주요 사용 패턴

### 캐시 (Cache-Aside 패턴)
```
1. 애플리케이션 → Redis GET
2-a. HIT: Redis 반환 → 완료
2-b. MISS: DB 조회 → Redis SET (TTL) → 반환
```
```bash
# TTL 설정으로 캐시 만료 자동화
SET product:1001 "{...json...}" EX 300  # 5분 캐시
```

### 세션 저장소
```bash
SET session:abc123 "{user_id: 1, role: admin}" EX 86400
# 로그아웃 시
DEL session:abc123
```

### 분산 락 (Redlock)
```bash
SET lock:resource:1 "owner-uuid" NX EX 30
# NX: 키가 없을 때만 SET → 원자적 잠금
```

### Pub/Sub 메시징
```bash
# 구독자
SUBSCRIBE channel:notifications

# 발행자
PUBLISH channel:notifications '{"event": "order_placed", "id": 42}'
```

---

## 4. 영속화 (Persistence)

| 방식 | 동작 | 장단점 |
|------|------|--------|
| **RDB** | 주기적 스냅샷 (`.rdb` 파일) | 재시작 빠름, 스냅샷 사이 데이터 유실 가능 |
| **AOF** | 모든 쓰기 명령 기록 (`.aof` 파일) | 유실 최소화, 파일 크기 큼, 재시작 느림 |
| **RDB+AOF** | 둘 다 사용 | 최고 안전성, AOF 우선 복구 |
| **None** | 순수 캐시 | 재시작 시 모든 데이터 삭제 |

```
# redis.conf 설정 예시
save 900 1        # 900초 내 1번 이상 변경 시 RDB
appendonly yes    # AOF 활성화
appendfsync everysec  # 1초마다 fsync (성능·안전 균형)
```

---

## 5. 고가용성 및 클러스터

### Sentinel (고가용성)
```
Master
├─ Replica 1
└─ Replica 2

Sentinel 1  ──┐
Sentinel 2  ──┼── 쿼럼 기반 Master 장애 감지 → 자동 페일오버
Sentinel 3  ──┘
```

### Redis Cluster (수평 확장)
```
16384개 해시 슬롯을 노드에 분산
Slot 0~5460    → Node A (+ Replica A')
Slot 5461~10922→ Node B (+ Replica B')
Slot 10923~16383→Node C (+ Replica C')
```
- 클라이언트가 MOVED 리다이렉션으로 올바른 노드 탐색

---

## 6. 메모리 관리 및 Eviction

| 정책 | 동작 |
|------|------|
| `noeviction` | 메모리 초과 시 오류 반환 |
| `allkeys-lru` | LRU 알고리즘으로 모든 키 대상 제거 |
| `volatile-lru` | TTL 설정된 키 중 LRU 제거 |
| `allkeys-lfu` | LFU(사용 빈도) 기반 제거 |
| `volatile-ttl` | TTL이 가장 짧은 키부터 제거 |

```bash
# 메모리 상태 확인
INFO memory
# maxmemory 설정
CONFIG SET maxmemory 2gb
CONFIG SET maxmemory-policy allkeys-lru
```

---

## 7. 성능 특성 및 주의점

| 항목 | 내용 |
|------|------|
| 읽기/쓰기 속도 | ~0.1ms (마이크로초 단위) |
| 처리량 | 초당 100만 연산 이상 가능 |
| 싱글스레드 | 긴 명령(`KEYS *`, `LRANGE` 대용량)이 전체 블로킹 |
| 메모리 용량 | 저장 가능 데이터 = RAM 크기 — 용량 계획 필수 |
| 네트워크 | 파이프라이닝·Lua 스크립트로 RTT 최소화 |

---

## 8. 주요 사용 사례

- **API 응답 캐싱**: DB 조회 결과를 수백~수천ms → 수ms로 단축
- **세션 저장**: 수평 확장 서버 환경에서 세션 공유
- **속도 제한(Rate Limiting)**: `INCR` + `EXPIRE` 조합
- **실시간 리더보드**: Sorted Set으로 점수 집계·랭킹 실시간 갱신
- **작업 큐**: List + BLPOP으로 경량 백그라운드 워커
- **Pub/Sub**: 알림·이벤트 브로드캐스팅 (소규모)

---

## 참고

- [[PostgreSQL]] — Redis 캐시 뒤의 영속 저장소
- [[MySQL]] — Redis와 조합해 읽기 부하 분산
- [[MongoDB]] — 문서 저장 + Redis 캐싱 조합 패턴
- [[SQLite]] — 단일 프로세스 내장형 저장소가 필요할 때
