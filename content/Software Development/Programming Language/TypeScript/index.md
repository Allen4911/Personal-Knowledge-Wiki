---
title: TypeScript
tags:
  - Programming Language
  - Frontend
  - Backend
  - Type Safety
  - Web
draft: false
---

# TypeScript

> JavaScript의 슈퍼셋 — 정적 타입 시스템을 더해 대규모 코드베이스의 신뢰성을 높인다.

관련 개념: [[JavaScript]] · [[React]] · [[Next.js]] · [[Node.js]] · [[REST API]] · [[Clean Architecture]] · [[Design Pattern]]

---

## 1. 정의

TypeScript(TS)는 Microsoft가 2012년 오픈소스로 공개한 [[JavaScript]]의 슈퍼셋이다. 모든 JavaScript 코드는 TypeScript로서 유효하며, 컴파일 시 순수 JavaScript로 변환된다. 핵심 가치는 **타입 안전성** — 개발 단계에서 오류를 미리 잡아 런타임 버그를 줄인다.

---

## 2. 핵심 특징

| 특징 | 내용 |
|------|------|
| 정적 타입 검사 | 변수·함수 반환값 타입을 컴파일 시 검증 |
| 점진적 도입 | `.js` → `.ts` 단계별 전환 가능, strict 설정으로 강도 조절 |
| 타입 추론 | 명시하지 않아도 대부분의 타입을 자동 추론 |
| 제네릭 | `Array<T>`, `Promise<T>` — 재사용 가능한 타입 안전 코드 |
| 고급 타입 | Union, Intersection, Conditional Type, Template Literal Type |

---

## 3. 타입 시스템 핵심

### 3.1 기본 타입

```typescript
// 원시 타입
const name: string = '서연';
const age: number = 28;
const active: boolean = true;

// 배열
const tags: string[] = ['TypeScript', 'React'];
const matrix: Array<number[]> = [[1, 2], [3, 4]];

// 튜플
const point: [number, number] = [37.5, 127.0];

// 유니온
type ID = string | number;
function findUser(id: ID) { ... }
```

### 3.2 인터페이스 vs 타입 별칭

```typescript
// interface — 확장(extends) 가능, 선언 병합 지원
interface User {
  id: number;
  name: string;
  email?: string; // 옵셔널
}

interface Admin extends User {
  role: 'admin' | 'superadmin';
}

// type alias — 유니온, 교차 타입, Mapped 타입에 유리
type ApiResponse<T> = {
  data: T;
  status: number;
  message: string;
};

type UserOrAdmin = User | Admin; // 유니온
type FullUser = User & { createdAt: Date }; // 교차
```

### 3.3 제네릭

```typescript
// 재사용 가능한 함수
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

// API 클라이언트
async function fetchData<T>(url: string): Promise<T> {
  const res = await fetch(url);
  return res.json() as T;
}

const users = await fetchData<User[]>('/api/users');
```

### 3.4 유틸리티 타입

```typescript
// 내장 유틸리티 타입
type PartialUser = Partial<User>;         // 모든 필드 옵셔널
type RequiredUser = Required<User>;       // 모든 필드 필수
type ReadonlyUser = Readonly<User>;       // 불변
type PickedUser = Pick<User, 'id' | 'name'>; // 일부 선택
type OmitEmail = Omit<User, 'email'>;    // 일부 제외
type UserRecord = Record<string, User>;  // 키-값 맵
```

---

## 4. 실전 패턴

### 4.1 React 컴포넌트 타입

```typescript
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
}

const Button: React.FC<ButtonProps> = ({
  label,
  onClick,
  variant = 'primary',
  disabled = false,
}) => (
  <button
    className={`btn btn-${variant}`}
    onClick={onClick}
    disabled={disabled}
  >
    {label}
  </button>
);
```

→ [[React]] · [[Next.js]] · [[UI Component]]

### 4.2 API 응답 타입 정의

```typescript
// REST API 응답 타입
interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
}

// [[REST API]] 클라이언트
async function getUsers(page: number): Promise<PaginatedResponse<User>> {
  return fetchData<PaginatedResponse<User>>(`/api/users?page=${page}`);
}
```

→ [[REST API]] · [[FastAPI]] · [[GraphQL]]

### 4.3 Zod를 활용한 런타임 검증

```typescript
import { z } from 'zod';

// 스키마 정의 → 타입 자동 추론
const UserSchema = z.object({
  id: z.number(),
  name: z.string().min(1),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>; // 타입 자동 생성

// 런타임 검증
const result = UserSchema.safeParse(apiData);
if (!result.success) {
  console.error(result.error.format());
}
```

---

## 5. tsconfig.json 핵심 설정

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,         // 권장: 모든 strict 체크 활성화
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "paths": {
      "@/*": ["./src/*"]    // 절대 경로 별칭
    }
  }
}
```

---

## 6. JavaScript와의 비교

| 항목 | [[JavaScript]] | TypeScript |
|------|-------------|-----------|
| 타입 | 동적(런타임) | 정적(컴파일타임) |
| 오류 탐지 | 실행 중 발생 | 코드 작성 중 탐지 |
| 리팩터링 | 위험 | 안전 (타입 추적) |
| 번들 크기 | 직접 사용 | JS로 트랜스파일 후 동일 |
| 채용 시장 | 기본 요구 | 점점 기본 요구로 전환 |

---

## 7. AI 에이전트와의 관계

[[Claude Code]] · [[AI Coding Assistant]]는 TypeScript 코드를 잘 이해하고, 타입 정의까지 포함한 완성도 높은 코드를 생성한다. [[MCP (Model Context Protocol)]] SDK가 TypeScript를 1순위 언어로 지원하며, [[Agentic AI]] 도구 UI([[Next.js]])의 기본 언어다.

---

## 8. 참고 링크

- [TypeScript 공식 문서](https://www.typescriptlang.org/docs/)
- [TypeScript Playground](https://www.typescriptlang.org/play) — 브라우저에서 즉시 실험
- [Total TypeScript](https://www.totaltypescript.com) — Matt Pocock의 심화 가이드
