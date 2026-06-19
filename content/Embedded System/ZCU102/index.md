---
title: ZCU102
tags:
  - Embedded
  - Board
  - Xilinx
  - ZynqMPSoC
  - EvaluationKit
draft: false
---

# ZCU102

> Xilinx(AMD)의 Zynq UltraScale+ MPSoC 공식 평가 보드 — ARM + FPGA 통합 개발의 표준 플랫폼.

관련 개념: [[Zynq MPSoC]] · [[PetaLinux]] · [[FPGA]] · [[ARM]] · [[RTOS]] · [[Embedded Linux]]

---

## 1. 개요

**ZCU102(Zynq UltraScale+ MPSoC ZCU102 Evaluation Kit)**는 Xilinx(현 AMD)가 출시한 공식 평가 보드다. [[Zynq MPSoC]] XCZU9EG 디바이스를 탑재하며, 산업용 AI·비전·통신 분야 프로토타이핑의 레퍼런스 플랫폼으로 널리 사용된다.

- 파트 번호: EK-U1-ZCU102-G
- 디바이스: Xilinx XCZU9EG-2FFVB1156E (Zynq UltraScale+ MPSoC)
- 공식 문서: UG1182 (ZCU102 Evaluation Board User Guide)

---

## 2. 핵심 사양

### 2.1 프로세서 시스템 (PS)

| 구성요소 | 사양 |
|---------|------|
| APU | Quad-core ARM Cortex-A53, 최대 1.5 GHz |
| RPU | Dual-core ARM Cortex-R5F, 최대 600 MHz |
| GPU | Mali-400 MP2 |
| 보안 | ARM TrustZone, AES/RSA/SHA 하드웨어 엔진 |

자세한 프로세서 구조는 [[Zynq MPSoC]] 참고.

### 2.2 FPGA 패브릭 (PL)

| 항목 | XCZU9EG 사양 |
|------|-------------|
| LUT | 274,080 |
| Flip-Flop | 548,160 |
| Block RAM | 912 개 (36Kb) |
| DSP Slice | 2,520 |
| GTH Transceiver (16.3 Gbps) | 4 |
| GTY Transceiver (32.75 Gbps) | 16 |

### 2.3 메모리

| 종류 | 용량 |
|------|------|
| PS DDR4 SDRAM | 4 GB (ECC 지원) |
| PL DDR4 SDRAM | 512 MB |
| QSPI Flash | 64 MB |
| SD/MicroSD | Micro SD 슬롯 (eMMC 선택) |

---

## 3. 주요 인터페이스

### 3.1 고속 인터페이스

| 인터페이스 | 수량 | 최대 속도 | 용도 |
|-----------|------|----------|------|
| DisplayPort 1.2 | 1 | 4K30fps | 영상 출력 |
| USB 3.0 | 2 | 5 Gbps | 호스트/디바이스 |
| GEM (GigE) | 4 포트 | 1 Gbps | 네트워크 |
| SATA | 2 | 6 Gbps | 스토리지 |
| PCIe Gen2 x4 | 1 | - | 확장 카드 |
| GTH/GTY | 최대 20 | 32.75 Gbps | 고속 시리얼 |

### 3.2 저속/범용 인터페이스

- **UART**: USB-UART 변환 4채널 (FTDI, `/dev/ttyUSB0~3`)
- **JTAG**: FTDI 기반 USB JTAG (hw_server 연결)
- **I2C**: 보드 관리 컨트롤러, 전원 IC 접근
- **GPIO**: FMC(FPGA Mezzanine Card) 확장 커넥터 2개 (HPC + LPC)
- **SFP+**: 광 모듈 슬롯 2개 (GTH 연결)

---

## 4. 부팅 모드

ZCU102는 보드의 SW6 DIP 스위치로 부팅 소스를 선택한다:

| 모드 | SW6 설정 | 용도 |
|------|---------|------|
| JTAG | 0000 | 디버깅, 메모리 직접 로드 |
| QSPI32 | 0010 | Flash에서 부팅 |
| SD카드 | 1110 | SD에서 부팅 (개발 시 가장 많이 사용) |
| eMMC | 0110 | eMMC에서 부팅 |

**개발 단계**에서는 SD 카드 부팅이 표준 — [[PetaLinux]] 빌드 결과물을 SD에 복사 후 부팅.

