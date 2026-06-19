---
title: VHDL
tags:
  - FPGA
  - RTL
  - VHDL
  - HardwareDescription
  - Synthesis
  - Simulation
draft: false
---

# VHDL

> Ada에서 태어난 강타입 HDL — VHDL은 명시적 타입 시스템과 엄격한 구문으로 대규모 RTL 설계의 신뢰성을 높인다.

관련 개념: [[Verilog]] · [[Vivado]] · [[Hardware Debug]] · [[AXI Interface]] · [[PL-PS Architecture]]

> **이 노트의 관점**: RTL 설계·합성·타이밍 관점. VHDL로 구현한 IP를 PS(ARM)와 통합하는 소프트웨어 관점은 [[FPGA]] 참고.

---

## 1. 개요

**VHDL(VHSIC Hardware Description Language, IEEE 1076)**은 1980년대 미국 국방부(DoD)의 VHSIC 프로그램에서 탄생했다. Ada 언어에서 유래한 강타입 문법을 가지며, 항공·방산·우주 분야에서 신뢰성과 형식적 검증이 중요할 때 선호된다.

주요 표준 개정:
- **VHDL-87**: 최초 IEEE 1076 표준
- **VHDL-93**: 동기 버스, 속성 개선
- **VHDL-2008**: 고정·부동 소수점 라이브러리, PSL 통합, `process(all)` 지원

VHDL과 [[Verilog]]는 기능적으로 동등하며 [[Vivado]]가 둘 다 지원하지만, 언어 철학이 다르다:

| 구분 | VHDL | Verilog |
|------|------|---------|
| 문법 계열 | Ada (강타입) | C (약타입) |
| 타입 시스템 | 엄격, 암묵적 변환 없음 | 느슨함 |
| 가독성 | 장황하지만 자기 설명적 | 간결하지만 함정 많음 |
| 주 사용처 | 유럽, 항공·방산 | 미국, ASIC/FPGA 상업 |
| 합성 지원 | IEEE 1076.6 서브셋 | IEEE 1364 전체 |

---

## 2. 설계 단위 구조

VHDL은 **엔티티(Entity)**와 **아키텍처(Architecture)**를 분리하는 구조를 강제한다.

### 2.1 엔티티(Entity) — 인터페이스 선언

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL;

entity counter is
    generic (
        WIDTH : integer := 8
    );
    port (
        clk   : in  std_logic;
        rst_n : in  std_logic;
        en    : in  std_logic;
        count : out std_logic_vector(WIDTH-1 downto 0)
    );
end entity counter;
```

### 2.2 아키텍처(Architecture) — 동작 구현

```vhdl
architecture rtl of counter is
    signal count_r : unsigned(WIDTH-1 downto 0) := (others => '0');
begin

    process(clk, rst_n)
    begin
        if rst_n = '0' then
            count_r <= (others => '0');
        elsif rising_edge(clk) then
            if en = '1' then
                count_r <= count_r + 1;
            end if;
        end if;
    end process;

    count <= std_logic_vector(count_r);

