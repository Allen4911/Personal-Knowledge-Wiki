---
draft: false
tags:
  - network
  - switch
  - soc
  - microchip
  - embedded
  - vsc7429
---

# VSC7429

VSC7429(Ocelot)는 Microsemi(현 Microchip Technology)가 제조한 산업용 이더넷 스위치 SoC(System-on-Chip)다. 저전력·소형 폼팩터를 유지하면서 10/100/1000BASE-T 포트 스위칭, [[VLAN]], QoS, 네트워크 동기화 등 엔터프라이즈급 기능을 내장한 임베디드 네트워크 플랫폼이다.

## 개요

VSC7429는 Microsemi의 Ocelot 패밀리에 속하며, 에너지 효율을 강조한 산업·통신·전술 단말 분야를 겨냥한다. 동일 Ocelot 패밀리에는 VSC7424(4포트), VSC7425(6포트), VSC7428(6포트+내장 CPU), VSC7429(6포트+내장 CPU+1588/SyncE) 등이 있다.

### 주요 특징

| 항목 | 사양 |
|------|------|
| 포트 수 | 6× 10/100/1000BASE-T (SGMII/RGMII) |
| 내장 CPU | MIPS 24KEc(340 MHz) |
| 패킷 버퍼 | 2 MB 내장 SRAM |
| VLAN | IEEE 802.1Q, QinQ(802.1ad) |
| 타이밍 | IEEE 1588v2 PTP, SyncE(G.8261) |
| 관리 인터페이스 | SPI, MIIM(MDIO), PCIe, PI(Parallel Interface) |
| 전력 소비 | 약 2~3 W (전체 부하) |
| 패키지 | 256-ball BGA |

## 아키텍처

VSC7429는 스위치 코어, 내장 CPU, PHY 제어, 타이밍 엔진, 패킷 프로세서 등을 하나의 칩에 통합한다.

### 스위치 코어 (Switch Core)

- 와이어 속도(Wire-Speed) L2/L3 패킷 포워딩
- 룩업 테이블: MAC 주소 테이블, [[VLAN]] 테이블, ACL 테이블
- Store-and-Forward 방식 또는 Cut-Through 선택 가능
- 내부 패브릭: 6Gbps 논블로킹 크로스바 구조

### 내장 MIPS CPU

- MIPS 24KEc 코어(340 MHz), 하드웨어 부동소수점 지원
- 32KB I-Cache, 16KB D-Cache
- DDR2/DDR3 외부 메모리 컨트롤러
- [[Embedded Linux]] 운용 가능: 메인라인 Linux 커널에 BSP 포함

### PHY 제어

- 내장 PHY 없음 — 외부 PHY 칩을 SGMII 또는 RGMII로 연결
- MDIO(Management Data Input/Output)로 외부 PHY 레지스터 접근
- 대표 외부 PHY: VSC8514(Quad PHY), VSC8522 등 Microsemi 자사 제품 또는 범용 PHY

### 패킷 프로세서 (Frame Processor, VCAP)

VCAP(Versatile Content Aware Processor)는 VSC7429의 고급 패킷 처리 엔진이다.

- **IS1(Ingress Stage 1)**: 수신 분류 — VLAN 태그 처리, QoS 매핑
- **IS2(Ingress Stage 2)**: ACL — 포트·MAC·IP·프로토콜 기반 허용/차단
- **ES0(Egress Stage 0)**: 송신 VLAN 태그 추가/제거/수정, QinQ 처리

## 주요 기능 상세

### VLAN 및 QinQ

- 4K VLAN 테이블
- IEEE 802.1Q Access/Trunk/Hybrid 포트 설정
- IEEE 802.1ad(QinQ) 이중 태깅: 전술 및 통신 사업자 환경에서 멀티 테넌시 구현
- PVLAN(Private VLAN): Isolated/Community/Promiscuous 포트 분리
- 상세 개념은 [[VLAN]] 참조

### IEEE 1588v2 PTP (Precision Time Protocol)

- 하드웨어 타임스탬프 엔진 내장 — 나노초(ns) 단위 정밀도
- **Boundary Clock(BC)**: 여러 PTP 도메인 간 정밀 시간 전달
- **Transparent Clock(TC)**: 통과 지연(residence time)을 보정하여 전달
- End-to-End(E2E) 및 Peer-to-Peer(P2P) 딜레이 메커니즘 지원
- [[Tactical Communication]] 및 [[MCPTT]] 환경에서 망 전체 동기화에 활용

### SyncE (Synchronous Ethernet, ITU-T G.8261)

- [[Ethernet]] 링크를 통해 주파수 동기화 신호 전달
- SDH/SONET 전화망 수준의 주파수 정확도(±4.6 ppm)
- ESMC(Ethernet Synchronization Messaging Channel) 프로토콜로 SSM(Synchronization Status Message) 교환
- 기지국(BTS/eNB/gNB) 연결, 전술 무선 장비 클럭 동기화에 사용

### QoS 및 트래픽 셰이핑

