---
title: Next.js
tags:
  - Frontend
  - Framework
  - React
  - SSR
  - Fullstack
draft: false
---

# Next.js

> Vercel이 만든 React 기반 풀스택 프레임워크 — SSR·SSG·App Router를 통해 React만으로는 부족했던 라우팅·서버 렌더링·배포를 한 번에 해결한다.

관련 개념: [[React]] · [[TypeScript]] · [[Tailwind CSS]] · [[REST API]] · [[Node.js]] · [[UI Component]]

---

## 1. 정의 및 개념

**Next.js**는 Vercel이 개발한 [[React]] 기반 풀스택 웹 프레임워크다. React가 "라이브러리"라면, Next.js는 그 위에 **라우팅·서버 렌더링·API Routes·최적화**를 얹은 완성형 프레임워크다.

2016년 출시 이후 빠르게 React 생태계의 표준 프레임워크가 됐다. 2022년 Next.js 13부터 도입된 **App Router**가 기존 Pages Router를 대체하며 구조가 크게 바뀌었다.

---

## 2. 렌더링 방식

Next.js의 핵심 가치는 **상황에 맞는 렌더링 전략 선택**이다.

| 방식 | 약어 | 언제 렌더링 | 특징 |
|------|------|-----------|------|
| 서버 사이드 렌더링 | SSR | 요청마다 서버에서 | 항상 최신 데이터 |
| 정적 사이트 생성 | SSG | 빌드 타임에 | 초고속, CDN 캐싱 |
| 증분 정적 재생성 | ISR | 주기적으로 재생성 | SSG + 자동 갱신 |
| 클라이언트 렌더링 | CSR | 브라우저에서 | 기존 React 방식 |

```
사용자 요청 → SSR: 서버가 HTML 완성해서 전달 (SEO에 유리)
빌드 시점  → SSG: 미리 HTML 생성 (블로그, 마케팅 페이지에 최적)
```

---

## 3. App Router (Next.js 13+)

### 3.1 파일 기반 라우팅

폴더 구조가 곧 URL이다. `app/` 디렉토리 안에 폴더를 만들면 자동으로 라우트가 생성된다.

```
app/
├── page.tsx          → /
├── about/
│   └── page.tsx      → /about
├── blog/
│   ├── page.tsx      → /blog
│   └── [slug]/
│       └── page.tsx  → /blog/:slug (동적 라우트)
└── layout.tsx        → 전체 공통 레이아웃
```

### 3.2 서버 컴포넌트 vs 클라이언트 컴포넌트

App Router의 핵심 개념. **기본값이 서버 컴포넌트**다.

```tsx
// 서버 컴포넌트 (기본값) — DB 직접 조회 가능, 번들 크기 0
async function ProductList() {
  const products = await db.query('SELECT * FROM products');
  return <ul>{products.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}

// 클라이언트 컴포넌트 — 상호작용 필요 시 'use client' 선언
'use client';
import { useState } from 'react';

function SearchBar() {
  const [query, setQuery] = useState('');
  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

### 3.3 레이아웃 (Layout)

중첩 레이아웃으로 공통 UI를 재사용한다. 페이지 이동 시 레이아웃은 리렌더링되지 않는다.

```tsx
// app/layout.tsx — 전체 공통 레이아웃
export default function RootLayout({ children }) {
  return (
    <html lang="ko">
      <body>
        <Header />
        <main>{children}</main>
        <Footer />
      </body>
    </html>
  );
}
```

---

## 4. API Routes

Next.js 안에서 백엔드 API를 직접 만든다. 별도 서버 없이 풀스택 구현 가능.

```tsx
// app/api/users/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  const users = await db.findAll();
  return NextResponse.json(users);
}

export async function POST(request: Request) {
  const body = await request.json();
  const user = await db.create(body);
  return NextResponse.json(user, { status: 201 });
}
```

[[REST API]] 설계 원칙을 그대로 따르며 [[Node.js]] 런타임에서 실행된다.

---

## 5. 성능 최적화 내장 기능

### 5.1 이미지 최적화

```tsx
import Image from 'next/image';

<Image
  src="/hero.jpg"
  alt="히어로 이미지"
  width={800}
  height={400}
  priority  // LCP 이미지에 적용
/>
```

- 자동 WebP/AVIF 변환
- 레이지 로딩 기본 적용
- CLS(누적 레이아웃 이동) 방지

### 5.2 폰트 최적화

```tsx
import { Noto_Sans_KR } from 'next/font/google';

const notoSans = Noto_Sans_KR({ subsets: ['latin'] });
```

빌드 타임에 폰트를 다운로드해 자체 호스팅 → 레이아웃 깜빡임 없음.

---

## 6. 배포

- **Vercel**: Next.js 공식 호스팅, git push만으로 자동 배포·프리뷰
- **Self-hosted**: `next build && next start` — [[Node.js]] 서버 필요
- **Docker**: 컨테이너 배포 가능
- **정적 내보내기**: `next export`로 순수 HTML/CSS/JS → S3, GitHub Pages 등

---

## 7. Pages Router vs App Router

| 항목 | Pages Router | App Router |
|------|-------------|------------|
| 도입 버전 | Next.js 초기 | Next.js 13 |
| 기본 컴포넌트 | 클라이언트 | 서버 |
| 데이터 패칭 | getServerSideProps | async 서버 컴포넌트 |
| 레이아웃 | _app.tsx 하나 | 중첩 layout.tsx |
| 권장 여부 | 레거시 유지 | 신규 프로젝트 표준 |

---

## 8. 실전 활용 사례

- **콘텐츠 사이트·블로그**: SSG + ISR로 초고속 + SEO
- **이커머스**: SSR로 항상 최신 재고·가격 표시
- **SaaS 대시보드**: 서버 컴포넌트 + 클라이언트 컴포넌트 혼합
- **AI 챗봇 UI**: Server Actions + 스트리밍 응답 처리

---

## 참고

- [[React]] — Next.js의 기반 라이브러리
- [[TypeScript]] — Next.js 프로젝트 기본 언어
- [[Tailwind CSS]] — Next.js와 가장 많이 조합되는 스타일링
- [[REST API]] — API Routes 설계 기반
- [[Node.js]] — Next.js 서버 런타임
- [[UI Component]] — shadcn/ui 등 컴포넌트 라이브러리 연계
