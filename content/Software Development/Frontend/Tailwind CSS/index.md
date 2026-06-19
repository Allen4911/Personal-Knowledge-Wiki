---
title: Tailwind CSS
tags:
  - Frontend
  - CSS
  - Styling
  - Utility
draft: false
---

# Tailwind CSS

> "유틸리티 퍼스트" CSS 프레임워크 — 미리 만들어진 컴포넌트 대신 작은 클래스를 조합해 HTML 안에서 바로 스타일을 완성한다.

관련 개념: [[React]] · [[Next.js]] · [[Vue.js]] · [[UI Component]] · [[JavaScript]]

---

## 1. 정의 및 개념

**Tailwind CSS**는 Adam Wathan이 2017년 만든 유틸리티 퍼스트(Utility-First) CSS 프레임워크다. Bootstrap처럼 `btn`, `card` 같은 완성형 컴포넌트를 제공하는 대신, `flex`, `pt-4`, `text-center`, `bg-blue-500` 같은 **단일 목적 클래스**를 조합해 원하는 디자인을 HTML에서 직접 완성한다.

```html
<!-- Bootstrap 방식 -->
<button class="btn btn-primary btn-lg">버튼</button>

<!-- Tailwind 방식 -->
<button class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-6 rounded-lg transition">
  버튼
</button>
```

언뜻 지저분해 보이지만, 별도 CSS 파일 없이 HTML만 보면 어떤 스타일인지 즉시 파악된다.

---

## 2. 핵심 개념

### 2.1 유틸리티 클래스 체계

Tailwind의 클래스는 규칙적인 패턴을 따른다.

```
속성-[크기/값]
예: p-4 (padding: 1rem), text-sm (font-size: 0.875rem)

색상:
bg-blue-500   → 배경 파란색 (500 = 중간 명도)
text-gray-700 → 텍스트 짙은 회색
border-red-300 → 테두리 연한 빨강

간격:
p-4  → padding: 1rem (4 × 0.25rem)
m-2  → margin: 0.5rem
px-6 → padding-left + padding-right: 1.5rem
py-3 → padding-top + padding-bottom: 0.75rem

레이아웃:
flex items-center justify-between
grid grid-cols-3 gap-4
w-full max-w-lg mx-auto
```

### 2.2 반응형 디자인

**모바일 퍼스트** 방식. 접두사로 브레이크포인트를 지정한다.

```html
<div class="
  text-sm          /* 모바일: 작은 글씨 */
  md:text-base     /* 태블릿(768px+): 기본 글씨 */
  lg:text-lg       /* 데스크탑(1024px+): 큰 글씨 */
  grid
  grid-cols-1      /* 모바일: 1열 */
  md:grid-cols-2   /* 태블릿: 2열 */
  lg:grid-cols-3   /* 데스크탑: 3열 */
">
```

| 접두사 | 최소 너비 | 대상 |
|--------|---------|------|
| (없음) | 0 | 모바일 |
| `sm:` | 640px | 큰 폰 |
| `md:` | 768px | 태블릿 |
| `lg:` | 1024px | 데스크탑 |
| `xl:` | 1280px | 넓은 화면 |
| `2xl:` | 1536px | 매우 넓은 화면 |

### 2.3 상태 변형

```html
<!-- hover, focus, active 등 상태별 스타일 -->
<button class="
  bg-blue-500
  hover:bg-blue-600
  focus:ring-2 focus:ring-blue-300 focus:outline-none
  active:scale-95
  transition-all duration-150
">
  클릭
</button>

<!-- 다크 모드 -->
<div class="bg-white dark:bg-gray-900 text-black dark:text-white">
```

### 2.4 임의 값 (Arbitrary Values)

디자인 토큰에 없는 값은 `[값]`으로 직접 지정한다.

```html
<div class="top-[117px] bg-[#1da1f2] text-[13px]">
```

---

## 3. 설정 및 커스터마이징

`tailwind.config.js`로 프로젝트 맞춤 설정.

```js
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{html,js,jsx,tsx,vue}'],  // 퍼지 대상 파일
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#eff6ff',
          500: '#3b82f6',
          900: '#1e3a8a',
        },
      },
      fontFamily: {
        sans: ['Noto Sans KR', 'sans-serif'],
      },
      spacing: {
        '128': '32rem',
      },
    },
  },
  plugins: [
    require('@tailwindcss/typography'),  // 마크다운 스타일
    require('@tailwindcss/forms'),       // 폼 요소 기본 스타일
  ],
}
```

