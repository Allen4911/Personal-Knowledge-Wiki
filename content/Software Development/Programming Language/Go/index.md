---
title: Go
tags:
  - Programming Language
  - Backend
  - Cloud
  - Concurrency
  - Microservice
draft: false
---

# Go

> Google이 만든 단순함의 언어 — 클라우드 네이티브·마이크로서비스의 사실상 표준.

관련 개념: [[Rust]] · [[Python]] · [[C-Cpp|C / C++]] · [[Microservice]] · [[Docker]] · [[REST API]] · [[System Design]]

---

## 1. 정의 및 배경

Go(Golang)는 2009년 Google이 공개한 정적 타입 컴파일 언어다. Robert Griesemer, Rob Pike, Ken Thompson(C·Unix 창시자)이 설계했다. 동기: C++의 복잡성·긴 컴파일 시간, Python의 느린 실행 속도 문제를 동시에 해결.

**클라우드 인프라의 언어** — Docker, Kubernetes, Terraform, Prometheus, Etcd가 모두 Go로 작성됐다.

---

## 2. 핵심 특징

| 특징 | 내용 |
|------|------|
| 빠른 컴파일 | 수만 줄을 수 초 내 컴파일, 개발 생산성 높음 |
| GC 내장 | 수동 메모리 관리 불필요, 저지연 GC |
| 고루틴(Goroutine) | OS 스레드보다 가벼운 동시성 단위 (수천~수만 개 가능) |
| 채널(Channel) | 고루틴 간 안전한 통신 — "메모리 공유 대신 통신으로" |
| 단순한 문법 | 25개 키워드만 존재, 제네릭은 1.18에서야 추가 |
| 단일 바이너리 | 의존성 없는 정적 링크 바이너리로 배포 |

---

## 3. 고루틴과 채널 — 동시성 모델

Go의 가장 강력한 특징이자 인기의 핵심이다.

```go
package main

import (
    "fmt"
    "sync"
)

// 고루틴: go 키워드 하나로 경량 스레드 생성
func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done()
    fmt.Printf("워커 %d 시작\n", id)
    // 작업 수행...
    fmt.Printf("워커 %d 완료\n", id)
}

func main() {
    var wg sync.WaitGroup
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go worker(i, &wg) // 5개 고루틴 동시 실행
    }
    wg.Wait()
}
```

```go
// 채널: 고루틴 간 데이터 전달
func producer(ch chan<- int) {
    for i := 0; i < 5; i++ {
        ch <- i // 채널에 전송
    }
    close(ch)
}

func main() {
    ch := make(chan int, 5) // 버퍼 채널
    go producer(ch)

    for v := range ch { // 채널에서 수신
        fmt.Println("받음:", v)
    }
}
```

---

## 4. 주요 용도

### 4.1 클라우드 네이티브 인프라

```
Docker    — 컨테이너 런타임
Kubernetes — 컨테이너 오케스트레이션
Terraform  — 인프라 as Code
Prometheus — 모니터링
Etcd      — 분산 키-값 저장소
```

→ [[Microservice]] · [[System Design]]

### 4.2 HTTP 서버 / API

```go
package main

import (
    "encoding/json"
    "net/http"
)

type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

func usersHandler(w http.ResponseWriter, r *http.Request) {
    users := []User{{1, "서연"}, {2, "태양"}}
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(users)
}

func main() {
    http.HandleFunc("/users", usersHandler)
    http.ListenAndServe(":8080", nil)
}
```

→ [[REST API]] · [[GraphQL]] · [[PostgreSQL]] · [[Redis]]

### 4.3 CLI 도구

- Cobra 프레임워크로 서브커맨드 CLI 구축
- 단일 바이너리라 배포가 `scp` 한 줄로 끝남

---

## 5. 에러 처리

Go는 예외(exception) 대신 명시적 에러 반환값을 사용한다.

```go
import (
    "errors"
    "fmt"
    "os"
)

// 에러를 두 번째 반환값으로
func readFile(path string) (string, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return "", fmt.Errorf("파일 읽기 실패: %w", err) // %w로 에러 래핑
    }
    return string(data), nil
}

// 호출부: 에러 즉시 체크
content, err := readFile("config.json")
if err != nil {
    // errors.Is로 에러 종류 확인
    if errors.Is(err, os.ErrNotExist) {
        fmt.Println("파일이 없음")
    }
    return err
}
```

보일러플레이트가 많다는 비판이 있지만, 에러 경로가 명확해 대규모 팀에서 유리하다.

---

## 6. 인터페이스 — 암묵적 구현

```go
// 인터페이스 정의
type Logger interface {
    Log(message string)
    Error(err error)
}

// 구현체 — implements 선언 없이 메서드만 충족하면 됨
type ConsoleLogger struct{}

func (l ConsoleLogger) Log(message string) {
    fmt.Println("[LOG]", message)
}

func (l ConsoleLogger) Error(err error) {
    fmt.Println("[ERR]", err)
}

// 사용: ConsoleLogger는 자동으로 Logger를 구현
func startServer(logger Logger) {
    logger.Log("서버 시작")
}
```

→ [[Clean Architecture]] · [[Design Pattern]]

---

## 7. Go vs 다른 언어

| 항목 | [[Python]] | [[Rust]] | Go |
|------|----------|--------|-----|
| 컴파일 | 인터프리터 | 느림 | 매우 빠름 |
| 성능 | 느림 | 최고 | 높음 |
| 메모리 관리 | GC | 소유권 | GC(저지연) |
| 학습 난이도 | 낮음 | 높음 | 낮음 |
| 동시성 | asyncio | async/Rayon | 고루틴(최강점) |
| 주요 용도 | AI/ML/스크립트 | 시스템/임베디드 | 클라우드/API |

---

## 8. 패키지 관리

```bash
# Go 모듈 초기화
go mod init github.com/myuser/myproject

# 의존성 추가
go get github.com/gin-gonic/gin@latest

# 빌드
go build -o server ./cmd/server/

# 테스트
go test ./... -v -race

# 포맷 (자동, 하나의 표준 스타일)
go fmt ./...

# 린트
golangci-lint run
```

---

## 9. AI/LLM 맥락

[[Agentic AI]] 백엔드 서버, [[MCP (Model Context Protocol)]] 서버 구현, [[AI Automation]] 파이프라인의 고성능 워커에 Go가 채택된다. [[Claude Code]] 같은 도구를 호출하는 오케스트레이터 서비스도 Go로 구현하는 경우가 많다. 단순한 문법 덕분에 [[AI Coding Assistant]]의 코드 생성 품질이 높다.

---

## 10. 참고 링크

- [Go 공식 문서](https://go.dev/doc/)
- [A Tour of Go](https://go.dev/tour/) — 대화형 입문 튜토리얼
- [Go by Example](https://gobyexample.com) — 패턴별 예제
- [Effective Go](https://go.dev/doc/effective_go) — 관용적 Go 작성법
