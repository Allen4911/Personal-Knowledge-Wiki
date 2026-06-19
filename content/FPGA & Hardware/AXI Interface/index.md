---
title: AXI Interface
tags:
  - FPGA
  - AXI
  - AMBA
  - 인터커넥트
  - 버스프로토콜
  - Xilinx
draft: false
---

# AXI Interface

> ARM이 정의한 AMBA 버스 패밀리의 핵심 프로토콜. FPGA 설계에서 IP 블록 간 고속 데이터 이동과 레지스터 접근의 사실상 표준.

관련 개념: [[PL-PS Architecture]] · [[Memory Map]] · [[DMA]] · [[Zynq MPSoC]] · [[Vivado]] · [[Verilog]]

---

## 1. AMBA 프로토콜 패밀리

AXI는 **AMBA(Advanced Microcontroller Bus Architecture)** 규격의 일부다.

| 프로토콜 | 정식 명칭 | 주요 용도 |
|---------|---------|---------|
| **AHB** | Advanced High-performance Bus | 구형 ARM 코어, 단순 마스터 연결 |
| **APB** | Advanced Peripheral Bus | 저속 주변장치 (GPIO, UART, SPI 레지스터) |
| **AXI4** | Advanced eXtensible Interface 4 | 고성능 메모리 맵 마스터-슬레이브 |
| **AXI4-Lite** | AXI4 경량판 | 단순 레지스터 I/O, 제어 인터페이스 |
| **AXI4-Stream** | AXI4 스트리밍 | 단방향 고속 데이터 스트림 (주소 없음) |

---

## 2. AXI4 — 5채널 구조

AXI4 프로토콜은 **5개의 독립 채널**로 이루어진다. 읽기와 쓰기가 완전히 분리되어 동시에 진행될 수 있다.

### 쓰기 경로 (3채널)

| 채널 | 신호 | 역할 |
|------|------|------|
| **AW** (Write Address) | AWADDR, AWLEN, AWSIZE, AWBURST, AWVALID, AWREADY | 슬레이브에 쓰기 목적지 주소와 버스트 정보 전달 |
| **W** (Write Data) | WDATA, WSTRB, WLAST, WVALID, WREADY | 실제 쓰기 데이터 전송, WSTRB로 바이트 선택 |
| **B** (Write Response) | BRESP, BVALID, BREADY | 슬레이브 → 마스터 쓰기 완료/오류 응답 |

### 읽기 경로 (2채널)

| 채널 | 신호 | 역할 |
|------|------|------|
| **AR** (Read Address) | ARADDR, ARLEN, ARSIZE, ARBURST, ARVALID, ARREADY | 슬레이브에 읽기 소스 주소와 버스트 정보 전달 |
| **R** (Read Data) | RDATA, RRESP, RLAST, RVALID, RREADY | 슬레이브 → 마스터 읽기 데이터 반환 |

---

## 3. 핵심 핸드셰이크: VALID / READY

모든 AXI 채널은 동일한 **VALID-READY 핸드셰이크**로 흐름을 제어한다.

- **VALID**: 데이터를 보내는 쪽(소스)이 데이터가 준비됐음을 표시
- **READY**: 데이터를 받는 쪽(목적지)이 수신 가능함을 표시
- **전송 발생 조건**: `VALID AND READY` 가 동시에 HIGH인 클록 엣지

VALID는 일단 HIGH가 되면 READY 없이 내려갈 수 없다(소스 의무). READY는 언제든 올리고 내릴 수 있다(목적지 자유).

---

## 4. 버스트 전송

AXI4는 단일 주소 발행으로 연속 데이터를 여러 번 전송하는 **버스트**를 지원한다.

| 파라미터 | 의미 |
|---------|------|
| **AWLEN / ARLEN** | 버스트 길이 - 1 (0이면 1회 전송, 255이면 256회 전송) |
| **AWSIZE / ARSIZE** | 1회 전송 폭 (1B~128B, 2의 거듭제곱) |
| **AWBURST / ARBURST** | FIXED(0), INCR(1), WRAP(2) |

### 버스트 타입

- **FIXED**: 주소 고정, FIFO 같은 하드웨어에서 사용
- **INCR**: 주소 증가 (가장 일반적), DDR 순차 접근
- **WRAP**: 주소가 경계에서 순환 (캐시 라인 접근 패턴)

---

## 5. AXI4-Lite — 단순 레지스터 인터페이스

AXI4-Lite는 버스트 없이 **1회 전송만** 지원하는 경량 프로파일이다.

커스텀 IP의 제어/상태 레지스터(CSR)에 적합하다. [[Vivado]] IP Packager에서 커스텀 IP 생성 시 기본 제공되는 슬레이브 인터페이스.

```verilog
// AXI4-Lite 슬레이브 레지스터 쓰기 예시 (Verilog)
always @(posedge ACLK) begin
    if (axi_awready && S_AXI_AWVALID &&
        axi_wready  && S_AXI_WVALID) begin
        case (axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB])
            2'h0: slv_reg0 <= S_AXI_WDATA;
            2'h1: slv_reg1 <= S_AXI_WDATA;
        endcase
    end
end
```

