---
title: JavaScript
tags:
  - Programming Language
  - Frontend
  - Backend
  - Web
  - Scripting
draft: false
---

# JavaScript

> 웹의 유일한 네이티브 언어 — 브라우저에서 서버까지, 프론트엔드와 백엔드를 단일 언어로 연결한다.

관련 개념: [[TypeScript]] · [[React]] · [[Next.js]] · [[Vue.js]] · [[Node.js]] · [[REST API]] · [[Python]]

---

## 1. 정의 및 역사

JavaScript(JS)는 1995년 Brendan Eich가 10일 만에 설계한 스크립팅 언어다. 초기에는 브라우저 내 간단한 상호작용용이었으나, 이제는 프론트엔드·백엔드·모바일·데스크톱·서버리스·[[AI Automation]] 스크립팅까지 폭넓게 쓰인다.

**ECMAScript(ES)** 표준으로 발전 — ES5(2009), ES6/ES2015가 현대 JS의 출발점이다.

---

## 2. 핵심 특징

| 특징 | 내용 |
|------|------|
| 동적 타입 | 런타임에 타입 결정 — 빠른 프로토타이핑, 런타임 오류 주의 |
| 이벤트 루프 | 단일 스레드 + 비동기 I/O — `async/await`, `Promise`로 논블로킹 처리 |
| 프로토타입 기반 OOP | 클래스 문법(ES6+)은 프로토타입 체인의 syntactic sugar |
| 일급 함수 | 함수를 변수에 할당, 인수로 전달, 반환값으로 사용 가능 |
| 브라우저 내장 | 별도 설치 없이 모든 브라우저에서 실행 |

---

## 3. 실행 환경

### 3.1 브라우저 (프론트엔드)
- DOM 조작, 이벤트 처리, 애니메이션
- [[React]] · [[Vue.js]] · [[Next.js]] 등 SPA/SSR 프레임워크의 기반
- Fetch API / WebSocket으로 [[REST API]] · GraphQL 통신 → [[GraphQL]]

### 3.2 Node.js (백엔드)
- V8 엔진 기반 서버사이드 런타임 → [[Node.js]]
- Express, Fastify로 REST API 서버 구축
- npm 생태계 — 200만+ 패키지

### 3.3 기타 환경
- **Deno**: 보안 강화, TypeScript 네이티브 지원 → [[TypeScript]]
- **Bun**: 번들러·런타임 통합, 속도 최적화
- **서버리스**: AWS Lambda, Cloudflare Workers

---

## 4. 현대 JavaScript (ES2015+)

```javascript
// 구조 분해 할당
const { name, age, ...rest } = user;
const [first, second, ...others] = array;

// 옵셔널 체이닝 & 널 병합
const city = user?.address?.city ?? '서울';

// async/await
async function fetchUser(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    const data = await res.json();
    return data;
  } catch (err) {
    console.error('오류:', err);
  }
}

// 모듈 시스템 (ESM)
import { useState, useEffect } from 'react';
export default function Component() { ... }
```

---

## 5. 주요 용도별 예시

### 5.1 프론트엔드 — React 컴포넌트

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>카운트: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}
```

→ [[React]] · [[Next.js]] · [[UI Component]]

### 5.2 백엔드 — Express 서버

```javascript
import express from 'express';
const app = express();

app.use(express.json());

app.get('/api/items', async (req, res) => {
  const items = await db.query('SELECT * FROM items');
  res.json(items);
});

app.listen(3000, () => console.log('서버 시작'));
```

→ [[Node.js]] · [[REST API]] · [[PostgreSQL]]

---

## 6. JavaScript vs TypeScript

| 항목 | JavaScript | [[TypeScript]] |
|------|-----------|-------------|
| 타입 시스템 | 동적 (런타임) | 정적 (컴파일 타임) |
| 오류 탐지 | 런타임에 발견 | 컴파일 시 사전 탐지 |
| IDE 지원 | 기본 자동완성 | 강력한 IntelliSense |
| 학습 곡선 | 낮음 | 중간 |
| 대규모 프로젝트 | 관리 어려움 | 권장 |

프로덕션 대규모 프로젝트에서는 [[TypeScript]] 사용이 사실상 표준이 됐다.

---

## 7. 생태계 도구

```bash
# 패키지 매니저
npm install react        # npm
yarn add react           # yarn
pnpm add react           # pnpm (빠른 설치)

# 번들러
npx vite                 # Vite (현대 표준)
webpack --config ...     # Webpack (레거시 대형 프로젝트)

# 코드 품질
npx eslint src/          # 린팅
npx prettier --write .   # 포맷팅
npx tsc --noEmit         # TypeScript 타입 체크
```

---

## 8. AI 에이전트와의 관계

[[Claude Code]] · [[AI Coding Assistant]]는 JavaScript/TypeScript 코드 생성에 매우 능숙하다. [[MCP (Model Context Protocol)]] 서버 구현에 Node.js/TypeScript가 자주 선택되며, [[Agentic AI]] UI 레이어([[Next.js]] 기반)에서도 핵심 언어다.

---

## 9. 참고 링크

- [MDN Web Docs](https://developer.mozilla.org/ko/docs/Web/JavaScript)
- [javascript.info](https://ko.javascript.info) — 한국어 완전 가이드
- [Node.js 공식](https://nodejs.org)