end architecture rtl;
```

하나의 엔티티에 여러 아키텍처(`behavioral`, `rtl`, `structural`)를 정의하고 컴파일 시 선택할 수 있다 — 시뮬레이션용 행동 모델과 합성용 RTL 모델을 분리하는 데 유용하다.

---

## 3. 타입 시스템

VHDL의 강타입 시스템은 RTL 설계 오류를 컴파일 단계에서 조기 검출한다.

### 3.1 std_logic

```vhdl
-- 9값 논리 시스템 (IEEE 1164)
-- 'U' 초기화 안 됨, 'X' 강제 알 수 없음, '0', '1', 'Z' 고임피던스
-- 'W' 약한 알 수 없음, 'L' 약한 0, 'H' 약한 1, '-' 무관(Don't care)
signal data : std_logic;
signal bus  : std_logic_vector(7 downto 0);
```

시뮬레이션에서 `'U'`(Uninitialized)가 전파되면 초기화 오류를 즉시 포착할 수 있다 — [[Verilog]]의 `x`/`z`와 유사하지만 VHDL의 타입 검사가 더 엄격하다.

### 3.2 numeric_std

산술 연산을 위한 표준 타입:

```vhdl
use IEEE.NUMERIC_STD.ALL;

signal a : unsigned(7 downto 0);   -- 부호 없는 정수
signal b : signed(7 downto 0);     -- 부호 있는 정수 (2의 보수)

-- 명시적 변환 필수
signal c : std_logic_vector(7 downto 0);
c <= std_logic_vector(a + b);  -- 직접 합산 불가, 명시 변환 필요
```

암묵적 타입 변환이 없으므로 `std_logic_vector ↔ unsigned ↔ signed` 간 변환을 명시해야 한다. 장황하지만 타입 불일치로 인한 합성 오류를 사전 차단한다.

### 3.3 사용자 정의 타입

```vhdl
-- FSM 상태 타입
type state_t is (IDLE, FETCH, EXEC, WRITE);
signal curr_state : state_t;

-- 레코드 타입 (구조체)
type axi_addr_t is record
    addr  : std_logic_vector(31 downto 0);
    valid : std_logic;
    ready : std_logic;
end record;

-- 배열 타입
type rom_t is array (0 to 255) of std_logic_vector(7 downto 0);
constant rom_data : rom_t := (
    0 => x"A5", 1 => x"FF", others => x"00"
);
```

---

## 4. 동시 문장과 순차 문장

VHDL은 두 실행 도메인을 언어 차원에서 명확히 구분한다.

### 4.1 동시 문장(Concurrent Statements)

아키텍처 본문에 직접 기술되며, 신호 변화마다 동시에 평가된다:

```vhdl
architecture rtl of example is
    signal a, b, y : std_logic;
begin
    -- 동시 신호 할당
    y <= a and b;

    -- 동시 조건부 할당
    y <= '1' when (a = '1' and b = '1') else '0';

    -- 동시 선택 할당
    with sel select
        y <= a when "00",
             b when "01",
             c when "10",
             '0' when others;
end architecture;
```

### 4.2 순차 문장(Sequential Statements) — Process

`process` 안에서만 사용 가능하며, 소프트웨어처럼 위에서 아래로 순서대로 평가된다:

```vhdl
process(clk, rst_n)
    variable temp : unsigned(7 downto 0);  -- 즉시 업데이트
begin
    if rst_n = '0' then
        q <= '0';
    elsif rising_edge(clk) then
        temp := unsigned(data) + 1;        -- variable: 즉시 반영
        q <= std_logic_vector(temp);       -- signal: 다음 델타 사이클
    end if;
end process;
```

`signal`과 `variable`의 업데이트 시점 차이에 주의:
- **signal**: 프로세스 종료 후 업데이트 (시뮬레이션 델타 사이클)
- **variable**: 할당 즉시 업데이트

---

## 5. FSM 설계 패턴

VHDL에서 표준적인 FSM 구현 — 사용자 정의 상태 타입과 2-process 스타일:

```vhdl
architecture rtl of fsm_example is
    type state_t is (IDLE, FETCH, EXEC, WRITE);
    signal curr_state, next_state : state_t;
begin

    -- 1) 상태 등록 프로세스 (Sequential)
    state_reg: process(clk, rst_n)
    begin
        if rst_n = '0' then
            curr_state <= IDLE;
        elsif rising_edge(clk) then
            curr_state <= next_state;
        end if;
    end process state_reg;

    -- 2) 다음 상태 + 출력 프로세스 (Combinational)
    comb_logic: process(curr_state, start, done)
    begin
        next_state <= curr_state;  -- 기본값: 자기 유지
        fetch_en   <= '0';
        exec_en    <= '0';

        case curr_state is
            when IDLE  => if start = '1' then next_state <= FETCH; end if;
            when FETCH => next_state <= EXEC;
                          fetch_en   <= '1';
            when EXEC  => if done = '1' then next_state <= WRITE; end if;
                          exec_en    <= '1';
            when WRITE => next_state <= IDLE;
            when others => next_state <= IDLE;
        end case;
    end process comb_logic;

