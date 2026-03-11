# Architecture

## Overview

Engram is a modular memory system with four core components:

```
┌──────────────────────────────────────────────────┐
│                   Agent (OpenClaw, etc.)           │
│                                                    │
│  [before_turn] ◄── Retriever ◄── Storage          │
│       │                            ▲               │
│       ▼                            │               │
│  [agent executes with memories]    │               │
│       │                            │               │
│  [after_turn] ──► Extractor ──► Updater ──► Storage│
└──────────────────────────────────────────────────┘
```

## Core Components

### 1. Extractor
**Input**: Conversation messages (user + assistant)
**Output**: Structured facts

Uses a lightweight LLM with function calling to extract memorable facts:

```typescript
interface ExtractedFact {
  content: string;        // "User prefers dark mode"
  category: string;       // "preference" | "decision" | "task" | "person" | "deadline"
  confidence: number;     // 0.0 - 1.0
  source: {
    role: string;         // who said it
    turnIndex: number;    // which turn
  };
}
```

**Extraction prompt strategy**:
- Skip short messages (<50 chars)
- Skip tool-heavy turns (noise)
- Focus on: preferences, decisions, facts, deadlines, people, tasks

### 2. Updater (Deduplicator)
**Input**: Extracted facts + existing memories
**Output**: Memory operations (ADD/UPDATE/DELETE/NOOP)

For each extracted fact:
1. Embed the fact
2. Search existing memories (top-k by vector similarity)
3. If similar memories found (score > threshold):
   - LLM compares new fact vs existing
   - Decides: UPDATE (merge), DELETE (contradiction), NOOP (duplicate)
4. If no similar memories: ADD

```typescript
interface MemoryOperation {
  type: 'ADD' | 'UPDATE' | 'DELETE' | 'NOOP';
  fact: ExtractedFact;
  existingMemoryId?: string;  // for UPDATE/DELETE
  mergedContent?: string;     // for UPDATE
  reason: string;             // LLM's reasoning
}
```

### 3. Storage
**Interface**: Pluggable storage backends

```typescript
interface MemoryStore {
  add(memory: MemoryItem): Promise<string>;
  update(id: string, memory: Partial<MemoryItem>): Promise<void>;
  delete(id: string): Promise<void>;
  search(query: string, opts: SearchOpts): Promise<SearchResult[]>;
  list(opts: ListOpts): Promise<MemoryItem[]>;
}
```

**Default backend**: SQLite + local embeddings
- SQLite for structured data (id, content, metadata, timestamps)
- Embedding vectors stored as BLOBs
- HNSW index for fast similarity search

**Optional backends**: Qdrant, ChromaDB, Postgres+pgvector

### 4. Retriever
**Input**: Current user message/query
**Output**: Relevant memories to inject

```typescript
interface RetrievalConfig {
  limit: number;           // max memories to return (default: 5)
  threshold: number;       // min relevance score (default: 0.4)
  strategy: 'vector' | 'hybrid' | 'graph';  // search strategy
  recencyBoost: number;    // boost recent memories (default: 0.1)
}
```

## Data Model

### MemoryItem
```typescript
interface MemoryItem {
  id: string;              // UUID
  content: string;         // The remembered fact
  embedding: Float32Array; // Vector embedding
  
  // Scoping
  userId: string;          // Who this memory belongs to
  agentId?: string;        // Which agent created it
  sessionId?: string;      // Which session (optional)
  
  // Metadata
  category: string;        // preference, decision, task, person, deadline
  importance: number;      // 0.0 - 1.0 (for future decay)
  accessCount: number;     // How many times retrieved
  
  // Timestamps
  createdAt: Date;
  updatedAt: Date;
  lastAccessedAt: Date;
}
```

## OpenClaw Plugin Hooks

```typescript
// before_agent_start — inject relevant memories
async function onBeforeAgentStart(context: AgentContext) {
  const memories = await retriever.search(context.userMessage, {
    userId: context.userId,
    agentId: context.agentId,
    limit: config.recallLimit,
  });
  
  if (memories.length > 0) {
    context.prependToSystemPrompt(formatMemories(memories));
  }
}

// agent_end — extract and store facts
async function onAgentEnd(context: AgentContext) {
  const messages = context.getConversationMessages();
  const facts = await extractor.extract(messages);
  
  for (const fact of facts) {
    await updater.process(fact, {
      userId: context.userId,
      agentId: context.agentId,
    });
  }
}
```

## REST API

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Health check |
| POST | /memories | Store a memory |
| GET | /memories/search | Search memories |
| GET | /memories | List memories |
| GET | /memories/:id | Get a memory |
| PATCH | /memories/:id | Update a memory |
| DELETE | /memories/:id | Delete a memory |
| POST | /extract | Extract facts from messages |
| GET | /stats | Memory statistics |

## LLM Usage

Engram uses LLMs for two operations:

1. **Fact Extraction**: ~200 input tokens + ~100 output tokens per turn
2. **Dedup Decision**: ~300 input tokens + ~50 output tokens per candidate

With Claude Haiku at $0.25/1M input, $1.25/1M output:
- Per turn cost: ~$0.0002
- 100 turns/day × 14 agents × 30 days = **~$25/month**

## Embedding Strategy

**Default**: Local embeddings (e.g., `all-MiniLM-L6-v2` via ONNX)
- Zero API cost
- ~384 dimensions
- Good enough for fact matching

**Optional**: OpenAI `text-embedding-3-small`
- Better multilingual support
- 1536 dimensions
- ~$0.02/1M tokens
