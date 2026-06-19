---
title: DDR 메모리
tags:
  - FPGA
  - DDR
  - 메모리
  - DRAM
  - 인터페이스
  - Xilinx
draft: false
---

# DDR 메모리

> Double Data Rate SDRAM — 클록의 상승 엣지와 하강 엣지 양쪽에서 데이터를 전송해 이전 세대 대비 두 배 대역폭을 달성한 DRAM 인터페이스. Zynq 기반 시스템에서 대용량 데이터 버퍼의 사실상 표준.

관련 개념: [[PL-PS Architecture]] · [[AXI Interface]] · [[Memory Map]] · [[Zynq MPSoC]] · [[DMA]]

---

## 1. DDR 세대별 비교

| 세대 | 출시 | 전압 | 최대 속도 | 핀 수 | 특징 |
|------|------|------|---------|-------|------|
| DDR3 | 2007 | 1.5 V (DDR3L: 1.35 V) | DDR3-2133 (17 GB/s) | 240핀 DIMM | 가장 광범위한 레거시 지원 |
| DDR4 | 2014 | 1.2 V | DDR4-3200 (25.6 GB/s) | 288핀 DIMM | Zynq MPSoC 기본 채택 |
| LPDDR4 | 2014 | 1.1 V | LPDDR4X-4267 | BGA | 모바일/임베디드, 소비 전력 최소화 |
| DDR5 | 2020 | 1.1 V | DDR5-6400 (51.2 GB/s) | 288핀 DIMM | 채널 분리, 온다이 ECC |

[[Zynq MPSoC]] ([[ZCU102]] 기준)는 PS 측에 72비트 폭 DDR4 인터페이스(ECC 포함)를 기본 제공한다.

---

## 2. DDR 기본 동작 원리

DRAM은 커패시터에 전하를 저장해 비트를 표현한다. 전하가 서서히 방전되므로 주기적인 **리프레시**가 필요하다.

### DRAM 내부 구조

- **뱅크(Bank)**: DDR4는 보통 16개 뱅크 (4 뱅크 그룹 × 4 뱅크)
- **행(Row) / 열(Column)**: 2차원 배열로 셀 주소 지정
- **비트라인 / 워드라인**: 행 활성화 → 비트라인 전하 감지 → 열 선택

### 주요 커맨드

| 커맨드 | 동작 | 설명 |
|--------|------|------|
| ACT | 행 활성화 | 특정 뱅크의 워드라인 열어 센스 앰프로 데이터 래치 |
| RD | 읽기 | 활성화된 행에서 열 주소로 데이터 버스트 읽기 |
| WR | 쓰기 | 활성화된 행에 열 주소로 데이터 버스트 쓰기 |
| PRE | 프리차지 | 뱅크 비활성화, 다음 ACT 준비 |
| REF | 리프레시 | 전체 행 순차 리프레시 (약 64 ms 주기) |

---

## 3. 핵심 타이밍 파라미터

DDR 타이밍은 클록 사이클(nCK) 또는 나노초(ns) 단위로 표기한다.

| 파라미터 | 의미 | 일반값 (DDR4-2400) |
|---------|------|-----------------|
| **CL** (CAS Latency) | RD 커맨드 → 데이터 출력까지 사이클 수 | 17 |
| **tRCD** | ACT → RD/WR 가능까지 최소 지연 | 17 |
| **tRP** | PRE → 다음 ACT 가능까지 최소 지연 | 17 |
| **tRAS** | ACT → PRE 가능까지 최소 지연 | 39 |
| **tRC** | ACT → 같은 뱅크 ACT 최소 간격 (tRAS + tRP) | 56 |
| **tRFC** | REF 커맨드 완료까지 지연 | 260 ns (8 Gb) |
| **tFAW** | 4-activate window (4개 ACT 최소 간격) | 30 ns |

타이밍은 MIG(Memory Interface Generator) IP 또는 [[Zynq MPSoC]] PS DDR 컨트롤러 설정 시 정확히 입력해야 한다. 잘못된 타이밍은 데이터 손상이나 시스템 불안정으로 이어진다.

---

## 4. 물리 인터페이스 신호

| 신호 그룹 | 신호명 | 설명 |
|---------|-------|------|
| **클록** | CK_P / CK_N | 차동 클록 (FPGA → DDR, 기준 클록) |
| **커맨드** | CS_N, RAS_N, CAS_N, WE_N | DDR3 커맨드 (DDR4는 CA 버스로 통합) |
| **주소** | A[17:0], BA[1:0], BG[1:0] | 행/열 주소, 뱅크 그룹/뱅크 선택 |
| **데이터** | DQ[63:0] | 양방향 데이터 버스 (64비트 채널) |
| **스트로브** | DQS_P / DQS_N | 데이터 샘플링 기준 차동 신호 |
| **마스크** | DM / DBI_N | 쓰기 마스크 / 데이터 반전 |
| **전원** | VDD, VSS, VREF | 코어 전원, 기준 전압 |

