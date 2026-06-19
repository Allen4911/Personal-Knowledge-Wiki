---
title: 인터럽트 시스템 (Interrupt System)
tags:
  - Embedded System
  - Interrupt System
  - IRQ
  - 실시간처리
draft: false
---

# 인터럽트 시스템 (Interrupt System)

> 하드웨어 이벤트가 발생했을 때 CPU가 현재 실행을 일시 중단하고 미리 등록된 핸들러(ISR)를 실행하는 메커니즘. 폴링 대비 CPU 효율과 응답 시간 모두 개선한다.

관련 개념: [[Bare Metal]] · [[Linux Driver]] · [[DMA]] · [[RTOS]] · [[ARM]] · [[Zynq MPSoC]]

---

## 1. 인터럽트 vs 폴링

| 기준 | 인터럽트 | 폴링 |
|------|---------|------|
| CPU 효율 | 이벤트 시에만 CPU 사용 | 지속적으로 CPU 점유 |
| 응답 지연 | 수십 ns~수 μs | 폴링 주기에 종속 |
| 구현 복잡도 | 높음 (컨텍스트 저장 등) | 낮음 |
| 적합 상황 | 비정기적 이벤트 | 매우 빠르고 규칙적인 이벤트 |

---

## 2. 인터럽트 처리 흐름

```
하드웨어 이벤트 발생 (GPIO 엣지, UART RX, DMA 완료 등)
  ↓
인터럽트 컨트롤러 (GIC / NVIC)가 CPU에 IRQ 신호 전달
  ↓
CPU: 현재 실행 중단
      - 프로그램 카운터(PC), CPSR(상태 레지스터) 스택에 저장
      - 벡터 테이블 조회 → ISR 주소 로드
  ↓
ISR (Interrupt Service Routine) 실행
  ↓
인터럽트 컨트롤러에 EOI (End of Interrupt) 전송
  ↓
저장된 컨텍스트 복원 → 원래 코드 재개
```

---

## 3. ARM 인터럽트 컨트롤러

### Cortex-M: NVIC (Nested Vectored Interrupt Controller)

- 최대 240개 외부 IRQ
- 하드웨어 우선순위 중첩(Nesting) 지원
- 벡터 테이블: FLASH 시작 주소에 함수 포인터 배열

```c
/* Cortex-M NVIC 설정 예시 */
NVIC_SetPriority(USART1_IRQn, 3);    /* 우선순위 설정 */
NVIC_EnableIRQ(USART1_IRQn);         /* IRQ 활성화 */

void USART1_IRQHandler(void) {        /* 이름은 startup 파일에 정의 */
    if (USART1->SR & USART_SR_RXNE) {
        uint8_t data = USART1->DR;
        rx_buffer_push(data);
    }
}
```

### Cortex-A / [[Zynq MPSoC]]: GIC (Generic Interrupt Controller)

- **GIC-400 / GIC-500** 계열
- 인터럽트 분류:
  - **SGI** (Software Generated Interrupt, 0~15): 코어 간 통신
  - **PPI** (Private Peripheral Interrupt, 16~31): 코어별 타이머 등
  - **SPI** (Shared Peripheral Interrupt, 32~): 공유 주변장치

---

## 4. ISR 작성 원칙

**빠르게, 짧게, 안전하게.**

```
ISR 내 허용                    ISR 내 금지
─────────────────────────────────────────────
플래그 세트                   메모리 할당 (kmalloc)
하드웨어 레지스터 읽기/쓰기   블로킹 대기 (sleep, mutex_lock)
간단한 버퍼 조작              긴 연산
EOI 전송                      printk 과도 사용 (UART 블로킹)
tasklet / workqueue 스케줄    사용자 공간 접근
```

---

## 5. Linux 상단부(Top Half) / 하단부(Bottom Half) 구조

IRQ 응답 시간을 최소화하면서 무거운 처리를 지연하는 패턴이다.

