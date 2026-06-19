---
title: Tactical Communication (전술 통신)
tags:
  - Network
  - TacticalCommunication
  - 전술통신
  - 군사통신
  - 방산
draft: false
---

# Tactical Communication (전술 통신)

> 군·특수부대·공공안전 조직이 작전 환경에서 사용하는 통신 체계. 민간 인프라에 의존하지 않고 기동 중에도 신뢰성 높은 음성·데이터 링크를 유지하는 것이 핵심이다.

관련 개념: [[MCPTT]] · [[VoIP]] · [[Routing]] · [[Ethernet]]

---

## 1. 전술 통신의 특수 요구사항

민간 통신과 달리 전술 통신은 극단적 환경을 전제로 설계된다.

| 요구사항 | 이유 |
|----------|------|
| 항재밍(Anti-Jam) | 적의 전자전(EW) 대응 |
| 저피탐(LPI/LPD) | 방사 신호 최소화, 적 감청 방지 |
| 이동 중 통신 | 기갑·항공·도보 기동 중에도 링크 유지 |
| 인프라 독립성 | 민간 기지국·인터넷 없이 자급자족 |
| 암호화 | 내용 기밀성, 적 활용 불가 |
| 상호 운용성 | 다군종·다국간 연합 작전 |
| 저지연 | 전술 결심 지원, 실시간 상황 공유 |

---

## 2. 통신 계층 구조

전술 통신은 전장 조직 계층과 대응한다.

| 계층 | 거리 | 주요 수단 |
|------|------|-----------|
| 전략 (Strategic) | 대륙 간 | 위성, 해저케이블, MPLS |
| 작전 (Operational) | 수백 km | 위성, 군사 위성통신(MILSATCOM) |
| 전술 (Tactical) | 수십 km | MANET, HF/VHF/UHF 무전기 |
| 소부대 (Squad) | < 5 km | UHF/VHF PRR, MCPTT |
| 개인 (Personal) | < 500 m | 블루투스 PTT 인터컴 |

---

## 3. 핵심 기술 요소

### MANET (Mobile Ad-hoc Network)

고정 인프라 없이 노드들이 동적으로 자가 구성하는 네트워크.

- 각 노드가 라우터 역할 동시 수행
- 링크 품질 기반 동적 [[Routing]] (OLSR, BATMAN, AODV)
- 노드 이동·손실에도 자동 토폴로지 재구성
- 군용 MANET: SINCGARS, JTRS, MUOS 기반 적용

### 주파수 도약 (FHSS, Frequency Hopping Spread Spectrum)

- 미리 공유한 시드로 의사난수 주파수 시퀀스를 생성
- ms 단위로 반송 주파수를 전환, 재밍·도청 어려움
- SINCGARS(미 육군 표준 VHF 무전기) 핵심 기능

### 직접 시퀀스 확산 스펙트럼 (DSSS)

- 신호를 광대역으로 확산시켜 배경 잡음 수준으로 낮춤
- 수신자는 동일 코드로 역확산해 복원
- GPS, 군용 Link 16 데이터링크에 적용

---

## 4. 주요 전술 무선 체계

| 체계 | 국가 | 특징 |
|------|------|------|
| SINCGARS | 미국 | VHF FM, 주파수 도약, 보병 표준 |
| Harris Falcon III | 미국 | SDR 기반, 멀티밴드, NATO 상호 운용 |
| PRC-117G | 미국 | 멀티밴드 매뉴팩처, 위성 직결 |
| JTRS/HMS | 미국 | Software Defined Radio, 파형 소프트웨어 교체 |
| TETRA | 유럽 | 경찰·소방, 디지털 트렁킹, 암호화 PTT |
| P25 | 북미 | 공공안전 표준, APCO |
| ST-5000 | 한국 | 한국군 표준 전술 무전기 |

---

## 5. Software Defined Radio (SDR)

하드웨어 고정 무선기와 달리, 파형(변조·코딩·프로토콜)을 소프트웨어로 정의한다.

- 단일 하드웨어로 다수 파형 지원 (VHF, UHF, 위성, Link 16 등)
- 현장에서 파형 업데이트, 새 프로토콜 배포 가능
- 미국 JTRS(Joint Tactical Radio System) 프로그램의 핵심 개념
- GNU Radio 기반 민간 SDR 연구와 기술 기반 공유

---

## 6. 전술 IP 네트워킹

현대 전술 통신은 IP 기반으로 전환하고 있다.

- **전술 클라우드**: 기동 중인 차량·항공기가 에지 노드 구성
- **전술 데이터링크**: Link 16(항공), Link 11(해군), VMF(지상)
- **PACE 계획**: Primary / Alternate / Contingency / Emergency 통신 수단 복수 준비
- **MCPTT over LTE**: [[MCPTT]] 기반 그룹 PTT를 전술망 위에서 운용하는 추세

---

## 7. 암호화

전술 통신에서 암호화는 선택이 아닌 필수다.

| 계층 | 방식 |
|------|------|
| 링크 암호화 | 물리·데이터링크 계층 전체 암호화 (TRANSEC) |
| 음성 암호화 | 보코더 출력 암호화 (Type 1, NSA 인증) |
| 데이터 암호화 | AES-256, 키 관리 시스템(KMS) |
| 주파수 도약 코드 | 시드 보호, 암호화된 홉 시퀀스 |

미국 NSA Type 1 인증: 최고 비밀 정보를 보호할 수 있는 상용 암호 장비 기준.

---

## 8. 전자전 대응 (EMCON / ECM)

| 개념 | 설명 |
|------|------|
| EMCON (Emission Control) | 방사 신호 최소화, 위치 노출 방지 |
| ECM (Electronic Countermeasures) | 적 통신·레이더 재밍 |
| ECCM (Electronic Counter-Countermeasures) | 재밍 환경에서 생존 능력 (주파수 도약, 고출력 등) |
| ESM (Electronic Support Measures) | 적 신호 수집·분석·위치 추적 |

---

## 9. IP 기반 전술망과 [[MCPTT]]

전통 PMR(TETRA, P25)의 PTT 기능을 LTE/5G 기반 [[MCPTT]]로 전환하는 흐름이 공공안전 및 일부 군사 영역에서 진행 중이다.

| 항목 | 전통 PMR | [[MCPTT]] |
|------|---------|---------|
| 네트워크 | 전용 주파수 | LTE/5G |
| 데이터 | 제한적 | 광대역 |
| 배포 비용 | 높음 | 상대적 낮음 |
| 상호 운용 | 벤더 종속 | 3GPP 표준 |
| 오프네트워크 | 직접 통신 가능 | D2D ProSe |

---

## 10. 한국군 전술 통신 체계

- **전술 정보통신 체계(TICN)**: 한국군 디지털화 사업. IP 기반 전술망 구성
- **전술 무전기 ST-5000**: VHF/UHF SDR 계열, 주파수 도약 지원
- **KJCCS**: 한국군 합동지휘통제체계, 전술망과 연동
- **재난안전통신망(PS-LTE)**: 경찰·소방·군 일부 [[MCPTT]] 운용

---

## 참고

- [[MCPTT]] — LTE/5G 기반 미션 크리티컬 PTT 표준
- [[VoIP]] — 전술 IP 음성 통신의 기반 기술
- [[Routing]] — 전술 MANET 동적 라우팅
- [[Ethernet]] — 전술 차량 내 유선 백본 네트워크
