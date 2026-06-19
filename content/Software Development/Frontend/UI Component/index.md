---
title: UI Component
tags:
  - Frontend
  - UI
  - Design
  - Component
  - Library
draft: false
---

# UI Component

> 재사용 가능한 UI 조각의 집합 — 버튼·폼·모달·테이블 같은 공통 요소를 미리 만들어 두고, 일관된 디자인과 접근성을 프로젝트 전반에 적용한다.

관련 개념: [[React]] · [[Vue.js]] · [[Next.js]] · [[Tailwind CSS]] · [[TypeScript]] · [[Design Pattern]]

---

## 1. 정의 및 개념

**UI Component(UI 컴포넌트)**는 화면을 구성하는 독립적·재사용 가능한 UI 단위다. 버튼 하나, 드롭다운 하나가 컴포넌트이고, 이것들이 모여 카드·폼·내비게이션이 되며, 다시 모여 페이지가 된다.

**UI 컴포넌트 라이브러리**는 이런 컴포넌트들을 패키지로 묶어 제공한다. 팀이 처음부터 버튼을 만들 필요 없이, 이미 접근성·반응형·다크모드가 구현된 컴포넌트를 가져다 쓴다.

```
컴포넌트 계층:
원자(Atom)     → 버튼, 입력창, 텍스트, 아이콘
분자(Molecule) → 검색창(입력 + 버튼), 폼 필드(라벨 + 입력 + 에러)
유기체(Organism)→ 헤더(로고 + 내비 + 검색창), 제품 카드 목록
템플릿         → 레이아웃 구조
페이지         → 실제 데이터가 채워진 화면
```

이 계층 구조는 **Atomic Design** 방법론에서 온다.

---

## 2. 주요 UI 컴포넌트 라이브러리

### 2.1 shadcn/ui (React + Tailwind)

2023년 급부상한 새로운 방식. **npm 패키지가 아니라 소스 코드를 복사**해 프로젝트에 직접 포함시킨다.

```bash
npx shadcn-ui@latest add button
# → components/ui/button.tsx 파일이 생성됨
```

```tsx
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'

export default function Example() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>프로젝트 현황</CardTitle>
      </CardHeader>
      <CardContent>
        <Button variant="default">시작하기</Button>
        <Button variant="outline">취소</Button>
        <Button variant="destructive">삭제</Button>
      </CardContent>
    </Card>
  )
}
```

**특징**: 라이브러리 의존성이 없어 마음대로 수정 가능. Radix UI(접근성) + [[Tailwind CSS]] 조합.

### 2.2 MUI (Material UI)

Google의 Material Design 스펙을 [[React]]로 구현한 가장 성숙한 라이브러리.

```tsx
import { Button, TextField, Card, CardContent } from '@mui/material'

<Card>
  <CardContent>
    <TextField label="이름" variant="outlined" fullWidth />
    <Button variant="contained" color="primary">제출</Button>
  </CardContent>
</Card>
```

**특징**: 완성도 높은 컴포넌트, 테마 커스터마이징 강력. Material Design 느낌이 강해 커스텀 디자인에는 과할 수 있음.

### 2.3 Ant Design (antd)

중국 Alibaba가 만든 엔터프라이즈급 UI 라이브러리. 관리자 패널·데이터 테이블·폼에 특히 강함.

```tsx
import { Table, Form, Input, Select, DatePicker } from 'antd'

<Form layout="vertical" onFinish={handleSubmit}>
  <Form.Item name="name" label="이름" rules={[{ required: true }]}>
    <Input />
  </Form.Item>
  <Form.Item name="role" label="역할">
    <Select options={roleOptions} />
  </Form.Item>
</Form>
```

**특징**: 복잡한 데이터 폼·테이블 컴포넌트 최강. 번들 크기가 크고 디자인이 고정적.

### 2.4 Headless UI

Tailwind Labs가 만든 **스타일 없는 접근성 컴포넌트**. 동작만 제공하고 스타일은 직접 작성.

```tsx
import { Dialog, Transition } from '@headlessui/react'

<Dialog open={isOpen} onClose={closeModal}>
  <Dialog.Overlay className="fixed inset-0 bg-black/30" />
  <Dialog.Panel className="bg-white rounded-xl p-6 max-w-md mx-auto">
    <Dialog.Title className="text-lg font-bold">확인</Dialog.Title>
    <p>정말 삭제하시겠습니까?</p>
  </Dialog.Panel>
</Dialog>
```

**특징**: WAI-ARIA 접근성 완벽 처리. [[Tailwind CSS]]와 조합해 완전 커스텀 UI 제작.

### 2.5 Vue 생태계

[[Vue.js]] 프로젝트에서 주로 쓰이는 라이브러리:

