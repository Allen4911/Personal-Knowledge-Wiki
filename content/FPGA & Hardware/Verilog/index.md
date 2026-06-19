---
title: Verilog
tags:
  - FPGA
  - RTL
  - Verilog
  - HardwareDescription
  - Synthesis
  - Simulation
draft: false
---

# Verilog

> 하드웨어를 코드로 기술하는 언어 — Verilog는 동시(concurrent) 실행 모델로 실리콘 회로의 동작을 RTL 수준에서 정의한다.

관련 개념: [[VHDL]] · [[Vivado]] · [[Hardware Debug]] · [[AXI Interface]] · [[PL-PS Architecture]]

> **이 노트의 관점**: RTL 설계·합성·시뮬레이션 관점. 임베디드 소프트웨어에서 FPGA IP를 활용하는 관점은 [[FPGA]] 참고.

---

## 1. 개요

**Verilog(IEEE 1364)**는 1984년 Gateway Design Automation이 개발하고, 1995년 IEEE 표준으로 채택된 하드웨어 기술 언어(HDL, Hardware Description Language)다. 이후 2001년 Verilog-2001(IEEE 1364-2001), 2005년 SystemVerilog(IEEE 1800)로 발전했다.

C 언어 계열 문법으로 소프트웨어 개발자에게 친숙하지만, **실행 모델이 소프트웨어와 근본적으로 다르다**:

| 구분 | 소프트웨어 (C) | Verilog RTL |
|------|------------|-------------|
| 실행 모델 | 순차(Sequential) | 동시(Concurrent) |
| 기본 단위 | 명령어 | 신호(Signal) / 모듈 |
| 시간 개념 | 런타임 없음 | 클록 사이클 |
| 추상화 | 알고리즘 | 게이트 / 레지스터 |
| 컴파일 결과 | 기계어 | 넷리스트(Netlist) |

---

## 2. RTL 설계란

**RTL(Register-Transfer Level)**은 클록 에지마다 레지스터 간에 데이터가 어떻게 이동하는지를 기술하는 추상화 수준이다.

- **상위**: 행동 수준(Behavioral) — 알고리즘 기술, 합성 불가
- **RTL**: 합성 가능한 레지스터·조합 회로 기술 ← **설계의 주력**
- **하위**: 게이트 수준(Gate-level) — [[Vivado]] 합성 결과

Verilog RTL은 [[Vivado]] 합성 엔진이 읽어 FPGA의 LUT·FF·BRAM·DSP로 맵핑한다.

---

## 3. 모듈 구조

Verilog의 기본 단위는 `module`이다.

```verilog
module counter #(
    parameter WIDTH = 8
)(
    input  wire        clk,
    input  wire        rst_n,
    input  wire        en,
    output reg [WIDTH-1:0] count
);

always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        count <= {WIDTH{1'b0}};
    else if (en)
        count <= count + 1'b1;
end

endmodule
```

### 주요 구성요소

| 키워드 | 역할 |
|--------|------|
| `module` / `endmodule` | 회로 블록 경계 |
| `input`, `output`, `inout` | 포트 방향 |
| `wire` | 조합 논리 신호 (연결선) |
| `reg` | 레지스터 (FF) 또는 always 내 변수 |
| `parameter` | 인스턴스 파라미터 (합성 시 상수) |
| `localparam` | 모듈 내부 상수 |

---

## 4. always 블록과 합성 규칙

합성 가능한 RTL을 위한 두 가지 패턴:

### 4.1 클록 동기 로직 (Sequential Logic)

```verilog
always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        q <= 1'b0;      // 비동기 리셋
    else
        q <= d;          // D 플립플롭
end
```

- `posedge clk`: 상승 에지 트리거 → 플립플롭(FF) 합성
- `<=` (논블로킹 할당): 순차 로직에서 필수 — 모든 신호가 현재 사이클 값을 기준으로 동시 업데이트

### 4.2 조합 논리 (Combinational Logic)

```verilog
always @(*) begin
    case (sel)
        2'b00: y = a;
        2'b01: y = b;
        2'b10: y = c;
        default: y = 4'b0;
    endcase
end
```

