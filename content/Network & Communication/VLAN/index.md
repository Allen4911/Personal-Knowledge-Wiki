---
draft: false
tags:
  - network
  - vlan
  - layer2
  - switch
---

# VLAN

VLAN(Virtual LAN, 가상 LAN)은 물리적 연결과 무관하게 네트워크를 논리적으로 분리하는 기술이다. IEEE 802.1Q 표준에 정의되어 있으며, [[Network Switch]]의 핵심 기능 중 하나다.

## 개념

전통적인 Ethernet LAN에서 동일 세그먼트의 모든 장치는 같은 브로드캐스트 도메인을 공유한다. 장치가 늘어날수록 브로드캐스트 트래픽이 증가하고, 보안 격리가 어려워진다.

VLAN은 하나의 물리 스위치를 여러 개의 독립된 가상 스위치처럼 분리한다.

- 서로 다른 VLAN 간 통신은 [[Routing]](Layer 3)이 필요
- 각 VLAN은 독립된 브로드캐스트 도메인 구성
- 보안: VLAN 간 트래픽 격리로 무단 접근 방지
- 유연성: 물리적 위치와 무관하게 논리 그룹 구성 가능

## IEEE 802.1Q 태깅

[[Ethernet]] 프레임에 4바이트 VLAN 태그를 삽입하는 표준이다.

| 비트 | 필드 | 설명 |
|------|------|------|
| 16비트 | TPID | 0x8100 — VLAN 태그 식별자 |
| 3비트 | PCP | Priority Code Point — QoS 우선순위(0~7) |
| 1비트 | DEI | Drop Eligible Indicator — 혼잡 시 폐기 여부 |
| 12비트 | VID | VLAN ID — 0~4095(유효 범위 1~4094) |

**예약 VID**:
- VID 0: 우선순위 태깅만(VLAN 미지정)
- VID 1: 대부분 스위치의 기본(Native) VLAN
- VID 4095: 예약

## 포트 모드

### Access 포트

- 단일 VLAN에만 속하는 포트
- PC, 서버, IP 전화기 등 End-Device에 연결
- 수신 프레임에 VLAN 태그가 없으면 포트의 Access VLAN ID를 부여
- 송신 시 VLAN 태그를 제거하여 전달 (End-Device는 VLAN을 인식하지 못해도 됨)

### Trunk 포트

- 여러 VLAN의 트래픽을 하나의 링크로 전달
- [[Network Switch]] 간 연결, 스위치-라우터 간 연결에 사용
- 프레임에 802.1Q 태그를 유지한 채 전달
- **Native VLAN**: Trunk 포트에서 태그 없이 전달되는 VLAN. 양단이 동일해야 함(보안 취약점 주의)

### Hybrid 포트

- Trunk와 Access의 혼합 방식. 일부 VLAN은 태그 있음, 일부는 태그 없음
- Cisco 환경에서는 잘 사용하지 않으나 일부 벤더(Huawei 등)에서 지원

## Inter-VLAN Routing

서로 다른 VLAN 간 통신을 위해 Layer 3 장비가 필요하다.

### Router-on-a-Stick

단일 라우터 인터페이스를 서브인터페이스(Sub-Interface)로 분할하여 각 VLAN의 게이트웨이 역할 수행.

스위치에서 라우터 연결 포트를 Trunk로 설정하고, 라우터에서 `encapsulation dot1Q <VID>` 명령으로 각 서브인터페이스에 VLAN을 매핑한다.

### L3 스위치 (SVI 방식)

[[Network Switch]]에 SVI(Switched Virtual Interface)를 생성하여 각 VLAN의 게이트웨이로 사용한다. 별도 라우터 없이 스위치 내에서 VLAN 간 라우팅을 처리한다. 처리 속도가 빠르고 구성이 단순하다.

## VLAN 활용 사례

### 보안 격리

- **관리 VLAN**: 네트워크 장비 관리용 별도 VLAN (예: VLAN 99)
- **사용자 VLAN**: 일반 PC 트래픽
- **서버 VLAN**: 서버 팜 격리
- **IoT/OT VLAN**: 제조·산업 설비 트래픽 분리