| 라이브러리 | 특징 |
|-----------|------|
| Element Plus | Ant Design 대응, 엔터프라이즈 관리자 |
| Vuetify | Material Design Vue 구현 |
| PrimeVue | 다양한 컴포넌트, 테마 풍부 |
| Naive UI | 가볍고 현대적 |

---

## 3. 컴포넌트 설계 원칙

### 3.1 Props로 변형(Variant) 제어

```tsx
// 나쁜 예: 각각 별도 컴포넌트
<PrimaryButton>제출</PrimaryButton>
<DangerButton>삭제</DangerButton>

// 좋은 예: variant prop으로 통일
<Button variant="primary">제출</Button>
<Button variant="danger">삭제</Button>
<Button variant="ghost" size="sm">취소</Button>
```

### 3.2 합성 (Composition) 패턴

```tsx
// 유연한 합성 — 내부 구조를 외부에서 제어
<Card>
  <Card.Header>
    <Card.Title>제목</Card.Title>
  </Card.Header>
  <Card.Body>
    <p>내용</p>
  </Card.Body>
  <Card.Footer>
    <Button>확인</Button>
  </Card.Footer>
</Card>
```

### 3.3 접근성 (Accessibility)

- `aria-label`, `role` 속성 — 스크린 리더 지원
- 키보드 내비게이션 — Tab, Enter, Escape 동작
- 포커스 트랩 — 모달 열릴 때 포커스가 모달 안에만 머묾
- 색상 대비 비율 — WCAG 기준 4.5:1 이상

---

## 4. 디자인 시스템과의 관계

UI 컴포넌트 라이브러리는 **디자인 시스템의 코드 구현체**다.

```
디자인 시스템
├── 디자인 토큰 (색상·타이포·간격)
│   └── tailwind.config.js / CSS 변수
├── 컴포넌트 스펙 (Figma)
│   └── UI Component 라이브러리 (코드)
└── 사용 가이드라인
    └── Storybook (컴포넌트 문서·시각화)
```

**Storybook**은 컴포넌트를 독립적으로 개발·문서화·시각화하는 도구. 각 컴포넌트를 모든 variant·상태로 렌더링해 디자이너·개발자가 공통 언어로 소통한다.

---

## 5. 선택 기준

| 상황 | 추천 |
|------|------|
| 빠른 MVP, 커스터마이징 중요 | shadcn/ui + [[Tailwind CSS]] |
| 관리자 패널, 데이터 테이블 중심 | Ant Design 또는 MUI |
| 디자인 시스템 구축, 완전 커스텀 | Headless UI + [[Tailwind CSS]] |
| [[Vue.js]] 프로젝트, 관리자 | Element Plus |
| 접근성 최우선 | Radix UI (shadcn/ui 기반) |

---

## 6. 실전 활용 패턴

```tsx
// 공통 컴포넌트를 프로젝트에 맞게 래핑
// components/common/Button.tsx
import { Button as ShadcnButton } from '@/components/ui/button'
import { cn } from '@/lib/utils'

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger'
  loading?: boolean
  children: React.ReactNode
}

export function Button({ variant = 'primary', loading, children, ...props }) {
  return (
    <ShadcnButton
      variant={variant === 'danger' ? 'destructive' : variant === 'secondary' ? 'outline' : 'default'}
      disabled={loading}
      {...props}
    >
      {loading ? '처리 중...' : children}
    </ShadcnButton>
  )
}
```

라이브러리 컴포넌트를 직접 쓰는 것보다, **프로젝트 요구사항에 맞게 한 번 래핑**해 쓰면 나중에 라이브러리 교체가 쉬워진다.

---

## 7. 장단점

### 장점
- 버튼·폼·모달 등 반복 작업 제거 → 개발 속도 대폭 향상
- 접근성·반응형이 이미 구현된 컴포넌트
- 팀 전체 UI 일관성 자동 확보

### 한계
- 라이브러리 스타일과 기획 디자인 차이 → 커스터마이징 비용
- 번들 크기 증가 (tree-shaking으로 최소화 가능)
- 라이브러리 버전 업데이트 시 breaking change 리스크

---

## 참고

- [[React]] — UI 컴포넌트 라이브러리의 주 사용 환경
- [[Vue.js]] — Element Plus 등 Vue 전용 컴포넌트 생태계
- [[Tailwind CSS]] — shadcn/ui, Headless UI의 스타일 기반
- [[Next.js]] — 컴포넌트 라이브러리가 주로 쓰이는 앱 프레임워크
- [[TypeScript]] — 컴포넌트 Props 타입 정의 필수
- [[Design Pattern]] — Atomic Design, Compound Pattern 등