---

## 5. 개발 환경 구성

### 5.1 필수 소프트웨어

| 도구 | 역할 |
|------|------|
| Vivado | PL 비트스트림 설계·합성 |
| Vitis (구 SDK) | 임베디드 SW 개발, [[Bare Metal]] / [[RTOS]] |
| [[PetaLinux]] | 임베디드 Linux 빌드 |
| hw_server | JTAG 디버깅 서버 |

### 5.2 시리얼 콘솔 연결

```bash
# 4개 USB-UART 포트 중 첫 번째가 PS UART0 (Linux 콘솔)
screen /dev/ttyUSB0 115200

# 또는 minicom
minicom -D /dev/ttyUSB0 -b 115200
```

### 5.3 JTAG 디버깅

```bash
# Xilinx hw_server 실행 (백그라운드)
hw_server &

# Vitis에서 접속 또는 xsct 커맨드라인
xsct% connect
xsct% targets  # 연결된 코어 목록 확인
```

---

## 6. SD 카드 파티션 구조

[[PetaLinux]] 빌드 결과를 SD 카드에 배포하는 표준 구조:

| 파티션 | 파일시스템 | 내용 |
|-------|-----------|------|
| 파티션 1 (FAT32) | FAT32 | BOOT.BIN (FSBL+PMU+비트스트림+U-Boot), image.ub (커널+DTB) |
| 파티션 2 (EXT4) | EXT4 | rootfs (루트 파일시스템) |

```
SD 카드 파티션 1 (FAT32):
  ├── BOOT.BIN        ← FSBL + PMU Firmware + Bitstream + U-Boot
  ├── image.ub        ← FIT Image (Linux Kernel + DTB)
  └── boot.scr        ← U-Boot 부팅 스크립트

SD 카드 파티션 2 (EXT4):
  └── rootfs/         ← 전체 Linux 루트 파일시스템
```

---

## 7. 전원 및 열 관리

- **전원**: 12V DC 잭 (ATX 커넥터 아님)
- **소비 전력**: 전형적으로 25~40W (PL 활용도에 따라 변동)
- **열 방출**: 히트싱크 + 팬 기본 장착 (중·대형 설계 시 추가 냉각 고려)
- **PMBUS**: 전력 모니터링 IC (INA226)로 각 레일별 전압·전류 측정 가능

---

## 8. FMC 확장

두 개의 FMC 커넥터로 딸보드(Daughterboard) 확장:

- **FMC HPC (High Pin Count)**: GTH 트랜시버 포함, 고속 ADC/DAC 보드 연결
- **FMC LPC (Low Pin Count)**: 범용 확장, 카메라·통신 모듈

주요 FMC 보드 예시:
- **FMC-IMAGEON**: HDMI 입출력 + 카메라 (영상 처리)
- **AD-FMCOMMS3**: RF 트랜시버 (SDR 개발)
- **FMC-PMODS**: PMOD 인터페이스 4개

---

## 9. 주요 활용 사례

- **[[PetaLinux]] 개발**: Yocto 기반 임베디드 Linux 빌드·배포
- **이종 멀티프로세싱**: A53(Linux) + R5([[RTOS]]) 동시 실행 (OpenAMP)
- **영상 처리 파이프라인**: 카메라 → [[FPGA]] PL → DisplayPort 출력
- **AI 추론**: DPU(Deep Processing Unit) IP를 PL에 배포 → ARM에서 Vitis AI 실행
- **고속 통신**: GTY 트랜시버 기반 100GbE / PCIe 프로토타입

---

## 참고

- [[Zynq MPSoC]] — ZCU102에 탑재된 SoC 상세 구조
- [[PetaLinux]] — ZCU102에서 실행하는 Linux 빌드 환경
- [[FPGA]] — ZCU102 PL 패브릭 활용 (임베디드 관점)
- [[ARM]] — ZCU102 A53 / R5 프로세서 구조
- [[RTOS]] — R5에서 실행되는 실시간 OS
- [[Embedded Linux]] — A53에서 실행되는 Linux
- [[Device Tree]] — ZCU102 하드웨어를 Linux에 기술하는 방법
- [[Bare Metal]] — Vitis SDK로 R5 베어메탈 개발