### VoIP 품질 보장

[[SIP]] 및 [[RTP]] 기반 IP 전화([[VoIP]])에서 Voice VLAN을 별도로 구성하여 QoS 우선순위를 높인다. Cisco IP Phone은 두 개의 802.1Q 태그를 처리할 수 있어, 음성(Voice VLAN)과 데이터(Data VLAN)를 같은 포트에서 분리 처리한다.

### 전술 통신 네트워크

[[Tactical Communication]] 환경에서 지휘망, 작전망, 행정망을 VLAN으로 분리하여 단일 인프라에서 보안 격리를 유지한다.

### MCPTT

[[MCPTT]] 서비스에서 우선순위가 높은 PTT 트래픽과 일반 데이터 트래픽을 VLAN으로 분리하여 지연 최소화 및 QoS 보장.

## Private VLAN (PVLAN)

하나의 VLAN 내에서 포트 간 통신을 더 세밀하게 제어하는 기술이다.

- **Primary VLAN**: 외부와의 통신 허용
- **Isolated VLAN**: 동일 VLAN 내 다른 Isolated 포트와 통신 불가(서버 간 격리)
- **Community VLAN**: 같은 Community 내에서는 통신 허용, 다른 Community와는 불가

데이터센터 환경에서 테넌트 간 격리에 주로 사용한다.

## QinQ (IEEE 802.1ad, Double Tagging)

VLAN 태그를 이중으로 쌓는 기술이다.

- 서비스 제공자(SP)가 고객 VLAN을 자신의 네트워크 VLAN으로 감싸는 형태
- 고객 VLAN(C-VLAN, 내부 태그)과 서비스 제공자 VLAN(S-VLAN, 외부 태그)으로 구성
- TPID: 0x88A8(S-VLAN), 0x8100(C-VLAN)
- [[VSC7429]] 같은 산업용 스위치 칩에서 QinQ를 하드웨어로 처리

## 스패닝 트리와 VLAN

기본 STP(IEEE 802.1D)는 VLAN을 구분하지 않고 단일 트리만 구성한다.

- **PVST+(Per-VLAN Spanning Tree Plus)**: Cisco 독점, VLAN마다 독립 STP 인스턴스
- **MSTP(Multiple Spanning Tree, 802.1s)**: 표준 기반, VLAN 그룹별 STP 인스턴스 구성. 부하 분산 가능: VLAN 10·30은 인스턴스1의 루트로, VLAN 20·40은 인스턴스2의 루트로 설정

## 임베디드 시스템에서의 VLAN

[[Embedded Linux]]에서 `8021q` 커널 모듈을 통해 VLAN 인터페이스를 생성할 수 있다.

```bash
# VLAN 10 인터페이스 생성 (eth0 기반)
ip link add link eth0 name eth0.10 type vlan id 10
ip addr add 192.168.10.100/24 dev eth0.10
ip link set eth0.10 up
```

[[VSC7429]] 같은 하드웨어 스위치 칩의 경우, 드라이버를 통해 칩 내부의 VLAN 테이블을 직접 설정하거나 DSA(Distributed Switch Architecture) 프레임워크를 활용한다.

## 관련 노트

- [[Ethernet]] — VLAN 태깅의 기반이 되는 L2 프레임 구조
- [[Network Switch]] — VLAN을 실제로 구현하는 하드웨어
- [[Routing]] — VLAN 간 통신을 위한 L3 라우팅
- [[VSC7429]] — VLAN 및 QinQ를 지원하는 산업용 스위치 SoC
- [[TCP-IP]] — VLAN 위에서 동작하는 상위 프로토콜
- [[SIP]] — Voice VLAN에서 주로 사용하는 시그널링
- [[RTP]] — Voice VLAN에서 실시간 미디어 전송
- [[VoIP]] — VLAN 기반 음성 서비스
- [[MCPTT]] — 우선순위 기반 VLAN 활용 통신 서비스
- [[Tactical Communication]] — 군용/전술 환경에서의 VLAN 활용
