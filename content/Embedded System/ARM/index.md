---
title: ARM
tags:
  - Embedded
  - Architecture
  - Processor
  - ARM
draft: false
---

# ARM

> 임베디드 세계의 사실상 표준 프로세서 아키텍처 — 저전력·고성능의 균형으로 MCU부터 서버까지 지배한다.

관련 개념: [[RTOS]] · [[Zynq MPSoC]] · [[Bare Metal]] · [[Interrupt System]] · [[Embedded Linux]]

---

## 1. 정의 및 개념

**ARM(Advanced RISC Machine)**은 영국 Arm Ltd.가 설계한 RISC 기반 프로세서 아키텍처다. 직접 칩을 제조하지 않고 **IP(지적재산권) 라이선스** 모델로 반도체 회사에 설계를 공급한다.

임베디드 시스템에서 ARM이 지배적인 이유:
- RISC 구조 → 명령어 단순·전력 효율 우수
- 생태계: 툴체인, RTOS, 드라이버 풍부
- 확장성: MCU(Cortex-M)부터 서버(Neoverse)까지 동일 ISA

---

## 2. 코어 시리즈

### 2.1 Cortex-A 시리즈 (Application)

고성능 애플리케이션 프로세서. 리치 OS([[Embedded Linux]], Android) 실행 대상.

| 코어 | 특징 | 임베디드 사례 |
|------|------|---------------|
| Cortex-A53 | 64비트, 저전력 | [[Zynq MPSoC]] PS 메인 코어 |
| Cortex-A72 | 고성능 64비트 | Raspberry Pi 4 |
| Cortex-A9 | 32비트 | Zynq-7000 |

### 2.2 Cortex-R 시리즈 (Real-time)

실시간 처리 특화. 결정론적(Deterministic) 응답 시간이 핵심 요구사항인 환경.

- 잠금 없는 캐시 또는 TCM(Tightly Coupled Memory)으로 지연 예측 가능
- [[Zynq MPSoC]]에서 Cortex-R5F 듀얼 코어로 [[RTOS]] 실행
- 산업 제어, 자동차 ECU, 안전 시스템(ASIL-B 등급 가능)

### 2.3 Cortex-M 시리즈 (Microcontroller)

초저전력 MCU용. OS 없이 [[Bare Metal]]로 직접 동작하는 경우가 많음.

| 코어 | FPU | DSP | 주요 사용처 |
|------|-----|-----|-------------|
| Cortex-M0/M0+ | 없음 | 없음 | IoT 센서, 초저전력 |
| Cortex-M4 | 있음 | 있음 | STM32, 모터 제어 |
| Cortex-M7 | 있음 | 있음 | 고성능 MCU |
| Cortex-M33 | 있음 | 있음 | TrustZone 보안 |

---

## 3. 레지스터 구조 (AArch32/AArch64)

### AArch32 (32비트 모드)
- R0~R12: 범용 레지스터
- R13(SP): 스택 포인터
- R14(LR): 링크 레지스터 (함수 반환 주소)
- R15(PC): 프로그램 카운터
- CPSR: 현재 프로그램 상태 레지스터 (플래그 + 모드 비트)

### AArch64 (64비트 모드, ARMv8+)
- X0~X30: 64비트 범용 레지스터 (W0~W30은 하위 32비트)
- SP: 스택 포인터
- PC: 프로그램 카운터 (직접 접근 불가)
- PSTATE: 프로세서 상태 (AArch32의 CPSR 대체)

---

## 4. 예외 및 인터럽트 처리

ARM의 [[Interrupt System]]은 **예외 벡터 테이블** 중심으로 동작한다.

```
예외 발생
  → LR에 복귀 주소 저장
  → SPSR에 CPSR 저장
  → PC가 벡터 테이블 해당 엔트리로 점프
  → ISR 실행
  → MOVS PC, LR 또는 ERET으로 복귀
```

- ARMv7: FIQ(Fast Interrupt Request), IRQ(Interrupt Request) 구분
- ARMv8 이후: GIC(Generic Interrupt Controller)로 통합 관리
- [[Zynq MPSoC]]에서는 GIC-400/GIC-500 사용

---

## 5. 동작 모드와 특권 레벨

### AArch32 동작 모드
- **User**: 애플리케이션 실행 (비특권)
- **Supervisor (SVC)**: OS 커널
- **IRQ / FIQ**: 인터럽트 처리
- **Abort**: 메모리 접근 오류
- **Undefined**: 미정의 명령어
- **System**: 특권 유저 모드
- **Hypervisor / Monitor**: 가상화·TrustZone (ARMv7-A+)

### AArch64 예외 레벨 (EL)
| EL | 역할 |
|----|------|
| EL0 | 사용자 애플리케이션 |
| EL1 | OS 커널 (Linux) |
| EL2 | 하이퍼바이저 |
| EL3 | Secure Monitor (TrustZone) |

[[Embedded Linux]]는 EL1, [[PetaLinux]] 부트 과정에서 EL3→EL2→EL1 천이가 일어난다.

---

## 6. 임베디드 개발 환경

### 툴체인
- `aarch64-linux-gnu-gcc`: AArch64 Linux 크로스 컴파일
- `arm-none-eabi-gcc`: [[Bare Metal]] / RTOS 용 (OS 없음)
- `arm-linux-gnueabihf-gcc`: ARMv7 hard-float Linux

### 주요 명령어 세트 확장
- NEON: SIMD 미디어 처리 (Cortex-A)
- VFP: 부동소수점 (Cortex-M4/M7)
- Helium (MVE): Cortex-M55+ SIMD

---

## 7. [[Zynq MPSoC]]에서의 ARM 활용

[[ZCU102]] 보드 기준 ARM 구성:

| 코어 | 수량 | 동작 주파수 | 역할 |
|------|------|-------------|------|
| Cortex-A53 | 4 | 최대 1.5 GHz | [[PetaLinux]] / [[Embedded Linux]] |
| Cortex-R5F | 2 | 최대 600 MHz | [[RTOS]] / 베어메탈 실시간 제어 |
| Mali-400 GPU | 1 | - | 그래픽 (선택적) |

Cortex-A53 클러스터는 APU(Application Processing Unit), Cortex-R5F는 RPU(Real-time Processing Unit)라 부른다.

---

## 8. 실전 활용 포인트

- **부트 순서**: BootROM → FSBL → U-Boot → Linux (각 단계별 EL 전환 발생)
- **캐시 일관성**: DMA([[DMA]])와 CPU 캐시 사이 `cache flush/invalidate` 필수
- **디버깅**: JTAG + OpenOCD 또는 DS-5/Vitis 디버거로 레지스터 직접 확인

---

## 참고

- [[RTOS]] — ARM Cortex-R/M 위에서 실행되는 실시간 OS
- [[Zynq MPSoC]] — Cortex-A53 + Cortex-R5 + FPGA 통합 SoC
- [[ZCU102]] — Zynq MPSoC 기반 개발 보드
- [[Bare Metal]] — OS 없이 ARM 하드웨어 직접 제어
- [[Interrupt System]] — ARM 인터럽트·예외 처리 상세
- [[PetaLinux]] — AArch64 ARM 기반 임베디드 Linux 빌드
- [[Embedded Linux]] — ARM 위의 리눅스 운영체제
- [[DMA]] — ARM 캐시와 DMA 일관성 이슈
