---
draft: false
---

# Vercel

## 개요

Vercel은 프론트엔드 및 풀스택 웹 애플리케이션 배포에 특화된 클라우드 플랫폼이다. [[Next.js]]를 만든 Vercel Inc.가 운영하며, Git 기반 워크플로우에 깊이 통합되어 Push 한 번으로 전 세계 엣지에 자동 배포된다. "Zero-config" 철학을 표방해 대부분의 프레임워크를 별도 설정 없이 인식·빌드·배포한다.

## 핵심 특징

### Edge Network
- 전 세계 100+ PoP(Point of Presence)에 정적 자산을 캐싱
- Anycast 라우팅으로 사용자와 가장 가까운 엣지에서 응답
- 자동 HTTP/2·HTTP/3, Brotli 압축, 스마트 캐시 무효화

### 자동 Preview 배포
- PR/브랜치마다 고유한 URL의 미리보기 환경이 자동 생성됨
- 팀원·디자이너·QA가 병렬로 피드백 가능
- PR 병합 시 production으로 승격, 이전 배포는 즉시 롤백 가능

### Serverless & Edge Functions
| 유형 | 런타임 | 특징 |
|------|--------|------|
| Serverless Functions | Node.js, Python, Go, Ruby | 요청당 실행, 콜드스타트 존재 |
| Edge Functions | V8 Isolates (경량) | 콜드스타트 0ms에 가까움, 글로벌 분산 |
| Edge Middleware | V8 Isolates | 라우팅·인증·리다이렉트 처리 |

### 빌드 시스템
- Turborepo 기반 원격 캐시 지원(모노레포에 유리)
- `next build`, `vite build`, `gatsby build` 등 자동 감지
- 빌드 결과물은 불변(immutable) URL로 영구 보존

## 지원 프레임워크

Vercel이 공식 지원·최적화하는 프레임워크:
- **[[Next.js]]** — 최우선 지원, ISR·RSC·App Router 완전 통합
- **[[React]]** (SPA/Vite)
- SvelteKit, Astro, Remix, Gatsby 등

## vercel.json 설정

```json
{
  "version": 2,
  "routes": [
    { "src": "/api/(.*)", "dest": "/api/$1" },
    { "src": "/(.*)", "dest": "/index.html" }
  ],
  "env": {
    "DATABASE_URL": "@database_url"
  },
  "regions": ["icn1", "nrt1"]
}
```

주요 필드:
- `regions`: 서버리스 함수 실행 리전 지정 (ICN=서울, NRT=도쿄)
- `env`: Vercel 대시보드에 저장한 Secret을 `@변수명`으로 참조
- `headers`, `redirects`, `rewrites`: 고급 라우팅 설정

## 환경 변수 관리

```bash
# CLI로 환경 변수 추가
vercel env add DATABASE_URL production
vercel env add DATABASE_URL preview

# 로컬에서 환경 변수 풀다운
vercel env pull .env.local
```

- Production / Preview / Development 세 환경을 별도 관리
- 암호화 저장, UI 또는 CLI로 제어
- `NEXT_PUBLIC_` 접두사: 클라이언트 번들에 인라인, 나머지는 서버 전용

## 도메인 및 DNS

1. 프로젝트 설정 → Domains → 커스텀 도메인 추가
2. DNS 공급자에서 CNAME → `cname.vercel-dns.com` 지정
3. 또는 Vercel DNS를 직접 사용(네임서버 위임)하면 자동 SSL 발급·갱신

[[Cloudflare]] DNS를 앞단에 두는 경우, Cloudflare Proxy(오렌지 클라우드)는 Off로 두어야 Vercel의 SSL이 정상 작동한다.

## Analytics & Monitoring

- **Vercel Analytics**: 실제 방문자 Core Web Vitals(LCP, FID, CLS) 측정
- **Speed Insights**: 페이지별 성능 점수, 리전별 분포
- **Log Drains**: Datadog·Logtail 등으로 런타임 로그 스트리밍

## 가격 정책 (2025 기준)

| 플랜 | 특징 |
|------|------|
| Hobby (무료) | 개인 프로젝트, 상업적 사용 불가, 대역폭 100GB/월 |
| Pro ($20/월) | 팀 협업, 상업 사용, 대역폭 1TB/월, 고급 Analytics |
| Enterprise | 전용 지원, SSO, SAML, 99.99% SLA |

## 장점과 단점

**장점**
- Git Push → 배포까지 수십 초, 설정 최소화
- Preview URL로 팀 리뷰 문화 자연스럽게 정착
- Next.js 창시사 → 최신 기능(RSC, App Router)이 가장 빠르게 지원됨
- 글로벌 엣지 네트워크 기본 제공

**단점**
- Hobby 플랜에서 상업적 사용 불허
- 빌드 시간·함수 실행 시간 한도가 있어 대형 프로젝트는 비용 주의
- 복잡한 백엔드 로직은 별도 서버([[AWS]], [[Azure]])와 조합 필요
- 벤더 락인 위험: Vercel 고유 기능(Edge Middleware 등)에 의존하면 이식성 낮아짐

## 관련 노트

- [[Next.js Deployment]] — Next.js 전용 배포 전략 및 렌더링 모드
- [[Cloudflare]] — CDN·DNS·Workers 등 인프라 레이어
- [[CI-CD]] — 자동화 파이프라인 전체 맥락
- [[GitHub Actions]] — Vercel Action을 통한 커스텀 CI 연동
- [[Next.js]] — 프레임워크 본체
- [[Docker]] — Vercel 대신 컨테이너로 배포할 때의 대안