- `@(*)`: 모든 입력 신호 감지 → LUT 합성
- `=` (블로킹 할당): 조합 로직에서 사용

### 4.3 블로킹 vs 논블로킹 혼용 금지

```verilog
// 잘못된 예 — 합성 결과 예측 불가
always @(posedge clk) begin
    a = b;    // 블로킹
    c <= a;   // 논블로킹 — a가 새 값? 이전 값?
end
```

---

## 5. 합성과 타이밍

### 5.1 합성 흐름

```
Verilog RTL
    ↓  (Vivado 합성)
Elaboration → 넷리스트 (로직 게이트)
    ↓  (Implementation)
배치(Place) → 라우팅(Route) → 비트스트림
```

### 5.2 타이밍 제약(XDC)

합성만으로는 타이밍이 보장되지 않는다. XDC 파일에서 클록 제약을 명시한다:

```tcl
# 200 MHz 클록 생성
create_clock -name clk_200 -period 5.0 [get_ports clk]

# 입력 지연 제약
set_input_delay -clock clk_200 -max 2.0 [get_ports data_in]

# 출력 지연 제약
set_output_delay -clock clk_200 -max 1.5 [get_ports data_out]
```

[[Vivado]] 정적 타이밍 분석기(STA)가 이 제약 대비 실제 경로 지연을 계산하여 **슬랙(Slack)**을 보고한다:

- **Setup Slack**: 양수면 타이밍 충족. 음수면 Setup 위반 → 클록 경계에서 데이터 샘플링 오류.
- **Hold Slack**: 라우팅 후 검토 필수, 동일 사이클 내 신호 도달 시간 문제.

### 5.3 합성 어트리뷰트

[[Vivado]]에 합성 힌트를 전달하는 Verilog 속성:

```verilog
(* KEEP = "TRUE" *)         // 최적화로 삭제되지 않도록
(* MARK_DEBUG = "TRUE" *)   // ILA 디버그 프로브 연결 대상
(* RAM_STYLE = "BLOCK" *)   // BRAM으로 합성 (기본값: LUT RAM)
(* DSP48_USE = "YES" *)     // DSP48 슬라이스 강제 사용
```

`MARK_DEBUG` 어트리뷰트는 [[Hardware Debug]]의 ILA 인스트루먼테이션과 직접 연결된다.

---

## 6. 파라미터화 설계

재사용 가능한 RTL을 위해 `parameter`로 비트 폭·깊이 등을 인스턴스별로 변경한다:

```verilog
module sync_fifo #(
    parameter DATA_WIDTH = 32,
    parameter DEPTH      = 256,
    parameter ADDR_WIDTH = $clog2(DEPTH)
)(
    input  wire                  clk,
    input  wire                  rst_n,
    input  wire                  wr_en,
    input  wire [DATA_WIDTH-1:0] wr_data,
    input  wire                  rd_en,
    output reg  [DATA_WIDTH-1:0] rd_data,
    output wire                  full,
    output wire                  empty
);
    reg [DATA_WIDTH-1:0] mem [0:DEPTH-1];
    reg [ADDR_WIDTH:0]   wr_ptr, rd_ptr;

    assign full  = (wr_ptr[ADDR_WIDTH] != rd_ptr[ADDR_WIDTH]) &&
                   (wr_ptr[ADDR_WIDTH-1:0] == rd_ptr[ADDR_WIDTH-1:0]);
    assign empty = (wr_ptr == rd_ptr);
endmodule

// 인스턴스화
sync_fifo #(
    .DATA_WIDTH(64),
    .DEPTH(512)
) u_fifo (
    .clk(clk), .rst_n(rst_n), ...
);
```

`$clog2()`는 Verilog-2001 이상에서 합성 가능한 상수 함수 — 주소 비트 폭 자동 계산에 관용적으로 쓰인다.

---

## 7. FSM 설계 패턴

RTL에서 제어 로직의 핵심 패턴이다. **3-always** 스타일이 합성 가독성과 검증 용이성을 균형 있게 제공한다:

