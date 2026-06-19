---
title: Python
tags:
  - Programming Language
  - Scripting
  - AI
  - Data Science
  - Backend
draft: false
---

# Python

> "읽기 좋은 코드"를 철학으로 삼는 언어 — AI·데이터 과학·백엔드 자동화의 공용어.

관련 개념: [[LLM]] · [[RAG]] · [[AI Agent Framework]] · [[FastAPI]] · [[JavaScript]] · [[Go]] · [[Prompt Engineering]]

---

## 1. 정의 및 위치

Python은 1991년 Guido van Rossum이 만든 인터프리터형 동적 타입 언어다. 읽기 쉬운 문법, 방대한 생태계, AI/ML 프레임워크 독점적 지원 덕분에 현재 세계에서 가장 많이 사용되는 언어(TIOBE 1위권) 중 하나다.

**"Batteries included"** — 표준 라이브러리만으로도 파일 처리, HTTP, JSON, 정규식, 암호화 등 대부분의 작업이 가능하다.

---

## 2. 핵심 특징

| 특징 | 내용 |
|------|------|
| 동적 타입 | 변수 타입 선언 없이 사용, 개발 속도 우선 |
| 인터프리터 | 컴파일 없이 즉시 실행, REPL 환경 지원 |
| 들여쓰기 강제 | 중괄호 대신 들여쓰기로 블록 구분 |
| GIL(Global Interpreter Lock) | 멀티스레드 병렬성 제한 — CPU 바운드 작업은 멀티프로세스로 우회 |
| 타입 힌트(3.5+) | `def func(x: int) -> str:` — 런타임 미적용, IDE·정적 분석용 |

---

## 3. 주요 생태계

### 3.1 AI / 데이터 과학

Python은 AI 인프라의 사실상 표준이다.

- **NumPy / Pandas**: 수치 연산, 데이터프레임
- **PyTorch / TensorFlow**: 딥러닝 프레임워크 (C++ 코어, Python 인터페이스) → [[LLM]]
- **LangChain / LlamaIndex**: [[RAG]] · [[AI Agent Framework]] 구현
- **Anthropic SDK, OpenAI SDK**: [[LLM]] API 호출 → [[Claude Code]] · [[OpenAI]]
- **Hugging Face Transformers**: 오픈소스 모델 허브

### 3.2 백엔드 웹

- **FastAPI**: 비동기, 타입 힌트 기반 고성능 API → [[FastAPI]] · [[REST API]]
- **Django**: 배터리 포함 풀스택 웹 프레임워크
- **Flask**: 경량 마이크로 프레임워크

### 3.3 스크립팅 / 자동화

- 파일 처리, 크롤링, CI/CD 스크립트
- [[AI Automation]] 파이프라인 구축
- [[Prompt Engineering]] 실험·평가 자동화

---

## 4. 코드 예시

### 4.1 기본 문법

```python
# 리스트 컴프리헨션
squares = [x**2 for x in range(10) if x % 2 == 0]

# 타입 힌트 + 데코레이터
from functools import wraps
from typing import Callable

def retry(times: int) -> Callable:
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    pass
        return wrapper
    return decorator
```

### 4.2 LLM API 호출

```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Python의 GIL을 설명해줘."}]
)
print(message.content[0].text)
```

→ [[LLM]] · [[Prompt Engineering]] · [[Claude Code]]

### 4.3 FastAPI 엔드포인트

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.post("/items/")
async def create_item(item: Item):
    return {"item": item.name, "total": item.price * 1.1}
```

→ [[FastAPI]] · [[REST API]]

---

## 5. 성능 특성과 한계

Python은 인터프리터 언어라 순수 연산 속도는 [[C-Cpp|C/C++]]·[[Rust]]·[[Go]]에 비해 느리다. 그러나:

- **AI/ML**: NumPy·PyTorch는 내부적으로 C/CUDA 실행 → 속도 문제 없음
- **I/O 바운드**: `asyncio` + `await`로 비동기 처리 시 충분한 처리량
- **병목 부분만 C 확장**: Cython, ctypes, cffi로 하이브리드 가능

---

## 6. 버전 현황

| 버전 | 주요 변화 |
|------|-----------|
| Python 3.10 | `match` 구문 (패턴 매칭) |
| Python 3.11 | 실행 속도 10~60% 향상 |
| Python 3.12 | GIL 선택적 비활성화 실험 (PEP 703) |
| Python 3.13 | 자유 스레딩(Free-threaded) 공식 지원 시작 |

---

## 7. AI 에이전트와의 관계

[[Claude Code]] · [[AI Coding Assistant]] 등 AI 에이전트가 Python 코드를 가장 잘 이해하고 생성한다. [[Agentic AI]] 파이프라인 구현의 1순위 언어이며, [[MCP (Model Context Protocol)]] 서버 구현에도 자주 사용된다.

---

## 8. 참고 링크

- [Python 공식 문서](https://docs.python.org/3/)
- [Real Python](https://realpython.com) — 실전 튜토리얼
- [Awesome Python](https://github.com/vinta/awesome-python)
