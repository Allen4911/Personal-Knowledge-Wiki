---
title: REST API
tags:
  - Backend
  - API
  - HTTP
  - Architecture
  - Web
draft: false
---

# REST API

> 웹의 공용 언어 — HTTP 위에서 자원(Resource)을 표현하고 조작하는 아키텍처 스타일.

관련 개념: [[GraphQL]] · [[Node.js]] · [[FastAPI]] · [[Spring Boot]] · [[System Design]] · [[Microservice]] · [[JavaScript]] · [[TypeScript]]

---

## 1. 정의

REST(Representational State Transfer)는 2000년 Roy Fielding의 박사 논문에서 제안한 웹 아키텍처 원칙이다. REST를 따르는 HTTP API를 **RESTful API** 또는 **REST API**라고 부른다.

핵심 아이디어: **자원(Resource)을 URI로 식별하고, HTTP 메서드로 행위를 표현한다.**

---

## 2. REST의 6가지 원칙

| 원칙 | 내용 |
|------|------|
| 클라이언트-서버 분리 | UI와 데이터 저장소를 분리해 각자 독립적으로 발전 |
| 무상태(Stateless) | 각 요청은 완전한 정보를 포함 — 서버가 세션 저장 안 함 |
| 캐시 가능 | 응답에 캐시 가능 여부 명시 (`Cache-Control`) |
| 균일한 인터페이스 | HTTP 메서드·상태 코드·URI 규칙의 일관된 사용 |
| 계층화 시스템 | 클라이언트는 직접 서버와 통신하는지 프록시와 하는지 알 필요 없음 |
| 코드 온 디맨드 (선택) | 서버가 실행 가능한 코드를 클라이언트에 전송 (JavaScript 등) |

---

## 3. URI 설계 원칙

```
# 자원은 명사, 복수형
GET    /users          → 사용자 목록
GET    /users/{id}     → 특정 사용자
POST   /users          → 사용자 생성
PUT    /users/{id}     → 사용자 전체 수정
PATCH  /users/{id}     → 사용자 일부 수정
DELETE /users/{id}     → 사용자 삭제

# 중첩 자원
GET    /users/{id}/posts          → 특정 사용자의 게시글 목록
POST   /users/{id}/posts          → 게시글 생성
GET    /users/{id}/posts/{postId} → 특정 게시글

# 필터링·정렬·페이지네이션 → 쿼리 파라미터
GET /users?active=true&sort=name&page=1&size=20
GET /posts?category=tech&tag=api&search=rest

# 행위가 필요한 경우 (예외적 허용)
POST /users/{id}/activate
POST /orders/{id}/cancel
```

---

## 4. HTTP 메서드와 상태 코드

### 4.1 HTTP 메서드

| 메서드 | 의미 | 멱등성 | 안전 |
|--------|------|--------|------|
| GET | 자원 조회 | ✅ | ✅ |
| POST | 자원 생성 | ❌ | ❌ |
| PUT | 자원 전체 교체 | ✅ | ❌ |
| PATCH | 자원 부분 수정 | ❌ | ❌ |
| DELETE | 자원 삭제 | ✅ | ❌ |

- **멱등성**: 동일 요청을 여러 번 보내도 결과가 같다.
- **안전**: 서버 상태를 변경하지 않는다.

### 4.2 주요 HTTP 상태 코드

```
2xx 성공
  200 OK           — 조회·수정 성공
  201 Created      — 생성 성공 (Location 헤더에 새 리소스 URI)
  204 No Content   — 삭제 성공, 응답 본문 없음

3xx 리다이렉션
  301 Moved Permanently
  304 Not Modified  — 캐시된 응답 그대로 사용

4xx 클라이언트 오류
  400 Bad Request   — 잘못된 요청 (검증 실패)
  401 Unauthorized  — 인증 필요
  403 Forbidden     — 인증됐으나 권한 없음
  404 Not Found     — 자원 없음
  409 Conflict      — 중복 데이터 등 충돌
  422 Unprocessable Entity — 의미론적 오류

5xx 서버 오류
  500 Internal Server Error
  502 Bad Gateway
  503 Service Unavailable
```