```verilog
// 상태 정의 (SystemVerilog enum)
localparam [1:0]
    IDLE  = 2'b00,
    FETCH = 2'b01,
    EXEC  = 2'b10,
    WRITE = 2'b11;

reg [1:0] curr_state, next_state;

// 1) 상태 등록 (Sequential)
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) curr_state <= IDLE;
    else        curr_state <= next_state;
end

// 2) 다음 상태 결정 (Combinational)
always @(*) begin
    case (curr_state)
        IDLE:  next_state = start ? FETCH : IDLE;
        FETCH: next_state = EXEC;
        EXEC:  next_state = done  ? WRITE : EXEC;
        WRITE: next_state = IDLE;
        default: next_state = IDLE;
    endcase
end

// 3) 출력 생성 (Combinational)
always @(*) begin
    fetch_en = (curr_state == FETCH);
    exec_en  = (curr_state == EXEC);
end
```

---

## 8. 시뮬레이션과 테스트벤치

합성 전 RTL 기능을 검증하는 테스트벤치는 **합성 불가능한 코드**를 허용한다:

```verilog
`timescale 1ns / 1ps

module tb_counter;
    reg        clk = 0;
    reg        rst_n;
    reg        en;
    wire [7:0] count;

    always #5 clk = ~clk;  // 100 MHz 클록

    counter #(.WIDTH(8)) dut (
        .clk(clk), .rst_n(rst_n),
        .en(en), .count(count)
    );

    initial begin
        rst_n = 0; en = 0;
        #20 rst_n = 1;
        #10 en = 1;
        #100;
        $display("count = %0d", count);
        $finish;
    end

    initial begin
        $dumpfile("tb_counter.vcd");
        $dumpvars(0, tb_counter);
    end
endmodule
```

[[Vivado]] Simulator(xsim) 또는 ModelSim/Questa로 시뮬레이션한다. 기능 검증은 시뮬레이션으로, 보드 위 실제 동작 검증은 [[Hardware Debug]](ILA)로 진행하는 것이 표준 워크플로다.

---

## 9. AXI 인터페이스 연동

[[AXI Interface]]를 Verilog로 구현할 때 핵심 패턴 — AXI4-Lite 슬레이브:

```verilog
module axi_lite_slave (
    input  wire        s_axi_aclk,
    input  wire        s_axi_aresetn,
    // Write address channel
    input  wire [31:0] s_axi_awaddr,
    input  wire        s_axi_awvalid,
    output reg         s_axi_awready,
    // Write data channel
    input  wire [31:0] s_axi_wdata,
    input  wire  [3:0] s_axi_wstrb,
    input  wire        s_axi_wvalid,
    output reg         s_axi_wready,
    // Write response
    output reg   [1:0] s_axi_bresp,
    output reg         s_axi_bvalid,
    input  wire        s_axi_bready
    // read 채널 생략
);
    // OKAY 응답
    assign s_axi_bresp = 2'b00;
    // ... handshake FSM
endmodule
```

[[PL-PS Architecture]]에서 PS(ARM)가 마스터, 이 모듈이 슬레이브로 동작한다.

---

## 10. Verilog vs SystemVerilog

실무에서는 SystemVerilog(SV)가 표준이나, 레거시 호환·단순 RTL에서는 순수 Verilog도 사용된다:

| 기능 | Verilog-2001 | SystemVerilog |
|------|-------------|---------------|
| `logic` 타입 | 없음 (`reg`/`wire`) | `logic` (4-state, wire/reg 통합) |
| `always_ff` / `always_comb` | 없음 | 합성 의도 명확화 |
| `enum` / `struct` | 없음 | 지원 |
| `interface` | 없음 | 포트 번들링 |
| 검증(UVM) | 미지원 | 완전 지원 |

[[Vivado]]는 SystemVerilog를 합성 도구로 완전 지원한다.

---

## 참고

- [[VHDL]] — 동등한 HDL, Ada 계열 강타입 언어로 유럽 항공·방산에서 선호
- [[Vivado]] — Verilog RTL을 합성·구현하는 Xilinx 공식 툴
- [[Hardware Debug]] — RTL 동작을 보드 위에서 검증하는 ILA·VIO 디버깅
- [[AXI Interface]] — FPGA 내 버스 프로토콜, Verilog로 슬레이브/마스터 구현
- [[PL-PS Architecture]] — Zynq에서 Verilog IP가 PS와 연동되는 구조
