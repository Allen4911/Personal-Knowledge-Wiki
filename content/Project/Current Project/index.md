---
title: Current Project
tags:
  - Project
  - PKM
  - AI
  - Knowledge Management
draft: false
---

# Current Project

> 현재 진행 중인 프로젝트 목록과 상태를 추적한다. 각 프로젝트의 목표·진행 현황·다음 액션을 한 곳에서 관리한다.

관련 노트: [[Architecture]] · [[Design Document]] · [[Issue Log]] · [[Test Report]] · [[Lessons Learned]]

---

## 1. Personal Knowledge Wiki (진행 중)

### 개요

Quartz v5 기반의 개인 지식 베이스 구축 프로젝트. 흩어진 학습 자료와 프로젝트 기록을 하나의 연결된 위키로 통합하는 것이 목표다.

| 항목 | 내용 |
|------|------|
| 시작일 | 2025년 하반기 |
| 상태 | 활성 (콘텐츠 지속 추가 중) |
| 기술 스택 | Quartz v5, Obsidian, GitHub Pages |
| 브랜치 전략 | `v5` (main), `wiki-content` (콘텐츠 작업) |

### 목적

- 임베디드 시스템·FPGA·AI·투자 분야 학습 내용을 구조화
- [[Zettelkasten]] 방식의 링크 기반 노트로 지식 간 연결 강화
- [[Second Brain]] 구축으로 반복 검색 비용 제거
- 기술 면접·문서 작성 시 빠른 레퍼런스 제공

### 현재 콘텐츠 구조

| 섹션 | 주요 내용 |
|------|-----------|
| AI | Claude Code, OpenAI, Gemini, MCP, RAG, Prompt Engineering |
| Embedded System | ARM, RTOS, Linux Driver, Zynq MPSoC, PetaLinux |
| FPGA & Hardware | Vivado, VHDL, Verilog, AXI, DDR |
| Investment | 포트폴리오, 종목 분석, 시장 분석 |
| Knowledge Management | PKM 워크플로우, Zettelkasten, Second Brain |
| Project | 프로젝트 관리 (이 섹션) |

### 진행 현황

- [x] Quartz v5 플러그인 시스템 세팅
- [x] AI 섹션 P1 배치 — Claude Code, OpenAI, Gemini, AI Tools & Reviews
- [x] 임베디드 시스템 / FPGA 섹션 뼈대 생성
- [x] 투자 / 지식관리 섹션 초기화
- [ ] Project 섹션 콘텐츠 충실화 (현재 작업)
- [ ] Software Development / Tools / Web & Cloud 섹션 콘텐츠
- [ ] 크로스 링크 유효성 전체 점검

### 다음 액션

1. Project 섹션 3개 노트 완성 (Current / Past / Lessons Learned)
2. Software Development 섹션 핵심 노트 작성
3. 전체 wikilink 유효성 점검

---

## 2. AI 도구 통합 워크플로우 (진행 중)

### 개요

[[Claude Code]]·[[MCP (Model Context Protocol)]]·[[AI Agent Framework]]를 일상 개발 워크플로우에 통합하는 실험 프로젝트. 반복 작업 자동화와 코드 리뷰 품질 향상이 핵심 목표다.

| 항목 | 내용 |
|------|------|
| 상태 | 실험적 운영 |
| 핵심 도구 | Claude Code CLI, MCP 서버, gstack 플러그인 |
| 목표 | 반복 작업 자동화, 코드 리뷰 품질 향상 |

### 현재 적용 영역

- **지식 위키 콘텐츠 생성**: [[Agentic AI]] 패턴으로 노트 작성 지원
- **코드 리뷰**: `/code-review` 명령어로 PR 자동 검토
- **TDD 적용**: 테스트 우선 개발 워크플로우 강제
- **토큰 최적화**: RTK(Rust Token Killer)로 Claude Code 비용 60–90% 절감

### 성과 측정 지표

- 노트 작성 시간: 수동 대비 약 70% 단축
- 코드 리뷰 커버리지: 주요 PR 100% 자동 검토
- 월간 토큰 비용: RTK 적용 후 지속 모니터링 중

---

## 3. Zynq MPSoC 기반 영상처리 시스템 (유지보수 단계)

### 개요

Xilinx ZCU102 보드를 활용한 실시간 영상처리 시스템. PL(FPGA 로직)과 PS(ARM Cortex-A53) 간 고속 데이터 전송 구조를 구현했다.

| 항목 | 내용 |
|------|------|
| 상태 | 유지보수 / 기능 추가 검토 중 |
| 하드웨어 | [[ZCU102]] (Zynq UltraScale+ MPSoC) |
| 인터페이스 | AXI4-Stream, AXI4-Lite, HP 포트 DMA |
| OS | PetaLinux 2022.x |

### 현재 이슈

- DMA 버퍼 오버플로우 간헐적 발생 → [[Issue Log]] 참조
- PetaLinux 버전 업그레이드 검토 중 (2022 → 2024)
- 리눅스 드라이버 UIO vs character device 방식 전환 고려

### 관련 노트

[[Architecture]] · [[Design Document]] · [[Test Report]] · [[Zynq MPSoC]] · [[PetaLinux]]

---

## 프로젝트 관리 원칙

- **우선순위**: 지식 위키 > AI 워크플로우 > 하드웨어 프로젝트 순
- **리뷰 주기**: 매주 월요일 각 프로젝트 상태 점검
- **완료 기준**: 문서화 + 테스트 통과 + 위키 반영
- **회고**: 프로젝트 완료 후 반드시 [[Lessons Learned]]에 기록