---

## 5. 요청·응답 설계

### 5.1 응답 형식 일관성

```json
// 단일 자원 응답
{
  "id": 1,
  "name": "서연",
  "email": "seoyeon@example.com",
  "createdAt": "2026-06-15T09:00:00Z"
}

// 목록 응답 (페이지네이션 포함)
{
  "data": [
    { "id": 1, "name": "서연" },
    { "id": 2, "name": "태양" }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 142,
    "totalPages": 8
  }
}

// 에러 응답
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "ID 99인 사용자를 찾을 수 없습니다.",
    "timestamp": "2026-06-15T09:00:00Z"
  }
}
```

### 5.2 버전 관리

```
# URI 버전 (가장 일반적)
GET /v1/users
GET /v2/users

# 헤더 버전
GET /users
Accept: application/vnd.myapp.v2+json

# 쿼리 파라미터
GET /users?version=2
```

---

## 6. 인증 패턴

### 6.1 JWT Bearer Token

```http
POST /auth/login
Content-Type: application/json

{ "email": "user@example.com", "password": "..." }

→ 200 OK
{ "accessToken": "eyJhbGc...", "refreshToken": "...", "expiresIn": 3600 }

# 이후 요청
GET /api/me
Authorization: Bearer eyJhbGc...
```

### 6.2 API Key

```http
# 헤더 방식 (권장)
GET /api/data
X-API-Key: abc123xyz

# 쿼리 방식 (퍼블릭 캐싱 불가)
GET /api/data?api_key=abc123xyz
```

---

## 7. 실전 구현 예시

### 7.1 FastAPI (Python)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class PostCreate(BaseModel):
    title: str
    content: str

@app.get("/posts/{post_id}")
async def get_post(post_id: int):
    post = await db.get_post(post_id)
    if not post:
        raise HTTPException(status_code=404, detail="게시글 없음")
    return post

@app.post("/posts", status_code=201)
async def create_post(body: PostCreate):
    return await db.create_post(body.model_dump())
```

→ [[FastAPI]]

### 7.2 Node.js Express

```javascript
app.get('/posts/:id', async (req, res) => {
  const post = await Post.findByPk(req.params.id);
  if (!post) return res.status(404).json({ error: { code: 'POST_NOT_FOUND' } });
  res.json(post);
});

app.post('/posts', authenticate, async (req, res) => {
  const post = await Post.create({ ...req.body, authorId: req.user.id });
  res.status(201).location(`/posts/${post.id}`).json(post);
});
```

→ [[Node.js]]

---

## 8. REST vs GraphQL vs gRPC

| 항목 | REST | [[GraphQL]] | gRPC |
|------|------|---------|------|
| 프로토콜 | HTTP/1.1+ | HTTP | HTTP/2 |
| 데이터 형식 | JSON/XML | JSON | Protocol Buffers |
| 오버페칭 | 발생 가능 | 없음 | 없음 |
| 언더페칭 | 발생 가능 | 없음 | 없음 |
| 학습 비용 | 낮음 | 중간 | 높음 |
| 캐싱 | HTTP 캐시 자연스러움 | 복잡 | 복잡 |
| 적합 대상 | 범용 퍼블릭 API | 복잡 클라이언트 | 내부 서비스 간 |

---

## 9. OpenAPI 문서화

```yaml
# openapi.yaml
openapi: "3.0.3"
info:
  title: User API
  version: "1.0"
paths:
  /users/{id}:
    get:
      summary: 사용자 조회
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: integer }
      responses:
        "200":
          description: 성공
          content:
            application/json:
              schema: { $ref: '#/components/schemas/User' }
        "404":
          description: 사용자 없음
```

[[FastAPI]]·Spring Boot는 코드에서 OpenAPI 문서를 자동 생성한다.

---

## 10. 참고 링크

- [REST 원칙 원문 (Roy Fielding 논문)](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- [HTTP 상태 코드 MDN](https://developer.mozilla.org/ko/docs/Web/HTTP/Status)
- [OpenAPI Specification](https://swagger.io/specification/)
