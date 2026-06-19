---
title: PL-PS Architecture
tags:
  - FPGA
  - Zynq
  - PL
  - PS
  - 이종통합
  - SoC설계
  - Xilinx
draft: false
---

# PL-PS Architecture

> Zynq 계열 SoC의 핵심 설계 철학 — ARM 프로세서 서브시스템(PS)과 FPGA 패브릭(PL)을 단일 칩 위에 통합하고 고속 AXI 버스로 연결해 소프트웨어의 유연성과 하드웨어의 병렬성을 동시에 활용한다.

관련 개념: [[Zynq MPSoC]] · [[AXI Interface]] · [[DDR]] · [[Memory Map]] · [[DMA]] · [[Interrupt System]] · [[Device Tree]]

---

## 1. PL과 PS의 역할 분리

| 영역 | 정식 명칭 | 핵심 구성요소 | 주요 역할 |
|------|---------|------------|---------|
| **PS** | Processing System | ARM Cortex-A53/R5, DDR 컨트롤러, 주변장치 | 운영체제, 제어 알고리즘, 통신 스택 |
| **PL** | Programmable Logic | LUT, BRAM, DSP, 트랜시버 | 실시간 신호 처리, 프로토콜 구현, 병렬 가속 |

PS는 범용 연산에, PL은 반복적·시간 결정적 작업에 적합하다. 두 영역이 협력할 때 순수 MCU나 순수 FPGA 설계가 달성하기 어려운 성능을 낸다.

---

## 2. 인터커넥트 포트 구성

PS와 PL 사이의 데이터 경로는 목적에 따라 여러 [[AXI Interface|AXI]] 포트로 구분된다.

### PS가 마스터인 포트 (PS → PL)

| 포트 | 폭 | 수량 | 용도 |
|------|-----|------|------|
| **AXI GP** (General Purpose) | 32 / 128 비트 | 4 (GP0~GP3) | PL IP 레지스터 읽기/쓰기, 제어 채널 |

GP 포트는 대역폭이 낮지만 지연이 짧아 소량의 레지스터 I/O에 적합하다. 32비트 GP0/GP1(ZCU102 기준)은 구형 Zynq-7000 호환 포트, 128비트 GP2/GP3은 MPSoC 신규 포트다.

### PL이 마스터인 포트 (PL → PS)

| 포트 | 폭 | 수량 | 용도 |
|------|-----|------|------|
| **AXI HP** (High Performance) | 128 비트 | 4 (HP0~HP3) | PL → PS [[DDR|DDR]] 고속 DMA |
| **AXI HPC** (High Perf. Coherency) | 128 비트 | 2 (HPC0, HPC1) | 캐시 일관성 포함 DDR 접근 |
| **AXI ACP** (Accelerator Coherency Port) | 128 비트 | 1 | PS L2 캐시 경유 접근 |
| **AXI ACE** (AXI Coherency Extensions) | 128 비트 | 1 | 완전한 캐시 코히런시 |

**HP 포트**는 가장 흔히 쓰인다. [[DMA]] 컨트롤러(AXI DMA IP)가 PL 내에서 HP 포트를 통해 PS DDR에 데이터를 읽고 쓴다.

---

## 3. 인터럽트 연결

PL에서 발생한 이벤트를 PS에 알리는 경로:

| 방향 | 신호 | 수량 | 설명 |
|------|------|------|------|
| PL → PS | PL_PS_IRQ | 16개 | PL IP에서 PS GIC-400으로 인터럽트 전달 |
| PS → PL | PS_PL_FCLK | 4개 | PS 생성 클록을 PL로 공급 |
| PS → PL | PS_RESETN | - | PS가 PL 리셋 신호 제어 |

[[Interrupt System]] GIC(Generic Interrupt Controller)는 PL_PS_IRQ[15:0]을 SPI(Shared Peripheral Interrupt) 번호로 매핑한다. [[Device Tree]]에서:

```dts
interrupts = <0 89 4>;
/* 0: SPI, 89: IRQ 번호(89+32=121 GIC), 4: 에지 트리거 */
```

---

## 4. 클록 공급

PL의 모든 클록은 PS가 PL에 공급하거나, PL 내 MMCM/PLL이 별도로 생성한다.

| 클록 소스 | 신호명 | 최대 주파수 | 설명 |
|---------|-------|----------|------|
| PS PLL → PL | FCLK_CLK0 ~ FCLK_CLK3 | 250 MHz | PS에서 설정·공급하는 PL 클록 |
| MMCM (PL 내부) | clk_out* | 구현 의존 | PL 내에서 FCLK를 입력으로 체배/분주 |
| GTH/GTY 리커버리 | rx_clk | 라인 속도 의존 | 직렬 트랜시버 수신 클록 |

[[Vivado]] 블록 디자인에서 `Clocking Wizard` IP로 FCLK를 입력 받아 원하는 주파수를 생성하는 것이 표준 패턴이다.

---

## 5. 리셋 관리

PL은 PS 없이 독립 리셋이 불가능하다. PS가 PL 리셋을 제어하는 구조:

```
PS Boot → PL_RESETN 유지 LOW (PL 리셋 상태)
  → FSBL에서 비트스트림 다운로드 완료
  → PL_RESETN HIGH (PL 동작 시작)
```

[[Vivado]] 블록 디자인의 `Processor System Reset` IP가 클록·리셋·인에이블 시퀀싱을 자동으로 처리한다. PL IP들은 이 IP의 `peripheral_aresetn`에 연결해야 안전한 리셋이 보장된다.

---

## 6. 비트스트림 로드