[[Verilog]]로 작성한 커스텀 IP에 AXI4-Lite 슬레이브를 추가하는 것이 Zynq 기반 설계의 표준 패턴이다.

---

## 6. AXI4-Stream — 스트리밍 데이터

주소 없이 **단방향 데이터 파이프**를 구성한다. DSP·영상 처리·신호 처리 파이프라인에 적합.

| 신호 | 방향 | 의미 |
|------|------|------|
| TDATA | M→S | 페이로드 데이터 |
| TVALID | M→S | 데이터 유효 |
| TREADY | S→M | 수신 준비 |
| TLAST | M→S | 패킷/프레임의 마지막 데이터임을 표시 |
| TKEEP | M→S | 유효한 바이트 레인 마스크 |
| TUSER | M→S | 사용자 정의 사이드밴드 신호 |

스트림 데이터는 [[DMA]]의 AXI DMA IP를 통해 PS [[Memory Map|메모리 맵]] DDR로 라우팅된다.

---

## 7. Zynq에서의 AXI 포트

[[PL-PS Architecture]]에서 PL과 PS를 연결하는 AXI 포트는 용도에 따라 구분된다:

| 포트 | 폭 | 마스터 | 주요 용도 |
|------|-----|--------|---------|
| AXI GP0/GP1 | 32비트 | PS | PL IP 레지스터 읽기/쓰기 |
| AXI GP2/GP3 | 128비트 | PS | PL IP 고속 제어 |
| AXI HP0~HP3 | 128비트 | PL | PL→DDR 고속 DMA |
| AXI ACP | 128비트 | PL | PL→PS 캐시 경유 접근 |

HP 포트를 통한 PL → DDR 전송이 [[DMA]] 기반 가속기의 핵심 경로다.

---

## 8. AXI Interconnect vs SmartConnect

[[Vivado]] 블록 디자인에서 여러 마스터·슬레이브를 연결할 때 두 가지 인터커넥트 IP가 있다:

| IP | 특징 | 권장 상황 |
|----|------|---------|
| **AXI Interconnect** | 구형, 클록 교차 지원 | 레거시 호환 필요 시 |
| **AXI SmartConnect** | 신형, 고성능 최적화, QoS 지원 | Zynq UltraScale+ 신규 설계 |

SmartConnect는 폭 변환(Width Conversion)·클록 교차(Clock Crossing)·프로토콜 변환(AXI4 ↔ AXI4-Lite)을 자동으로 처리한다.

---

## 9. 트랜잭션 ID (ARID, AWID)

AXI4는 각 트랜잭션에 **ID 태그**를 붙여 여러 미처리 트랜잭션(outstanding transaction)을 동시에 관리한다.

- 마스터는 다른 ID로 여러 읽기 요청을 동시 발행 가능
- 슬레이브는 같은 ID 내에서는 순서 보장, 다른 ID 간에는 재정렬 허용
- 응답은 ID를 포함해 돌아오므로 마스터가 매핑 추적

이 기능이 AXI4가 파이프라인 메모리 접근에서 높은 대역폭을 달성하는 기반이다.

---

## 10. 응답 코드 (RRESP / BRESP)

| 코드 | 값 | 의미 |
|------|-----|------|
| OKAY | 2'b00 | 정상 완료 |
| EXOKAY | 2'b01 | 독점 접근(Exclusive) 성공 |
| SLVERR | 2'b10 | 슬레이브 오류 (주소 없음, 권한 위반 등) |
| DECERR | 2'b11 | 디코더 오류 (매핑되지 않은 주소) |

DECERR는 [[Memory Map]] 설정 실수 시 자주 나타나는 응답 코드다.

---

## 11. 디버깅

AXI 트랜잭션 디버깅은 [[Hardware Debug]]에서 ILA(Integrated Logic Analyzer)를 활용한다.

```tcl
# Vivado ILA로 AXI 신호 캡처
create_debug_core u_ila_0 ila
set_property C_DATA_DEPTH 4096 [get_debug_cores u_ila_0]
connect_debug_port u_ila_0/probe0 [get_nets {M_AXI_ARVALID}]
connect_debug_port u_ila_0/probe1 [get_nets {M_AXI_ARREADY}]
connect_debug_port u_ila_0/probe2 [get_nets {M_AXI_RVALID}]
```

AXI 프로토콜 위반(예: VALID 이후 무단 LOW 전환)은 설계 초기에 시뮬레이션으로 검출하는 것이 효율적이다.

---

## 참고

- [[PL-PS Architecture]] — AXI 포트를 통한 PS-PL 연결 구조
- [[Memory Map]] — AXI 슬레이브 주소 할당 방법
- [[DMA]] — AXI HP 포트 활용 고속 데이터 전송
- [[Zynq MPSoC]] — AXI 기반 PS-PL 인터커넥트 전체 구성
- [[Vivado]] — AXI IP 블록 디자인 및 SmartConnect 사용
- [[Verilog]] — AXI 슬레이브 RTL 구현
- [[Hardware Debug]] — ILA를 이용한 AXI 트랜잭션 캡처
