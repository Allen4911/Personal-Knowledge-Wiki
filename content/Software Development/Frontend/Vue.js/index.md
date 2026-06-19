---
title: Vue.js
tags:
  - Frontend
  - JavaScript
  - Framework
  - UI
draft: false
---

# Vue.js

> Evan You가 만든 프로그레시브 JavaScript 프레임워크 — 가볍게 시작해 점진적으로 확장할 수 있고, [[React]]보다 낮은 학습 곡선이 특징이다.

관련 개념: [[React]] · [[JavaScript]] · [[TypeScript]] · [[Tailwind CSS]] · [[UI Component]] · [[Node.js]]

---

## 1. 정의 및 개념

**Vue.js**는 2014년 Evan You(전 Google 직원)가 만든 오픈소스 프론트엔드 프레임워크다. **"프로그레시브(Progressive)"** 라는 단어가 핵심이다 — 기존 HTML 파일에 스크립트 태그 하나로 시작할 수도 있고, 대규모 SPA로 확장할 수도 있다.

[[React]]가 "라이브러리 + 생태계 조합"이라면, Vue는 **공식적으로 라우터(Vue Router)·상태관리(Pinia)·빌드도구(Vite)를 함께 제공**해 처음부터 일관된 경험을 준다.

---

## 2. 핵심 개념

### 2.1 싱글 파일 컴포넌트 (SFC)

Vue의 가장 특징적인 문법. 하나의 `.vue` 파일 안에 템플릿·스크립트·스타일을 모두 담는다.

```vue
<!-- MyButton.vue -->
<template>
  <button @click="handleClick" :class="{ active: isActive }">
    {{ label }}
  </button>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({ label: String })
const isActive = ref(false)

function handleClick() {
  isActive.value = !isActive.value
}
</script>

<style scoped>
button { padding: 8px 16px; }
.active { background: #42b983; color: white; }
</style>
```

`<style scoped>`는 이 컴포넌트에만 CSS가 적용되도록 자동 격리한다.

### 2.2 반응형 시스템 (Reactivity)

**Composition API** (Vue 3 권장 방식):

```js
import { ref, reactive, computed } from 'vue'

// ref: 단순 값
const count = ref(0)
count.value++  // .value로 접근

// reactive: 객체
const user = reactive({ name: '앨런', age: 30 })
user.name = '김앨런'  // 직접 접근

// computed: 파생 값
const doubled = computed(() => count.value * 2)
```

**Options API** (Vue 2 스타일, 레거시):

```js
export default {
  data() { return { count: 0 } },
  computed: { doubled() { return this.count * 2 } },
  methods: { increment() { this.count++ } }
}
```

### 2.3 템플릿 디렉티브

Vue는 HTML 템플릿에 특수 속성(디렉티브)으로 동적 동작을 추가한다.

```vue
<template>
  <!-- 조건부 렌더링 -->
  <p v-if="isLoggedIn">환영합니다!</p>
  <p v-else>로그인해 주세요.</p>

  <!-- 리스트 렌더링 -->
  <ul>
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  </ul>

  <!-- 양방향 바인딩 -->
  <input v-model="searchQuery" placeholder="검색..." />

  <!-- 이벤트 핸들링 -->
  <button @click="submit">제출</button>

  <!-- 속성 바인딩 -->
  <img :src="imageUrl" :alt="imageAlt" />
</template>
```

### 2.4 컴포넌트 통신

```vue
<!-- 부모 → 자식: Props -->
<ChildComponent :title="pageTitle" :count="itemCount" />

<!-- 자식 → 부모: Emit -->
<script setup>
const emit = defineEmits(['update', 'close'])
emit('update', newValue)
</script>
```

---

## 3. Vue 3 주요 변화 (Vue 2 대비)

| 항목 | Vue 2 | Vue 3 |
|------|-------|-------|
| 권장 API | Options API | Composition API |
| 반응형 | Object.defineProperty | Proxy 기반 (더 강력) |
| 성능 | 기준 | 2배 빠른 렌더링 |
| TypeScript | 제한적 지원 | 완전 지원 |
| 번들 크기 | ~20KB | ~13KB (tree-shaking) |
| 빌드 도구 | webpack | Vite (기본) |

---

## 4. 공식 생태계

Vue는 핵심 라이브러리와 함께 공식 생태계를 제공한다.

| 도구 | 역할 |
|------|------|
| **Vue Router** | SPA 라우팅 |
| **Pinia** | 상태 관리 (Vuex 후속) |
| **Vite** | 번들러·개발 서버 (Vue 개발자가 만듦) |
| **Nuxt.js** | Vue 기반 SSR 프레임워크 ([[Next.js]] 대응) |
| **Vitest** | 단위 테스트 프레임워크 |

---

## 5. React vs Vue 비교

| 항목 | [[React]] | Vue.js |
|------|--------|-------|
| 유형 | 라이브러리 | 프레임워크 |
| 템플릿 | JSX (JS 안에 HTML) | HTML 템플릿 확장 |
| 학습 곡선 | 중상 | 낮음~중 |
| 생태계 | 더 크고 다양 | 공식 도구 통일 |
| 스타일 | 함수형 중심 | 옵션·컴포지션 선택 |
| SSR | [[Next.js]] | Nuxt.js |
| 점유율 | 1위 | 3위 (Angular 다음) |

Vue는 **Django/Laravel 등 서버 렌더링 앱에 점진적 추가** 용도로도 많이 쓰인다.

---

## 6. Nuxt.js — Vue의 Next.js

Vue 기반 풀스택 SSR 프레임워크. [[Next.js]]와 개념이 거의 동일하다.

```
Nuxt.js 특징:
- 파일 기반 라우팅 (pages/ 폴더)
- SSR / SSG / ISR 지원
- Auto-imports: 컴포넌트·Composable 자동 임포트
- Nitro: 어디서나 배포 가능한 서버 엔진
```

---

## 7. 실전 활용 사례

- **기존 서버 렌더링 앱 부분 적용**: Laravel Blade + Vue 컴포넌트 혼합
- **관리자 대시보드**: Vue + Element Plus 조합 (중국 개발사 선호)
- **중소 규모 SPA**: [[React]]보다 빠른 개발 시작
- **Nuxt 콘텐츠 사이트**: [[Next.js]]와 동일한 패턴, Vue 선호 팀에서 사용

---

## 8. 장단점

### 장점
- 가장 낮은 진입 장벽 — HTML 아는 사람이 빠르게 배움
- 공식 생태계로 선택 피로 없음
- SFC 구조의 직관성 (템플릿·로직·스타일 한 파일)
- [[TypeScript]] 완전 지원 (Vue 3)

### 한계
- [[React]] 대비 영어권 커뮤니티·라이브러리 수 적음
- 대기업 채용 공고에서 React 선호 높음
- Composition API와 Options API 혼재로 코드 스타일 혼란 가능

---

## 참고

- [[React]] — 비교 대상 프론트엔드 라이브러리
- [[Next.js]] — React 기반 SSR 프레임워크 (Vue의 Nuxt.js에 대응)
- [[JavaScript]] — Vue의 기반 언어
- [[TypeScript]] — Vue 3 권장 언어
- [[Tailwind CSS]] — Vue SFC와 잘 조합되는 스타일링
- [[Node.js]] — Vue CLI·Vite 실행 환경
