---
title: Vivado
tags:
  - FPGA
  - Vivado
  - Synthesis
  - Implementation
  - Xilinx
  - Timing
  - Bitstream
draft: false
---

# Vivado

> RTL에서 비트스트림까지 — Vivado는 합성·배치·라우팅·타이밍 분석·디버깅을 하나의 환경에서 처리하는 Xilinx(AMD)의 FPGA 개발 플랫폼이다.

관련 개념: [[Verilog]] · [[VHDL]] · [[Hardware Debug]] · [[AXI Interface]] · [[PL-PS Architecture]] · [[Memory Map]]

> **이 노트의 관점**: RTL 합성·구현·타이밍 클로저 관점. PetaLinux·드라이버 연동은 [[FPGA]] 참고.

---

## 1. 개요

**Vivado Design Suite**는 AMD(구 Xilinx)가 개발한 FPGA 통합 개발 환경(IDE)이다. 2012년 ISE를 대체하며 출시되었고, 7 시리즈 이후 모든 Xilinx FPGA(UltraScale, UltraScale+, Versal)를 지원한다.

Vivado가 ISE 대비 도입한 핵심 변화:
- **HLS(High-Level Synthesis)** 통합 — C/C++ → RTL 자동 변환
- **IP Integrator(Block Design)** — IP 블록 GUI 연결
- **ECO(Engineering Change Order)** — 합성 없이 넷리스트 부분 수정
- **Tcl 기반 자동화** — GUI 모든 동작을 Tcl로 스크립팅 가능

---

## 2. 설계 플로

### 2.1 전체 플로

```
RTL 소스 (Verilog / VHDL)
        ↓
[1] Synthesis (합성)
    RTL → Generic 넷리스트 (로직 게이트)
        ↓
[2] Implementation
    [2a] Opt Design (논리 최적화)
    [2b] Place Design (LUT/FF/BRAM 배치)
    [2c] Route Design (배선)
    [2d] Phys Opt Design (물리 최적화)
        ↓
[3] Timing Analysis (STA)
    Setup/Hold Slack 검증
        ↓
[4] Bitstream Generation
    .bit / .bin → FPGA 프로그래밍
```

### 2.2 Tcl 기반 플로

```tcl
# 프로젝트 없는 Non-Project 플로 (CI/CD 친화)
read_verilog  [glob src/*.v]
read_xdc      constraints/timing.xdc

synth_design  -top my_top -part xczu9eg-ffvb1156-2-e
opt_design
place_design
phys_opt_design
route_design
report_timing_summary -file reports/timing.rpt
write_bitstream -force output/top.bit
```

Non-Project 플로는 모든 단계가 Tcl 명령으로 제어되어 버전 관리와 CI 파이프라인에 적합하다.

---

## 3. 합성(Synthesis)

### 3.1 합성 전략

```tcl
synth_design \
    -top        my_top \
    -part       xczu9eg-ffvb1156-2-e \
    -directive  PerformanceOptimized \
    -flatten_hierarchy rebuilt
```

| 옵션 | 설명 |
|------|------|
| `-directive Default` | 기본 합성 |
| `-directive PerformanceOptimized` | 타이밍 우선, 면적 증가 허용 |
| `-directive AreaOptimized_high` | 면적 최소화 |
| `-flatten_hierarchy rebuilt` | 계층 구조 재구성 (크로스-바운더리 최적화) |

### 3.2 합성 리포트 해석

```
Report Synthesis Strategy  : Vivado Synthesis Defaults
Elaborating module: my_top
Synthesizing module: counter
  Register               : 8 bits
  LUT as Logic           : 3
  LUT as Memory          : 0
  BRAM                   : 0
```

`LUT as Logic`이 예상보다 많다면 RTL에서 불필요한 조합 로직을 확인한다.

### 3.3 중요 합성 경고

| 경고 메시지 | 원인 | 조치 |
|-------------|------|------|
| `[Synth 8-3848] Net … is not driven` | 미연결 신호 | 포트 연결 확인 |
| `[Synth 8-327] Latch inferred for …` | 조합 로직 래치 | `default` 추가, 모든 분기 출력 할당 |
| `[Synth 8-6014] Unused sequential element` | 최적화로 FF 제거 | 신호 실제 필요 여부 검토 |