PL이 동작하려면 **비트스트림(.bit 또는 .bin)**을 FPGA 패브릭에 로드해야 한다.

| 로드 방법 | 설명 |
|---------|------|
| **FSBL에서 자동 로드** | BOOT.BIN에 비트스트림 포함, 부팅 시 자동 로드 |
| **Linux에서 런타임 로드** | `/sys/class/fpga_manager/` 를 통해 동적 부분 재구성 |
| **JTAG** | [[Vivado]] Hardware Manager에서 직접 다운로드 (개발 시) |

[[PetaLinux]] 환경에서 런타임 비트스트림 로드:

```bash
# FPGA Manager를 통한 전체 비트스트림 로드
echo 0 > /sys/class/fpga_manager/fpga0/flags
cp design.bin /lib/firmware/
echo design.bin > /sys/class/fpga_manager/fpga0/firmware
```

---

## 7. 전형적인 설계 패턴

### 패턴 A: 제어 레지스터 + DMA 전송

가장 흔한 패턴. CPU가 GP 포트로 PL IP를 제어하고, 대용량 데이터는 DMA로 처리한다.

```
[APU Linux]
   |
   | AXI GP0 (제어)
   ↓
[PL AXI4-Lite 슬레이브]  ← 시작/중지 레지스터, 상태 레지스터
   |
   | 처리 완료 → PL_PS_IRQ (인터럽트)
   ↓
[APU Linux IRQ 핸들러]
   |
   | AXI DMA (HP0)
   ↓
[PS DDR ← 결과 데이터 저장]
```

### 패턴 B: 스트리밍 파이프라인

입력 소스 → AXI-Stream 체인 → AXI DMA → DDR 구조.

```
[ADC / 카메라 / 이더넷]
   |
   | AXI4-Stream
   ↓
[PL 신호처리 IP 체인]
   |
   | AXI4-Stream
   ↓
[AXI DMA (S2MM)]
   |
   | AXI HP1
   ↓
[PS DDR 버퍼]
   |
   | Linux read() / DMA-BUF
   ↓
[유저 애플리케이션]
```

### 패턴 C: 오프로드 가속기

CPU 부하가 높은 연산(FFT, 행렬 연산, 암호화)을 PL로 오프로드.

```
[APU]  데이터 → DDR (DMA flush)
         ↓ 레지스터 트리거 (GP 포트)
[PL 가속기]  DDR에서 데이터 읽기 (HP 포트)
              연산 수행 (병렬, 파이프라인)
              결과 DDR 쓰기 (HP 포트)
              완료 인터럽트 (PL_PS_IRQ)
         ↑
[APU]  결과 DDR에서 읽기
```

---

## 8. 부분 재구성 (Partial Reconfiguration)

Zynq UltraScale+는 시스템이 동작 중에 PL의 **일부 영역만 새 비트스트림으로 교체**하는 부분 재구성을 지원한다.

- **정적 영역**: 항상 유지되는 기본 로직 (AXI 인터커넥트, DMA 등)
- **동적 영역 (Reconfigurable Partition)**: 런타임에 교체 가능한 IP 블록

활용 사례: OFDM 변조/복조, 다중 프로토콜 지원 장비, 암호화 알고리즘 교체.

---

## 9. 성능 병목 분석

PS-PL 시스템에서 성능 저하의 주요 원인:

| 병목 요인 | 증상 | 대응 |
|---------|------|------|
| GP 포트 대역폭 부족 | 레지스터 폴링 속도 저하 | 인터럽트 방식으로 전환 |
| HP 포트 경합 | DMA 처리량 저하 | HP 포트 분산 배분 |
| DDR 대역폭 포화 | 다수 DMA 동시 활성 시 지연 | 우선순위 QoS 설정 |
| PL 클록 주파수 제한 | 타이밍 위반 | 파이프라인 단계 추가, 레지스터 삽입 |
| 캐시 flush/invalidate 오버헤드 | SW 처리 지연 | Non-Cacheable 버퍼 또는 HPC 포트 활용 |

---

## 10. 개발 흐름 요약

```
1. 시스템 아키텍처 설계
   - PS/PL 역할 분리, AXI 포트 선택

2. Vivado 블록 디자인
   - Zynq MPSoC IP 추가, FCLK 설정
   - 커스텀 IP 배치, AXI 연결
   - Memory Map 주소 할당

3. 합성 & 구현 & 비트스트림 생성
   - 타이밍 클로저 확인

4. 하드웨어 Export (XSA)
   - Vitis / PetaLinux로 전달

5. 소프트웨어 개발
   - Bare Metal: xparameters.h 기반 드라이버
   - Linux: Device Tree + 커널 드라이버 작성

6. 통합 테스트
   - JTAG 디버깅, ILA 트리거 (Hardware Debug)
   - Linux perf / DMA 처리량 측정
```

---

## 참고

- [[Zynq MPSoC]] — PL-PS 아키텍처의 실제 구현체 (A53, R5, PL 패브릭)
- [[AXI Interface]] — GP/HP/ACP 포트의 프로토콜 상세
- [[DDR]] — HP 포트를 통한 PS DDR 접근 방법
- [[Memory Map]] — GP 포트 슬레이브 주소 배치
- [[DMA]] — AXI DMA IP를 통한 HP 포트 활용
- [[Interrupt System]] — PL_PS_IRQ 연결 및 GIC 설정
- [[Device Tree]] — PL IP를 Linux에 노출하는 방법
- [[PetaLinux]] — 비트스트림 포함 부팅 이미지 빌드
- [[Hardware Debug]] — ILA·VIO를 통한 PL-PS 경계 디버깅
