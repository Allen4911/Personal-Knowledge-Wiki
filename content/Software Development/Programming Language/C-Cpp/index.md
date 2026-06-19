---
title: C / C++
tags:
  - Programming Language
  - Systems Programming
  - Performance
  - Low Level
draft: false
---

# C / C++

> 시스템 프로그래밍의 양대 산맥 — C는 단순함과 이식성, C++는 객체지향과 고성능을 결합한다.

관련 개념: [[Rust]] · [[Go]] · [[Python]] · [[System Design]] · [[Embedded Linux]] · [[RTOS]] · [[Design Pattern]]

---

## 1. 정의 및 위치

**C**는 1972년 Dennis Ritchie가 Unix 개발을 위해 만든 절차적 언어다. 운영체제, 드라이버, 임베디드 시스템의 기반이 되는 "lingua franca"다.

**C++**는 1983년 Bjarne Stroustrup이 C에 객체지향·제네릭 프로그래밍을 더한 언어로, 게임 엔진·고빈도 트레이딩·컴파일러 등 성능이 극히 중요한 영역에서 사용된다.

---

## 2. 핵심 특징

### 2.1 C의 특징

| 특징 | 설명 |
|------|------|
| 저수준 메모리 접근 | 포인터로 메모리 주소를 직접 조작 |
| 이식성 | 거의 모든 플랫폼에 컴파일러 존재 |
| 단순한 런타임 | GC·VM 없이 직접 실행, 예측 가능한 성능 |
| 표준 라이브러리 최소화 | 필요한 것만 링크, 바이너리 크기 제어 가능 |

### 2.2 C++의 추가 특징

- **RAII(Resource Acquisition Is Initialization)**: 생성자/소멸자로 자원 자동 관리
- **템플릿 메타프로그래밍**: 컴파일 타임에 코드 생성, 런타임 오버헤드 0
- **STL(Standard Template Library)**: `vector`, `map`, `algorithm` 등 고성능 컨테이너
- **스마트 포인터**: `unique_ptr`, `shared_ptr`로 메모리 누수 방지
- **Modern C++(11/14/17/20)**: `auto`, `lambda`, `constexpr`, `ranges` 등 현대적 문법

---

## 3. 주요 용도

### 3.1 시스템 프로그래밍 (C 주도)
- 운영체제 커널 (Linux, Windows 커널 핵심부)
- 디바이스 드라이버 → [[Linux Driver]] · [[Embedded Linux]]
- RTOS 위 펌웨어 → [[RTOS]] · [[Bare Metal]]
- [[ARM]] · [[Zynq MPSoC]] 등 임베디드 타깃

### 3.2 고성능 애플리케이션 (C++ 주도)
- 게임 엔진 (Unreal Engine, 핵심 렌더링)
- 금융 시스템 (마이크로초 단위 저지연 거래)
- 데이터베이스 엔진 내부 (MySQL, PostgreSQL C 기반) → [[MySQL]] · [[PostgreSQL]]
- AI 프레임워크 바인딩 (PyTorch, TensorFlow C++ 코어) → [[LLM]] · [[AI Coding Assistant]]

---

## 4. 메모리 모델

```c
// C: 수동 메모리 관리
int *arr = malloc(sizeof(int) * 10);
arr[0] = 42;
free(arr);  // 반드시 해제 — 안 하면 메모리 누수

// C++: RAII로 자동 관리
#include <vector>
std::vector<int> arr(10);
arr[0] = 42;
// 스코프 종료 시 자동 해제
```

포인터 오류(dangling pointer, buffer overflow, use-after-free)는 C/C++의 고질적 취약점 → 현대 대안으로 [[Rust]] 등장.

---

## 5. 빌드 시스템

```bash
# C: gcc / clang
gcc -O2 -Wall -o output main.c

# C++: g++ / clang++
g++ -std=c++17 -O2 -o output main.cpp

# CMake (대규모 프로젝트 표준)
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

---

## 6. C vs C++ vs Rust 비교

| 항목 | C | C++ | [[Rust]] |
|------|---|-----|--------|
| 메모리 안전성 | 수동 | 스마트포인터 보조 | 컴파일 타임 보장 |
| 학습 난이도 | 중간 | 높음 | 높음 |
| 생태계 성숙도 | 50년+ | 40년+ | 2015년~ |
| 주요 용도 | OS·임베디드 | 게임·HFT | 시스템·WebAssembly |
| 속도 | 최고 수준 | 최고 수준 | 최고 수준 |

---

## 7. AI/LLM 연동 맥락

[[LLM]] 기반 코딩 에이전트([[Claude Code]] · [[AI Coding Assistant]])는 C/C++ 코드를 직접 읽고 분석할 수 있다. 복잡한 포인터 버그·메모리 누수 탐지에서 AI 보조가 특히 유용하다. 단, 자동 생성 코드는 반드시 Valgrind·AddressSanitizer로 검증 필요.

---

## 8. 참고 링크

- [cppreference.com](https://en.cppreference.com) — C/C++ 표준 레퍼런스
- [ISO C++ 공식](https://isocpp.org)
- Linux 커널 소스 코드 (C의 실전 교과서)
