---
draft: false
tags:
  - network
  - ethernet
  - layer2
  - protocol
---

# Ethernet

Ethernet은 가장 널리 보급된 유선 LAN(Local Area Network) 기술로, IEEE 802.3 표준에 정의되어 있다. OSI 모델의 물리 계층(Layer 1)과 데이터링크 계층(Layer 2)에 해당하며, 현대 네트워크 인프라의 기반을 이룬다.

## 개념

Ethernet은 원래 1970년대 Xerox PARC에서 개발된 CSMA/CD(Carrier Sense Multiple Access with Collision Detection) 기반 공유 매체 기술로 출발했다. 이후 전이중(Full-Duplex) 스위치 기반 구조로 발전하면서 CSMA/CD는 사실상 사용되지 않게 되었다.

Ethernet 네트워크에서 데이터의 기본 전송 단위는 **프레임(Frame)**이다. 각 장치는 고유한 **MAC 주소**(48비트, 예: 00:1A:2B:3C:4D:5E)로 식별된다.

## Ethernet 프레임 구조

| 필드 | 크기 | 설명 |
|------|------|------|
| Preamble | 7바이트 | 동기화 패턴 (0xAA 반복) |
| SFD | 1바이트 | Start Frame Delimiter (0xAB) |
| 목적지 MAC | 6바이트 | 수신 장치 MAC 주소 |
| 출발지 MAC | 6바이트 | 송신 장치 MAC 주소 |
| EtherType / Length | 2바이트 | 상위 프로토콜(0x0800=IPv4, 0x0806=ARP, 0x8100=VLAN) |
| Payload | 46~1500바이트 | [[TCP-IP]] 패킷 등 상위 계층 데이터 |
| FCS | 4바이트 | CRC-32 오류 검출 |

**MTU(Maximum Transmission Unit)**: 기본 1500바이트. Jumbo Frame을 활성화하면 최대 9000바이트까지 가능하며 대용량 데이터 전송 효율을 높인다.

## 속도 및 규격

| 규격 | 속도 | 매체 |
|------|------|------|
| 10BASE-T | 10 Mbps | UTP 케이블(Cat3 이상) |
| 100BASE-TX (Fast Ethernet) | 100 Mbps | UTP 케이블(Cat5 이상) |
| 1000BASE-T (Gigabit Ethernet) | 1 Gbps | UTP 케이블(Cat5e 이상) |
| 1000BASE-SX/LX | 1 Gbps | 광섬유 |
| 10GBASE-T | 10 Gbps | UTP 케이블(Cat6A 이상) |
| 10GBASE-SR/LR | 10 Gbps | 광섬유 |
| 25G/40G/100G/400G | 고속 | 광섬유/DAC/AEC |

임베디드 및 산업용 네트워크에서는 주로 10/100/1000BASE-T가 사용된다.

## MAC 주소

- 48비트(6바이트) 고유 식별자
- OUI(Organizationally Unique Identifier): 상위 24비트, 제조사 할당
- 나머지 24비트: 제조사가 장치별로 부여
- **브로드캐스트 주소**: FF:FF:FF:FF:FF:FF — 동일 네트워크 세그먼트의 모든 장치에 전달
- **멀티캐스트 주소**: 첫 번째 바이트의 LSB가 1인 주소

[[Network Switch]]는 MAC 주소 테이블(CAM Table)을 유지하여, 수신한 프레임의 출발지 MAC을 포트와 매핑하고 목적지 MAC을 가진 포트로만 프레임을 전달한다.

## Auto-Negotiation

PHY(Physical Layer Device) 간에 속도(10/100/1000)와 이중화 방식(Half/Full Duplex)을 자동 협상하는 메커니즘이다. IEEE 802.3u에서 정의되었으며, Fast Link Pulse(FLP) 신호를 교환하여 양단이 지원하는 최고 성능으로 링크를 수립한다.

[[VSC7429]] 같은 산업용 스위치 칩에서는 각 포트의 Auto-Negotiation 파라미터를 레지스터로 제어한다.

## VLAN 태깅 (IEEE 802.1Q)

Ethernet 프레임에 4바이트 태그를 삽입하여 논리적 네트워크([[VLAN]])를 구분한다.

- **TPID**: 0x8100 (VLAN 태그임을 표시)
- **PCP(Priority Code Point)**: 3비트, QoS 우선순위(0~7)
- **DEI(Drop Eligible Indicator)**: 1비트, 혼잡 시 폐기 우선순위
- **VID(VLAN Identifier)**: 12비트, 0~4095 범위의 VLAN ID

## 전이중(Full-Duplex) 동작

현대 Ethernet은 스위치를 중심으로 포인트-투-포인트(Point-to-Point) 연결을 구성하므로, 송신과 수신이 동시에 이루어지는 Full-Duplex가 기본이다. 이로 인해 충돌(Collision)이 발생하지 않아 CSMA/CD가 불필요하다.

## 링크 집합(Link Aggregation, IEEE 802.3ad/LACP)

여러 Ethernet 포트를 하나의 논리 링크로 묶어 대역폭을 늘리거나 이중화를 구현한다.

- **LACP(Link Aggregation Control Protocol)**: 양단 장치 간 자동으로 집합 그룹 협상
- [[Network Switch]]와 서버/NAS 연동 시 자주 사용
- 로드밸런싱 방식: src/dst MAC, src/dst IP, 포트 번호 등 조합

## 임베디드 환경에서의 Ethernet

[[Zynq MPSoC]], [[ZCU102]] 같은 SoC는 내장 GEM(Gigabit Ethernet MAC)을 갖추고, 외부 PHY 칩과 RGMII/SGMII 인터페이스로 연결된다.

- **RGMII(Reduced GMII)**: 1 Gbps용 MII 변형, 핀 수가 적음
- **SGMII**: 직렬 1 Gbps 인터페이스, 광섬유 SFP 연결에 유용
- [[Linux Driver]] 관점에서 Ethernet MAC은 `net_device` 드라이버로 등록되며, PHY는 `phy_device`로 관리

## STP (Spanning Tree Protocol, IEEE 802.1D)

Ethernet 네트워크에서 루프 발생 시 브로드캐스트 폭풍을 방지하기 위한 프로토콜이다.

- **RSTP(Rapid STP, 802.1w)**: 수렴 시간을 수 초 이내로 단축
- **MSTP(Multiple STP, 802.1s)**: VLAN별 독립 트리 구성 가능
- 현대 [[Network Switch]]에서는 RSTP 또는 MSTP가 기본 적용된다.

## 관련 노트

- [[TCP-IP]] — Ethernet 위에서 동작하는 네트워크/전송 계층 프로토콜
- [[VLAN]] — Ethernet 프레임 태깅을 통한 논리 네트워크 분리
- [[Network Switch]] — Ethernet 프레임 스위칭 장비
- [[VSC7429]] — 산업용 Ethernet 스위치 SoC
- [[Routing]] — L3 이상에서의 경로 결정