**DQS**는 DDR 인터페이스 신호 품질 분석의 핵심이다. DQS 에지와 DQ 중앙이 정렬되어야 셋업/홀드 마진이 확보된다.

---

## 5. 트레이닝 (Training)

DDR 인터페이스 초기화 시 컨트롤러와 DRAM 사이의 **신호 지연 차이를 보정**하는 과정이다.

| 트레이닝 단계 | 목적 |
|------------|------|
| **Write Leveling** | DQS를 CK에 정렬 (PCB 배선 지연 보정) |
| **Read Gate Training** | 읽기 DQS 버스트 타이밍 포착 |
| **Read DQ Centering** | DQ 데이터 눈(eye)의 중앙에 샘플 포인트 정렬 |
| **Write DQ Centering** | 쓰기 데이터와 DQS 간 위상 정렬 |

[[Zynq MPSoC]]의 PS DDR 컨트롤러는 전원 인가 후 자동으로 트레이닝을 수행한다. FSBL 로그에서 트레이닝 결과를 확인할 수 있다.

---

## 6. ECC (Error Correcting Code)

서버·산업용 시스템에서 데이터 신뢰성을 위해 ECC를 사용한다.

- **SECDED**: Single Error Correction Double Error Detection
- 64비트 데이터 + 8비트 ECC = 72비트 폭 인터페이스
- 1비트 오류: 자동 수정, 이벤트 로깅
- 2비트 오류: 검출 후 시스템 정지 (수정 불가)

[[ZCU102]] 보드의 DDR4는 ECC 모드를 지원하며, [[PetaLinux]] 커널 설정에서 ECC 활성화 시 `/sys/devices/` 아래 오류 카운터를 확인할 수 있다.

---

## 7. MIG IP (Memory Interface Generator)

PL 측에서 DDR에 직접 접근하려면 [[Vivado|Vivado]] MIG 7 Series 또는 UltraScale MIG IP를 사용한다.

MIG가 제공하는 유저 인터페이스(UI):

```
[커스텀 로직]
    ↓↑ app_addr, app_cmd, app_en
    ↓↑ app_wdf_data, app_wdf_wren
    ↓↑ app_rd_data, app_rd_data_valid
[MIG UI]
    ↓↑ PHY 레이어 (DQ, DQS, CK 등)
[DDR DRAM]
```

MIG UI는 낮은 추상화 레벨이다. 대부분의 경우 [[AXI Interface|AXI4]] 마스터 → AXI SmartConnect → MIG AXI 슬레이브 경로를 사용하는 것이 표준 패턴이다.

---

## 8. PS DDR vs PL DDR

[[PL-PS Architecture|Zynq MPSoC 아키텍처]]에서 DDR 접근 경로는 두 가지다:

| 경로 | 컨트롤러 | 접근 주체 | 특징 |
|------|---------|---------|------|
| **PS DDR** | PS 내장 DDR 컨트롤러 | APU, RPU, PL(HP 포트 경유) | 초기화 빠름, Linux에서 주메모리 |
| **PL DDR** | MIG IP (PL 배치) | PL 로직 전용 | 독립 대역폭, 지연 설계 필요 |

대부분의 설계에서 PL은 **AXI HP 포트**를 통해 PS DDR에 접근한다. [[DMA]] 엔진이 이 경로를 자동으로 관리한다.

---

## 9. 대역폭 계산

DDR4-2400 64비트 단일 채널 예:

```
전송 속도 = 2400 MT/s (Mega-Transfers/sec)
데이터 폭 = 64 bit = 8 byte
이론 대역폭 = 2400 × 8 = 19.2 GB/s

효율 (실제) ≈ 70~80% → 약 13~15 GB/s 유효 대역폭
```

AXI HP 포트 4개를 모두 활용해도 PS DDR 컨트롤러 포트 대역폭을 초과하지 않도록 설계해야 한다.

---

## 10. 캐시 일관성 문제

PL이 [[AXI Interface|AXI HP 포트]]로 DDR에 데이터를 쓸 때, [[ARM|APU(A53)]] 캐시에는 이 변경이 즉시 반영되지 않는다.

- **PL → DDR 쓰기 후 CPU 읽기**: CPU가 캐시에서 오래된 값을 읽을 수 있음 → Cache Invalidate 필요
- **CPU → DDR 쓰기 후 PL 읽기**: CPU 캐시 데이터가 DDR에 flush되지 않았을 수 있음 → Cache Flush 필요

Linux에서 [[DMA|dma_alloc_coherent()]] 로 할당한 버퍼는 이 문제를 자동으로 처리한다.

---

## 참고

- [[PL-PS Architecture]] — PS DDR 컨트롤러와 AXI HP 포트 구조
- [[AXI Interface]] — DDR에 접근하는 AXI4 버스 프로토콜
- [[Memory Map]] — DDR 주소 영역 할당
- [[Zynq MPSoC]] — PS DDR 컨트롤러 및 메모리 서브시스템
- [[DMA]] — HP 포트를 통한 PL-DDR 고속 전송
- [[ZCU102]] — DDR4 ECC 인터페이스가 탑재된 평가 보드