- 8개의 우선순위 큐(포트당)
- 스케줄링: SP(Strict Priority), WFQ(Weighted Fair Queuing), DWRR
- 포트 및 큐별 셰이퍼(Shaper): CIR/EIR(Committed/Excess Information Rate) 설정
- 802.1p PCP 및 IP DSCP 기반 큐 매핑
- [[RTP]] 미디어 트래픽의 낮은 지연 보장

### ACL (Access Control List)

IS2 VCAP 기반 ACL로 포트별·VLAN별·IP별 세밀한 접근 제어를 수행한다.

- 최대 256개 ACL 규칙
- 액션: 허용, 차단, 미러링, 리마킹(DSCP/PCP 변경)
- [[Tactical Communication]] 환경의 보안 격리에 활용

### 포트 미러링

임의 포트의 수신/송신 트래픽을 분석 포트로 복사. Wireshark 등 분석 도구와 연동.

### IGMP Snooping

멀티캐스트 그룹 정보를 수집하여 필요 포트로만 멀티캐스트 전달. [[RTP]] 멀티캐스트 스트리밍 효율화.

## Linux 커널 드라이버

VSC7429(Ocelot)용 드라이버는 Linux 메인라인에 포함되어 있다.

- **경로**: `drivers/net/dsa/ocelot/` (DSA 기반) 또는 `drivers/net/ethernet/mscc/`
- **DSA(Distributed Switch Architecture)**: 각 스위치 포트를 독립 네트워크 인터페이스로 노출
- 내장 MIPS CPU에서 [[Embedded Linux]]를 직접 실행하거나, 외부 SoC([[Zynq MPSoC]] 등)에서 SPI/PCIe를 통해 VSC7429를 제어

### SPI를 통한 외부 제어

VSC7429가 Slave 모드일 때 외부 호스트 CPU(예: [[Zynq MPSoC]])가 SPI로 내부 레지스터에 접근하는 방식이다.

- VSC7429 내부 레지스터 맵은 32비트 주소 공간으로 구성
- SPI 프레임: 주소(24비트) + R/W 비트 + 데이터(32비트)
- Linux `regmap-spi` 및 Ocelot 드라이버로 추상화

### 레지스터 구조

VSC7429 레지스터는 기능 블록별로 그룹화되어 있다.

- **SYS**: 시스템 제어, 클럭 설정
- **ANA**: 분석기(MAC 학습, VLAN, ACL)
- **REW**: 리라이터(프레임 수정, 태깅)
- **QS**: 큐 시스템(버퍼, 스케줄러)
- **PTP**: 타임스탬프 엔진
- **PORT**: 포트별 설정

## 활용 사례

### 전술 통신 단말

[[Tactical Communication]] 장비에서 다수의 통신 인터페이스(무선 링크, 유선 Ethernet, 광섬유)를 단일 스위치로 통합한다.

- 포트별 VLAN으로 지휘망/작전망/행정망 분리
- PTP/SyncE로 전술 망 전체 시간 동기화
- ACL로 인가된 단말만 통신 허용

### MCPTT/VoIP 게이트웨이

[[MCPTT]] 및 [[VoIP]] 서비스를 위한 게이트웨이 장비에 탑재된다.

- [[SIP]] 시그널링과 [[RTP]] 미디어 트래픽의 QoS 분리
- Low-latency 큐로 음성 트래픽 우선 처리
- PTP로 패킷망 지연 측정 및 동기화

### 산업 자동화

PLC(Programmable Logic Controller), HMI(Human Machine Interface), 센서 네트워크를 연결하는 산업 Ethernet 스위치 코어로 사용한다.

- 광온도 범위(-40~85°C) 동작
- 결정론적 지연이 필요한 실시간 제어에 SyncE 활용

## 개발 및 디버깅

- **Microsemi Ocelot SDK**: 레지스터 접근 API, 드라이버, 예제 제공
- **MESA(Microsemi Ethernet Switch API)**: 오픈소스로 공개된 고수준 C API
- **JTAG**: 내장 MIPS CPU 디버깅
- **LED 매핑**: 각 포트의 Link/Activity 상태를 GPIO로 출력

MESA API를 사용하면 복잡한 레지스터 조작 없이 `mesa_vlan_port_conf_set()`, `mesa_qos_port_conf_set()` 등의 함수로 VLAN/QoS 설정이 가능하다.

## 관련 노트

- [[Ethernet]] — VSC7429가 처리하는 L2 프레임 기술
- [[VLAN]] — VSC7429의 핵심 기능인 논리 네트워크 분리
- [[Network Switch]] — VSC7429가 구현하는 스위칭 기능
- [[TCP-IP]] — VSC7429 위에서 동작하는 상위 프로토콜
- [[Routing]] — VSC7429 내장 CPU의 소프트웨어 라우팅
- [[SIP]] — VoIP 시그널링 트래픽 처리
- [[RTP]] — 실시간 미디어 트래픽 QoS 처리
- [[VoIP]] — 음성 서비스를 위한 스위칭 인프라
- [[MCPTT]] — 미션 크리티컬 PTT 서비스 연동
- [[Tactical Communication]] — 전술 단말 네트워크 인프라
- [[Embedded Linux]] — VSC7429 내장 MIPS에서 운용하는 OS
- [[Zynq MPSoC]] — VSC7429와 연동되는 외부 SoC 플랫폼