---

## 4. 빌드 최적화 (PurgeCSS 통합)

Tailwind는 사용하지 않는 클래스를 빌드 시 자동 제거한다(Tree-shaking). 개발 시에는 수천 개의 클래스가 있지만, 프로덕션 빌드는 **실제 사용한 클래스만** 포함해 보통 5~15KB 수준.

```
개발 모드: ~3MB (모든 유틸리티 포함)
프로덕션:  ~5~15KB (사용된 클래스만)
```

---

## 5. @apply — 반복 클래스 추출

자주 쓰는 조합을 CSS로 추출해 재사용한다.

```css
/* globals.css */
@layer components {
  .btn-primary {
    @apply bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded transition;
  }

  .card {
    @apply bg-white rounded-xl shadow-md p-6 border border-gray-100;
  }
}
```

단, **과도한 @apply 사용은 Tailwind의 장점을 희석**한다. [[UI Component]] 라이브러리 수준의 재사용이 아니라면 HTML에 직접 쓰는 게 낫다.

---

## 6. 생태계 및 연관 도구

| 도구 | 설명 |
|------|------|
| **shadcn/ui** | [[React]] + Tailwind 기반 [[UI Component]] — 복사해서 쓰는 방식 |
| **Headless UI** | Tailwind Labs가 만든 접근성 컴포넌트 (스타일 없음) |
| **DaisyUI** | Tailwind 위의 컴포넌트 플러그인 |
| **Tailwind UI** | Tailwind Labs 공식 유료 컴포넌트 모음 |
| **Tailwind CSS IntelliSense** | VS Code 확장 — 자동완성·미리보기 |

---

## 7. Tailwind vs Bootstrap vs CSS Modules

| 항목 | Tailwind | Bootstrap | CSS Modules |
|------|---------|-----------|-------------|
| 방식 | 유틸리티 클래스 | 완성형 컴포넌트 | CSS 파일 격리 |
| 커스터마이징 | 매우 자유 | 변수 오버라이드 | 완전 자유 |
| 번들 크기 | 매우 작음 (purge) | 큰 편 | 작음 |
| 디자인 개성 | 높음 | Bootstrap 느낌 | 높음 |
| 학습 곡선 | 클래스 암기 필요 | 낮음 | CSS 지식 필요 |

---

## 8. [[Next.js]] · [[React]]와 함께 쓰기

```tsx
// [[Next.js]] App Router 예시
// app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

// 컴포넌트
export default function HeroSection() {
  return (
    <section className="min-h-screen flex flex-col items-center justify-center bg-gradient-to-br from-blue-50 to-indigo-100 px-4">
      <h1 className="text-4xl md:text-6xl font-bold text-gray-900 text-center mb-6">
        환영합니다
      </h1>
      <p className="text-lg text-gray-600 max-w-2xl text-center">
        Tailwind CSS로 빠르게 만든 히어로 섹션
      </p>
    </section>
  );
}
```

---

## 9. 장단점

### 장점
- HTML 파일 하나만 보면 스타일 전체 파악 가능
- 디자인 시스템 강제 → 일관된 간격·색상
- 빌드 최적화로 프로덕션 CSS 매우 작음
- [[React]]·[[Next.js]]·[[Vue.js]] 모두와 잘 통합

### 한계
- HTML 클래스가 길어져 가독성 저하 가능
- 처음에는 클래스 이름 암기 필요 (IntelliSense 필수)
- CSS 애니메이션 복잡한 경우 한계 (Framer Motion 보완)
- 기존 CSS-in-JS 방식과 철학 충돌

---

## 참고

- [[React]] — Tailwind와 가장 많이 조합되는 UI 라이브러리
- [[Next.js]] — Tailwind 기본 스타터에 포함
- [[Vue.js]] — Vue SFC에서도 Tailwind 사용 가능
- [[UI Component]] — shadcn/ui 등 Tailwind 기반 컴포넌트 라이브러리
- [[JavaScript]] — Tailwind 설정·플러그인 작성 언어
