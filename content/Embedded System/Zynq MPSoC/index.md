---
title: Zynq MPSoC
tags:
  - Embedded
  - SoC
  - Xilinx
  - ARM
  - FPGA
  - ZynqMPSoC
draft: false
---

# Zynq MPSoC

> 하나의 칩 위에 ARM 쿼드코어 + 실시간 듀얼코어 + FPGA 패브릭 + GPU — Xilinx가 설계한 이종 집적 SoC의 정점.

관련 개념: [[ARM]] · [[FPGA]] · [[RTOS]] · [[PetaLinux]] · [[ZCU102]] · [[Embedded Linux]] · [[Device Tree]]

---

## 1. 정의 및 배경

**Zynq UltraScale+ MPSoC(Multi-Processor SoC)**는 AMD(구 Xilinx)가 설계한 이종(Heterogeneous) SoC다. 2015년 출시, UltraScale+ 공정(16nm FinFET+) 기반.

이전 세대 Zynq-7000(ARM Cortex-A9 + 28nm)의 후계로, 다음을 단일 패키지에 통합:
- **APU**: Application Processing Unit (ARM Cortex-A53 쿼드)
- **RPU**: Real-time Processing Unit (ARM Cortex-R5F 듀얼)
- **PL**: Programmable Logic (FPGA 패브릭, UltraScale+ 아키텍처)
- **GPU**: Mali-400 MP2
- **PMU**: Platform Management Unit (MicroBlaze 기반)

---

## 2. 아키텍처 전체 구조

### 2.1 처리 서브시스템 (PS)

#### APU — Application Processing Unit
- ARM Cortex-A53 × 4 (AArch64, 최대 1.5 GHz)
- L1 캐시: I-cache 32KB + D-cache 32KB / 코어
- L2 캐시: 1 MB (공유)
- ARMv8-A 아키텍처: EL0~EL3 예외 레벨, TrustZone 지원
- [[PetaLinux]] / [[Embedded Linux]] 실행 대상

#### RPU — Real-time Processing Unit
- ARM Cortex-R5F × 2 (AArch32, 최대 600 MHz)
- 락스텝(Lockstep) 모드: 두 코어가 동일 코드를 실행하며 출력 비교 → 기능 안전(IEC 61508 SIL-3)
- 분리(Split) 모드: 각 코어 독립 실행 (FreeRTOS 등 [[RTOS]] 실행)
- TCM(Tightly Coupled Memory): 256KB ATCM + 256KB BTCM / 코어 (결정론적 접근)

#### GPU
- Mali-400 MP2 (OpenGL ES 2.0 / OpenCL 1.1)
- 디스플레이 파이프라인과 연동 (DisplayPort 출력)

#### PMU — Platform Management Unit
- MicroBlaze 소프트코어 기반 전용 마이크로컨트롤러
- 전원 시퀀싱, 클록 관리, 보안 부팅 감시
- FSBL(First Stage Boot Loader) 이전에 PMU 펌웨어 실행

### 2.2 프로그래머블 로직 (PL)

UltraScale+ FPGA 패브릭 — 제품군별 크기 차이:

| 제품군 | LUT | BRAM | DSP | 트랜시버 |
|--------|-----|------|-----|---------|
| ZU2EG | 103K | 144 | 360 | GTH 없음 |
| ZU7EV | 504K | 912 | 1,728 | GTH 16 |
| ZU9EG ([[ZCU102]]) | 600K | 1,824 | 2,520 | GTH 4 + GTY 16 |
| ZU19EG | 1,143K | 3,168 | 4,272 | GTY 44 |

---

## 3. PS-PL 인터커넥트

PS와 PL은 고속 AXI 버스로 연결된다 — 이것이 Zynq의 핵심 혁신:

### 3.1 AXI 포트 구성

| 포트 | 대역폭 | 방향 | 특징 |
|------|--------|------|------|
| AXI GP0/GP1 (32비트) | 낮음 | PS Master → PL Slave | 레지스터 읽기/쓰기 |
| AXI GP2/GP3 (128비트) | 중간 | PS Master → PL Slave | UltraScale+ 신규 |
| AXI HP0~HP3 (128비트) | 높음 | PL Master → PS DDR | DMA, 대용량 전송 |
| AXI ACP (128비트) | 높음 | PL Master → PS Cache | 캐시 일관성 |
| AXI ACE (128비트) | 높음 | PL Master ↔ PS Cache | 완전 캐시 코히런시 |

### 3.2 인터럽트 연결

PL에서 발생한 인터럽트 → PS GIC로 전달:
- PL to PS 인터럽트: 16개 (PL_PS_IRQ[15:0])
- [[Interrupt System]] 항목에서 GIC(Generic Interrupt Controller) 상세 설명

