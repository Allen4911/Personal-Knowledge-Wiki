---
title: React
tags:
  - Frontend
  - JavaScript
  - UI
  - Framework
draft: false
---

# React

> Meta(구 Facebook)가 만든 UI 구축용 JavaScript 라이브러리 — 컴포넌트 기반으로 복잡한 인터페이스를 선언적으로 작성한다.

관련 개념: [[Next.js]] · [[Vue.js]] · [[TypeScript]] · [[JavaScript]] · [[UI Component]] · [[Tailwind CSS]]

---

## 1. 정의 및 개념

**React**는 2013년 Meta(Facebook)가 공개한 오픈소스 UI 라이브러리다. "라이브러리"라는 표현이 맞다 — 라우팅·상태관리·빌드 도구는 포함되지 않으며, 오직 **UI 렌더링**에 집중한다.

핵심 아이디어는 두 가지다:
- **컴포넌트(Component)**: UI를 독립적으로 재사용 가능한 조각으로 쪼갠다.
- **선언적 프로그래밍**: "어떻게 그릴지"가 아니라 "무엇을 보여줄지"를 기술한다.

```jsx
// 선언적 UI 예시
function Greeting({ name }) {
  return <h1>안녕하세요, {name}님!</h1>;
}
```

---

## 2. 핵심 개념

### 2.1 JSX

JavaScript 안에 HTML을 직접 쓰는 문법 확장. 브라우저가 이해하는 순수 JS로 변환(transpile)된다.

```jsx
const element = <div className="card">Hello</div>;
// 실제로는 React.createElement('div', { className: 'card' }, 'Hello')
```

### 2.2 컴포넌트와 Props

```jsx
// 부모가 자식에게 데이터를 넘기는 방법 = Props
function Card({ title, description }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <p>{description}</p>
    </div>
  );
}

// 사용
<Card title="React" description="UI 라이브러리" />
```

### 2.3 State와 useState

컴포넌트 내부의 변하는 데이터. State가 바뀌면 React가 자동으로 화면을 다시 렌더링한다.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);  // 초기값 0

  return (
    <div>
      <p>현재 값: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

### 2.4 useEffect — 사이드 이펙트 처리

API 호출, 타이머, DOM 조작 등 렌더링 외부 작업을 처리한다.

```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]);  // userId가 바뀔 때만 실행

  if (!user) return <p>로딩 중...</p>;
  return <p>{user.name}</p>;
}
```

### 2.5 가상 DOM (Virtual DOM)

React는 실제 DOM 대신 메모리 내 가상 DOM을 유지한다. State 변경 시 가상 DOM끼리 비교(diffing)해 **변경된 부분만** 실제 DOM에 반영 → 불필요한 DOM 조작 최소화.

---

## 3. 상태 관리 패턴

| 범위 | 도구 | 용도 |
|------|------|------|
| 컴포넌트 내 | `useState` | 단순 로컬 상태 |
| 컴포넌트 트리 | `useContext` | 전역 공유 데이터 (테마, 로그인) |
| 복잡한 전역 상태 | Redux / Zustand / Jotai | 대규모 앱 상태 관리 |
| 서버 상태 | React Query / SWR | API 응답 캐싱·갱신 |

---

## 4. 생태계 및 연관 기술

### 4.1 프레임워크

- **[[Next.js]]**: React 기반 풀스택 프레임워크 — SSR, SSG, App Router 제공
- **Remix**: SSR 중심의 React 프레임워크
- **Gatsby**: 정적 사이트 생성기

### 4.2 스타일링

- **[[Tailwind CSS]]**: 유틸리티 클래스 방식
- CSS Modules: 파일 단위 스코프
- styled-components / Emotion: CSS-in-JS

### 4.3 [[UI Component]] 라이브러리

- **shadcn/ui**: Radix UI + Tailwind 조합, 복사해 쓰는 방식
- MUI (Material UI): Google Material Design 구현
- Ant Design: 엔터프라이즈 UI 컴포넌트

---

## 5. 함수형 vs 클래스형 컴포넌트

React 16.8(2019)에 Hook이 도입된 이후 **함수형 컴포넌트 + Hook**이 표준이다. 클래스형은 레거시 코드에서만 만난다.

```jsx
// 현대적 방식 (함수형 + Hook)
function Button({ label, onClick }) {
  const [clicked, setClicked] = useState(false);
  return (
    <button onClick={() => { setClicked(true); onClick(); }}>
      {clicked ? '클릭됨!' : label}
    </button>
  );
}
```

---

## 6. 실전 활용 사례

- **SPA(Single Page Application)**: 대시보드, 관리자 패널
- **[[Next.js]] 기반 웹사이트**: SSR/SSG 결합 콘텐츠 사이트
- **모바일 앱**: React Native로 iOS/Android 공유 코드
- **AI 서비스 프론트엔드**: 채팅 UI, 스트리밍 응답 표시

---

## 7. 장단점

### 장점
- 거대한 생태계 — 사실상 프론트엔드 표준
- 컴포넌트 재사용으로 개발 속도 향상
- Virtual DOM으로 성능 최적화
- [[TypeScript]] 지원 우수

### 한계
- 라이브러리 조각 조합 → 초기 설정 번거로움
- Hook 개념 학습 곡선 존재
- 과도한 리렌더링 시 성능 이슈 (useMemo/useCallback 필요)

---

## 참고

- [[Next.js]] — React 기반 풀스택 프레임워크
- [[Vue.js]] — 비교 대상 프론트엔드 프레임워크
- [[TypeScript]] — React 프로젝트 표준 언어
- [[JavaScript]] — 기반 언어
- [[Tailwind CSS]] — React 프로젝트 스타일링
- [[UI Component]] — 컴포넌트 라이브러리 개념
