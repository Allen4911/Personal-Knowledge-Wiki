---
title: FPGA (임베디드 시스템)
tags:
  - Embedded
  - FPGA
  - PL
  - HardwareAcceleration
  - ZynqMPSoC
draft: false
---

# FPGA (임베디드 시스템)

> 소프트웨어가 달리는 프로세서 옆에 붙은 재구성 가능한 하드웨어 — 임베디드 시스템에서 FPGA는 '가속기'이자 '맞춤형 주변장치'다.

관련 개념: [[Zynq MPSoC]] · [[ZCU102]] · [[ARM]] · [[DMA]] · [[PetaLinux]] · [[Device Tree]]

> **이 노트의 관점**: 임베디드 소프트웨어 개발자가 FPGA를 활용하는 시스템 통합 관점. 순수 RTL 설계·합성·타이밍 분석은 `FPGA & Hardware` 섹션을 참고.

---

## 1. 임베디드 시스템에서 FPGA의 역할

일반 임베디드 시스템(MCU + 센서)과 달리 **FPGA를 포함한 시스템**은 두 영역이 협력한다:

- **PS(Processing System)**: ARM 프로세서 — 운영체제, 애플리케이션, 통신 프로토콜
- **PL(Programmable Logic)**: FPGA 패브릭 — 커스텀 하드웨어 가속, 인터페이스 구현, 신호 처리

이 구조가 가장 잘 구현된 제품이 Xilinx(AMD)의 [[Zynq MPSoC]]다 — 동일 칩 위에 PS와 PL이 고속 인터커넥트로 연결된다.

---

## 2. FPGA를 임베디드에 쓰는 이유

### 2.1 하드웨어 가속

소프트웨어(ARM CPU)로 처리하기엔 너무 느린 연산을 FPGA로 오프로드:

| 사례 | CPU 한계 | FPGA 가속 효과 |
|------|---------|--------------|
| 영상 처리 (1080p 60fps) | 단일 코어 불가 | 파이프라인 병렬화로 실시간 처리 |
| FFT / 고속 신호 처리 | 수십 ms | 수 µs (고정 레이턴시) |
| 암호화 (AES/RSA) | SW 병목 | 전용 하드웨어 10~100x 가속 |
| 레이더·LiDAR 포인트클라우드 | 실시간 불가 | HLS IP로 파이프라인 구현 |

### 2.2 맞춤형 인터페이스

표준 MCU에 없는 인터페이스를 FPGA로 구현:
- 고속 ADC/DAC 직결 (JESD204B, LVDS)
- 독점 산업 프로토콜 (EtherCAT 슬레이브, PROFINET RT)
- 다수 GPIO를 정밀 타이밍으로 제어 (PWM 수백 채널)

### 2.3 결정론적(Deterministic) 동작

[[RTOS]]도 수 µs의 지터가 있지만, FPGA 로직은 **클록 사이클 단위 정밀도**로 동작. 실시간 제어 루프에서 결정론성이 중요한 경우 FPGA가 필수.

---

## 3. PS-PL 통합 구조

### 3.1 인터커넥트 계층

[[Zynq MPSoC]]에서 PS와 PL은 **AXI(Advanced eXtensible Interface)** 버스로 연결된다:

| AXI 인터페이스 | 방향 | 용도 |
|-------------|------|------|
| AXI GP (General Purpose) | PS→PL | PS가 PL 레지스터 읽기/쓰기 |
| AXI HP (High Performance) | PL→PS DDR | PL이 시스템 메모리 직접 접근 |
| AXI ACP (Accelerator Coherency Port) | PL→PS 캐시 | 캐시 일관성 유지하며 접근 |
| AXI ACE | 양방향 | 완전 캐시 일관성 |

### 3.2 메모리 맵

PS 소프트웨어가 PL IP 블록의 레지스터에 접근하는 방식:
1. Vivado에서 IP 블록에 베이스 주소 할당 (예: `0xA000_0000`)
2. PL은 AXI Slave 인터페이스로 해당 주소에 응답
3. PS(Linux/RTOS)에서 `mmap()` 또는 `/dev/mem`으로 직접 접근
4. [[Device Tree]]에 `reg` 속성으로 주소·크기 선언

---

## 4. 임베디드 개발자의 FPGA 워크플로

