---
title: Hardware Debug
tags:
  - FPGA
  - HardwareDebug
  - ILA
  - VIO
  - JTAG
  - Timing
  - Vivado
draft: false
---

# Hardware Debug

> 시뮬레이션이 끝난 곳에서 시작한다 — Hardware Debug는 실리콘 위에서 동작하는 RTL의 실제 신호를 캡처·분석하는 기법과 도구의 집합이다.

관련 개념: [[Vivado]] · [[Verilog]] · [[VHDL]] · [[AXI Interface]] · [[PL-PS Architecture]]

> **이 노트의 관점**: RTL 신호 관측·타이밍 위반 진단·하드웨어 레벨 버그 트래킹. 소프트웨어(PS) 드라이버 디버깅은 [[FPGA]] 참고.

---

## 1. 왜 Hardware Debug가 필요한가

시뮬레이션과 실제 하드웨어는 다르다:

| 시뮬레이션의 한계 | 실제 하드웨어의 특수성 |
|----------------|-------------------|
| 이상적인 지연 모델 | 실제 배선 RC 지연 |
| 결정론적 초기화 | 파워업 불확정 상태 |
| 단순화된 I/O 모델 | SI(신호 무결성), 반사, 크로스토크 |
| 클록 분포 완벽 가정 | 클록 스큐, 지터 |
| 외부 인터페이스 없음 | DDR, PCIe, 고속 직렬 링크 |

FPGA Hardware Debug의 핵심 도전: **관측 행위가 회로 동작을 변경하면 안 된다**. 전통적인 오실로스코프는 핀에만 접근 가능하고, 내부 신호는 보이지 않는다. Xilinx ILA가 이 문제를 해결한다.

---

## 2. ILA (Integrated Logic Analyzer)

### 2.1 개념

**ILA**는 FPGA 내부에 삽입되는 논리 분석기다. BRAM을 트리거 버퍼로 사용하여 내부 신호를 캡처하고, JTAG을 통해 [[Vivado]] Hardware Manager로 파형을 전송한다.

```
내부 RTL 신호
    ↓  (프로브 연결)
ILA Core (FPGA 내부)
    - Trigger Logic: 언제 캡처할지
    - Capture BRAM: 트리거 전후 데이터 저장
    ↓  (JTAG)
Vivado Hardware Manager
    - 파형 표시
    - 트리거 조건 설정
```

### 2.2 ILA 삽입 방법

**방법 1: RTL 어트리뷰트**

```verilog
// Verilog
(* MARK_DEBUG = "TRUE" *) wire [7:0]  state;
(* MARK_DEBUG = "TRUE" *) wire        axi_valid;
(* MARK_DEBUG = "TRUE" *) wire [31:0] data_r;
```

```vhdl
-- VHDL
attribute mark_debug : string;
attribute mark_debug of state    : signal is "true";
attribute mark_debug of axi_valid: signal is "true";
```

합성 후 [[Vivado]]의 `Set Up Debug` 위저드가 마킹된 신호를 자동 감지하여 ILA를 삽입한다.

**방법 2: Tcl 직접 삽입**

```tcl
# 합성 후 넷리스트에 ILA 추가
create_debug_core u_ila ila
set_property C_DATA_DEPTH     4096 [get_debug_cores u_ila]
set_property C_TRIGIN_EN      false [get_debug_cores u_ila]
set_property C_EN_STRG_QUAL   true  [get_debug_cores u_ila]
set_property C_ADV_TRIGGER    true  [get_debug_cores u_ila]
set_property ALL_PROBE_SAME_MU true [get_debug_cores u_ila]

# 클록 연결
set_property port_width 1 [get_debug_ports u_ila/clk]
connect_debug_port u_ila/clk [get_nets clk_200]

# 프로브 연결
set_property port_width 8 [get_debug_ports u_ila/probe0]
connect_debug_port u_ila/probe0 [get_nets u_ctrl/state_r[*]]

create_debug_port u_ila probe1
set_property port_width 1 [get_debug_ports u_ila/probe1]
connect_debug_port u_ila/probe1 [get_nets u_axi/m_valid]
```

**방법 3: Block Design의 System ILA**

IP Integrator에서 [[AXI Interface]] 버스 전체를 모니터링하는 `System ILA`를 삽입한다. AXI4/AXI4-Lite/AXI4-Stream 채널 단위로 캡처할 수 있다.

