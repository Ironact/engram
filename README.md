# 🧠 Engram

**Persistent memory layer for AI agents.**

Engram automatically extracts, stores, and recalls facts from conversations — so your AI agents remember everything without you telling them to.

> **engram** /ˈen.ɡræm/ — *n.* The physical trace of a memory in the brain. A lasting change in neural tissue that represents what was learned.

## Why Engram?

AI agents forget. Every session starts from zero. Instructions given in conversation vanish after context compaction. Your agent "knows" things only as long as the context window holds them.

Engram fixes this by moving memory **outside the agent lifecycle**:

- **Auto-capture**: Facts are extracted from conversations automatically — no manual saving
- **Auto-recall**: Relevant memories are injected before every response — no manual searching
- **Deduplication**: New facts are compared against existing memories — no duplicates, contradictions resolved
- **Multi-agent**: Each agent maintains its own memory partition — isolated but shareable
- **Self-hosted**: Runs on your machine. No cloud dependency. No API fees.

## How It Works

```
[Conversation ends]
        │
        ▼
  ┌─────────────┐     ┌──────────────┐     ┌─────────────┐
  │  Extractor   │────▶│   Updater    │────▶│   Storage   │
  │  (LLM)       │     │  (Dedup)     │     │  (Vector)   │
  │              │     │              │     │             │
  │ "Extract     │     │ ADD/UPDATE/  │     │ SQLite +    │
  │  facts from  │     │ DELETE/NOOP  │     │ Embeddings  │
  │  this chat"  │     │              │     │             │
  └─────────────┘     └──────────────┘     └─────────────┘

[Next conversation starts]
        │
        ▼
  ┌─────────────┐     ┌──────────────┐
  │  Retriever   │────▶│  Injection   │
  │  (Search)    │     │  (Context)   │
  │              │     │              │
  │ "Find facts  │     │ Prepend to   │
  │  relevant to │     │ system       │
  │  this query" │     │ prompt       │
  └─────────────┘     └──────────────┘
```

## Quick Start

### As an OpenClaw Plugin

```bash
# Install
npm install -g engram

# Add to your OpenClaw config
openclaw plugins add engram
```

```json
{
  "plugins": {
    "entries": {
      "engram": {
        "enabled": true,
        "config": {
          "autoCapture": true,
          "autoRecall": true,
          "recallLimit": 5,
          "llm": "haiku"
        }
      }
    }
  }
}
```

### As a Standalone Server

```bash
# Start the Engram server
engram serve --port 8420

# Store a memory
curl -X POST http://localhost:8420/memories \
  -H "Content-Type: application/json" \
  -d '{"content": "User prefers dark mode", "user_id": "abel", "agent_id": "friday"}'

# Search memories
curl "http://localhost:8420/memories/search?query=ui+preferences&user_id=abel&limit=5"
```

### As a Library

```typescript
import { Engram } from 'engram';

const memory = new Engram({
  storage: 'sqlite',     // or 'qdrant', 'chroma'
  llm: 'haiku',          // for fact extraction
  embedder: 'local',     // or 'openai'
});

// Store facts from a conversation
await memory.add([
  { role: 'user', content: 'I build backends in Python' },
  { role: 'assistant', content: 'Got it!' }
], { userId: 'abel', agentId: 'friday' });

// Recall relevant memories
const memories = await memory.search('suggest a project', {
  userId: 'abel',
  limit: 5,
});
// → [{ memory: "User builds backends in Python", score: 0.87 }]
```

## Features

### 🔄 Automatic Fact Extraction
Engram uses a lightweight LLM (Claude Haiku by default) to extract structured facts from conversations via function calling. No manual tagging needed.

### 🧹 Smart Deduplication
New facts are compared against existing memories using vector similarity. The LLM decides: **ADD** (new fact), **UPDATE** (modify existing), **DELETE** (contradiction), or **NOOP** (already known).

### 🔍 Hybrid Search
Combines vector similarity search with keyword matching (BM25) for accurate retrieval. Supports relevance scoring and threshold filtering.

### 👥 Multi-Agent Partitioning
Each agent has its own memory namespace. Memories are isolated by default but can be shared across agents when needed.

### 🏠 Fully Self-Hosted
Runs entirely on your machine. Uses SQLite for storage and local embeddings by default. Zero cloud dependencies.

### 🔌 Plugin Architecture
- **OpenClaw** plugin (first-class)
- **REST API** for any agent framework
- Extensible adapters for Claude Code, LangChain, CrewAI

## Architecture

```
engram/
├── packages/
│   ├── core/           # Memory engine (extract, update, retrieve, store)
│   ├── server/         # REST API server
│   ├── openclaw/       # OpenClaw plugin
│   └── cli/            # CLI tool
├── adapters/
│   ├── llm/            # LLM providers (Anthropic, OpenAI, local)
│   ├── embedder/       # Embedding providers (local, OpenAI)
│   └── storage/        # Storage backends (SQLite, Qdrant, ChromaDB)
└── docs/
```

## Comparison

| | Engram | Mem0 (Cloud) | Mem0 (OSS) | OpenClaw Native |
|---|---|---|---|---|
| Auto-capture | ✅ | ✅ | ✅ | ❌ (LLM discretion) |
| Auto-recall | ✅ | ✅ | ✅ | ❌ (LLM discretion) |
| Self-hosted | ✅ | ❌ | ✅ | ✅ |
| Multi-agent | ✅ | Partial | ❌ | N/A |
| Cost | ~$0.001/turn | $249/mo (Pro) | LLM costs only | $0 |
| Deduplication | ✅ | ✅ | ✅ | ❌ |
| Graph memory | 🔜 | ✅ (Pro) | ❌ | ❌ |
| Korean optimized | ✅ | ❌ | ❌ | ❌ |

## Roadmap

- [x] Core memory engine (extract, update, retrieve)
- [x] SQLite + vector storage
- [x] OpenClaw plugin
- [x] REST API server
- [ ] Graph memory (entity relationships)
- [ ] Memory decay & importance scoring
- [ ] Cross-agent knowledge sharing
- [ ] Web UI for memory inspection
- [ ] Adapters: Claude Code MCP, LangChain, CrewAI

## Contributing

We'd love your contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Areas we especially need help:
- Storage backend adapters (Postgres+pgvector, Milvus, Weaviate)
- Agent framework adapters (Claude Code MCP, LangChain, CrewAI)
- Embedding model benchmarks (multilingual, especially CJK)
- Memory lifecycle management (decay, dedup strategies)

## License

MIT — see [LICENSE](LICENSE) for details.

---

Built by [Ironact](https://ironact.net) 🦾
