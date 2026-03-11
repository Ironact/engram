# Engram MVP Spec

## Goal
OpenClaw 플러그인으로 동작하는 자동 기억 시스템. Mem0의 핵심 기능을 셀프호스트 가능한 오픈소스로 제공.

## MVP Scope (v0.1)

### Must Have
- [ ] **Core Engine**
  - [ ] Fact Extractor (LLM function calling)
  - [ ] Memory Updater (ADD/UPDATE/DELETE/NOOP)
  - [ ] Vector Search (similarity retrieval)
  - [ ] SQLite Storage (memories + embeddings)

- [ ] **OpenClaw Plugin**
  - [ ] `before_agent_start` hook → auto-recall
  - [ ] `agent_end` hook → auto-capture
  - [ ] Config: autoCapture, autoRecall, recallLimit, threshold
  - [ ] Agent tools: `engram_search`, `engram_store`, `engram_forget`

- [ ] **REST API Server**
  - [ ] CRUD endpoints for memories
  - [ ] Search endpoint
  - [ ] Health check

- [ ] **CLI**
  - [ ] `engram serve` — start server
  - [ ] `engram search <query>` — search memories
  - [ ] `engram list` — list memories
  - [ ] `engram forget <id>` — delete memory
  - [ ] `engram stats` — memory statistics

- [ ] **Multi-Agent Support**
  - [ ] userId + agentId partitioning
  - [ ] Isolated by default

### Nice to Have (v0.2+)
- [ ] Graph memory (entity relationships)
- [ ] Memory decay / importance scoring
- [ ] Cross-agent memory sharing (opt-in)
- [ ] Web UI for memory inspection
- [ ] Local embeddings (ONNX, zero API cost)
- [ ] Adapters: Claude Code MCP, LangChain

## Tech Stack
- **Runtime**: Node.js (TypeScript)
- **Storage**: better-sqlite3 + vector extensions
- **Embeddings**: OpenAI text-embedding-3-small (MVP) → local ONNX (v0.2)
- **LLM**: Claude Haiku (extraction + dedup)
- **Server**: Fastify
- **Build**: tsup
- **Package manager**: pnpm
- **Monorepo**: pnpm workspaces

## Package Structure
```
packages/
  core/         # Memory engine (extract, update, retrieve, store)
  server/       # Fastify REST API
  openclaw/     # OpenClaw plugin adapter
  cli/          # CLI tool
```

## Development Plan

### Phase 1: Core Engine (Week 1)
1. Set up monorepo (pnpm workspaces + TypeScript)
2. Implement SQLite storage with vector support
3. Implement Extractor (LLM function calling)
4. Implement Updater (dedup logic)
5. Implement Retriever (hybrid search)
6. Unit tests

### Phase 2: Server + CLI (Week 1-2)
1. Fastify REST API
2. CLI commands
3. Integration tests

### Phase 3: OpenClaw Plugin (Week 2)
1. Plugin hooks (before_agent_start, agent_end)
2. Agent tools (search, store, forget)
3. Config integration
4. Test with 1 agent (FRIDAY)

### Phase 4: Multi-Agent + Polish (Week 2-3)
1. Deploy to all 14 agents
2. Multi-agent partitioning verification
3. README + docs polish
4. npm publish
5. GitHub release

## Success Criteria
- [ ] FRIDAY가 어제 대화 내용을 다음 세션에서 자동으로 기억
- [ ] 14개 에이전트 전원 적용, 각자 독립 기억
- [ ] npm install 한 줄로 설치 가능
- [ ] GitHub Stars 100+ (1개월 목표)
