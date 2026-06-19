---
title: Node.js
tags:
  - Backend
  - JavaScript
  - Runtime
  - Async
  - Server
draft: false
---

# Node.js

> 브라우저 밖에서 실행되는 JavaScript 런타임 — 단일 언어로 프론트엔드와 백엔드를 동시에.

관련 개념: [[JavaScript]] · [[TypeScript]] · [[REST API]] · [[GraphQL]] · [[React]] · [[Next.js]] · [[PostgreSQL]] · [[Redis]] · [[Microservice]]

---

## 1. 정의 및 등장 배경

Node.js는 2009년 Ryan Dahl이 Chrome V8 엔진을 서버사이드에 이식해 만든 JavaScript 런타임이다. 등장 전까지 JavaScript는 브라우저 전용이었으나, Node.js 덕분에 서버, CLI, 데스크톱(Electron) 등 어디서든 실행 가능해졌다.

핵심 아이디어: **이벤트 루프 기반 비동기 I/O** — 파일 읽기, 네트워크 요청 같은 느린 작업을 기다리는 동안 다른 작업을 처리해 단일 스레드로 높은 동시성을 달성한다.

---

## 2. 이벤트 루프와 비동기 모델

```
요청 수신
   ↓
이벤트 루프 (단일 스레드)
   ├─ I/O 작업 → libuv 스레드 풀에 위임 → 완료 시 콜백
   ├─ 타이머  → setTimeout / setInterval
   └─ 즉시 실행 → 동기 코드
```

```javascript
// 콜백 → Promise → async/await 진화
import { readFile } from 'fs/promises';

async function loadConfig(path) {
  const raw = await readFile(path, 'utf-8'); // 논블로킹 I/O
  return JSON.parse(raw);
}

// 병렬 실행 — Promise.all
const [config, users] = await Promise.all([
  loadConfig('./config.json'),
  fetchUsers(),          // DB 쿼리
]);
```

---

## 3. 핵심 특징

| 특징 | 내용 |
|------|------|
| 비동기 I/O | 파일·네트워크 I/O를 논블로킹으로 처리 |
| npm 생태계 | 240만+ 패키지 — 세계 최대 패키지 레지스트리 |
| 단일 언어 풀스택 | [[JavaScript]]/[[TypeScript]]로 프론트·백엔드 공유 |
| 경량 배포 | 단일 프로세스, 컨테이너 친화적 |
| 스트리밍 | 대용량 데이터를 청크 단위로 처리 |

---

## 4. 주요 프레임워크

### 4.1 Express.js — 경량 미니멀

```javascript
import express from 'express';
import cors from 'cors';

const app = express();
app.use(cors());
app.use(express.json());

// 미들웨어 체인
const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: '인증 필요' });
  req.user = verifyToken(token);
  next();
};

app.get('/api/users', authMiddleware, async (req, res) => {
  const users = await db.query('SELECT id, name FROM users');
  res.json(users);
});

app.listen(3000, () => console.log('서버 시작: http://localhost:3000'));
```

### 4.2 Fastify — 고성능

Express 대비 2~3배 높은 처리량. JSON 직렬화 최적화, 스키마 기반 검증 내장.

```javascript
import Fastify from 'fastify';
const app = Fastify({ logger: true });

app.get('/users/:id', {
  schema: {
    params: { type: 'object', properties: { id: { type: 'integer' } } },
    response: {
      200: { type: 'object', properties: { id: { type: 'integer' }, name: { type: 'string' } } }
    }
  }
}, async (request) => {
  return db.getUser(request.params.id);
});

await app.listen({ port: 3000 });
```

### 4.3 NestJS — 엔터프라이즈 구조

[[TypeScript]] 기반, 모듈·컨트롤러·서비스 아키텍처. [[Clean Architecture]] 적용에 적합.

```typescript
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.findOne(id);
  }

  @Post()
  @HttpCode(201)
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }
}
```

---

## 5. 데이터베이스 연동

```javascript
// Prisma ORM (TypeScript 친화)
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

// [[PostgreSQL]] 조회
const users = await prisma.user.findMany({
  where: { active: true },
  include: { posts: { take: 3, orderBy: { createdAt: 'desc' } } },
});

// [[Redis]] 캐싱 레이어
import { createClient } from 'redis';
const redis = createClient({ url: process.env.REDIS_URL });

const cached = await redis.get(`user:${id}`);
if (cached) return JSON.parse(cached);

const user = await prisma.user.findUnique({ where: { id } });
await redis.setEx(`user:${id}`, 3600, JSON.stringify(user));
```

→ [[PostgreSQL]] · [[Redis]] · [[MySQL]]

---

## 6. 스트리밍 처리

```javascript
import { createReadStream } from 'fs';
import { pipeline } from 'stream/promises';
import { createGzip } from 'zlib';

// 대용량 파일을 메모리 적재 없이 압축 전송
app.get('/download/:file', async (req, res) => {
  res.setHeader('Content-Encoding', 'gzip');
  await pipeline(
    createReadStream(`./files/${req.params.file}`),
    createGzip(),
    res
  );
});
```

---

## 7. 런타임 비교

| 항목 | Node.js | Deno | Bun |
|------|---------|------|-----|
| 언어 | JS/TS | TS 네이티브 | JS/TS |
| 패키지 | npm | npm/esm.sh | npm 호환 |
| 보안 모델 | 기본 허용 | 권한 기반 | 기본 허용 |
| 처리 속도 | 빠름 | 빠름 | 매우 빠름 |
| 생태계 성숙도 | 최대 | 성장 중 | 성장 중 |

---

## 8. AI/LLM 연동

[[MCP (Model Context Protocol)]] 서버를 Node.js/TypeScript로 구현하는 패턴이 가장 일반적이다. [[Claude Code]] · [[AI Coding Assistant]] 보조 개발 시 가장 익숙한 환경 중 하나이며, [[Agentic AI]] 워크플로우 오케스트레이션 레이어로도 활용된다.

```javascript
// MCP 서버 (Node.js + TypeScript SDK)
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
const server = new Server({ name: 'my-mcp-server', version: '1.0.0' });
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{ name: 'query_db', description: 'DB 조회', inputSchema: { type: 'object' } }]
}));
```

→ [[MCP (Model Context Protocol)]] · [[AI Agent Framework]]

---

## 9. 참고 링크

- [Node.js 공식 문서](https://nodejs.org/docs)
- [Express.js 문서](https://expressjs.com)
- [Fastify 문서](https://fastify.dev)
- [NestJS 문서](https://docs.nestjs.com)
- [Prisma 문서](https://www.prisma.io/docs)
