---
title: DMA (Direct Memory Access)
tags:
  - Embedded System
  - DMA
  - 메모리전송
  - 성능최적화
draft: false
---

# DMA (Direct Memory Access)

> CPU 개입 없이 주변장치와 메모리, 또는 메모리 간에 데이터를 직접 전송하는 하드웨어 메커니즘. CPU를 데이터 복사에서 해방시켜 처리 효율을 극적으로 높인다.

관련 개념: [[Linux Driver]] · [[Interrupt System]] · [[Zynq MPSoC]] · [[ARM]] · [[Bare Metal]]

---

## 1. DMA 의 필요성

CPU가 직접 데이터를 옮기면:

```
CPU  →  레지스터 읽기  →  레지스터 쓰기  →  반복 (수백만 번)
```

대역폭의 대부분을 데이터 복사가 소비하고 실제 연산에 쓸 사이클이 줄어든다.
DMA 컨트롤러가 이를 대신하면 CPU는 전송 완료 [[Interrupt System|인터럽트]]를 받을 때까지 다른 작업을 수행할 수 있다.

---

## 2. 동작 원리

```
[CPU]  DMA 채널 설정
         - 소스 주소 (src)
         - 목적 주소 (dst)
         - 전송 크기 (len)
         - 트리거 조건 (주변장치 요청 또는 소프트웨어)
       ↓ 설정 완료 → 전송 시작

[DMA 컨트롤러]
       버스 마스터로 메모리 버스 점유
       src → dst 데이터 이동 (CPU 무관)
       ↓ 전송 완료

[CPU]  완료 인터럽트(IRQ) 수신 → 후처리
```

---

## 3. 전송 방식

| 방식 | 설명 | 적합 용도 |
|------|------|----------|
| **Memory-to-Memory** | RAM 영역 간 복사 | memcpy 가속, 버퍼 복사 |
| **Peripheral-to-Memory** | 장치 FIFO → RAM | UART·SPI 수신, ADC 샘플 수집 |
| **Memory-to-Peripheral** | RAM → 장치 FIFO | UART·SPI 송신, DAC 출력 |
| **Scatter-Gather** | 불연속 메모리 분산 전송 | 네트워크 패킷, 파일 I/O |

---

## 4. 캐시 일관성 (Cache Coherency)

DMA 전송과 CPU 캐시 사이의 불일치는 임베디드 개발에서 가장 흔한 버그 중 하나다.

```
[문제 시나리오]
1. CPU가 버퍼에 데이터 기록 → L1/L2 캐시에만 존재 (아직 RAM에 미반영)
2. DMA가 RAM에서 읽기 → 오래된(stale) 데이터 전송
3. CPU가 DMA 수신 버퍼를 읽기 → 캐시에서 오래된 값 반환
```

### 해결 방법

| 기법 | 설명 |
|------|------|
| **Cache Flush** | DMA 전송 전, CPU 캐시 → RAM에 기록 |
| **Cache Invalidate** | DMA 수신 후, 캐시 무효화 → 다음 CPU 읽기 시 RAM에서 재로드 |
| **Non-Cacheable 메모리** | DMA 버퍼 영역을 캐시 불가 속성으로 매핑 |
| **DMA 일관성 API** | `dma_alloc_coherent()` — Linux 커널이 자동 관리 |

```c
/* Linux DMA API 예시 */
dma_addr_t dma_handle;
void *buf = dma_alloc_coherent(dev, 4096, &dma_handle, GFP_KERNEL);
/* buf: CPU 가상 주소, dma_handle: DMA 물리 주소 */
```

---

## 5. Linux DMA 엔진 API

[[Linux Driver]] 에서 DMA 채널을 사용하는 표준 방법:

```c
#include <linux/dmaengine.h>
#include <linux/dma-mapping.h>

/* 1. 채널 획득 (Device Tree dmas 속성 기반) */
struct dma_chan *chan = dma_request_chan(dev, "tx");

/* 2. 전송 디스크립터 준비 */
struct dma_async_tx_descriptor *desc;
desc = dmaengine_prep_slave_single(chan, dma_addr, len,
                                   DMA_MEM_TO_DEV, DMA_PREP_INTERRUPT);

/* 3. 완료 콜백 등록 */
desc->callback = my_dma_done_callback;

/* 4. 전송 제출 및 시작 */
dmaengine_submit(desc);
dma_async_issue_pending(chan);

/* 5. 완료 대기 또는 인터럽트로 비동기 처리 */
```

---

## 6. [[Zynq MPSoC]] DMA 구성 요소

| IP 블록 | 역할 |
|---------|------|
| **GDMA** (Global DMA) | PS 내부 고속 메모리 이동 (8채널) |
| **LPDA** (Local DMA) | PS 저전력 도메인 전용 DMA |
| **VDMA** (Video DMA) | PL 연결 비디오 스트림 (AXI4-Stream ↔ 메모리) |
| **CDMA** (Central DMA) | AXI 버스 상의 블록 이동, 단순 M2M |
| **AXI DMA** | PL IP 연동 scatter-gather DMA |

[[FPGA]] PL에 배치한 커스텀 IP와 PS DDR 사이 데이터를 AXI DMA로 고속 전송하는 것이 전형적인 사용 패턴이다.

---

## 7. Bare Metal 에서의 DMA

[[Bare Metal]] 환경에서는 DMA 엔진 API 없이 레지스터를 직접 제어한다.

```c
/* Xilinx AXI DMA 단순 모드 예시 */
#define AXI_DMA_BASE     0xA0000000UL
#define MM2S_CTRL        (*(volatile uint32_t *)(AXI_DMA_BASE + 0x00))
#define MM2S_SA          (*(volatile uint32_t *)(AXI_DMA_BASE + 0x18))
#define MM2S_LENGTH      (*(volatile uint32_t *)(AXI_DMA_BASE + 0x28))

void dma_start(uint32_t src, uint32_t len)
{
    MM2S_CTRL   = 0x0001;    /* Run */
    MM2S_SA     = src;
    MM2S_LENGTH = len;       /* 전송 시작 */
}
```

---

## 8. 활용 사례

- **영상 처리**: 카메라 프레임 버퍼를 VDMA로 DDR에 직접 저장
- **오디오 DMA**: I2S 주변장치 FIFO와 오디오 버퍼 간 연속 전송
- **네트워크**: 이더넷 MAC의 Scatter-Gather DMA로 패킷 무복사 수신
- **신호 처리**: ADC 샘플을 DMA로 수집 → CPU는 FFT 연산에만 집중
- **[[FPGA]] 가속기**: PS DDR ↔ PL 가속기 사이 대용량 데이터 고속 전달

---

## 참고

- [[Linux Driver]] — DMA 엔진 API를 활용하는 드라이버 구현
- [[Interrupt System]] — DMA 완료 알림 메커니즘
- [[Zynq MPSoC]] — GDMA·VDMA·AXI DMA 구성 요소
- [[Bare Metal]] — DMA 레지스터 직접 제어 방식
- [[ARM]] — 캐시 일관성 아키텍처 (MESI, AMBA ACE)
