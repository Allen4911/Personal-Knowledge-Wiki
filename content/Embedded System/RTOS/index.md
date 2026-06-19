---
title: RTOS
tags:
  - Embedded
  - OS
  - RealTime
  - RTOS
  - FreeRTOS
draft: false
---

# RTOS

> "정해진 시간 안에 반드시 응답한다" — 실시간성(Determinism)이 기능보다 우선하는 운영체제.

관련 개념: [[ARM]] · [[Interrupt System]] · [[Bare Metal]] · [[Zynq MPSoC]] · [[Embedded Linux]]

---

## 1. 정의 및 개념

**RTOS(Real-Time Operating System)**는 작업(Task)의 완료 시점을 보장하는 운영체제다. 일반 OS(Linux, Windows)와의 핵심 차이는 **응답 시간의 예측 가능성**에 있다.

| 구분 | 일반 OS | RTOS |
|------|---------|------|
| 핵심 목표 | 처리량(Throughput) 최대화 | 응답 시간(Latency) 보장 |
| 스케줄링 | 우선순위 + 타임슬라이스 | 우선순위 기반 선점형 |
| 인터럽트 지연 | 수십~수백 µs | 수 µs 이하 |
| 메모리 관리 | 가상 메모리 + 스왑 | 정적 할당 권장 |

---

## 2. 실시간성 분류

### Hard Real-Time
- 데드라인 초과 = 시스템 실패
- 항공, 자동차 에어백, 의료기기
- RTOS + 정적 분석(WCET)으로 데드라인 수학적 증명

### Firm Real-Time
- 데드라인 초과 시 결과가 쓸모없어짐 (오류는 아님)
- 비디오 스트리밍, 금융 거래

### Soft Real-Time
- 데드라인 초과 허용, 품질 저하만 발생
- 온라인 게임, 일반 멀티미디어

---

## 3. 핵심 개념

### 3.1 태스크(Task) / 스레드

RTOS의 기본 실행 단위. 각 태스크는 독립적인 스택과 컨텍스트를 가진다.

- **우선순위**: 숫자로 표현 (FreeRTOS: 0이 최저, configMAX_PRIORITIES-1이 최고)
- **상태**: Running → Ready → Blocked → Suspended
- **컨텍스트 스위칭**: 현재 태스크 레지스터 저장 → 다음 태스크 레지스터 복원

### 3.2 스케줄러

**선점형(Preemptive)** 방식이 표준:
- 고우선순위 태스크가 Ready 상태가 되면 현재 실행 중인 태스크를 즉시 중단
- 타임슬라이스(Round-Robin)를 동일 우선순위 태스크 간에 적용

### 3.3 동기화 프리미티브

| 메커니즘 | 용도 | 주의사항 |
|---------|------|---------|
| Mutex | 공유 자원 상호 배제 | 우선순위 역전(Priority Inversion) 주의 |
| Semaphore | 이벤트 신호 / 카운팅 | Binary vs Counting 구분 |
| Queue | 태스크 간 데이터 전달 | Thread-safe FIFO |
| Event Group | 다중 이벤트 조합 대기 | FreeRTOS 전용 개념 |

**우선순위 역전 해결**: Priority Inheritance Protocol — Mutex 보유 중인 저우선순위 태스크를 임시로 고우선순위로 승격.

### 3.4 인터럽트와 RTOS

[[Interrupt System]]과 RTOS의 상호작용:
- ISR(인터럽트 서비스 루틴)은 최대한 짧게 유지
- ISR에서 태스크로 데이터 전달: `xQueueSendFromISR()` 같은 `FromISR` API 사용
- Deferred Interrupt Handling 패턴: ISR → Semaphore Give → 태스크에서 처리

---

## 4. 주요 RTOS 비교