### 2.3 ILA 파라미터 선택

| 파라미터 | 의미 | 선택 기준 |
|----------|------|-----------|
| `C_DATA_DEPTH` | 캡처 샘플 수 (2^N) | 깊은 이벤트는 8192~65536, BRAM 소비 주의 |
| `C_NUM_OF_PROBES` | 프로브 개수 | 필요한 신호만 (리소스 절약) |
| `C_ADV_TRIGGER` | 고급 트리거 | 복잡한 조건 필요 시 활성화 |
| `C_EN_STRG_QUAL` | 저장 한정자 | 관심 이벤트만 선택 캡처 |

### 2.4 트리거 설정

```
트리거 조건 예시:
  probe0[3:0] == 4'hA   (상태가 특정 값일 때)
  AND probe1 == 1'b1    (AXI valid 신호 활성)
  AND probe2 R          (rising edge 감지)

트리거 위치:
  Pre-Trigger: 트리거 이전 데이터 캡처 (버그 발생 원인 추적)
  Post-Trigger: 트리거 이후 데이터 캡처 (결과 확인)
```

고급 트리거(Advanced Trigger)에서 `TRIG_OUT` 포트를 VIO와 연결하거나 외부 핀으로 출력할 수 있다.

---

## 3. VIO (Virtual Input/Output)

ILA가 **관측** 도구라면, VIO는 **자극(Stimulus)** 도구다. JTAG을 통해 FPGA 내부 신호를 소프트웨어로 실시간 구동한다.

```tcl
# VIO 삽입
create_debug_core u_vio vio
set_property C_NUM_PROBE_OUT 2 [get_debug_cores u_vio]  # 출력 (소프트웨어 → HW)
set_property C_NUM_PROBE_IN  1 [get_debug_cores u_vio]  # 입력 (HW → 소프트웨어)

# 출력 프로브: 소프트웨어에서 신호 구동
set_property C_PROBE_OUT0_WIDTH 1  [get_debug_cores u_vio]  # sw_reset
set_property C_PROBE_OUT1_WIDTH 8  [get_debug_cores u_vio]  # sw_data
# 입력 프로브: 하드웨어 상태 읽기
set_property C_PROBE_IN0_WIDTH  8  [get_debug_cores u_vio]  # status
```

VIO 활용 사례:
- **리셋 제어**: 보드 리셋 신호를 VIO로 구동하여 소프트웨어 없이 RTL 초기화
- **레지스터 초기값**: DUT에 테스트 데이터 주입
- **FSM 강제 전이**: 특정 상태로 즉시 전이하여 엣지케이스 검증
- **스캔 체인 대체**: 내부 상태 레지스터 값 읽기

---

## 4. JTAG 디버깅 인프라

모든 Xilinx ILA/VIO 데이터는 JTAG 체인을 통해 전송된다.

### 4.1 JTAG 연결

```tcl
open_hw_manager
connect_hw_server -host localhost -port 3121
open_hw_target

# 연결된 디바이스 확인
get_hw_devices
# → {xczu9eg_0}

# 비트스트림 프로그래밍
set_property PROGRAM.FILE {output/design.bit} [get_hw_devices xczu9eg_0]
program_hw_devices [get_hw_devices xczu9eg_0]
refresh_hw_device  [get_hw_devices xczu9eg_0]
```

### 4.2 JTAG을 통한 ILA 제어

```tcl
# ILA 트리거 설정
set_property TRIGGER_COMPARE_VALUE eq1'b1 \
    [get_hw_probes u_ila/probe1 -of_objects [get_hw_ilas]]

# 트리거 실행
run_hw_ila [get_hw_ilas hw_ila_1]
wait_on_hw_ila [get_hw_ilas hw_ila_1]

# 데이터 업로드
upload_hw_ila_data [get_hw_ilas hw_ila_1]

# 파형 데이터 저장
write_hw_ila_data -csv_file capture.csv [get_hw_ila_datas hw_ila_data_1]
```

---

## 5. 타이밍 위반 디버깅

### 5.1 Setup 타이밍 위반 (WNS < 0)

Setup 위반은 **데이터가 클록 에지보다 늦게 도착**하는 문제다.

