---
draft: false
---

# Next.js Deployment

## 개요

[[Next.js]]는 서버사이드 렌더링(SSR), 정적 사이트 생성(SSG), 증분 정적 재생성(ISR), 클라이언트사이드 렌더링(CSR)을 하나의 프레임워크에서 지원한다. 배포 방식은 선택한 렌더링 전략과 호스팅 환경에 따라 결정된다.

## 렌더링 전략과 배포 요건

### 1. SSR (Server-Side Rendering)
- 요청마다 서버에서 HTML을 생성해 반환
- **Node.js 런타임 필수** — 순수 정적 호스팅 불가
- 적합한 배포 환경: [[Vercel]], Node.js 서버, [[Docker]] + [[Kubernetes]]

```js
// app/page.tsx (App Router, 기본값은 SSR)
export default async function Page() {
  const data = await fetch('https://api.example.com/data', {
    cache: 'no-store' // 매 요청마다 새로운 데이터
  });
  return <div>{data}</div>;
}
```

### 2. SSG (Static Site Generation)
- 빌드 시 HTML을 미리 생성, 이후 정적 파일로 서빙
- Node.js 런타임 불필요 → S3, Cloudflare Pages, GitHub Pages에 배포 가능
- `next export` (Pages Router) 또는 `output: 'export'` (App Router)

```js
// next.config.js
module.exports = {
  output: 'export', // 완전 정적 빌드
  trailingSlash: true,
};
```

### 3. ISR (Incremental Static Regeneration)
- 정적 페이지를 생성하되, 지정 시간 이후 백그라운드에서 갱신
- Node.js 런타임 필요(revalidate 트리거 처리)
- [[Vercel]] 최적화: On-demand Revalidation API 지원

```js
// fetch revalidation
const data = await fetch('https://api.example.com/data', {
  next: { revalidate: 3600 } // 1시간마다 갱신
});
```

### 4. React Server Components (RSC)
- App Router 기반, 서버에서만 실행되는 컴포넌트
- 번들 크기 감소, DB 직접 쿼리 가능
- Edge Runtime 또는 Node.js Runtime 선택 가능

## 배포 환경별 비교

| 환경 | SSR | SSG | ISR | 난이도 |
|------|-----|-----|-----|--------|
| [[Vercel]] | ✅ | ✅ | ✅ (최적) | 낮음 |
| [[Docker]] + [[Kubernetes]] | ✅ | ✅ | 부분 지원 | 높음 |
| AWS Amplify | ✅ | ✅ | ✅ | 중간 |
| [[Cloudflare]] Pages + Workers | 부분 | ✅ | ✅ | 중간 |
| Netlify | ✅ | ✅ | ✅ | 낮음 |
| 순수 정적(S3, GitHub Pages) | ❌ | ✅ | ❌ | 낮음 |

## Vercel 배포 (권장)

```bash
# Vercel CLI 설치
npm i -g vercel

# 프로젝트 연결 및 배포
vercel

# 프로덕션 배포
vercel --prod
```

- `vercel.json` 없이도 Next.js 자동 감지
- 브랜치 Push → Preview URL 자동 생성
- 환경 변수는 대시보드 또는 `vercel env add`로 관리

## Docker 배포

### Dockerfile (Standalone 모드)

```dockerfile
FROM node:20-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

`next.config.js`에서 `output: 'standalone'` 활성화 필수:

```js
module.exports = {
  output: 'standalone',
};
```

standalone 빌드는 `node_modules` 없이 실행 가능한 최소 번들을 생성해 이미지 크기를 크게 줄인다.

## 환경 변수

```bash
# .env.local (로컬 전용, git 제외)
DATABASE_URL=postgresql://...
NEXT_PUBLIC_API_URL=https://api.example.com

# .env.production (빌드 시 자동 로드)
NEXT_PUBLIC_API_URL=https://api.prod.example.com
```

- `NEXT_PUBLIC_` 접두사: 클라이언트 번들에 인라인 → 소스코드에 노출됨
- 나머지: 서버 전용, Node.js 런타임에서만 접근 가능

## 빌드 최적화

### next.config.js 주요 설정

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',           // Docker용 최소 빌드
  images: {
    domains: ['cdn.example.com'], // 외부 이미지 허용 도메인
    formats: ['image/avif', 'image/webp'],
  },
  compress: true,                 // gzip 압축
  poweredByHeader: false,         // X-Powered-By 헤더 제거
  reactStrictMode: true,
};
```

### 번들 분석

```bash
npm install @next/bundle-analyzer
ANALYZE=true npm run build
```

## CI/CD 파이프라인 연동

[[GitHub Actions]]로 자동화하는 전형적인 흐름:

```
코드 Push → 테스트 → 빌드 → 배포
```

- Vercel 배포: `amondnet/vercel-action` 또는 Vercel CLI
- Docker 배포: 이미지 빌드 → 레지스트리 Push → 서버 재기동

자세한 파이프라인 설정은 [[CI-CD]] 참조.

## 성능 체크리스트

- [ ] `next/image` 사용 (자동 최적화·WebP 변환)
- [ ] `next/font` 사용 (폰트 사전 로드, CLS 방지)
- [ ] 불필요한 `use client` 제거 → 서버 컴포넌트 최대화
- [ ] 동적 import로 무거운 컴포넌트 코드 스플리팅
- [ ] API Route 대신 Server Actions 활용 (왕복 감소)

## 관련 노트

- [[Next.js]] — 프레임워크 개념 및 기능
- [[Vercel]] — 가장 간단한 Next.js 배포 플랫폼
- [[Docker]] — 컨테이너화 배포 전략
- [[CI-CD]] — 자동화 배포 파이프라인
- [[GitHub Actions]] — CI/CD 워크플로우 자동화
- [[Cloudflare]] — CDN 및 Pages 배포