---

## 4. 타이밍 분석(STA)

### 4.1 XDC 제약 파일

```tcl
# 기본 클록 정의
create_clock -name clk_pl -period 5.000 [get_ports clk]

# PLL/MMCM 출력 클록 (자동 전파)
create_generated_clock \
    -name clk_200 \
    -source [get_pins u_clk_wiz/clk_in1] \
    -multiply_by 2 \
    [get_pins u_clk_wiz/clk_out1]

# 비동기 경로 false path
set_false_path -from [get_clocks clk_pl] -to [get_clocks clk_200]

# 멀티사이클 패스
set_multicycle_path 2 -setup -from [get_cells u_slow_reg] -to [get_cells u_reg]
set_multicycle_path 1 -hold  -from [get_cells u_slow_reg] -to [get_cells u_reg]
```

### 4.2 타이밍 리포트 해석

```
Report Timing Summary
----- Setup -----
Worst Negative Slack (WNS): -0.234 ns   ← 타이밍 위반!
Total Negative Slack (TNS): -1.456 ns
Number of Failing Endpoints: 3

----- Hold -----
Worst Hold Slack (WHS):  0.123 ns       ← 충족
```

**WNS < 0**: Setup 타이밍 위반. 세 가지 해결 방향:

1. **RTL 수정**: 크리티컬 패스의 조합 로직을 파이프라인으로 분할
2. **제약 완화**: 실제로 멀티사이클인 경로 `set_multicycle_path` 적용
3. **구현 전략 변경**: `-directive PerformanceExplore` 또는 Phys Opt 추가

### 4.3 크리티컬 패스 탐색

```tcl
# 가장 나쁜 타이밍 경로 상위 10개
report_timing -nworst 10 -delay_type max -sort_by slack

# 특정 경로 상세 분석
report_timing \
    -from [get_pins u_reg/C] \
    -to   [get_pins u_next_reg/D] \
    -delay_type max \
    -input_pins
```

리포트에서 **Slack = Required - Arrival**을 이해하는 것이 핵심이다:
- `Required Path Delay`: 클록 주기 - Setup Time
- `Data Arrival Time`: 소스 FF → 콤비 로직 → 목적지 FF 경로 총 지연

---

## 5. IP Integrator (Block Design)

[[AXI Interface]] 기반 시스템을 GUI로 구성하는 환경이다.

### 5.1 기본 워크플로

1. **Block Design 생성** → IP 추가 (Zynq PS, AXI GPIO, AXI DMA 등)
2. **Connection Automation** → AXI 마스터-슬레이브 자동 연결
3. **Address Editor** → [[Memory Map]] 기반 베이스 주소 할당
4. **Validate Design** → 연결 오류 검사
5. **Generate Output Products** → HDL wrapper 생성

### 5.2 Tcl로 Block Design 자동화

```tcl
create_bd_design "system"

# Zynq MPSoC PS 추가
create_bd_cell -type ip -vlnv xilinx.com:ip:zynq_ultra_ps_e:3.5 zynq_ps
apply_board_preset [get_bd_cells zynq_ps]

# AXI GPIO 추가
create_bd_cell -type ip -vlnv xilinx.com:ip:axi_gpio:2.0 axi_gpio_0
set_property CONFIG.C_GPIO_WIDTH 8 [get_bd_cells axi_gpio_0]

# AXI 연결
connect_bd_intf_net [get_bd_intf_pins zynq_ps/M_AXI_HPM0_FPD] \
                    [get_bd_intf_pins axi_gpio_0/S_AXI]

# 주소 할당
assign_bd_address [get_bd_addr_segs axi_gpio_0/S_AXI/Reg]
```

---

## 6. 시뮬레이션 (xsim)

Vivado 내장 시뮬레이터로 합성 전 기능 검증을 수행한다:

```tcl
# 시뮬레이션 설정
set_property top tb_counter [get_filesets sim_1]
launch_simulation

# xsim 콘솔 명령
run 1us          # 1 마이크로초 실행
log_wave -r /    # 모든 신호 로깅
restart          # 시뮬레이션 초기화
```

