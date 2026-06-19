---
title: Past Project
tags:
  - Project
  - FPGA
  - Embedded System
  - AI
draft: false
---

# Past Project

> 완료된 프로젝트의 기록 아카이브. 무엇을 만들었고, 어떤 결정을 내렸으며, 무엇을 배웠는지를 남긴다. [[Lessons Learned]]와 함께 미래 프로젝트의 기반이 된다.

관련 노트: [[Current Project]] · [[Lessons Learned]] · [[Architecture]] · [[Design Document]]

---

## 1. AXI DMA 기반 고속 데이터 전송 모듈

### 개요

Zynq MPSoC([[ZCU102]])의 PL–PS 연동에서 고속 스트리밍 데이터를 처리하기 위해 [[AXI Interface]] 기반 DMA 모듈을 설계·검증한 프로젝트.

| 항목 | 내용 |
|------|------|
| 완료 시기 | 2024년 상반기 |
| 하드웨어 | Xilinx ZCU102 (Zynq UltraScale+ MPSoC) |
| 인터페이스 | AXI4-Stream (PL→PS), AXI4-Lite (제어 레지스터) |
| 개발 도구 | [[Vivado]] 2022.1, PetaLinux 2022.1 |
| 언어 | [[Verilog]] (RTL), C (리눅스 드라이버) |

### 주요 목표와 달성 결과

- **목표**: 1Gbps 이상의 연속 스트리밍 처리
- **결과**: 최대 2.4Gbps 처리 확인, 버퍼 레이턴시 < 5μs
- **도전과제**: [[DMA]] 버퍼 언더런 문제 → scatter-gather 방식으로 해결

### 기술 결정 사항

1. **DMA 방식 선택**: Simple DMA 대신 Scatter-Gather DMA 채택
   - 이유: 연속 스트리밍 환경에서 CPU 개입 최소화 필요
2. **드라이버 구조**: UIO 대신 커스텀 character device 드라이버 구현
   - 이유: 인터럽트 처리 및 버퍼 관리의 세밀한 제어 필요
3. **메모리 배치**: [[DDR]] 고정 영역을 Device Tree로 예약
   - 이유: Linux 가상 메모리와의 충돌 방지

### 교훈

- Scatter-Gather descriptor 체인 설계 시 캐시 일관성(cache coherency) 문제를 초기부터 고려해야 한다
- PL 클럭 도메인과 PS 클럭 도메인 간 CDC(Clock Domain Crossing) 설계를 소홀히 하면 간헐적 데이터 오염이 발생한다
- 자세한 내용은 [[Lessons Learned]] 참조

---

## 2. PetaLinux 기반 임베디드 Linux 포팅

### 개요

커스텀 FPGA 보드에 [[PetaLinux]]를 포팅하고, 주변장치 드라이버(SPI, I2C, UART, 커스텀 IP)를 [[Device Tree]] 기반으로 통합한 프로젝트.

| 항목 | 내용 |
|------|------|
| 완료 시기 | 2023년 하반기 |
| 타겟 보드 | 커스텀 Zynq-7000 기반 보드 |
| PetaLinux 버전 | 2022.1 |
| 커널 버전 | Linux 5.15 |
| 주변장치 | SPI Flash, I2C EEPROM, 커스텀 FPGA IP |

### 주요 목표와 달성 결과

- **목표**: 부팅 시간 30초 이내, 커스텀 IP 드라이버 정상 동작
- **결과**: 부팅 28초 달성, 모든 주변장치 정상 동작 확인
- **도전과제**: BSP 패키지 미지원 보드 → Yocto 레이어 커스터마이징으로 해결

### 기술 결정 사항

1. **Device Tree 구조**: 보드별 오버레이(overlay) 방식 채택
   - 이유: 하드웨어 변경 시 커널 재컴파일 없이 DTB만 교체 가능
2. **부트로더**: U-Boot 커스터마이징으로 빠른 부팅 시퀀스 구현
3. **드라이버 모델**: 커스텀 IP는 platform driver + device tree 바인딩으로 구현

### 교훈

