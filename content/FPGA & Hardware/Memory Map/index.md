---
title: Memory Map
tags:
  - FPGA
  - 메모리맵
  - 주소공간
  - Zynq
  - 임베디드
  - 시스템설계
draft: false
---

# Memory Map

> 시스템 내 모든 리소스(DDR, 주변장치 레지스터, OCM, PL IP)에 고유한 주소를 부여한 주소 공간 배치표. 소프트웨어와 하드웨어가 같은 주소를 공유하는 약속이다.

관련 개념: [[AXI Interface]] · [[DDR]] · [[PL-PS Architecture]] · [[Zynq MPSoC]] · [[Device Tree]] · [[Bare Metal]]

---

## 1. 메모리 맵이란

프로세서는 주소 버스로 모든 리소스를 접근한다. **메모리 맵**은 어떤 주소 범위가 무엇에 해당하는지를 정의한 표다.

주소 공간(Address Space) 안에 다음 항목들이 배치된다:
- 메인 메모리 ([[DDR]], OCM, SRAM)
- 주변장치 레지스터 (UART, GPIO, SPI, I2C ...)
- PL에 배치된 커스텀 IP 레지스터
- 인터럽트 컨트롤러, DMA 컨트롤러
- 부팅 ROM

32비트 시스템은 최대 4 GB (0x0000_0000 ~ 0xFFFF_FFFF), 64비트 시스템은 훨씬 넓은 공간을 가진다.

---

## 2. Zynq MPSoC 주소 맵 (전체)

[[Zynq MPSoC]]는 64비트 주소 공간을 사용한다.

### 저위 주소 영역 (0x0000_0000 ~ 0xFFFF_FFFF)

| 주소 범위 | 크기 | 용도 |
|---------|------|------|
| 0x0000_0000 ~ 0x0003_FFFF | 256 KB | OCM (On-Chip Memory) — 부팅 초기 |
| 0x0004_0000 ~ 0x000F_FFFF | 예약 | - |
| 0x0010_0000 ~ 0x0011_FFFF | 128 KB | RPU ATCM (Tightly Coupled Memory) |
| 0x0020_0000 ~ 0x0021_FFFF | 128 KB | RPU BTCM |
| 0x8000_0000 ~ 0xBFFF_FFFF | 1 GB | DDR Low (PS) |
| 0xA000_0000 ~ 0xAFFF_FFFF | 256 MB | PL AXI GP0/GP2 슬레이브 기본 |
| 0xB000_0000 ~ 0xBFFF_FFFF | 256 MB | PL AXI GP1/GP3 슬레이브 기본 |
| 0xC000_0000 ~ 0xCFFF_FFFF | 256 MB | QSPI XIP |
| 0xE000_0000 ~ 0xEFFF_FFFF | 256 MB | LPS 주변장치 (UART, I2C, SPI ...) |
| 0xF800_0000 ~ 0xFFFF_FFFF | 128 MB | PMU, RPU, APU 시스템 레지스터 |

### 고위 주소 영역 (DDR High)

| 주소 범위 | 크기 | 용도 |
|---------|------|------|
| 0x0008_0000_0000 ~ 0x000F_FFFF_FFFF | 32 GB | DDR High (PS) |
| 0x0010_0000_0000 ~ | | PL 고위 AXI 슬레이브 영역 |

---

## 3. PS 주변장치 주소

주요 PS 주변장치 레지스터의 기본 주소:

| 주변장치 | 기본 주소 | 크기 |
|---------|---------|------|
| UART0 | 0xFF00_0000 | 4 KB |
| UART1 | 0xFF01_0000 | 4 KB |
| I2C0 | 0xFF02_0000 | 4 KB |
| SPI0 | 0xFF04_0000 | 4 KB |
| GPIO | 0xFF0A_0000 | 4 KB |
| SD0 | 0xFF16_0000 | 4 KB |
| GEM0 (이더넷) | 0xFF0B_0000 | 4 KB |
| GIC-400 | 0xF9010000 | - |
| DDR 컨트롤러 | 0xFD07_0000 | 64 KB |

이 주소들은 [[Bare Metal]] 코드에서 직접 포인터로 접근하거나, [[Device Tree]]에 정의해 Linux 드라이버에서 `ioremap()`으로 매핑한다.

---

## 4. PL IP 주소 할당

[[Vivado]] 블록 디자인에서 [[AXI Interface|AXI4-Lite 슬레이브]] IP를 배치하면 Address Editor에서 주소를 할당한다.

### 주소 Editor 구성 예시

```
Master          | Slave IP          | Offset Address | Range
PS7_M_AXI_GP0  | my_ip_0/S_AXI    | 0x4000_0000    | 64 KB
PS7_M_AXI_GP0  | axi_dma_0/S_AXI_LITE | 0x4040_0000 | 64 KB
PS7_M_AXI_GP0  | axi_timer_0/S_AXI | 0x4200_0000   | 64 KB
```

**범위(Range)** 는 2의 거듭제곱이어야 하며, 겹치는 주소 영역이 없어야 한다. Vivado는 겹침을 자동 경고한다.

### Bare Metal에서의 접근

```c
#define MY_IP_BASE    0x40000000UL
#define MY_IP_CTRL    (*(volatile uint32_t *)(MY_IP_BASE + 0x00))
#define MY_IP_STATUS  (*(volatile uint32_t *)(MY_IP_BASE + 0x04))
#define MY_IP_DATA    (*(volatile uint32_t *)(MY_IP_BASE + 0x08))

// 레지스터 쓰기
MY_IP_CTRL = 0x00000001;

// 레지스터 읽기
uint32_t status = MY_IP_STATUS;
```

