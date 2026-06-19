---
title: MCP (Model Context Protocol)
tags:
  - AI
  - MCP
  - 프로토콜
draft: false
---

# MCP (Model Context Protocol)

> Anthropic이 설계한 LLM↔외부 도구/데이터 연결 표준 프로토콜. LLM 에이전트가 파일·DB·API 등 외부 자원에 일관된 방식으로 접근할 수 있게 한다.

관련 개념: [[LLM]] · [[Claude Code]] · [[Agentic AI]] · [[AI Agent Framework]]

---

## 1. 정의

MCP는 LLM 호스트 애플리케이션과 외부 서버 사이의 **인터페이스 계약**이다.

- 각 도구 제공자가 MCP 서버를 1회 구현 → 모든 MCP 호환 클라이언트가 재사용 가능
- 독점 플러그인 시스템 대신 **오픈 표준** 지향
- [[LLM]]이 도구를 호출하는 방식을 통일해 생태계 분열 방지

---

## 2. 아키텍처 — 3계층

```
┌──────────────────────────────────────────────┐
│  Host (앱: Claude Desktop, IDE, 에이전트)      │
│    └── MCP Client (프로토콜 처리)               │
│               ↕ MCP Protocol                  │
│    MCP Server A      MCP Server B     ...     │
│    (파일시스템)        (DB / API)              │
└──────────────────────────────────────────────┘
```

| 계층 | 역할 |
|------|------|
| **Host** | LLM 실행 환경 (Claude Desktop, IDE 확장 등) |
| **Client** | MCP 프로토콜 구현체. Host에 내장 |
| **Server** | 외부 도구·데이터 제공. 도메인별 독립 구현 |

> ![MCP 아키텍처 host-client-server](assets/mcp-architecture.png)

---

## 3. 3대 Primitive

### Tools (실행)
[[LLM]]이 호출 가능한 함수. JSON 스키마로 입출력 정의.

### Resources (데이터)
LLM이 읽을 수 있는 정적/동적 데이터. URI로 식별.

### Prompts (템플릿)
재사용 가능한 파라미터화된 프롬프트 템플릿.

---

## 4. 전송(Transport) 방식

| 방식 | 사용처 | 특성 |
|------|--------|------|
| **stdio** | 로컬 프로세스 | 단순, 로컬 전용 |
| **HTTP** | 원격 서버 | 범용, 상태 비저장 |
| **SSE** | 스트리밍 | 실시간 이벤트 전달 |

---

## 5. MCP vs Function Calling

| 항목 | Function Calling | MCP |
|------|-----------------|-----|
| 표준화 | 벤더별 독자 구현 | 오픈 표준 |
| 재사용성 | 모델·앱별 재구현 | 서버 1회 구현 → 범용 |
| 생태계 | 분리됨 | 공유 서버 저장소 |
| 보안 | 클라이언트 책임 | 프로토콜 레벨 권한 모델 |

---

## 6. 보안과 권한

- **Least Privilege**: 서버가 필요한 도구만 노출
- **신뢰 경계**: Host가 허용 서버를 명시적으로 승인
- **사용자 확인**: 민감한 작업(파일 삭제 등) 전 확인 요청
- **감사 로그**: 도구 호출 이력 기록 권장

[[Claude Code]]는 MCP 서버를 통해 파일시스템·셸·브라우저에 접근하며, 위험 작업 전 사용자 확인을 원칙으로 한다.

---

## 7. 생태계 및 서버 예시

| 서버 | 제공 도구 |
|------|-----------|
| filesystem | 파일 읽기·쓰기·검색 |
| github | 저장소·PR·이슈 조회 |
| sqlite / postgres | DB 쿼리 |
| brave-search | 웹 검색 |
| puppeteer | 브라우저 자동화 |

[[AI Agent Framework]] 에서 MCP를 통해 다양한 도구를 에이전트에 연결하는 패턴이 확산 중이다.

---

## 참고

- [[LLM]] — MCP를 통해 도구를 호출하는 기반 모델
- [[Claude Code]] — MCP 클라이언트·서버 활용 사례
- [[Agentic AI]] — MCP 기반 도구 사용 에이전트
- [[AI Agent Framework]] — MCP 통합 프레임워크