- PetaLinux 버전과 Vivado 버전은 반드시 일치시켜야 한다 (버전 불일치 시 BSP 빌드 실패)
- Device Tree 노드 작성 시 `compatible` 문자열 매칭 규칙을 커널 소스에서 먼저 확인해야 한다

---

## 3. RTOS 기반 MCU 제어 시스템

### 개요

ARM Cortex-M 계열 MCU에 [[RTOS]](FreeRTOS)를 적용하여 다중 센서 데이터를 실시간으로 수집·처리·통신하는 [[Bare Metal]] 대비 구조적 시스템을 구현한 프로젝트.

| 항목 | 내용 |
|------|------|
| 완료 시기 | 2023년 상반기 |
| MCU | STM32H743 (ARM Cortex-M7) |
| RTOS | FreeRTOS v10 |
| 통신 | CAN, UART, SPI |
| 개발 도구 | STM32CubeIDE, Ozone (JTAG 디버거) |

### 주요 목표와 달성 결과

- **목표**: 10개 태스크 동시 실행, 태스크 응답 시간 < 1ms
- **결과**: 최악 케이스 응답 시간 800μs 달성
- **도전과제**: 태스크 간 우선순위 역전(Priority Inversion) 문제 → 뮤텍스 + 우선순위 상속으로 해결

### 기술 결정 사항

1. **태스크 설계**: 기능별 단일 책임 원칙 적용 (센서 태스크 / 통신 태스크 / 모니터 태스크 분리)
2. **메모리 관리**: Heap_4 사용 + 정적 할당 혼용으로 단편화 최소화
3. **인터럽트 전략**: ISR에서는 큐 삽입만 수행, 실제 처리는 태스크로 위임

### 교훈

- FreeRTOS에서 ISR과 일반 태스크 API는 다르다 (`xQueueSendFromISR` vs `xQueueSend`) — 혼용 시 하드폴트 발생
- 스택 크기 산정은 항상 보수적으로 잡고, `uxTaskGetStackHighWaterMark()`로 실측 후 조정

---

## 4. LLM 기반 코드 리뷰 자동화 파이프라인

### 개요

GitHub Actions + [[Claude Code]] API를 활용해 PR 생성 시 자동으로 코드 리뷰를 수행하고 인라인 코멘트를 달아주는 CI 파이프라인 구축 프로젝트.

| 항목 | 내용 |
|------|------|
| 완료 시기 | 2024년 하반기 |
| 기술 스택 | GitHub Actions, Claude API, Python |
| 리뷰 범위 | 버그 탐지, 보안 이슈, 코드 품질, 테스트 커버리지 |

### 주요 목표와 달성 결과

- **목표**: PR당 평균 리뷰 시간 70% 단축
- **결과**: 자동 리뷰가 수동 리뷰 이슈의 약 65% 선행 탐지
- **도전과제**: 컨텍스트 길이 제한 → 파일 단위 청크 분할로 해결

### 기술 결정 사항

1. **[[Prompt Engineering]]**: 시스템 프롬프트에 코드 리뷰 체크리스트 임베드
2. **모델 선택**: [[LLM]] 비용 대비 품질 — Claude Sonnet 채택 (Opus 대비 비용 5분의 1, 품질 85% 수준)
3. **출력 파싱**: JSON 구조화 출력으로 GitHub API 코멘트 자동 게시

### 교훈

- LLM 리뷰는 논리적 버그·보안 이슈에 강하지만 도메인 특화 컨텍스트(하드웨어 제약, 비즈니스 규칙)는 별도 주입이 필요하다
- [[RAG]] 방식으로 코드베이스 문서를 컨텍스트에 추가하면 리뷰 품질이 크게 향상된다

---

## 프로젝트 아카이브 규칙

- 프로젝트 완료 후 **2주 이내** 이 노트에 기록
- 기술 결정 사항은 **결정 이유**와 함께 반드시 기록 (무엇을 했는가 < 왜 그렇게 했는가)
- 실패한 접근법도 동일하게 기록 — 이후 동일 실수 방지
- 교훈은 [[Lessons Learned]]로 자동 연결