end architecture rtl;
```

`next_state <= curr_state;` 기본값 설정은 조합 로직에서 래치(latch) 합성을 방지하는 VHDL FSM의 관용 패턴이다.

---

## 6. 합성 서브셋

VHDL 전체 문법 중 합성 가능한 서브셋(IEEE 1076.6)은 제한적이다:

### 합성 가능

```vhdl
-- if/case 문 (process 내)
-- rising_edge(clk), falling_edge(clk)
-- std_logic, std_logic_vector, unsigned, signed
-- generic, port
-- component 인스턴스화
-- generate 문 (파라미터화 구조)
-- constant, signal, variable
```

### 합성 불가 (시뮬레이션 전용)

```vhdl
-- wait for 10 ns;      -- 절대 시간 대기
-- after 5 ns           -- 전파 지연 모델
-- file I/O (text_io)   -- 파일 읽기/쓰기
-- assert/report        -- 실행시간 검사 (시뮬레이션 전용)
```

---

## 7. 패키지(Package)와 컴포넌트

대형 프로젝트에서 타입·상수·함수를 공유하는 방법:

```vhdl
-- 패키지 선언
package axi_pkg is
    constant AXI_DATA_WIDTH : integer := 32;
    constant AXI_ADDR_WIDTH : integer := 32;

    type axi_lite_mosi_t is record
        awaddr  : std_logic_vector(AXI_ADDR_WIDTH-1 downto 0);
        awvalid : std_logic;
        wdata   : std_logic_vector(AXI_DATA_WIDTH-1 downto 0);
        wvalid  : std_logic;
        bready  : std_logic;
    end record;
end package axi_pkg;

-- 패키지 사용
library work;
use work.axi_pkg.all;

entity my_ip is
    port (
        s_axi : in  axi_lite_mosi_t;
        ...
    );
end entity;
```

이 패턴은 [[AXI Interface]] 버스 신호를 레코드로 묶어 포트 선언을 단순화한다.

---

## 8. 타이밍 분석 관점

VHDL로 작성한 RTL도 [[Verilog]]와 동일한 합성·타이밍 분석 파이프라인을 거친다. VHDL의 강타입 시스템이 주는 타이밍 관련 이점:

- **클록 도메인 교차(CDC)**: `std_logic` 타입 수준에서 의도하지 않은 비동기 연결을 더 쉽게 감지
- **래치 방지**: `process` 감지 목록과 기본값 패턴으로 조합 로직 래치 합성 차단
- **경로 식별**: 신호 이름이 자기 설명적(self-documenting)이어서 크리티컬 패스 추적 용이

[[Vivado]] 타이밍 리포트에서 경로 시작(`Source`)과 끝(`Destination`)은 VHDL signal 이름으로 표시된다.

---

## 9. 테스트벤치

VHDL 테스트벤치는 엔티티 포트가 없는 빈 엔티티로 시작한다:

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity tb_counter is
    -- 포트 없음
end entity tb_counter;

architecture sim of tb_counter is
    signal clk   : std_logic := '0';
    signal rst_n : std_logic := '0';
    signal en    : std_logic := '0';
    signal count : std_logic_vector(7 downto 0);

    -- DUT 컴포넌트
    component counter is
        generic (WIDTH : integer := 8);
        port (clk, rst_n, en : in std_logic;
              count : out std_logic_vector(7 downto 0));
    end component;

begin
    dut: counter generic map (WIDTH => 8)
                 port map (clk => clk, rst_n => rst_n,
                           en => en, count => count);

    -- 클록 생성 (합성 불가)
    clk <= not clk after 5 ns;

    stim: process
    begin
        wait for 20 ns;
        rst_n <= '1';
        wait for 10 ns;
        en <= '1';
        wait for 100 ns;
        report "count = " & integer'image(to_integer(unsigned(count)));
        wait;
    end process stim;
end architecture sim;
```

[[Vivado]] xsim, ModelSim, GHDL(오픈소스) 등으로 시뮬레이션한다. 실제 보드 동작 검증은 [[Hardware Debug]]의 ILA를 사용한다.

---

## 10. VHDL-2008 주요 개선

```vhdl
-- process(all): 모든 신호 자동 감지 (Verilog @(*) 상당)
comb: process(all)
begin
    y <= a and b;
end process;

-- 고정소수점 연산
use IEEE.FIXED_PKG.ALL;
signal fp : sfixed(7 downto -8);  -- Q8.8 형식

-- 향상된 PSL assertion
-- psl assert always (req -> next[1 to 3] ack);
```

---

## 참고

- [[Verilog]] — 경쟁 HDL, C 계열 문법으로 상업 FPGA·ASIC 설계에 광범위하게 사용
- [[Vivado]] — VHDL RTL을 합성·구현하는 Xilinx 공식 툴
- [[Hardware Debug]] — 합성된 회로를 보드 위에서 ILA로 검증
- [[AXI Interface]] — VHDL 패키지로 AXI 버스 신호를 구조화하는 패턴
- [[PL-PS Architecture]] — VHDL IP가 Zynq PS와 연동되는 구조