```
[타이밍 리포트 예시]
Slack (VIOLATED):   -0.234 ns
  Source:      u_mul/p_reg[15]/C   (클록 FF)
  Destination: u_acc/sum_reg[0]/D  (다음 FF)
  
  Data Path Delay:    4.876 ns
    Logic Delay:      2.340 ns  ← LUT 6단계 → 경로 단축 필요
    Net Delay:        2.536 ns  ← 배선 길이 문제 → Pblock으로 근접 배치
  
  Clock Path Skew:   -0.123 ns
  Clock Uncertainty:  0.130 ns
  Required Time:      4.642 ns
```

**해결 접근**:

1. **파이프라인 삽입**: `Logic Delay`가 크면 조합 로직 중간에 레지스터 추가
   ```verilog
   // 2사이클로 분할
   always @(posedge clk) begin
       mid_r <= a_in * b_in;       // 1사이클
       sum_r <= mid_r + c_in;      // 2사이클
   end
   ```

2. **Pblock(배치 제약)**: `Net Delay`가 크면 관련 셀을 FPGA 특정 영역에 배치 강제
   ```tcl
   create_pblock pb_fast_path
   add_cells_to_pblock [get_pblocks pb_fast_path] [get_cells u_mul]
   add_cells_to_pblock [get_pblocks pb_fast_path] [get_cells u_acc]
   resize_pblock [get_pblocks pb_fast_path] -add {SLICE_X0Y0:SLICE_X10Y10}
   ```

3. **DSP 활용**: 곱셈기를 LUT 대신 DSP48E2로 합성
   ```verilog
   (* USE_DSP = "yes" *) reg [31:0] product;
   ```

### 5.2 Hold 타이밍 위반 (WHS < 0)

Hold 위반은 **데이터가 클록 에지보다 너무 일찍 도착**하는 문제다. 라우팅 완료 후 발생하며, 수동 수정이 어렵다.

[[Vivado]] `phys_opt_design`이 대부분의 Hold 위반을 버퍼 삽입으로 자동 수정한다:
```tcl
phys_opt_design -directive AggressiveExplore
```

### 5.3 클록 도메인 교차(CDC) 문제

다른 클록 도메인 신호를 직접 샘플링하면 메타스태빌리티가 발생한다. ILA로 관찰 시 증상:

- 같은 패턴이 재현되지 않음
- FSM이 알 수 없는 상태로 전이
- 데이터가 간헐적으로 잘못된 값

해결: 2-FF 동기화기(Two-FF Synchronizer) 삽입:
```verilog
// CDC 동기화기 — 두 플립플롭으로 메타스태빌리티 해소
(* ASYNC_REG = "TRUE" *) reg sync_ff1, sync_ff2;

always @(posedge clk_dst or negedge rst_n) begin
    if (!rst_n) begin
        sync_ff1 <= 1'b0;
        sync_ff2 <= 1'b0;
    end else begin
        sync_ff1 <= signal_src;
        sync_ff2 <= sync_ff1;
    end
end
assign signal_synced = sync_ff2;
```

`ASYNC_REG` 어트리뷰트는 [[Vivado]]가 이 레지스터를 CDC 처리 중으로 인식하여 Hold 최적화를 적절히 조정한다.

---

## 6. AXI 버스 디버깅

[[AXI Interface]] 기반 시스템에서 핸드셰이크 오류는 가장 흔한 디버깅 대상이다.

### 6.1 AXI 핸드셰이크 모니터링

```verilog
// AXI4-Stream 핸드셰이크 캡처
(* MARK_DEBUG = "TRUE" *) wire        m_valid;
(* MARK_DEBUG = "TRUE" *) wire        m_ready;
(* MARK_DEBUG = "TRUE" *) wire [31:0] m_data;
(* MARK_DEBUG = "TRUE" *) wire        m_last;
```

ILA 트리거 조건: `m_valid == 1 AND m_ready == 0` → 백프레셔(backpressure) 발생 시점 캡처.

### 6.2 System ILA (Protocol-Aware)

Block Design에서 `System ILA`를 AXI 버스에 직접 탭(Tap)하면 채널 단위로 분해된 파형을 볼 수 있다:

```tcl
# AXI4 버스에 System ILA 삽입
connect_bd_intf_net -intf_net [get_bd_intf_nets s_axi_conn] \
    [get_bd_intf_pins u_sysila/SLOT_0_AXI]
```

