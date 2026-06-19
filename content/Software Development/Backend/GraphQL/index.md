---
title: GraphQL
tags:
  - Backend
  - API
  - Query Language
  - Facebook
  - Schema
draft: false
---

# GraphQL

> 클라이언트가 원하는 데이터를 정확히 요청하는 API 쿼리 언어 — 오버페칭·언더페칭 문제를 근본적으로 해결.

관련 개념: [[REST API]] · [[Node.js]] · [[TypeScript]] · [[React]] · [[Next.js]] · [[PostgreSQL]] · [[Microservice]] · [[System Design]]

---

## 1. 정의 및 등장 배경

GraphQL은 2012년 Facebook(Meta)이 모바일 앱 데이터 요청 문제를 해결하기 위해 내부 개발하고, 2015년 오픈소스로 공개한 API 쿼리 언어 및 런타임이다.

**등장 배경**: Facebook 뉴스피드에서 REST API로는 한 화면에 필요한 데이터를 모으려면 수십 번 요청해야 했다(언더페칭). 반대로 불필요한 필드까지 받아와야 했다(오버페칭). GraphQL은 이 두 문제를 동시에 해결한다.

---

## 2. 핵심 개념

### 2.1 스키마(Schema) — 계약서

```graphql
# 타입 정의 — 서버와 클라이언트 간 계약
type User {
  id: ID!          # !: 필수(non-null)
  name: String!
  email: String!
  posts: [Post!]!  # 게시글 목록
  createdAt: String!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  tags: [String!]!
}

# 진입점
type Query {
  user(id: ID!): User
  users(page: Int, size: Int): [User!]!
  post(id: ID!): Post
}

type Mutation {
  createUser(name: String!, email: String!): User!
  updatePost(id: ID!, title: String, content: String): Post!
  deletePost(id: ID!): Boolean!
}

type Subscription {
  postAdded: Post!       # 실시간 알림
}
```

### 2.2 오버페칭·언더페칭 해결

```graphql
# REST: /users/1 → id, name, email, address, phone, bio, avatar... 전부 반환
# GraphQL: 필요한 필드만 명시

query {
  user(id: "1") {
    name        # 이름만 필요
    email       # 이메일만 필요
    # 나머지 필드는 요청하지 않음 → 전송 안 됨
  }
}

# REST: 프로필 + 게시글 = 2번 요청 (언더페칭)
# GraphQL: 한 번 요청으로 중첩 자원 조회

query GetUserWithPosts {
  user(id: "1") {
    name
    posts {           # 중첩 조회 — 추가 요청 불필요
      title
      createdAt
      tags
    }
  }
}
```

---

## 3. Query · Mutation · Subscription

### 3.1 Query (조회)

```graphql
# 변수 사용
query GetUser($id: ID!, $includePost: Boolean = false) {
  user(id: $id) {
    id
    name
    email
    posts @include(if: $includePost) {  # 조건부 포함
      title
    }
  }
}

# 변수
{
  "id": "42",
  "includePost": true
}
```

### 3.2 Mutation (쓰기)

```graphql
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    id
    title
    author {
      name
    }
  }
}

# 변수
{
  "input": {
    "title": "GraphQL 완전 정복",
    "content": "...",
    "tags": ["backend", "api"]
  }
}
```

### 3.3 Subscription (실시간)

```graphql
# WebSocket으로 서버 이벤트 구독
subscription OnNewPost {
  postAdded {
    id
    title
    author {
      name
    }
  }
}
```

---

## 4. 서버 구현

### 4.1 Node.js — Apollo Server

```typescript
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';
import { typeDefs } from './schema';

const resolvers = {
  Query: {
    user: async (_: unknown, { id }: { id: string }, { dataSources }) => {
      return dataSources.usersAPI.getUser(id);
    },
    users: async (_: unknown, { page = 1, size = 20 }, { dataSources }) => {
      return dataSources.usersAPI.getUsers(page, size);
    },
  },

  Mutation: {
    createUser: async (_: unknown, { name, email }, { dataSources, user }) => {
      if (!user) throw new GraphQLError('인증 필요', { extensions: { code: 'UNAUTHENTICATED' } });
      return dataSources.usersAPI.createUser({ name, email });
    },
  },

  // 중첩 타입 리졸버
  User: {
    posts: async (parent: User, _, { dataSources }) => {
      return dataSources.postsAPI.getPostsByUser(parent.id);
    },
  },
};

const server = new ApolloServer({ typeDefs, resolvers });
const { url } = await startStandaloneServer(server, { listen: { port: 4000 } });
console.log(`GraphQL 서버: ${url}`);
```