| RTOS | 라이선스 | 타깃 | 특징 |
|------|---------|------|------|
| FreeRTOS | MIT | MCU/MPU | 가장 광범위한 사용, AWS FreeRTOS로 IoT 확장 |
| Zephyr | Apache 2.0 | MCU | Linux Foundation 관리, 네이티브 BSD 소켓 |
| ThreadX (Azure RTOS) | MIT | MCU/MPU | MS 인수, MISRA-C 준수, 항공·의료 인증 |
| VxWorks | 상용 | 산업/항공 | DO-178C/IEC 61508 인증, 높은 비용 |
| QNX | 상용 | 자동차/의료 | 마이크로커널, POSIX 준수, ISO 26262 인증 |

---

## 5. FreeRTOS 실전

[[Zynq MPSoC]]의 Cortex-R5F에서 FreeRTOS 실행이 일반적인 패턴이다.

### 기본 태스크 생성
```c
void vTaskExample(void *pvParameters) {
    for (;;) {
        /* 작업 수행 */
        vTaskDelay(pdMS_TO_TICKS(100));  /* 100ms 대기 */
    }
}

/* main에서 */
xTaskCreate(vTaskExample, "Example", 512, NULL, tskIDLE_PRIORITY + 1, NULL);
vTaskStartScheduler();
```

### 큐를 통한 태스크 간 통신
```c
QueueHandle_t xQueue = xQueueCreate(10, sizeof(uint32_t));

/* 송신 태스크 */
uint32_t data = 42;
xQueueSend(xQueue, &data, portMAX_DELAY);

/* 수신 태스크 */
uint32_t received;
xQueueReceive(xQueue, &received, portMAX_DELAY);
```

---

## 6. [[Zynq MPSoC]]에서의 RTOS 구성

[[ZCU102]] 기준 이중 OS 구성:

- Cortex-A53 (APU): [[PetaLinux]] / [[Embedded Linux]]
- Cortex-R5F (RPU): FreeRTOS (실시간 제어)
  - Motor Control Task
  - Sensor Read Task
  - Communication Task

**OpenAMP**: APU(Linux)와 RPU(RTOS) 간 메시지 패싱 프레임워크  
**RPMsg**: OpenAMP 위의 가상 직렬 채널

---

## 7. RTOS vs [[Embedded Linux]] 선택 기준

| 요구사항 | RTOS | Embedded Linux |
|---------|------|----------------|
| 인터럽트 응답 < 10µs | 적합 | 부적합 (PREEMPT_RT 패치 시 수십 µs) |
| 메모리 < 1 MB | 적합 | 부적합 |
| 파일시스템·네트워크 | 제한적 | 적합 |
| 풍부한 미들웨어 | 부적합 | 적합 |
| 보안 인증(IEC/DO) | 적합 (상용) | 복잡 |

[[Zynq MPSoC]]처럼 이종 프로세서가 있을 때는 **A53에 Linux + R5에 RTOS** 조합이 최적이다.

---

## 8. 일반적인 주의사항

- **ISR에서 블로킹 API 호출 금지**: `xQueueSend()` 대신 `xQueueSendFromISR()` 사용
- **스택 오버플로우**: `configCHECK_FOR_STACK_OVERFLOW` 활성화로 조기 탐지
- **우선순위 역전**: Mutex 사용 시 Priority Inheritance 옵션 활성화
- **동적 메모리**: 런타임 `malloc/free` 금지 → 정적 할당 또는 RTOS 전용 힙 사용

---

## 참고

- [[ARM]] — RTOS가 실행되는 프로세서 아키텍처 (Cortex-M/R)
- [[Interrupt System]] — RTOS와 인터럽트 연동 구조
- [[Bare Metal]] — RTOS 없이 하드웨어 직접 제어
- [[Zynq MPSoC]] — RPU에서 FreeRTOS 실행하는 SoC
- [[ZCU102]] — FreeRTOS + PetaLinux 동시 실행 개발 보드
- [[Embedded Linux]] — RTOS와 역할 비교
- [[PetaLinux]] — APU에서 실행되는 Linux 빌드 환경
