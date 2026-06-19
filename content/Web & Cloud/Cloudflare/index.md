---
draft: false
---

# Cloudflare

## 개요

Cloudflare는 세계 최대 규모의 CDN·보안·네트워크 인프라 플랫폼 중 하나다. 단순한 CDN을 넘어 DNS, DDoS 방어, Zero Trust 보안, Serverless 컴퓨팅(Workers), 스토리지(R2), 데이터베이스(D1)까지 아우르는 종합 인터넷 인프라 플랫폼으로 발전했다. 전 세계 330+ 도시에 PoP를 보유하며, 2025년 기준 인터넷 트래픽의 약 20%가 Cloudflare를 통과한다.

## 핵심 서비스

### DNS
- Authoritative DNS (도메인 관리) + Resolver (1.1.1.1)
- 세계에서 가장 빠른 DNS 응답 속도 중 하나 (< 10ms 평균)
- DNSSEC, HTTPS Record, CAA Record 지원
- Proxy 모드(오렌지 클라우드): 트래픽이 Cloudflare를 경유 → IP 은폐 + CDN + DDoS 방어
- DNS Only 모드(회색 클라우드): 단순 DNS 레코드, Cloudflare 경유 안 함

```
A    @    203.0.113.1     (Proxied: Orange)
CNAME www  example.com    (Proxied: Orange)
A    mail 203.0.113.2     (DNS Only: Gray)
```

### CDN (Content Delivery Network)
- 정적 자산(이미지, JS, CSS)을 엣지에서 캐싱·서빙
- Cache-Control 헤더 기반 캐시 정책 자동 적용
- 캐시 퍼지: 단일 파일, 태그 기반, 전체 퍼지 지원
- Tiered Cache: 엣지 → 상위 티어 → 오리진 구조로 오리진 부하 감소

### DDoS 보호
- L3/L4 (네트워크 레이어) 공격을 Anycast 네트워크가 흡수
- L7 (HTTP) 공격은 WAF(Web Application Firewall)가 차단
- 무제한 DDoS 보호가 모든 플랜에 포함 (Free 포함)

### WAF (Web Application Firewall)
- OWASP Top 10 기반 관리형 룰셋 제공
- SQL Injection, XSS, RFI/LFI 등 자동 차단
- 커스텀 규칙: IP, ASN, 국가, URI, 헤더 조건 조합
- Rate Limiting: 분당 요청 수 초과 시 블록 또는 챌린지

## Cloudflare Workers

### 개념
- V8 Isolate 기반 서버리스 실행 환경
- 330+ 엣지 PoP에서 동시 실행 → 콜드스타트 없음 (< 1ms)
- Node.js 런타임이 아니라 Web API 기반 (fetch, Request, Response, Cache API)

### 예시

```js
// worker.js
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);

    if (url.pathname === '/api/hello') {
      return new Response(JSON.stringify({ message: 'Hello from Edge!' }), {
        headers: { 'Content-Type': 'application/json' },
      });
    }

    // 오리진으로 패스스루
    return fetch(request);
  },
};
```

```toml
# wrangler.toml
name = "my-worker"
main = "src/worker.js"
compatibility_date = "2024-01-01"

[vars]
API_KEY = "placeholder"

[[kv_namespaces]]
binding = "MY_KV"
id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

### Workers AI
- GPU 추론을 엣지에서 실행 (Llama, Whisper, Stable Diffusion 등)
- `env.AI.run('@cf/meta/llama-3-8b-instruct', { prompt: '...' })`

## Cloudflare Pages

- 정적 사이트 및 풀스택 앱(Pages Functions)을 위한 호스팅
- Git 연동 → Push 시 자동 빌드·배포 ([[GitHub Actions]] 없이도 가능)
- 브랜치마다 Preview URL 생성 ([[Vercel]]과 유사)
- Pages Functions: `/functions` 디렉토리에 Workers 코드 배치 → 서버리스 API 구성

```
/
├── public/          # 정적 자산
├── functions/
│   └── api/
│       └── hello.js # GET /api/hello 처리
```

## R2 (Object Storage)

- S3 호환 API를 제공하는 객체 스토리지
- **이그레스(egress) 비용 0원** — AWS S3 대비 가장 큰 차별점
- Workers에서 직접 바인딩해 파일 읽기/쓰기 가능

```js
// Workers에서 R2 사용
const object = await env.MY_BUCKET.get('image.png');
return new Response(object.body);
```

## D1 (SQLite Database)

- 엣지에서 실행되는 서버리스 SQLite 데이터베이스
- Workers와 바인딩해 SQL 직접 실행
- 글로벌 읽기 복제본으로 전 세계 낮은 지연

```js
const result = await env.DB.prepare(
  'SELECT * FROM users WHERE id = ?'
).bind(userId).first();
```

## Zero Trust (Cloudflare Access)

- VPN 없이 내부 앱에 대한 접근 제어
- SSO(Google, GitHub, Okta 등)와 연동해 신원 기반 접근
- 장치 상태 확인(WARP 클라이언트 설치 여부 등) 조건 추가 가능

## 실전 설정 패턴

### Next.js + Vercel + Cloudflare DNS
```
사용자 → Cloudflare DNS (Gray, 프록시 OFF) → Vercel CDN → 오리진
```
Cloudflare Proxy ON + Vercel 조합은 인증서 충돌 위험 → DNS Only 권장

### Workers를 API 게이트웨이로 사용
```
사용자 → Cloudflare Workers (인증·레이트리밋·라우팅) → 백엔드 서비스
```

### R2 + Workers로 이미지 서빙
```
업로드: 클라이언트 → Workers → R2 저장
서빙: 사용자 → Cloudflare CDN 캐시 (Cache API) → R2 (캐시 미스 시)
```

## 가격 정책

| 서비스 | Free | Pro ($20/월) | Business ($200/월) |
|--------|------|--------------|-------------------|
| CDN/DDoS | 무제한 | 무제한 | 무제한 |
| WAF 규칙 | 5개 | 20개 | 100개 |
| Workers | 10만 req/일 | 1천만 req/월 | 1천만 req/월 |
| R2 | 10GB | 10GB+유료 | 10GB+유료 |

Workers Paid Plan ($5/월): 1천만 req/월 포함, 초과는 $0.30/백만 건

## 장점과 단점

**장점**
- Free 플랜에서도 DDoS 방어, CDN, DNS 제공 — 중소 프로젝트에 가성비 최고
- 단일 플랫폼에서 CDN·보안·서버리스·스토리지를 통합 관리
- R2의 이그레스 무료 정책으로 대용량 파일 서비스 비용 절감

**단점**
- Workers의 CPU 시간 제한 (Free: 10ms, Paid: 30ms) — 무거운 연산 부적합
- Node.js API 미지원 — 기존 라이브러리 호환성 확인 필요
- D1은 아직 성숙하지 않음 — 프로덕션 중요 워크로드에 주의

## 관련 노트

- [[Vercel]] — 프론트엔드 배포, Cloudflare DNS와 조합 패턴
- [[Next.js Deployment]] — Next.js와 Cloudflare Pages/Workers 연동
- [[CI-CD]] — 배포 자동화 파이프라인
- [[Docker]] — 컨테이너 기반 배포와의 비교
- [[AWS]] — R2 대비 S3, Workers 대비 Lambda
- [[Infrastructure as Code]] — Terraform으로 Cloudflare 리소스 관리