[[Vivado]] Hardware Manager에서 AXI 트랜잭션이 어드레스·데이터·응답 채널 단위로 시각화된다.

---

## 7. ChipScope Pro (레거시) vs ILA

구 ISE 시절 도구인 **ChipScope Pro**는 [[Vivado]] ILA의 전신이다. 현재는 Vivado ILA로 완전 대체되었으나, 레거시 프로젝트에서 만날 수 있다:

| 구분 | ChipScope Pro | Vivado ILA |
|------|--------------|------------|
| 통합 환경 | ISE 별도 도구 | Vivado 내장 |
| 삽입 방식 | ICON + ILA core 수동 | `MARK_DEBUG` 어트리뷰트 |
| 프로토콜 인식 | 제한적 | AXI4/Stream/Lite 완전 지원 |
| Tcl 자동화 | 제한적 | 완전 지원 |

---

## 8. 외부 계측 도구

ILA 외에 보드 레벨 디버깅에 사용하는 도구:

### 8.1 Logic Analyzer (외부)

- **Saleae Logic**: USB 기반, 최대 500 MHz 샘플링, SPI/I2C/UART 디코딩
- **Tektronix MSO**: 혼합 신호 오실로스코프, 아날로그+디지털 동시 캡처
- 적합한 경우: FPGA 외부 핀(GPIO, 직렬 버스) 모니터링

FPGA 내부 신호는 ILA로, 외부 인터페이스는 외부 LA로 분담한다.

### 8.2 JTAG Boundary Scan

BScan(경계 스캔)으로 IC 핀 레벨 연결성 검사:
```tcl
# Vivado에서 JTAG Boundary Scan
open_hw_manager
connect_hw_server
open_hw_target
# BSDL 파일로 경계 스캔 실행
```

PCB 제작 후 FPGA-DDR, FPGA-PHY 간 연결 검증에 사용한다.

---

## 9. 디버깅 방법론

### 9.1 재현 가능한 트리거 설정

간헐적 버그 디버깅의 핵심은 **정확한 트리거 조건**이다:

```
1. 버그 증상 식별 — ILA에서 어떤 신호 패턴이 버그를 나타내는가?
2. 트리거 조건 설정 — 해당 패턴을 트리거로 지정
3. 트리거 위치 조정 — Pre-trigger 샘플 늘려 원인 신호 확보
4. 반복 캡처 — 재현될 때까지 Run Trigger 반복
5. 파형 분석 — 트리거 이전 신호 순서로 원인 추적
```

### 9.2 계층적 디버깅 순서

```
레벨 1: 타이밍 리포트 확인 (Vivado STA)
    ↓ 타이밍 충족 확인
레벨 2: 시뮬레이션 재검증 (xsim, ModelSim)
    ↓ 기능 정상 확인
레벨 3: ILA 기본 신호 캡처
    ↓ 신호 패턴 이상 식별
레벨 4: ILA 고급 트리거 + VIO 자극
    ↓ 엣지 케이스 재현
레벨 5: CDC 분석 / 글리치 탐지
```

### 9.3 KEEP 어트리뷰트로 신호 보존

합성기가 최적화로 제거할 수 있는 신호를 디버깅용으로 유지:

```verilog
(* KEEP = "TRUE" *) wire [3:0] intermediate;
assign intermediate = a_in ^ b_in;  // 최적화 없이 넷리스트에 유지
```

---

## 10. Partial Reconfiguration 디버깅

[[PL-PS Architecture]]의 동적 재구성(DFX) 환경에서 ILA는 정적 영역(Static Region)에 배치하여 재구성 중에도 관측을 유지한다:

```tcl
# 정적 ILA는 PR 영역 밖에 배치
create_pblock pb_static_ila
add_cells_to_pblock [get_pblocks pb_static_ila] [get_cells u_ila]
set_property IS_STATIC_REGION true [get_pblocks pb_static_ila]
```

---

## 참고

- [[Vivado]] — ILA/VIO 삽입 및 타이밍 분석 환경
- [[Verilog]] — `MARK_DEBUG`, `KEEP`, `ASYNC_REG` 어트리뷰트 작성
- [[VHDL]] — `mark_debug` attribute로 ILA 프로브 마킹
- [[AXI Interface]] — System ILA로 버스 트랜잭션 모니터링
- [[PL-PS Architecture]] — JTAG을 통한 PS-PL 통합 디버깅 구조
