---
draft: false
tags:
  - network
  - switch
  - layer2
  - layer3
  - hardware
---

# Network Switch

Network Switch(네트워크 스위치)는 [[Ethernet]] 프레임을 MAC 주소 기반으로 목적지 포트로 전달하는 Layer 2 장비다. 현대 스위치는 [[VLAN]], [[Routing]], QoS, 보안 기능을 통합한 멀티레이어 장비로 발전했다.

## 개념

초기 LAN 구성에서는 허브(Hub)를 사용했다. 허브는 수신한 신호를 모든 포트로 브로드캐스트하므로 충돌 도메인이 크고 대역폭 낭비가 심했다. 스위치는 MAC 주소 테이블(CAM Table)을 유지하여 필요한 포트로만 프레임을 전달함으로써 이 문제를 해결했다.

**허브 vs 스위치**

| 구분 | 허브 | 스위치 |
|------|------|--------|
| 계층 | Layer 1 | Layer 2 (또는 L3) |
| 전달 방식 | 모든 포트 브로드캐스트 | 목적지 포트로만 전달 |
| 충돌 도메인 | 전체 공유 | 포트별 독립 |
| 대역폭 | 공유 | 포트별 전이중 |

## MAC 주소 학습 및 포워딩

스위치의 기본 동작은 세 단계로 설명할 수 있다.

1. **학습(Learning)**: 수신 프레임의 출발지 MAC 주소와 수신 포트를 CAM Table에 기록
2. **포워딩(Forwarding)**: 목적지 MAC이 테이블에 있으면 해당 포트로만 전달
3. **플러딩(Flooding)**: 목적지 MAC이 테이블에 없으면 모든 포트(브로드캐스트/멀티캐스트 포함)로 전달

CAM Table의 각 항목은 Aging Timer(일반적으로 300초)가 만료되면 삭제된다. 스위치 부팅 직후에는 테이블이 비어 있어 모든 프레임이 플러딩된다.

## 스위치 계층

### L2 스위치 (Layer 2 Switch)

- MAC 주소 기반 프레임 포워딩
- [[VLAN]](IEEE 802.1Q) 지원
- STP/RSTP/MSTP로 루프 방지
- 액세스 계층 및 배포 계층에서 사용

### L3 스위치 (Layer 3 Switch, Multi-Layer Switch)

- L2 스위칭 기능에 IP [[Routing]] 추가
- ASIC 기반 하드웨어 라우팅으로 소프트웨어 라우터보다 고속
- SVI(Switched Virtual Interface)로 VLAN 간 라우팅 처리
- OSPF, EIGRP 등 동적 라우팅 프로토콜 지원

### L4~L7 스위치 (Application-Aware Switch)

- 포트 번호, 애플리케이션 콘텐츠 기반 스위칭
- 로드밸런서, ADC(Application Delivery Controller) 범주에 해당
- 웹 서버 팜, 데이터센터 구성에 활용

## 스위칭 방식

| 방식 | 설명 | 특징 |
|------|------|------|
| Store-and-Forward | 전체 프레임 수신 후 FCS 검증, 그 후 전달 | 오류 프레임 걸러냄. 지연 높음 |
| Cut-Through | 목적지 MAC(첫 6바이트) 수신 즉시 전달 | 지연 최소화. 오류 프레임도 전달 |
| Fragment-Free | 64바이트 수신 후 전달(충돌 프레임 제거) | Cut-Through 절충안 |

산업·전술 환경에서 지연이 중요한 경우 Cut-Through 방식을 채택하고, 안정성이 중요한 경우 Store-and-Forward를 사용한다.

## 주요 기능

### VLAN

포트를 논리 그룹으로 분리하여 브로드캐스트 도메인과 보안 격리 구현. 상세 내용은 [[VLAN]] 참조.

### STP (Spanning Tree Protocol)

루프 발생 시 특정 포트를 블로킹 상태로 전환하여 브로드캐스트 폭풍 방지.

- 802.1D STP: 수렴 시간 30~50초
- 802.1w RSTP: 수렴 시간 1~2초
- 802.1s MSTP: VLAN 그룹별 독립 트리

### Link Aggregation (LAG, IEEE 802.3ad)

복수의 물리 포트를 하나의 논리 링크로 묶어 대역폭 증가 및 이중화.

### QoS (Quality of Service)

