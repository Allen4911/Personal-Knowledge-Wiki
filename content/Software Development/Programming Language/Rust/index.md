---
title: Rust
tags:
  - Programming Language
  - Systems Programming
  - Memory Safety
  - Performance
  - WebAssembly
draft: false
---

# Rust

> GC 없이 메모리 안전성을 보장하는 언어 — C/C++의 성능, 현대 언어의 안전성을 동시에.

관련 개념: [[C-Cpp|C / C++]] · [[Go]] · [[System Design]] · [[Microservice]] · [[AI Coding Assistant]]

---

## 1. 정의 및 등장 배경

Rust는 Mozilla Research가 2015년 공개한 시스템 프로그래밍 언어다. Firefox 브라우저 엔진(Servo) 개발 중 C++의 메모리 버그 문제를 해결하기 위해 탄생했다.

핵심 명제: **"메모리 안전하면서도 GC(가비지 컬렉션) 없이 C 수준 성능"**. 이 두 가지를 동시에 달성하는 유일한 언어.

Stack Overflow 개발자 설문 **"가장 사랑받는 언어" 9년 연속 1위** (2015~2023).

---

## 2. 소유권(Ownership) 시스템

Rust의 핵심 혁신은 컴파일러가 소유권 규칙을 강제하는 **Borrow Checker**다. 이를 통해 런타임 GC 없이 메모리 안전성을 보장한다.

### 2.1 소유권 3원칙

```rust
// 규칙 1: 각 값은 단 하나의 소유자를 가진다
let s1 = String::from("안녕");
let s2 = s1; // s1의 소유권이 s2로 이동(move)
// println!("{}", s1); // 컴파일 에러: s1은 더 이상 유효하지 않음

// 규칙 2: 빌림(Borrow) — 참조로 소유권 이전 없이 사용
fn print_length(s: &String) {
    println!("길이: {}", s.len());
}
let s3 = String::from("세계");
print_length(&s3); // 빌림
println!("{}", s3); // s3는 여전히 유효

// 규칙 3: 가변 참조는 한 번에 하나만
let mut s4 = String::from("Hello");
let r1 = &mut s4;
// let r2 = &mut s4; // 컴파일 에러: 동시 가변 참조 불가
r1.push_str(", world!");
```

### 2.2 수명(Lifetime)

```rust
// 컴파일러가 참조의 유효 기간을 추적
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
// dangling pointer 불가능 — 컴파일 시 검증
```

---

## 3. 핵심 특징

| 특징 | 내용 |
|------|------|
| 제로 코스트 추상화 | 추상화가 런타임 오버헤드를 추가하지 않음 |
| 패턴 매칭 | `match`, `if let`, `while let` — 타입 안전 분기 |
| 트레이트(Trait) | 인터페이스 역할, 제네릭 바운드에 활용 |
| `Option<T>` / `Result<T, E>` | null 포인터 없음, 에러를 타입으로 처리 |
| 동시성 안전 | `Send` / `Sync` 트레이트로 스레드 안전성 컴파일 보장 |

---

## 4. 주요 용도

### 4.1 시스템 프로그래밍

```rust
// [[C-Cpp|C/C++]] 대체 영역
// - Linux 커널 모듈 (2022년부터 공식 지원)
// - 임베디드 펌웨어 (no_std 환경)
// - 운영체제 (Redox OS, Theseus)
```

→ [[C-Cpp|C / C++]] · [[Embedded Linux]]

### 4.2 WebAssembly

```rust
// wasm-pack으로 브라우저에서 실행되는 Rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u32 {
    match n {
        0 | 1 => n,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}
```

WebAssembly로 컴파일하면 브라우저에서 네이티브 속도로 실행 → [[JavaScript]] · [[TypeScript]]와 연동.

### 4.3 CLI 도구 / 개발 도구

현대 CLI 도구 생태계에서 Rust가 주도적:
- **ripgrep** (rg): `grep` 대체, 10배 빠른 검색
- **exa / eza**: `ls` 대체
- **fd**: `find` 대체
- **bat**: `cat` 대체

### 4.4 고성능 백엔드

```rust
// Axum: 비동기 웹 프레임워크
use axum::{routing::get, Router, Json};
use serde::Serialize;

#[derive(Serialize)]
struct Health { status: String }

async fn health() -> Json<Health> {
    Json(Health { status: "ok".into() })
}

#[tokio::main]
async fn main() {
    let app = Router::new().route("/health", get(health));
    axum::Server::bind(&"0.0.0.0:3000".parse().unwrap())
        .serve(app.into_make_service())
        .await
        .unwrap();
}
```

→ [[REST API]] · [[Microservice]] · [[System Design]]

---

## 5. 에러 처리 패턴

```rust
use std::fs;
use std::io;

// ? 연산자로 간결한 에러 전파
fn read_config(path: &str) -> Result<String, io::Error> {
    let content = fs::read_to_string(path)?; // 에러면 즉시 반환
    Ok(content)
}

// 호출부에서 처리
match read_config("config.toml") {
    Ok(content) => println!("설정: {}", content),
    Err(e) => eprintln!("에러: {}", e),
}
```

---

## 6. Rust vs C++ vs Go

| 항목 | [[C-Cpp|C++]] | Rust | [[Go]] |
|------|-----|------|------|
| 메모리 안전성 | 수동 | 컴파일 보장 | GC |
| 성능 | 최고 | 최고 | 중상 |
| 학습 곡선 | 매우 높음 | 높음 | 낮음 |
| 컴파일 속도 | 느림 | 느림 | 매우 빠름 |
| 동시성 | 복잡 | 안전(컴파일 검증) | 고루틴(간편) |
| 주요 용도 | 게임·OS | 시스템·Wasm | 클라우드·마이크로서비스 |

---

## 7. AI/LLM 맥락

[[Local LLM]] 추론 엔진(candle, llm.rs), [[AI Coding Assistant]] 도구 체인에서 Rust 채택이 늘고 있다. [[Claude Code]] 같은 도구도 내부적으로 Rust CLI 도구(RTK)를 활용한다. 소유권 규칙이 복잡해 AI 코드 생성 시 컴파일 오류가 잦으므로, AI 보조 후 반드시 `cargo check`로 검증.

---

## 8. 시작하기

```bash
# 설치 (rustup)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 프로젝트 생성
cargo new my-project
cd my-project

# 빌드 및 실행
cargo run

# 릴리즈 빌드 (최적화)
cargo build --release

# 린트
cargo clippy

# 포맷
cargo fmt
```

---

## 9. 참고 링크

- [The Rust Book](https://doc.rust-lang.org/book/) — 공식 입문서 (한국어 번역 존재)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [crates.io](https://crates.io) — 패키지 레지스트리
