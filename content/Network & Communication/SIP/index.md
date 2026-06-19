---
title: SIP (Session Initiation Protocol)
tags:
  - Network
  - SIP
  - VoIP
  - 시그널링
draft: false
---

# SIP (Session Initiation Protocol)

> 멀티미디어 세션(음성·영상·메시징)의 시작, 수정, 종료를 담당하는 텍스트 기반 시그널링 프로토콜. RFC 3261로 정의되며 [[VoIP]] 생태계의 사실상 표준이다.

관련 개념: [[VoIP]] · [[RTP]] · [[Asterisk]] · [[MCPTT]]

---

## 1. SIP의 역할

SIP는 **전화를 거는 방법**만 정의한다. 실제 음성 데이터 흐름은 [[RTP]]가 담당한다. SIP가 협상하는 정보는 다음과 같다.

- 통화 상대방 주소(SIP URI)
- 사용할 코덱과 미디어 포트(SDP를 통해 교환)
- 세션 수정(보류, 전환, 추가 참가자)
- 세션 종료

---

## 2. SIP URI

SIP 주소는 이메일과 유사한 형식을 사용한다.

```
sip:alice@example.com
sip:bob@192.168.1.10:5060
sips:alice@example.com        ← TLS 암호화 버전
tel:+821012345678            ← 전화번호 기반
```

---

## 3. 핵심 메서드(Method)

| 메서드 | 목적 |
|--------|------|
| REGISTER | UA가 위치 서버에 현재 주소 등록 |
| INVITE | 세션 개시 또는 기존 세션 수정 |
| ACK | INVITE 최종 응답 확인(3-way handshake 완성) |
| BYE | 세션 종료 |
| CANCEL | 응답 미수신 INVITE 취소 |
| OPTIONS | 서버 기능·지원 코덱 조회 |
| SUBSCRIBE / NOTIFY | 이벤트 구독 및 알림(존재감, 통화 상태 등) |
| MESSAGE | 인스턴트 메시지 전송 |
| REFER | 통화 전환(Call Transfer) |

---

## 4. 응답 코드

HTTP와 유사한 3자리 숫자 체계를 사용한다.

| 범위 | 의미 | 예시 |
|------|------|------|
| 1xx | 잠정 응답(진행 중) | 100 Trying, 180 Ringing |
| 2xx | 성공 | 200 OK |
| 3xx | 리다이렉션 | 301 Moved Permanently |
| 4xx | 클라이언트 오류 | 404 Not Found, 401 Unauthorized |
| 5xx | 서버 오류 | 500 Internal Server Error |
| 6xx | 글로벌 실패 | 603 Decline |

---

## 5. 기본 통화 흐름 (INVITE → 200 OK → ACK)

```
Alice (UAC)               Proxy               Bob (UAS)
    │                       │                     │
    │──── INVITE ──────────►│                     │
    │                       │──── INVITE ────────►│
    │◄─── 100 Trying ───────│                     │
    │                       │◄─── 180 Ringing ────│
    │◄─── 180 Ringing ──────│                     │
    │                       │◄─── 200 OK ─────────│
    │◄─── 200 OK ───────────│                     │
    │──── ACK ─────────────►│──── ACK ───────────►│
    │                                              │
    │◄══════════════ RTP 미디어 ══════════════════►│
    │                                              │
    │──── BYE ─────────────►│──── BYE ───────────►│
    │◄─── 200 OK ───────────│◄─── 200 OK ──────────│
```

---

## 6. SDP (Session Description Protocol)

SIP는 미디어 정보를 본문에 SDP 형식으로 담아 교환한다.

```
v=0
o=alice 2890844526 2890844526 IN IP4 203.0.113.10
s=SIP Call
c=IN IP4 203.0.113.10
t=0 0
m=audio 49170 RTP/AVP 0 8 97
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:97 iLBC/8000
```

- `m=audio <포트> <프로파일> <코덱목록>`: 미디어 타입과 [[RTP]] 수신 포트 선언
- `a=rtpmap`: 페이로드 타입 번호와 코덱 매핑
- Offer/Answer 모델로 협상: INVITE의 SDP가 Offer, 200 OK의 SDP가 Answer

---

## 7. SIP 구성 요소

| 요소 | 역할 |
|------|------|
| UA (User Agent) | 통화를 시작·수신하는 단말 (소프트폰, IP폰, [[Asterisk]]) |
| Proxy Server | 요청을 다음 홉으로 라우팅, 정책 적용 |
| Registrar | UA 등록(AOR → Contact 주소 매핑) 관리 |
| Redirect Server | 새 목적지 주소를 응답으로 반환 |
| B2BUA | 양쪽 다리를 독립 제어하는 중개 에이전트 (PBX에서 사용) |

---

## 8. 인증

SIP는 HTTP Digest 인증 메커니즘을 차용한다.

1. 클라이언트가 REGISTER/INVITE 전송
2. 서버가 **401 Unauthorized** (또는 407 Proxy Auth Required) + `WWW-Authenticate` 헤더 반환
3. 클라이언트가 nonce 기반 MD5(또는 SHA-256) 해시를 `Authorization` 헤더에 포함해 재전송
4. 서버가 검증 후 **200 OK** 응답

---

## 9. 보안

| 위협 | 대응 |
|------|------|
| 메시지 도청 | SIP over TLS (SIPS URI) |
| 미디어 도청 | SRTP([[RTP]] 암호화 버전) |
| 등록 하이재킹 | Digest 인증, TLS |
| DoS (INVITE 폭풍) | Rate Limiting, Fail2Ban |

---

## 10. SIP Trunk

기업 PBX([[Asterisk]])와 통신사 PSTN 망을 IP로 직접 연결하는 방식. 기존 PRI/BRI 물리 회선을 대체하며 채널 수를 소프트웨어로 조정할 수 있다.

---

## 참고

- [[VoIP]] — SIP가 속하는 상위 기술 체계
- [[RTP]] — SIP가 협상한 미디어를 실제 전송하는 프로토콜
- [[Asterisk]] — SIP 기반 오픈소스 PBX
- [[MCPTT]] — SIP를 확장한 미션 크리티컬 PTT 표준