트래픽 유형별 우선순위 설정.

- 802.1p: VLAN 태그의 PCP 3비트(0~7 우선순위)
- DSCP(Differentiated Services Code Point): IP 헤더의 6비트
- 대기열(Queue) 스케줄링: WRR, SP, DWRR 등

[[VoIP]]([[SIP]], [[RTP]])는 낮은 지연을 위해 높은 우선순위(EF, Expedited Forwarding) 부여.

### Port Mirroring (SPAN)

특정 포트의 트래픽을 분석용 포트로 복사. 네트워크 분석, IDS 연동, 문제 해결에 활용.

### IGMP Snooping

멀티캐스트 트래픽을 필요한 포트로만 전달하여 불필요한 플러딩 방지. [[MCPTT]] 및 [[RTP]] 멀티캐스트 스트리밍에 중요.

## 스위치 아키텍처

### 데이터 플레인 (Data Plane)

- ASIC(Application-Specific Integrated Circuit): 고속 패킷 처리 전담 칩
- [[VSC7429]] 같은 스위치 SoC가 여기에 해당
- 라인 레이트(Line Rate)로 패킷 처리 — 포트 수와 속도에 관계없이 와이어 속도 처리

### 컨트롤 플레인 (Control Plane)

- CPU에서 STP, [[Routing]] 프로토콜, SNMP, CLI 처리
- 느린 경로(Slow Path): CPU로 올라오는 패킷 (ARP, ICMP, 라우팅 프로토콜 패킷 등)

### 관리 플레인 (Management Plane)

- CLI(SSH/Telnet/Console), SNMP, NETCONF/YANG, REST API
- 스위치 설정 및 모니터링

## 산업용 스위치

일반 상용 스위치와 달리 가혹한 환경에서 동작하도록 설계된 제품군이다.

- **동작 온도**: -40°C ~ +85°C (상용은 0~50°C)
- **내진·방진·방수**: IP67 이상 등급
- **전원 이중화**: 듀얼 DC 전원 입력
- **광섬유 인터페이스**: 장거리 연결(수 km~수십 km)
- **TSN(Time-Sensitive Networking, IEEE 802.1AS/Qbv)**: 마이크로초 단위 동기화 및 결정론적 전달, 산업 자동화에 활용

[[Tactical Communication]] 분야에서는 방폭·방진·저전력 산업용 스위치에 [[VSC7429]] 같은 내장형 스위치 SoC를 탑재한 임베디드 보드가 사용된다.

## 관리 및 모니터링

- **SNMP(Simple Network Management Protocol)**: 표준 네트워크 관리 프로토콜. MIB를 통해 포트 상태, 트래픽 카운터 등 조회
- **RMON(Remote Monitoring)**: 스위치 내부에서 트래픽 통계 수집
- **LLDP(Link Layer Discovery Protocol, IEEE 802.1AB)**: 인접 장치 자동 발견
- **CDP(Cisco Discovery Protocol)**: Cisco 독점, LLDP와 유사

## 임베디드 Linux와 스위치 드라이버

[[Embedded Linux]] 커널의 DSA(Distributed Switch Architecture) 프레임워크는 CPU에 연결된 [[Ethernet]] 스위치 칩을 통합된 방식으로 제어한다.

- 각 스위치 포트를 독립된 네트워크 인터페이스(`eth0`, `eth1` 등)로 노출
- `bridge` 명령이나 `ip link` 명령으로 VLAN 설정 가능
- [[VSC7429]]용 오픈소스 DSA 드라이버가 Linux 커널에 포함되어 있음(`drivers/net/dsa/ocelot/`)

## 관련 노트

- [[Ethernet]] — 스위치가 처리하는 L2 프레임 기술
- [[VLAN]] — 스위치의 핵심 논리 분리 기능
- [[Routing]] — L3 스위치의 IP 경로 결정
- [[VSC7429]] — 임베디드 환경에서의 스위치 SoC 구현
- [[TCP-IP]] — 스위치 위에서 동작하는 상위 프로토콜 스택
- [[VoIP]] — QoS 우선순위가 필요한 음성 트래픽
- [[SIP]] — VoIP 시그널링
- [[RTP]] — 실시간 미디어 스트리밍
- [[MCPTT]] — 미션 크리티컬 PTT 서비스
- [[Tactical Communication]] — 스위치를 활용한 전술 네트워크