→ [[Node.js]] · [[TypeScript]]

### 4.2 Python — Strawberry

```python
import strawberry
from typing import Optional

@strawberry.type
class User:
    id: int
    name: str
    email: str

@strawberry.type
class Query:
    @strawberry.field
    async def user(self, id: int) -> Optional[User]:
        return await db.get_user(id)

    @strawberry.field
    async def users(self, page: int = 1, size: int = 20) -> list[User]:
        return await db.get_users(page, size)

schema = strawberry.Schema(query=Query)

# FastAPI 통합
from strawberry.fastapi import GraphQLRouter
graphql_app = GraphQLRouter(schema)
app.include_router(graphql_app, prefix="/graphql")
```

→ [[Python]] · [[FastAPI]]

---

## 5. N+1 문제와 DataLoader

GraphQL의 대표적 함정 — 중첩 리졸버에서 N+1 쿼리 발생.

```typescript
// 문제: 사용자 10명 조회 → 각 사용자의 posts를 10번 개별 쿼리
Query.users → 1번 쿼리
User.posts (user 1) → 1번 쿼리
User.posts (user 2) → 1번 쿼리
... (총 11번)

// 해결: DataLoader로 배치 처리
import DataLoader from 'dataloader';

const postsByUserLoader = new DataLoader(async (userIds: string[]) => {
  // 한 번에 일괄 조회
  const posts = await db.query(
    'SELECT * FROM posts WHERE user_id = ANY($1)', [userIds]
  );
  return userIds.map(id => posts.filter(p => p.userId === id));
});

// 리졸버에서 사용
User: {
  posts: (parent) => postsByUserLoader.load(parent.id)
  // 자동으로 배치 — 쿼리 1번으로 해결
}
```

→ [[PostgreSQL]] · [[System Design]]

---

## 6. 클라이언트 — Apollo Client

```typescript
// React에서 사용
import { useQuery, useMutation, gql } from '@apollo/client';

const GET_USER = gql`
  query GetUser($id: ID!) {
    user(id: $id) {
      id
      name
      email
      posts {
        title
        createdAt
      }
    }
  }
`;

function UserProfile({ userId }: { userId: string }) {
  const { data, loading, error } = useQuery(GET_USER, {
    variables: { id: userId },
  });

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <div>
      <h1>{data.user.name}</h1>
      {data.user.posts.map(post => <PostCard key={post.title} post={post} />)}
    </div>
  );
}
```

→ [[React]] · [[Next.js]] · [[TypeScript]]

---

## 7. 스키마 퍼스트 vs 코드 퍼스트

| 방식 | 설명 | 적합 도구 |
|------|------|----------|
| 스키마 퍼스트 | `.graphql` 파일 먼저 작성 → 리졸버 구현 | Apollo Server, graphql-js |
| 코드 퍼스트 | 코드(클래스·데코레이터)에서 스키마 자동 생성 | NestJS GraphQL, Strawberry |

---

## 8. REST vs GraphQL — 선택 기준

| 상황 | 추천 |
|------|------|
| 퍼블릭 API, 다양한 클라이언트 | [[REST API]] |
| 모바일 앱, 대역폭 절약 중요 | GraphQL |
| 복잡한 중첩 데이터, 단일 요청 | GraphQL |
| 팀이 GraphQL에 익숙하지 않음 | [[REST API]] |
| 파일 업로드·다운로드 중심 | [[REST API]] |
| 실시간 요구사항 있음 | GraphQL (Subscription) |

---

## 9. 참고 링크

- [GraphQL 공식 사양](https://spec.graphql.org)
- [Apollo GraphQL 문서](https://www.apollographql.com/docs/)
- [Strawberry (Python)](https://strawberry.rocks)
- [The Guild — GraphQL 도구 모음](https://the-guild.dev)