시뮬레이션 단계:
- **Behavioral Simulation**: RTL 소스 직접 시뮬레이션 (빠름)
- **Post-Synthesis Functional**: 합성 넷리스트 기능 검증
- **Post-Implementation Timing**: 실제 배치·라우팅 지연 포함 시뮬레이션

Post-Implementation Timing 시뮬레이션은 SDF(Standard Delay Format) 파일을 사용하며, 실제 타이밍 위반을 시뮬레이션에서 확인할 수 있다.

---

## 7. 구현 전략과 디렉티브

타이밍 클로저가 어려울 때 구현 전략을 변경한다:

```tcl
# 구현 실행 전략 변경
set_property STRATEGY Performance_ExplorePostRoutePhysOpt \
    [get_runs impl_1]
launch_runs impl_1 -jobs 8
```

| 전략 | 특징 | 적합 상황 |
|------|------|-----------|
| `Default` | 속도/품질 균형 | 여유 있는 타이밍 |
| `Performance_ExplorePostRoutePhysOpt` | 라우팅 후 물리 최적화 추가 | WNS -0.5ns 이하 위반 |
| `Performance_WLBlockPlacement` | 배선 길이 최소화 배치 | 고주파수 설계 |
| `Area_Explore` | 면적 최소화 | 리소스 부족 |

---

## 8. 리소스 사용률 분석

```
+----------------------------+------+-------+------------+-----------+-------+
|          Site Type         | Used | Fixed | Prohibited | Available | Util% |
+----------------------------+------+-------+------------+-----------+-------+
| Slice LUTs                 | 8423 |     0 |          0 |    274080 |  3.07 |
| Slice Registers            | 12048|     0 |          0 |    548160 |  2.20 |
| Block RAM Tile             |   24 |     0 |          0 |       912 |  2.63 |
| DSPs                       |   12 |     0 |          0 |      2520 |  0.48 |
+----------------------------+------+-------+------------+-----------+-------+
```

리소스 사용률 90% 초과 시 배치·라우팅 경쟁이 심해져 타이밍 클로저가 어려워진다. BRAM이 부족한 경우 UltraRAM(URAM)으로 대체를 고려한다.

---

## 9. 비트스트림 생성과 프로그래밍

```tcl
# 비트스트림 생성
write_bitstream -force output/design.bit

# Partial Reconfiguration용 부분 비트스트림
write_bitstream -cell u_pr_region -force output/partial.bit

# JTAG으로 즉시 프로그래밍
open_hw_manager
connect_hw_server
open_hw_target
program_hw_devices [get_hw_devices xczu9eg_0]
refresh_hw_device  [get_hw_devices xczu9eg_0]
```

[[PL-PS Architecture]]에서 Zynq의 경우 비트스트림을 PS(ARM) 소프트웨어에서 로드할 수도 있다 (`devcfg` 또는 `/sys/class/fpga_manager`).

---

## 10. ILA 인스트루먼테이션

[[Hardware Debug]]의 핵심 도구인 ILA(Integrated Logic Analyzer)를 Vivado에서 삽입한다:

```tcl
# Tcl로 ILA 코어 삽입
create_debug_core u_ila ila
set_property C_DATA_DEPTH 4096 [get_debug_cores u_ila]
set_property C_TRIGIN_EN  false [get_debug_cores u_ila]

# 프로브 연결 (MARK_DEBUG 신호)
create_debug_port u_ila probe0
connect_debug_port u_ila/probe0 [get_nets u_ctrl/state_r[*]]
```

또는 [[Verilog]]/[[VHDL]] 소스에서 `(* MARK_DEBUG = "TRUE" *)` 어트리뷰트로 마킹 후 `Set Up Debug` 위저드로 자동 삽입한다.

---

## 참고

- [[Verilog]] — Vivado가 합성하는 RTL 언어 (C 계열)
- [[VHDL]] — Vivado가 합성하는 RTL 언어 (Ada 계열)
- [[Hardware Debug]] — Vivado ILA/VIO로 보드 위 동작 검증
- [[AXI Interface]] — IP Integrator에서 구성하는 버스 아키텍처
- [[PL-PS Architecture]] — Block Design의 PS-PL 연결 구조
- [[Memory Map]] — Address Editor에서 관리하는 AXI 주소 맵
