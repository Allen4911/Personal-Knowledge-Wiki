---
title: Bare Metal 프로그래밍
tags:
  - Embedded System
  - Bare Metal
  - 저수준프로그래밍
  - ARM
draft: false
---

# Bare Metal 프로그래밍

> OS 없이 하드웨어 위에서 직접 동작하는 소프트웨어. 부트로더부터 주변장치 제어까지 개발자가 모든 실행 환경을 구성한다.

관련 개념: [[ARM]] · [[RTOS]] · [[Interrupt System]] · [[DMA]] · [[Zynq MPSoC]]

---

## 1. 정의 및 핵심 개념

- **Bare Metal**: 운영체제(OS) 없이 프로세서와 주변장치를 직접 제어하는 프로그래밍 방식
- **OS 부재**: 스케줄러·메모리 관리자·파일시스템 등 OS 서비스가 존재하지 않음
- **결정론적 실행**: 인터럽트 지연·태스크 스위칭 오버헤드가 없어 타이밍 예측 가능
- **최소 자원**: 수 KB의 Flash·RAM으로도 동작 가능 — 초소형 MCU에 적합

---

## 2. 실행 흐름

```
전원 인가
  → 리셋 벡터 (0x00000000 또는 칩 정의 주소)
  → 스타트업 코드 (startup.s)
      - 스택 포인터 초기화
      - BSS 섹션 0 클리어
      - data 섹션 Flash → RAM 복사
  → main() 진입
  → 주변장치 초기화 (GPIO, UART, Timer …)
  → 슈퍼루프 (Super Loop) 또는 인터럽트 기반 이벤트 처리
```

### 슈퍼루프 패턴

```c
int main(void) {
    hal_init();          /* 클럭·주변장치 초기화 */
    uart_init(115200);

    while (1) {
        if (uart_rx_ready()) handle_command();
        sensor_poll();
        watchdog_kick();
    }
}
```

---

## 3. 메모리 맵 직접 제어

Bare Metal 에서는 주변장치 레지스터를 메모리 주소로 직접 접근한다.

```c
/* ARM Cortex-M GPIO 레지스터 직접 접근 예시 */
#define GPIOA_BASE   0x40020000UL
#define GPIOA_MODER  (*(volatile uint32_t *)(GPIOA_BASE + 0x00))
#define GPIOA_ODR    (*(volatile uint32_t *)(GPIOA_BASE + 0x14))

void led_on(void) {
    GPIOA_MODER |= (1U << 10);   /* PA5 출력 모드 */
    GPIOA_ODR   |= (1U << 5);    /* PA5 HIGH */
}
```

- `volatile` 키워드: 컴파일러 최적화로 레지스터 접근이 제거되지 않도록 필수
- 링커 스크립트(`.ld`)로 섹션별 메모리 배치 지정

---

## 4. 링커 스크립트 핵심 구조

```ld
MEMORY {
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS {
    .text  : { *(.text*)  } > FLASH
    .data  : { *(.data*)  } > RAM AT > FLASH   /* LMA != VMA */
    .bss   : { *(.bss*)   } > RAM
    _stack_top = ORIGIN(RAM) + LENGTH(RAM);
}
```

---

## 5. 주요 특징 및 장단점

| 항목 | 내용 |
|------|------|
| **장점** | 최저 지연, 예측 가능한 타이밍, 최소 자원 사용 |
| **장점** | OS 라이선스 불필요, 보안 공격 표면 감소 |
| **단점** | 멀티태스킹 구현 복잡, 개발·포팅 비용 높음 |
| **단점** | 디버깅 어려움 (OS 추상화 없음) |

---

## 6. 활용 사례

- **MCU 펌웨어**: STM32, NXP LPC, Microchip PIC 시리즈
- **부트로더**: U-Boot 1차 부트 스테이지 (SPL)
- **실시간 제어**: 모터 드라이버, PID 제어 루프
- **[[Zynq MPSoC]] PS 초기화**: FSBL(First Stage Boot Loader) — [[Device Tree]] 없이 레지스터 직접 설정
- **[[FPGA]] 테스트 로직**: 하드웨어 검증용 간단한 제어 펌웨어

---

## 7. Bare Metal vs RTOS vs Linux

| 기준 | Bare Metal | [[RTOS]] | [[Embedded Linux]] |
|------|-----------|----------|----------------|
| 응답 시간 | 수십 ns | 수 μs | 수십~수백 μs |
| 자원 요구 | 수 KB | 수십 KB | 수십 MB |
| 멀티태스킹 | 수동 | 지원 | 완전 지원 |
| 개발 난이도 | 높음 | 중간 | 낮음 |
| 적합 환경 | 단순 제어, 초저전력 | 복잡 실시간 | 네트워크·UI |

---

## 참고

- [[ARM]] — Cortex-M/A 아키텍처·명령어 세트
- [[RTOS]] — 멀티태스킹이 필요한 경우의 다음 단계
- [[Interrupt System]] — Bare Metal 이벤트 처리의 핵심 메커니즘
- [[DMA]] — CPU 없이 주변장치 간 데이터 전송
- [[Zynq MPSoC]] — ARM + FPGA 이중 구조 SoC
