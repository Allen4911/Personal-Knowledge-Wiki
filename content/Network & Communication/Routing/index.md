---
draft: false
tags:
  - network
  - routing
  - layer3
  - protocol
---

# Routing

Routing(라우팅)은 네트워크에서 패킷이 출발지에서 목적지까지 이동할 경로를 결정하는 과정이다. [[TCP-IP]] 모델의 인터넷 계층(Layer 3)에서 동작하며, 라우터(Router)가 이를 수행하는 핵심 장치다.

## 개념

라우터는 수신한 IP 패킷의 목적지 주소를 **라우팅 테이블(Routing Table)**과 대조하여 다음 홉(Next Hop)을 결정한다. 라우팅 테이블에는 목적지 네트워크 대역, 넥스트 홉 주소, 출력 인터페이스, 메트릭(경로 비용) 등이 기록된다.

패킷이 라우터를 하나 통과할 때마다 TTL(Time to Live) 값이 1 감소한다. TTL이 0이 되면 패킷을 폐기하고 ICMP "Time Exceeded" 메시지를 출발지로 반환한다.

## 라우팅 방식 분류

### 정적 라우팅 (Static Routing)

관리자가 수동으로 라우팅 테이블에 경로를 입력하는 방식이다.

- 소규모 네트워크, 단순한 토폴로지에 적합
- 설정이 간단하고 라우팅 오버헤드가 없음
- 네트워크 변화에 자동으로 대응하지 못함
- 기본 경로(Default Route): `0.0.0.0/0` — 일치하는 경로가 없을 때 사용하는 마지막 수단

### 동적 라우팅 (Dynamic Routing)

라우팅 프로토콜을 통해 라우터들이 자동으로 경로 정보를 교환하고 테이블을 갱신하는 방식이다.

- 네트워크 장애나 토폴로지 변경에 자동 대응
- 대규모 네트워크에서 필수적
- **수렴 시간(Convergence Time)**: 네트워크 변화 후 모든 라우터 테이블이 일관된 상태가 되는 데 걸리는 시간

## 주요 라우팅 프로토콜

### IGP (Interior Gateway Protocol) — 동일 AS 내부

**OSPF (Open Shortest Path First)**
- 링크 상태(Link-State) 알고리즘 기반
- Dijkstra 알고리즘으로 최단 경로 계산
- 빠른 수렴, 대규모 네트워크 지원
- Area 분리로 계층적 구조 구성 가능
- 메트릭: 링크 비용(Cost) = 기준 대역폭 / 실제 대역폭

**RIP (Routing Information Protocol)**
- 거리 벡터(Distance-Vector) 알고리즘 기반
- 홉 수(Hop Count)를 메트릭으로 사용, 최대 15홉
- 30초마다 전체 라우팅 테이블 브로드캐스트
- 소규모 네트워크에서만 실용적
- RIPv2: 서브넷 마스크 지원 및 멀티캐스트 업데이트

**EIGRP (Enhanced Interior Gateway Routing Protocol)**
- Cisco 독점 프로토콜(이후 일부 개방)
- DUAL(Diffusing Update Algorithm) 사용
- 빠른 수렴, 부분 업데이트로 트래픽 절감
- 복합 메트릭: 대역폭, 지연, 신뢰도, 부하

**IS-IS (Intermediate System to Intermediate System)**
- 링크 상태 프로토콜, OSPF와 유사
- 대형 ISP 백본 네트워크에서 선호
- IP와 독립적으로 설계되어 다양한 프로토콜 지원

### EGP (Exterior Gateway Protocol) — AS 간

**BGP (Border Gateway Protocol)**
- 인터넷의 핵심 라우팅 프로토콜(현재 BGP-4)
- 경로 벡터(Path-Vector) 알고리즘 기반
- AS_PATH, NEXT_HOP, LOCAL_PREF, MED 등 다양한 속성으로 경로 선택 정책 수립
- 수렴 속도가 느리지만 대규모 네트워크에서 안정적
- iBGP(동일 AS 내)와 eBGP(AS 간) 두 종류로 운용

## 라우팅 메트릭 비교

| 프로토콜 | 알고리즘 | 메트릭 | AD값 |
|---------|---------|--------|------|
| OSPF | Link-State | Cost | 110 |
| RIP | Distance-Vector | Hop Count | 120 |
| EIGRP | DUAL | 복합 | 90(internal) |
| IS-IS | Link-State | Cost | 115 |
| BGP | Path-Vector | AS_PATH 등 | 20(eBGP) |
| Static | — | — | 1 |

**AD(Administrative Distance)**: 동일 목적지에 여러 프로토콜이 경로를 제공할 때 우선순위를 결정하는 값. 낮을수록 우선

## 경로 선택 기준

1. **Longest Prefix Match**: 목적지 IP와 가장 길게 일치하는 네트워크 대역 선택
2. **Administrative Distance**: 복수 라우팅 소스 간 우선순위
3. **Metric**: 동일 AD의 복수 경로 간 최적 경로 선택

## ECMP (Equal-Cost Multi-Path)

동일한 메트릭의 경로가 여러 개일 때 부하를 분산하는 기법이다. OSPF, BGP 등에서 지원하며, 패킷을 여러 경로에 나누어 전송하여 대역폭 활용도를 높인다.

## 정책 기반 라우팅 (Policy-Based Routing, PBR)

목적지 IP뿐 아니라 출발지 IP, 프로토콜, 포트 번호 등 다양한 조건으로 경로를 결정하는 방식이다. 트래픽 엔지니어링, QoS 구현에 활용된다.

## L3 스위칭

[[Network Switch]]에 라우팅 기능을 내장한 것을 L3 스위치(Layer 3 Switch) 또는 멀티레이어 스위치라고 한다. ASIC 기반 하드웨어 포워딩으로 소프트웨어 라우터보다 고속으로 동작한다.

- VLAN 간 라우팅(Inter-VLAN Routing)을 별도 라우터 없이 처리
- 기업 내부 코어/배포 계층에서 주로 사용
- [[VLAN]] 인터페이스(SVI, Switched Virtual Interface)에 IP를 부여하여 게이트웨이 역할 수행

## VRF (Virtual Routing and Forwarding)

단일 라우터/스위치에서 복수의 독립적인 라우팅 테이블을 운용하는 가상화 기법이다.

- 고객별로 분리된 라우팅 테이블 제공(MPLS VPN 등에서 활용)
- 동일 IP 대역을 중복 사용하는 환경에서 격리 보장

## 임베디드/전술 통신에서의 라우팅

[[Tactical Communication]] 환경에서는 Ad-hoc 네트워크에 적합한 동적 라우팅 프로토콜이 필요하다.

- **OLSR(Optimized Link State Routing)**: MANET(이동형 애드혹 네트워크)용 표준
- **AODV(Ad-hoc On-Demand Distance Vector)**: 경로 필요 시에만 발견 절차 수행
- [[Embedded Linux]] 기반 SBC에서 `quagga`, `frr(FRRouting)` 등의 라우팅 데몬을 활용

## 관련 노트

- [[TCP-IP]] — 라우팅이 동작하는 인터넷 계층
- [[Ethernet]] — 라우터 간 물리 연결 매체
- [[VLAN]] — L3 라우팅과 연계한 논리 네트워크 분리
- [[Network Switch]] — L3 스위치의 하드웨어 기반 라우팅
- [[Tactical Communication]] — 이동형 전술 네트워크에서의 라우팅