---

## 5. Device Tree 에서의 메모리 맵

[[Device Tree]]에서 메모리 맵은 `reg` 프로퍼티로 표현한다.

```dts
// 메인 메모리 정의
memory@00000000 {
    device_type = "memory";
    reg = <0x0 0x00000000 0x0 0x80000000>; /* 2 GB */
};

// 커스텀 IP 정의
my_ip_0: my_ip@40000000 {
    compatible = "xlnx,my-ip-1.0";
    reg = <0x0 0x40000000 0x0 0x10000>;   /* 64 KB */
    interrupt-parent = <&gic>;
    interrupts = <0 89 4>;
};
```

Linux 드라이버는 `platform_get_resource()`로 `reg` 값을 읽어 `ioremap()`으로 가상 주소를 얻는다.

---

## 6. 가상 주소 vs 물리 주소

Linux 환경에서 프로세스는 물리 주소를 직접 쓸 수 없다. MMU(Memory Management Unit)가 가상 주소를 물리 주소로 변환한다.

| 개념 | 설명 | 예 |
|------|------|-----|
| **물리 주소** | 실제 하드웨어 버스 주소 | 0x40000000 (PL IP 레지스터) |
| **가상 주소** | 프로세스가 보는 주소, MMU가 번역 | 커널 매핑 후 임의 값 |
| **ioremap()** | 물리 → 커널 가상 주소 매핑 | 드라이버에서 주변장치 접근용 |
| **mmap()** | /dev/mem 또는 UIO를 통한 유저스페이스 매핑 | 애플리케이션에서 직접 접근 |

[[Bare Metal]]에서는 MMU 없이 물리 주소를 직접 사용한다. [[Embedded Linux]] 드라이버에서는 항상 `ioremap()`을 통해야 한다.

---

## 7. DMA 주소 공간

[[DMA]] 컨트롤러가 접근하는 주소는 CPU의 가상 주소가 아닌 **버스 주소(물리 주소)**다.

```c
dma_addr_t dma_handle;
void *cpu_buf = dma_alloc_coherent(dev, size, &dma_handle, GFP_KERNEL);

// cpu_buf: CPU가 사용하는 가상 주소
// dma_handle: DMA 컨트롤러에 전달할 버스 주소 (DDR 물리 주소)
```

IOMMU가 없는 [[Zynq MPSoC]] 설계에서는 버스 주소 = 물리 주소 = DDR 오프셋이 일반적이다.

---

## 8. 메모리 맵 설계 시 고려사항

### 정렬(Alignment) 요구사항

AXI 슬레이브 주소는 반드시 해당 범위의 2의 거듭제곱 경계에 정렬해야 한다.

```
범위 64 KB → 기본 주소는 0x1_0000의 배수여야 함
범위 1 MB  → 기본 주소는 0x10_0000의 배수여야 함
```

### 겹침 방지

두 슬레이브의 주소 범위가 겹치면 [[AXI Interface]] 디코더가 DECERR를 반환하거나 하드웨어 충돌이 발생한다. [[Vivado]] Address Editor는 자동으로 겹침을 검사한다.

### 보안 영역 분리

[[Zynq MPSoC]] TrustZone 설정에서 Secure/Non-Secure 영역을 주소 기반으로 구분한다. TZASC(TrustZone Address Space Controller)로 DDR 특정 영역을 Secure 전용으로 잠글 수 있다.

---

## 9. xparameters.h — Bare Metal 주소 정의

[[Vivado]]에서 빌드한 하드웨어를 [[Bare Metal]] SDK 프로젝트에 가져오면 `xparameters.h`가 자동 생성된다.

```c
/* xparameters.h 자동 생성 예시 */
#define XPAR_MY_IP_0_BASEADDR    0x40000000U
#define XPAR_MY_IP_0_HIGHADDR    0x4000FFFFU
#define XPAR_AXI_DMA_0_BASEADDR  0x40400000U
#define XPAR_AXI_UART16550_0_BASEADDR 0x40600000U
```

코드에서 주소를 하드코딩하지 않고 이 매크로를 사용하면, 주소가 변경될 때 `xparameters.h` 재생성만으로 코드 전체가 자동 갱신된다.

---

## 10. 메모리 맵 문서화

시스템 설계에서 메모리 맵은 팀 공유 문서로 관리해야 한다.

권장 항목:
- 기본 주소, 끝 주소, 크기
- 소유 컴포넌트 (IP 이름, 버전)
- 접근 가능한 마스터 (APU, RPU, PL DMA 등)
- 보안 레벨 (Secure / Non-Secure)
- 비고 (용도, 특이사항)

이 정보는 [[Device Tree]] 소스와 `xparameters.h`, 그리고 [[Vivado]] Address Editor를 1차 소스로 삼아 파생시키는 것이 이상적이다.

---

## 참고

- [[AXI Interface]] — 주소 공간에서 슬레이브 디코딩과 DECERR 응답
- [[DDR]] — PS DDR 주소 영역 (0x8000_0000, DDR High)
- [[PL-PS Architecture]] — GP/HP 포트의 주소 라우팅
- [[Zynq MPSoC]] — 전체 주소 맵 (Zynq MPSoC TRM 참조)
- [[Device Tree]] — 주변장치 reg 프로퍼티로 주소 공간 표현
- [[Bare Metal]] — xparameters.h 기반 주소 접근
- [[DMA]] — 버스 주소(물리 주소)와 CPU 가상 주소의 차이