순수 RTL 엔지니어와 달리, 임베디드 개발자는 **기존 IP 활용 + 통합 + 드라이버 작성**에 집중한다.

```
1. Vivado Block Design
   - Xilinx IP 추가 (DMA, AXI GPIO, AXI UART 등)
   - PS-PL 포트 연결
   - 주소 할당 및 비트스트림 생성

2. PetaLinux / SDK
   - [[Device Tree]]에 IP 노드 추가
   - 커널 드라이버 작성 또는 기존 드라이버 활성화
   - 사용자 공간 애플리케이션 작성

3. 검증
   - Logic Analyzer (ILA) 또는 JTAG 디버깅
   - [[DMA]] 전송 성능 측정
```

---

## 5. DMA를 통한 PS-PL 데이터 전송

[[DMA]]는 PS-PL 간 대용량 데이터 이동의 핵심이다:

- **AXI DMA IP**: PS 메모리 ↔ PL 스트림(AXI-Stream) 간 DMA
- **CDMA (Central DMA)**: PS 메모리 내부 영역 간 고속 복사
- Linux에서는 `xilinx_dma` 드라이버가 `/dev/dma-proxy`로 노출

캐시 일관성 주의: [[ARM]] A53의 캐시와 PL이 접근하는 DDR 사이에서 `cache_flush / invalidate` 필수.

---

## 6. HLS (High-Level Synthesis)

C/C++ 코드를 RTL로 변환하는 도구 — 임베디드 개발자가 FPGA 로직을 설계하는 현실적인 진입점.

- **Vitis HLS** (구 Vivado HLS): Xilinx 공식 툴
- C 함수 → AXI4-Lite 슬레이브 / AXI4-Stream 인터페이스 자동 생성
- 반복문 언롤(Unroll), 파이프라인(Pipeline) pragma로 성능 조절
- 순수 RTL(Verilog/VHDL) 대비 개발 속도 3~5x 향상, 성능은 15~30% 손실

---

## 7. 이 섹션과 FPGA & Hardware 섹션의 차이

| 관점 | 이 노트 (Embedded System/FPGA) | FPGA & Hardware 섹션 |
|------|-------------------------------|---------------------|
| 주요 독자 | 임베디드 SW 개발자 | RTL/하드웨어 엔지니어 |
| 핵심 관심사 | PS-PL 통합, 드라이버, DMA | RTL 설계, 타이밍, 합성 |
| 도구 | Vitis, PetaLinux, SDK | Vivado, ModelSim, VHDL/Verilog |
| 언어 | C/C++, Python (HLS 포함) | VHDL, Verilog |
| 검증 | 시스템 레벨 (실제 보드) | 시뮬레이션 + 파형 분석 |

두 관점은 교차한다 — AXI 버스 설계는 `FPGA & Hardware`에서 다루고, 이 노트는 그 AXI 버스를 **소프트웨어에서 활용하는 방법**에 집중한다.

---

## 8. 주요 Xilinx IP 블록 (임베디드 관점)

| IP 이름 | 기능 | 임베디드 활용 |
|---------|------|--------------|
| AXI GPIO | 범용 I/O | LED, 버튼, 간단한 제어 신호 |
| AXI UART Lite | 직렬 통신 | 디버그 콘솔, 외부 MCU 통신 |
| AXI DMA | 스트림 DMA | 영상 데이터, 대용량 전송 |
| AXI Timer | 하드웨어 타이머 | 정밀 타이밍, PWM |
| AXI Interrupt Controller | 인터럽트 집계 | PL 이벤트 → PS 인터럽트 전달 |
| Video DMA (VDMA) | 영상 프레임 DMA | 카메라, 디스플레이 파이프라인 |

---

## 참고

- [[Zynq MPSoC]] — FPGA(PL)와 ARM(PS)이 통합된 SoC
- [[ZCU102]] — Zynq MPSoC 기반 FPGA 개발 보드
- [[ARM]] — FPGA와 연동하는 프로세서 (AXI 마스터)
- [[DMA]] — PS-PL 간 데이터 전송 핵심 메커니즘
- [[PetaLinux]] — FPGA 드라이버를 포함한 Linux 빌드
- [[Device Tree]] — PL IP 블록을 Linux에 등록하는 방법
