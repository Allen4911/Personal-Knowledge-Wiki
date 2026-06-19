---
title: MCPTT (Mission Critical Push-to-Talk)
tags:
  - Network
  - MCPTT
  - PTT
  - 미션크리티컬
  - LTE
  - 5G
draft: false
---

# MCPTT (Mission Critical Push-to-Talk)

> 경찰·소방·군·재난 대응 등 미션 크리티컬 조직이 LTE/5G 광대역 네트워크 위에서 사용하는 그룹 음성 통신 표준. 3GPP에서 정의하며 [[SIP]] + [[RTP]] 기반으로 기존 PMR(전문 이동 무선) 기능을 IP 망에서 구현한다.

관련 개념: [[VoIP]] · [[SIP]] · [[RTP]] · [[Tactical Communication]]

---

## 1. 배경: 왜 MCPTT인가

기존 PMR(Tetra, P25, DMR)은 전용 주파수를 사용해 신뢰성이 높지만 대역폭이 제한적이고 멀티미디어 전송이 어렵다. LTE/5G 기반 MCPTT는 다음을 동시에 제공한다.

- 기존 PTT와 동등한 반이중(Half-Duplex) 그룹 통화
- 광대역 데이터(영상, 사진, 위치)를 동일 네트워크에서 전송
- 전국 단일 인프라, 기관 간 상호 운용(Interoperability)
- 우선순위 기반 자원 선점(Preemption)

---

## 2. 3GPP 표준 위치

| 릴리즈 | 주요 내용 |
|--------|-----------|
| Release 13 (2016) | MCPTT 기본 기능 정의: 그룹 통화, 긴급 호출, 플로어 제어 |
| Release 14 | MCData(데이터), MCVideo(영상) 추가 → 통칭 MCX |
| Release 15 | 미션 크리티컬 상호 운용, Iw 인터페이스 |
| Release 16 | 5G NR 기반 MCPTT, 향상된 QoS |
| Release 17 | UE-to-UE 직접 통신(ProSe/Sidelink) |

---

## 3. 시스템 아키텍처

```
[MCPTT 클라이언트]
       │  SIP (IMS 기반)
       ▼
[MCPTT 서버]
  ├─ 그룹 관리 서버 (GMS)
  ├─ ID 관리 서버 (IdMS)
  └─ 플로어 제어 서버 (FCS)
       │
  [IMS 코어] ── [LTE/5G EPC / 5GC]
       │
  [PSTN / TETRA 게이트웨이]
```

- **MCPTT 서버**: 그룹 통화 믹싱, 플로어 제어, 우선순위 관리
- **IMS 코어**: [[SIP]] 기반 세션 관리, 정책 제어
- **LTE QCI 65/66**: MCPTT 전용 QoS Class Identifier (우선 처리)

---

## 4. 플로어 제어 (Floor Control)

PTT의 핵심 메커니즘. 동시에 한 명만 발언권(Floor)을 가진다.

| 단계 | 동작 |
|------|------|
| 발언 요청 | 단말이 PTT 버튼 → MCPTT 플로어 제어 서버로 Floor Request |
| 발언 허가 | 서버가 Floor Granted 메시지 전송, [[RTP]] 스트림 활성화 |
| 발언 중 | 발언자 [[RTP]] 스트림 → 서버 믹싱 → 전체 그룹 브로드캐스트 |
| 발언 종료 | 버튼 해제 → Floor Release, 다음 요청자에게 기회 |
| 우선순위 선점 | 높은 우선순위 단말이 Floor Revoke로 발언권 강제 회수 |

플로어 제어 메시지는 별도 UDP 포트를 통해 MBCP(MCPTT Bearer Control Protocol)로 전달된다.

---

## 5. 통화 유형

| 유형 | 설명 |
|------|------|
| 그룹 통화 (Group Call) | 미리 정의된 그룹 멤버 전체 브로드캐스트. 가장 일반적 |
| 사설 통화 (Private Call) | 1:1 통화, 전이중(Full-Duplex) 또는 반이중 선택 |
| 긴급 그룹 통화 | 최고 우선순위, 수신 단말 자동 응답, 발언 강제 해제 |
| 긴급 경보 (Emergency Alert) | 위치·상태 정보 포함 일방 알림 |
| Broadcast 통화 | 수신자가 응답 불가, 지휘 명령 전달용 |
| Ambient Listening | 원격 단말 마이크 활성화 (요원 안전 확인) |

---

## 6. 인증과 보안

MCPTT는 인명과 관련된 통신이므로 보안이 매우 중요하다.

| 항목 | 적용 기술 |
|------|-----------|
| 사용자 인증 | OAuth 2.0 + OpenID Connect (IdMS) |
| 시그널링 암호화 | TLS 1.2/1.3 ([[SIP]] over TLS) |
| 미디어 암호화 | SRTP (DTLS-SRTP 키 교환) |
| 단말 인증 | LTE/5G SIM 기반 상호 인증 (AKA) |
| 단대단 암호화 | E2EE 레이어 (Release 16 이후 지원) |

---

## 7. QoS 및 우선순위

LTE/5G에서 MCPTT 트래픽은 전용 QCI(QoS Class Identifier)로 보호받는다.

| QCI | 용도 | 우선순위 |
|-----|------|---------|
| 65 | MCPTT 음성 (발언자 스트림) | 극히 높음 |
| 66 | MCPTT 시그널링 | 높음 |
| 69 | MCData 우선 데이터 | 높음 |
| 70 | MCVideo | 높음 |

재난 상황에서는 일반 상업 트래픽보다 MCPTT 베어러를 선점(Preemption)해 통화를 보장한다.

---

## 8. 오프네트워크 (Off-Network) 모드

기지국 없이 단말 간 직접 통신(D2D/ProSe)이 가능한 모드.

- 3GPP ProSe(Proximity Services) 기반 Sidelink(PC5 인터페이스) 사용
- 재난 현장에서 기지국 손실 시에도 현장 내 통신 유지
- 릴레이 단말이 네트워크와 연결을 연장할 수 있음

---

## 9. 기존 PMR과의 상호 운용

TETRA/P25/DMR 기존 인프라와 MCPTT 간의 연동이 현실적으로 중요하다.

- **MCPTT-TETRA 게이트웨이**: 서로 다른 플로어 제어 프로토콜을 변환
- 3GPP Release 15 Iw 인터페이스로 표준 상호 운용 정의
- 마이그레이션 기간 동안 혼재 운영 필요

---

## 10. 구현 현황

| 지역 | 네트워크 | 현황 |
|------|----------|------|
| 영국 | ESN (Emergency Services Network) | EE LTE 기반 구축 |
| 미국 | FirstNet (AT&T) | MCPTT 전국 서비스 |
| 한국 | PS-LTE (재난안전통신망) | 700 MHz LTE 기반 |
| 군사용 | 각국 국방부 별도 망 | MCPTT 변형/확장 적용 |

---

## 참고

- [[VoIP]] — MCPTT의 기반 기술 체계
- [[SIP]] — MCPTT 시그널링에 사용되는 프로토콜
- [[RTP]] — MCPTT 음성 미디어 전송 프로토콜
- [[Tactical Communication]] — 군용 전술 통신과 MCPTT 비교
