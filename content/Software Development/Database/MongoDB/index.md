---
title: MongoDB
tags:
  - Database
  - NoSQL
  - Document DB
  - MongoDB
draft: false
---

# MongoDB

> JSON과 유사한 BSON 문서를 저장하는 대표적인 NoSQL 문서 데이터베이스. 스키마리스(schema-less) 구조로 빠른 개발 반복과 유연한 데이터 모델링이 가능하며, 수평 확장(sharding)을 기본으로 설계되었다.

관련 개념: [[PostgreSQL]] · [[MySQL]] · [[Redis]] · [[SQLite]] · [[Software Architecture]]

---

## 1. 개요

- **개발**: 2007년 10gen(현 MongoDB Inc.) 창립, 2009년 오픈소스 공개
- **라이선스**: SSPL (Server Side Public License) — 클라우드 서비스 제공 시 소스 공개 의무
- **데이터 모델**: 컬렉션(Collection) + 문서(Document). RDBMS의 테이블·행에 대응
- **쿼리 언어**: MQL (MongoDB Query Language) — JSON 형태의 필터·프로젝션

---

## 2. 문서 구조 (BSON)

```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "title": "MongoDB 입문",
  "author": {
    "name": "김철수",
    "email": "cs@example.com"
  },
  "tags": ["NoSQL", "Database", "MongoDB"],
  "views": 1520,
  "published": true,
  "created_at": ISODate("2024-03-15T09:00:00Z"),
  "comments": [
    { "user": "이영희", "text": "좋은 글이에요", "likes": 5 }
  ]
}
```

- **BSON**: Binary JSON. JSON의 슈퍼셋 — `ObjectId`, `Date`, `Binary`, `Decimal128` 등 추가 타입
- **`_id`**: 모든 문서의 필수 고유 식별자. 미지정 시 12바이트 `ObjectId` 자동 생성
- **중첩 문서**: 연관 데이터를 하나의 문서에 임베드 → JOIN 없이 단일 조회

---

## 3. RDBMS vs MongoDB 개념 대응

| RDBMS | MongoDB | 설명 |
|-------|---------|------|
| Database | Database | 동일 |
| Table | Collection | 문서의 묶음 |
| Row | Document | BSON 객체 |
| Column | Field | 문서 내 키-값 |
| Primary Key | `_id` | 자동 생성 가능 |
| JOIN | `$lookup` / 임베딩 | 임베딩 선호 |
| INDEX | Index | B-Tree, 복합 등 |

---

## 4. 데이터 모델링 전략

### 임베딩 (Embedding)
```json
// 사용자와 주소를 한 문서에 임베드
{
  "_id": 1,
  "name": "박민준",
  "addresses": [
    { "type": "home", "city": "서울", "zip": "04000" },
    { "type": "work", "city": "판교", "zip": "13494" }
  ]
}
```
- 장점: 단일 읽기 작업, 빠른 조회
- 적합: 1:1, 1:소수 관계. 항상 함께 조회하는 데이터

### 참조 (Reference)
```json
// 주문 문서에 사용자 ID만 참조
{ "_id": ObjectId("..."), "user_id": 1, "total": 59000 }
```
- 장점: 데이터 중복 없음, 독립적 업데이트
- 적합: 1:다수, 다:다 관계. 큰 하위 문서

---

## 5. 주요 쿼리 예시 (MQL)

```javascript
// 삽입
db.articles.insertOne({ title: "MongoDB 기초", tags: ["DB", "NoSQL"] });

// 조회 (필터 + 프로젝션)
db.articles.find(
  { tags: "NoSQL", views: { $gte: 100 } },
  { title: 1, author: 1, _id: 0 }
);

// 업데이트 (배열에 요소 추가)
db.articles.updateOne(
  { _id: ObjectId("...") },
  { $push: { tags: "Backend" }, $inc: { views: 1 } }
);

// 집계 파이프라인
db.orders.aggregate([
  { $match:  { status: "completed" } },
  { $group:  { _id: "$user_id", total: { $sum: "$amount" } } },
  { $sort:   { total: -1 } },
  { $limit:  10 }
]);

// $lookup (LEFT JOIN 상당)
db.orders.aggregate([
  { $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "user"
  }},
  { $unwind: "$user" }
]);
```

---

## 6. 인덱스

| 인덱스 종류 | 설명 |
|------------|------|
| 단일 필드 | `{ field: 1 }` (오름차순) / `-1` (내림차순) |
| 복합 | `{ field1: 1, field2: -1 }` |
| 다중키(Multikey) | 배열 필드 자동 인덱싱 |
| 텍스트 | 전문 검색 `$text` |
| 지리공간 | `2dsphere`, `2d` |
| TTL | 일정 시간 후 문서 자동 삭제 (세션·로그) |
| 와일드카드 | `{ "$**": 1 }` — 동적 스키마 전체 인덱싱 |

---

## 7. 수평 확장 (Sharding)

```
MongoS (Router)
├─ Config Server (샤드 메타데이터)
├─ Shard 1 (Replica Set)  ← 청크 A~M
├─ Shard 2 (Replica Set)  ← 청크 N~Z
└─ Shard 3 (Replica Set)  ← 오버플로우 청크
```

- **샤드 키**: 데이터 분산 기준 필드. 카디널리티가 높아야 핫스팟 방지
- **범위 샤딩**: 샤드 키 범위로 분할. 범위 쿼리 효율적
- **해시 샤딩**: 샤드 키 해시로 균등 분산. 범위 쿼리 비효율

---

## 8. 복제 (Replica Set)

```
Primary (읽기·쓰기)
  ├─ Secondary 1 (자동 동기화)
  ├─ Secondary 2 (자동 동기화)
  └─ Arbiter    (투표만, 데이터 없음)
```

- 장애 시 Secondary 중 자동 선출(election)로 Primary 전환
- 읽기를 Secondary에서 처리 → `readPreference: secondaryPreferred`

---

## 9. 트랜잭션

- **단일 문서**: 항상 원자적 — 임베딩 모델의 핵심 강점
- **다중 문서 트랜잭션** (MongoDB 4.0+): ACID 지원. Replica Set 필수, 성능 비용 발생

```javascript
const session = client.startSession();
session.startTransaction();
try {
  await accounts.updateOne({ _id: 1 }, { $inc: { balance: -1000 } }, { session });
  await accounts.updateOne({ _id: 2 }, { $inc: { balance:  1000 } }, { session });
  await session.commitTransaction();
} catch (e) {
  await session.abortTransaction();
}
```

---

## 10. 주요 사용 사례

- **콘텐츠 관리**: 구조가 다양한 기사·제품·이벤트 데이터
- **사용자 프로필**: 유동적인 속성 집합 (설정, 태그, 선호도)
- **실시간 분석**: 집계 파이프라인으로 복잡한 분석 쿼리
- **이벤트 로그**: TTL 인덱스로 자동 만료 + 대용량 Append
- **IoT 데이터**: 시계열 컬렉션(Time Series Collection) 지원 (5.0+)

---

## 참고

- [[PostgreSQL]] — JSONB로 문서 저장이 필요하지만 트랜잭션도 중요할 때
- [[MySQL]] — 스키마가 명확하고 복잡한 JOIN이 필요할 때
- [[Redis]] — MongoDB 앞단 캐싱, 빠른 세션·카운터 처리
- [[SQLite]] — 내장형 경량 저장소가 필요할 때
