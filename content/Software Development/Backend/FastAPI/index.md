---
title: FastAPI
tags:
  - Backend
  - Python
  - API
  - Async
  - REST
draft: false
---

# FastAPI

> Python 최고속 웹 프레임워크 — 타입 힌트 하나로 API·문서·검증이 동시에.

관련 개념: [[Python]] · [[REST API]] · [[PostgreSQL]] · [[Redis]] · [[Docker]] · [[Microservice]] · [[LLM]] · [[RAG]]

---

## 1. 정의

FastAPI는 2018년 Sebastián Ramírez가 공개한 Python 비동기 웹 프레임워크다. Python 타입 힌트를 바탕으로 **요청 검증, 직렬화, OpenAPI 문서 자동 생성**을 한 번에 처리한다. 내부적으로 Starlette(ASGI)와 Pydantic을 결합했다.

**벤치마크 기준** — Node.js Express, Go Gin과 비교해도 손색없는 처리량. Flask 대비 2~5배 빠르다.

---

## 2. 핵심 특징

| 특징 | 내용 |
|------|------|
| 타입 힌트 기반 | 함수 시그니처만으로 요청·응답 스키마 자동 생성 |
| 자동 문서화 | `/docs`(Swagger UI), `/redoc`(ReDoc) 즉시 제공 |
| Pydantic 검증 | 요청 본문·쿼리 파라미터 자동 검증 및 변환 |
| async/await | 비동기 I/O 네이티브 지원 |
| 의존성 주입 | `Depends()`로 인증·DB 세션·설정 깔끔하게 주입 |

---

## 3. 기본 구조

```python
from fastapi import FastAPI, HTTPException, Depends, status
from pydantic import BaseModel, EmailStr
from typing import Optional

app = FastAPI(title="사용자 API", version="1.0.0")

# Pydantic 모델 — 요청 검증 + 응답 직렬화
class UserCreate(BaseModel):
    name: str
    email: EmailStr
    age: Optional[int] = None

class UserResponse(BaseModel):
    id: int
    name: str
    email: str

    class Config:
        from_attributes = True  # ORM 객체 직접 변환

# 라우터
@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    user = await db.get_user(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="사용자를 찾을 수 없음")
    return user

@app.post("/users/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(user: UserCreate):
    return await db.create_user(user.model_dump())
```

---

## 4. 의존성 주입 패턴

FastAPI의 `Depends()`는 [[Clean Architecture]]의 의존성 역전 원칙을 Python답게 구현한다.

```python
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

# DB 세션 의존성
async def get_db() -> AsyncSession:
    async with async_session_factory() as session:
        yield session
        await session.commit()

# JWT 인증 의존성
async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db)
) -> User:
    payload = verify_jwt(token)
    user = await db.get(User, payload["sub"])
    if not user:
        raise HTTPException(status_code=401, detail="인증 실패")
    return user

# 라우터에서 재사용
@app.get("/me", response_model=UserResponse)
async def get_me(current_user: User = Depends(get_current_user)):
    return current_user

@app.delete("/me")
async def delete_me(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    await db.delete(current_user)
```

---

## 5. 라우터 분리 — 프로젝트 구조

```
project/
├── main.py               # FastAPI 앱 생성·라우터 등록
├── api/
│   ├── users.py          # /users 라우터
│   ├── posts.py          # /posts 라우터
│   └── auth.py           # /auth 라우터
├── models/               # SQLAlchemy ORM 모델
├── schemas/              # Pydantic 스키마
├── services/             # 비즈니스 로직
└── dependencies.py       # 공통 Depends
```

```python
# api/users.py
from fastapi import APIRouter, Depends
router = APIRouter(prefix="/users", tags=["users"])

@router.get("/")
async def list_users(db=Depends(get_db)): ...

# main.py
from api.users import router as users_router
app.include_router(users_router)
```

---

## 6. 비동기 DB 연동

```python
# SQLAlchemy 2.0 비동기 + [[PostgreSQL]]
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost/mydb"
engine = create_async_engine(DATABASE_URL, echo=True)

class Base(DeclarativeBase): pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(nullable=False)
    email: Mapped[str] = mapped_column(unique=True)

# 쿼리
async with AsyncSession(engine) as session:
    result = await session.execute(select(User).where(User.active == True))
    users = result.scalars().all()
```

→ [[PostgreSQL]] · [[MySQL]] · [[SQLite]]

---

## 7. 백그라운드 작업

```python
from fastapi import BackgroundTasks

def send_email_task(email: str, subject: str):
    # 오래 걸리는 작업 — 응답 후 실행
    email_client.send(email, subject)

@app.post("/register")
async def register(user: UserCreate, background_tasks: BackgroundTasks):
    new_user = await db.create_user(user)
    background_tasks.add_task(send_email_task, user.email, "가입 완료")
    return new_user  # 이메일 전송 기다리지 않고 즉시 응답
```

무거운 작업은 Celery + [[Redis]] 조합으로 외부 큐에 위임한다.

---

## 8. AI/LLM API 서버로서

FastAPI는 [[LLM]] 서빙·[[RAG]] 파이프라인의 API 레이어로 가장 많이 선택된다. [[Python]] 생태계(PyTorch, Hugging Face, LangChain)와 자연스럽게 결합되기 때문이다.

```python
from anthropic import AsyncAnthropic
from fastapi.responses import StreamingResponse

client = AsyncAnthropic()

@app.post("/chat")
async def chat(message: str):
    async def generate():
        async with client.messages.stream(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=[{"role": "user", "content": message}]
        ) as stream:
            async for text in stream.text_stream:
                yield f"data: {text}\n\n"

    return StreamingResponse(generate(), media_type="text/event-stream")
```

→ [[LLM]] · [[RAG]] · [[AI Agent Framework]]

---

## 9. Flask vs Django vs FastAPI

| 항목 | Flask | Django | FastAPI |
|------|-------|--------|---------|
| 속도 | 보통 | 보통 | 빠름 |
| 비동기 | 제한적 | 제한적 | 네이티브 |
| 자동 문서 | 없음 | 없음 | 내장 |
| 검증 | 수동 | Form 기반 | Pydantic 자동 |
| ORM | 선택 | 내장(Django ORM) | 선택 |
| 적합 대상 | 소규모·프로토타입 | 풀스택 웹 | API·마이크로서비스 |

---

## 10. 참고 링크

- [FastAPI 공식 문서](https://fastapi.tiangolo.com)
- [Pydantic 문서](https://docs.pydantic.dev)
- [SQLAlchemy 비동기 가이드](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