```
[하드웨어 IRQ]
      ↓
상단부 (Top Half) = ISR
  - 즉시 실행, 인터럽트 비활성화 상태
  - 최소 작업: 데이터 저장, 플래그 설정, 하단부 스케줄
      ↓
하단부 (Bottom Half) — 3가지 메커니즘

  ┌─ Softirq   : 가장 빠름, 정적 등록, SMP 안전 필요
  ├─ Tasklet   : Softirq 기반, 동적 등록, 단일 CPU 직렬
  └─ Workqueue : 커널 스레드 컨텍스트, 블로킹 허용
```

```c
/* Tasklet 예시 */
static void my_tasklet_fn(unsigned long data) {
    /* 무거운 처리 — 인터럽트 활성화 상태 */
    process_rx_buffer();
}
DECLARE_TASKLET(my_tasklet, my_tasklet_fn, 0);

static irqreturn_t my_isr(int irq, void *dev_id) {
    save_hw_data();                 /* 상단부: 최소 작업 */
    tasklet_schedule(&my_tasklet);  /* 하단부 예약 */
    return IRQ_HANDLED;
}
```

---

## 6. [[Bare Metal]] 에서의 인터럽트

```c
/* ARM Cortex-A 벡터 테이블 설정 (단순화) */
void irq_handler(void) __attribute__((interrupt("IRQ")));

void irq_handler(void) {
    uint32_t irq_id = GIC_IAR;          /* 어느 IRQ인지 읽기 */

    if (irq_id == UART0_IRQ) {
        uart_rx_isr();
    } else if (irq_id == DMA_IRQ) {
        dma_done_isr();
    }

    GIC_EOIR = irq_id;                  /* EOI: 처리 완료 알림 */
}
```

---

## 7. 우선순위와 중첩(Nesting)

- **우선순위 역전(Priority Inversion)**: 낮은 우선순위 태스크가 높은 우선순위 IRQ를 간접 블로킹. [[RTOS]]에서 Priority Inheritance로 해결
- **인터럽트 중첩**: 더 높은 우선순위 IRQ가 현재 ISR을 중단하고 먼저 처리
- **임계 구역**: `local_irq_save()` / `local_irq_restore()` 로 인터럽트 일시 비활성화

---

## 8. [[Zynq MPSoC]] 인터럽트 라우팅

```
PL IP (커스텀 인터럽트)
  ↓ pl_ps_irq[15:0]
GIC-400 SPI 번호 할당
  ↓
Device Tree interrupts 속성 → [[Linux Driver]] devm_request_irq()
  ↓
Cortex-A53 코어 중 하나가 처리
```

PL에서 발생한 인터럽트를 PS의 Linux 드라이버가 처리하는 전형적인 경로다.

---

## 9. 활용 사례

- **UART RX**: 수신 완료 시 IRQ → ISR에서 FIFO 읽기 → 링 버퍼 저장
- **타이머**: 주기적 타이머 IRQ로 PWM, PID 제어 루프 구동
- **[[DMA]] 완료**: 전송 완료 IRQ → 다음 전송 준비 또는 데이터 처리
- **GPIO**: 버튼 엣지 감지 IRQ → 디바운싱 후 이벤트 처리
- **이더넷**: 패킷 수신 IRQ → NAPI 폴링 전환으로 고속 처리

---

## 참고

- [[Bare Metal]] — 벡터 테이블과 IRQ 핸들러 직접 구성
- [[Linux Driver]] — `devm_request_irq()`, tasklet, workqueue
- [[DMA]] — 전송 완료를 인터럽트로 통보
- [[RTOS]] — 우선순위 역전 방지, 인터럽트 기반 태스크 스케줄링
- [[ARM]] — NVIC (Cortex-M), GIC (Cortex-A) 아키텍처
- [[Zynq MPSoC]] — PL→PS 인터럽트 라우팅 경로
