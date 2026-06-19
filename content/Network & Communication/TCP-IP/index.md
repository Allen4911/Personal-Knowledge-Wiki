---
draft: false
tags:
  - network
  - protocol
  - tcp
  - ip
---

# TCP/IP

TCP/IP는 인터넷과 대부분의 현대 네트워크에서 사용하는 핵심 통신 프로토콜 스택이다. Transmission Control Protocol(TCP)과 Internet Protocol(IP) 두 프로토콜의 이름을 합쳐 부르지만, 실제로는 여러 계층의 프로토콜 집합 전체를 가리킨다.

## 개념

TCP/IP 모델은 4개 계층으로 구성된다.

| 계층 | 이름 | 대표 프로토콜 |
|------|------|--------------|
| 4 | 응용(Application) | HTTP, FTP, SSH, DNS, SIP, RTP |
| 3 | 전송(Transport) | TCP, UDP |
| 2 | 인터넷(Internet) | IP, ICMP, ARP |
| 1 | 네트워크 접근(Network Access) | Ethernet, Wi-Fi |

OSI 7계층 모델보다 단순하며, 실제 구현과 운용 관점에서 업계 표준으로 자리잡았다.

### IP (Internet Protocol)

IP는 패킷을 발신지에서 목적지까지 전달하는 비연결형(connectionless) 프로토콜이다.

- **IPv4**: 32비트 주소 체계(예: 192.168.1.1), 약 43억 개의 주소 공간
- **IPv6**: 128비트 주소 체계(예: 2001:db8::1), 사실상 무한한 주소 공간
- IP 자체는 신뢰성을 보장하지 않는다. 패킷 손실·순서 뒤바뀜·중복 수신이 발생할 수 있다.
- [[Routing]] 프로토콜(OSPF, BGP 등)을 통해 최적 경로를 선택한다.

### TCP (Transmission Control Protocol)

TCP는 신뢰성 있는 연결 지향(connection-oriented) 전송 프로토콜이다.

- **3-way handshake**: SYN → SYN-ACK → ACK 과정으로 연결 수립
- **흐름 제어(Flow Control)**: 슬라이딩 윈도우(Sliding Window)로 수신 측 처리 속도에 맞게 전송량 조절
- **혼잡 제어(Congestion Control)**: Slow Start, Congestion Avoidance, Fast Retransmit/Recovery
- **순서 보장**: 시퀀스 번호(Sequence Number)로 패킷 순서 재조립
- **에러 검출 및 재전송**: ACK/NACK 기반으로 손실 패킷 재전송

### UDP (User Datagram Protocol)

UDP는 비연결형 전송 프로토콜로 TCP에 비해 오버헤드가 작다.

- 신뢰성보다 속도가 중요한 애플리케이션에 사용
- 실시간 음성/영상([[RTP]]), DNS 쿼리, 게임 등에 활용
- 헤더 크기 8바이트(TCP는 최소 20바이트)

## IP 주소 체계

### 서브넷(Subnet)

IP 주소를 네트워크 부분과 호스트 부분으로 나누는 방법이다.

- **CIDR 표기**: 192.168.10.0/24 — 앞 24비트가 네트워크 주소
- **서브넷 마스크**: /24 = 255.255.255.0
- 서브네팅을 통해 하나의 큰 네트워크를 여러 작은 네트워크([[VLAN]])로 분할

### 사설 IP 대역

| 대역 | 범위 |
|------|------|
| Class A | 10.0.0.0/8 |
| Class B | 172.16.0.0/12 |
| Class C | 192.168.0.0/16 |

### NAT (Network Address Translation)

사설 IP ↔ 공인 IP 변환으로 IPv4 주소 고갈 문제를 완화한다. 대부분의 가정용 공유기와 기업 방화벽에서 사용한다.

## 주요 포트 번호

| 포트 | 프로토콜 |
|------|---------|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 5060 | [[SIP]] |
| 5004 | [[RTP]] |

## 패킷 구조

### IPv4 헤더 주요 필드

- **Version**: IP 버전(4 또는 6)
- **TTL(Time To Live)**: 패킷이 거쳐갈 수 있는 최대 라우터 홉 수. 0이 되면 폐기
- **Protocol**: 상위 프로토콜 번호(TCP=6, UDP=17, ICMP=1)
- **Source/Destination Address**: 출발지/목적지 IP 주소
- **Checksum**: 헤더 무결성 검사

### TCP 헤더 주요 필드

- **Source/Destination Port**: 포트 번호로 애플리케이션 식별
- **Sequence/Acknowledgment Number**: 순서 보장 및 확인 응답
- **Flags**: SYN, ACK, FIN, RST, PSH 등 제어 비트
- **Window Size**: 흐름 제어를 위한 수신 가능 크기

## 임베디드 시스템에서의 TCP/IP

임베디드 환경([[Embedded Linux]], [[Bare Metal]])에서는 경량 TCP/IP 스택이 사용된다.

- **lwIP(Lightweight IP)**: 메모리 제약이 심한 MCU 환경에서 널리 쓰이는 오픈소스 스택
- **uIP**: 8/16비트 MCU를 위한 초경량 스택
- [[Zynq MPSoC]], [[ZCU102]] 같은 SoC에서는 [[Embedded Linux]] 상의 표준 Linux 네트워크 스택을 사용

[[Network Switch]]나 [[VSC7429]] 같은 하드웨어 스위치 칩은 Layer 2에서 MAC/Ethernet 프레임을 처리하고, IP 레이어 이상은 CPU 소프트웨어나 별도 NPU가 담당한다.

## 관련 도구

- **ping**: ICMP Echo Request/Reply로 IP 연결성 테스트
- **traceroute / tracert**: TTL을 1씩 증가시켜 경로상 라우터 홉을 추적
- **tcpdump / Wireshark**: 패킷 캡처 및 프로토콜 분석
- **netstat / ss**: 소켓 상태 및 연결 목록 확인
- **iptables / nftables**: Linux 방화벽 및 NAT 규칙 설정

## 관련 노트

- [[Ethernet]] — 물리/데이터링크 계층, TCP/IP 패킷을 실어 나르는 매체
- [[Routing]] — IP 패킷의 경로 결정 프로토콜
- [[VLAN]] — 네트워크 논리 분할
- [[Network Switch]] — Ethernet 프레임 스위칭 장비
- [[SIP]] — 응용 계층 시그널링 프로토콜
- [[RTP]] — 실시간 미디어 전송 프로토콜
- [[VoIP]] — 음성 통신의 TCP/IP 적용