---

## 4. 메모리 서브시스템

### 4.1 메모리 컨트롤러

| 인터페이스 | 채널 | 최대 용량 |
|-----------|------|---------|
| PS DDR4 / LPDDR4 | 72비트 (ECC 포함) | 16 GB |
| PL DDR4 | 별도 컨트롤러 | 최대 32 GB |
| OCM (On-Chip Memory) | - | 256 KB |
| QSPI Flash | - | 256 MB |

### 4.2 메모리 맵 (기본)

| 주소 범위 | 크기 | 용도 |
|---------|------|------|
| 0x0000_0000 | 256 KB | OCM (부팅 초기) |
| 0x0010_0000 | - | 예약 |
| 0x8000_0000 | 2 GB | DDR Low (PS) |
| 0xA000_0000 | - | PL AXI GP 기본 |
| 0xC000_0000 | 1 GB | PCIe |
| 0x0800_0000_0000 | 32 GB | DDR High |

---

## 5. 부팅 시퀀스

Zynq MPSoC의 부팅은 여러 단계를 거친다:

```
전원 ON
  → PMU(Platform Management Unit) ROM 실행
      - 전원·클록 초기화
      - 보안 상태 확인
      - PMU 펌웨어 로드·실행
  → CSU(Configuration Security Unit) BootROM 실행
      - 부팅 디바이스 선택 (JTAG / QSPI / SD)
      - FSBL 이미지 검증 (선택적 RSA/AES)
      - FSBL을 OCM에 로드
  → FSBL(First Stage Boot Loader) 실행 (Cortex-A53 EL3)
      - PL 비트스트림 로드 (선택적)
      - U-Boot 로드
  → U-Boot 실행 (EL2/EL1)
      - 환경 변수 로드
      - 커널 이미지(image.ub) 로드
      - DTB([[Device Tree]]) 전달
  → Linux Kernel 실행 (EL1)
      - [[Embedded Linux]] / [[PetaLinux]] 환경 초기화
```

**BOOT.BIN** 파일이 PMU 펌웨어, FSBL, 비트스트림, U-Boot를 하나로 패키징한 파일.

---

## 6. 보안 기능

- **TrustZone**: [[ARM]] ARMv8 TrustZone → Secure World / Non-Secure World 분리
- **CSU**: 부팅 이미지 RSA 서명 검증 + AES-256 복호화
- **eFUSE**: 디바이스 고유 키 저장 (1회 프로그래밍)
- **Tamper Detection**: 물리 공격 감지 시 보안 자산 자동 삭제

---

## 7. 이종 멀티프로세싱 (AMP)

APU(Linux)와 RPU(RTOS)가 동시에 실행되는 **AMP(Asymmetric Multi-Processing)** 구성:

### OpenAMP 프레임워크
- **remoteproc**: Linux에서 R5 코어를 원격으로 시작/중지/로드
- **RPMsg**: 공유 메모리 기반 가상 직렬 채널 (Linux ↔ FreeRTOS 메시지 교환)

```bash
# Linux(A53)에서 R5 FreeRTOS 펌웨어 로드 및 시작
echo image_rproc_0.elf > /sys/class/remoteproc/remoteproc0/firmware
echo start > /sys/class/remoteproc/remoteproc0/state
```

---

## 8. 제품군 분류

| 배리언트 | 특징 | 주요 용도 |
|---------|------|---------|
| EG (Evaluation GPU) | APU + RPU + PL + GPU | 영상·AI·범용 |
| EV (Evaluation Video) | EG + H.264/H.265 VCU | 비디오 코덱 |
| CG (Configuration GPU) | APU + GPU, PL 없음 | 저비용 멀티미디어 |
| DR (Data Router) | GTY 대용량 트랜시버 | 네트워크 장비 |

---

## 참고

- [[ZCU102]] — Zynq MPSoC(XCZU9EG) 탑재 공식 평가 보드
- [[ARM]] — A53(APU) / R5F(RPU) 프로세서 상세
- [[FPGA]] — PL 패브릭 임베디드 활용 관점
- [[RTOS]] — RPU에서 실행되는 FreeRTOS 구성
- [[PetaLinux]] — APU에서 실행할 Linux 빌드 환경
- [[Embedded Linux]] — A53 기반 Linux 운영체제
- [[Device Tree]] — Zynq MPSoC 하드웨어를 Linux에 기술
- [[Interrupt System]] — GIC 기반 인터럽트 라우팅
- [[DMA]] — HP 포트 기반 PS-PL 고속 데이터 전송
