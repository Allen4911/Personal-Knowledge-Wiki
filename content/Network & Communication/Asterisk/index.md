---
title: Asterisk
tags:
  - Network
  - Asterisk
  - VoIP
  - PBX
  - 오픈소스
draft: false
---

# Asterisk

> 오픈소스 소프트웨어 PBX(Private Branch Exchange) 및 텔레포니 프레임워크. [[SIP]]·[[RTP]] 기반으로 음성 통화, IVR, 음성 메일, 컨퍼런스 등 기업 전화 시스템 기능을 리눅스 서버 위에서 구현한다.

관련 개념: [[VoIP]] · [[SIP]] · [[RTP]] · [[MCPTT]]

---

## 1. Asterisk란

Asterisk는 1999년 Mark Spencer가 개발한 오픈소스 통신 플랫폼으로, Digium(현 Sangoma)이 후원한다. 소프트웨어만으로 완전한 PBX 기능을 제공하며, 기존 하드웨어 PBX의 역할을 일반 리눅스 서버로 대체할 수 있다.

주요 활용 사례:
- 기업 내선 전화 시스템 (IP PBX)
- IVR (Interactive Voice Response) 자동 응답
- 콜센터 ACD (Automatic Call Distribution)
- 음성 게이트웨이 (PSTN ↔ VoIP 변환)
- 회의 서버 (MeetMe, ConfBridge)
- [[MCPTT]] 기반 미션 크리티컬 통신 연구·프로토타입

---

## 2. 아키텍처

Asterisk는 계층형 모듈 구조를 가진다.

```
[채널 드라이버]           [애플리케이션]
chan_sip / chan_pjsip      app_dial, app_queue
chan_dahdi                 app_voicemail
chan_iax2                  app_meetme
        │                        │
        └──────── [코어 엔진] ────┘
                  (다이얼플랜 실행 엔진)
                        │
              [코덱 변환기 / 브리지]
                        │
              [RTP 엔진 / SRTP]
```

- **채널 드라이버**: 프로토콜별 연결 추상화. `chan_pjsip`이 현재 권장 [[SIP]] 드라이버
- **다이얼플랜**: 통화 흐름을 정의하는 핵심 로직 (extensions.conf 또는 ARI)
- **브리지**: 두 채널 간 미디어([[RTP]]) 연결
- **AGI / AMI / ARI**: 외부 애플리케이션과의 연동 인터페이스

---

## 3. 다이얼플랜 (extensions.conf)

다이얼플랜은 Context → Extension → Priority 3단계로 구성된다.

```ini
[from-internal]
; 9로 시작하는 번호 → PSTN 게이트웨이로 발신
exten => _9.,1,NoOp(외부 발신: ${EXTEN})
 same => n,Dial(PJSIP/${EXTEN:1}@pstn-gateway,30)
 same => n,Hangup()

; 내선 1000~1099 → 해당 SIP 단말로 연결
exten => _10XX,1,Dial(PJSIP/${EXTEN},20)
 same => n,VoiceMail(${EXTEN}@default,u)
 same => n,Hangup()

; 8000 → 컨퍼런스 룸
exten => 8000,1,ConfBridge(1)
 same => n,Hangup()
```

| 요소 | 설명 |
|------|------|
| Context | 번호 공간의 논리적 분리 (내선·외선·IVR 등) |
| Extension | 패턴 매칭 가능. `_9.` = 9로 시작하는 모든 번호 |
| Priority | 실행 순서. `n` = 이전 번호 + 1 |

---

## 4. PJSIP 채널 드라이버

구형 `chan_sip` 대신 현재 권장되는 [[SIP]] 드라이버. `/etc/asterisk/pjsip.conf`에서 설정한다.

```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

[1001]
type=endpoint
context=from-internal
disallow=all
allow=ulaw
allow=alaw
allow=opus
auth=auth1001
aors=1001

[auth1001]
type=auth
auth_type=userpass
password=secret123
username=1001

[1001]
type=aor
max_contacts=1
```

---

## 5. AMI / AGI / ARI

| 인터페이스 | 프로토콜 | 용도 |
|-----------|---------|------|
| AMI (Asterisk Manager Interface) | TCP 텍스트 소켓 | 실시간 이벤트 수신, 채널·큐 제어 |
| AGI (Asterisk Gateway Interface) | 표준 입출력 (fork) | 다이얼플랜에서 외부 스크립트 호출 |
| ARI (Asterisk REST Interface) | REST + WebSocket | 스태시드 채널 기반 고수준 제어 |

ARI는 Asterisk를 미디어 서버로 사용하고 통화 로직을 외부 앱에서 제어하는 현대적 패턴에 적합하다.

---

## 6. 코덱 변환 (Transcoding)

Asterisk는 두 채널이 서로 다른 코덱을 사용할 때 CPU 기반 트랜스코딩을 수행한다.

```
IP Phone (G.729) ──► Asterisk ──► PSTN GW (G.711)
                    [G.729 → G.711 변환]
```

- 트랜스코딩은 CPU 부하를 유발하므로 가능하면 동일 코덱 사용 권장
- 하드웨어 DSP 카드(Digium TC400B 등)로 오프로드 가능

---

## 7. PSTN 연동

| 방식 | 설명 |
|------|------|
| SIP Trunk | 통신사와 IP로 직접 연결. `chan_pjsip` 사용 |
| DAHDI + PRI | T1/E1 물리 카드로 ISDN PRI 연결 |
| DAHDI + FXO | 아날로그 전화선(POTS) 연결 |
| GSM Gateway | 휴대폰 망을 통한 발신 |

---

## 8. 보안 설정 필수 항목

[[VoIP]] 서버는 인터넷에 노출 시 Toll Fraud(무단 과금 전화) 공격에 취약하다.

- **강력한 SIP 인증 암호** 설정 (기본값 변경)
- **Fail2Ban** 연동: 인증 실패 반복 IP 자동 차단
- **허용 IP 화이트리스트**: AMI, PJSIP ACL 적용
- **외부 발신 제한**: 다이얼플랜에서 프리픽스·행선지 화이트리스트
- **TLS/SRTP**: 시그널링과 미디어 암호화

---

## 9. 고가용성 구성

단일 Asterisk 장애 시 통화 불가를 방지하기 위한 방법:

| 방법 | 설명 |
|------|------|
| Active-Standby | Pacemaker + DRBD로 장애 시 페일오버 |
| Active-Active | Kamailio 앞단 로드밸런서 + 다수 Asterisk 노드 |
| 클라우드 배포 | Docker/Kubernetes 위에 FreePBX/Asterisk 구동 |

---

## 참고

- [[VoIP]] — Asterisk가 구현하는 상위 기술
- [[SIP]] — Asterisk의 주요 시그널링 프로토콜
- [[RTP]] — Asterisk가 처리하는 미디어 전송 계층
- [[MCPTT]] — Asterisk 기반 미션 크리티컬 PTT 연구 사례
