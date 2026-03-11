# Mem0 Deep Dive — 리서치 결과

## 1. Mem0가 정확히 해주는 것

### 핵심 한 문장
**대화에서 중요한 사실을 자동 추출 → 벡터DB에 저장 → 다음 대화 시 관련 기억을 자동 주입**

### 구체적 파이프라인

```
[사용자 대화] ──→ [Extraction Phase] ──→ [Update Phase] ──→ [Storage]
                        │                      │                │
                   LLM이 대화에서           기존 기억과 비교      벡터DB에
                   "사실" 추출            ADD/UPDATE/DELETE     영구 저장
                   (function calling)     결정 (중복 방지)
                   
[다음 대화 시작] ──→ [Retrieval Phase] ──→ [Context Injection]
                        │                      │
                   현재 질문으로           상위 N개를
                   벡터 검색              프롬프트에 삽입
```

### Phase 별 상세

#### Phase 1: Extraction (자동 캡처)
- 매 대화 턴 종료 후, LLM에게 "이 대화에서 기억할 만한 사실을 추출해" 요청
- LLM이 function calling으로 구조화된 사실(fact) 반환
- 예: "사용자는 Python으로 백엔드를 만든다", "프로젝트 마감은 3월 15일"
- **사용 모델**: gpt-4.1-nano (기본) — 경량 LLM으로 비용 절감

#### Phase 2: Update (중복 제거 + 일관성 유지)
- 추출된 사실을 벡터 임베딩으로 변환
- 기존 저장된 기억들과 유사도 검색
- LLM이 판단:
  - **ADD** — 새로운 사실 → 저장
  - **UPDATE** — 기존 기억 수정 (예: "마감이 3/15 → 3/20으로 변경")
  - **DELETE** — 모순되는 기억 제거
  - **NOOP** — 이미 있음, 무시
- 이 과정이 **implicit forgetting** — 쓸모없는 기억을 자동 정리

#### Phase 3: Retrieval (자동 주입)
- 다음 대화에서 사용자 메시지가 들어오면
- 해당 메시지를 벡터로 변환 → 저장소에서 관련 기억 top-k 검색
- 검색 결과를 시스템 프롬프트에 주입:
  ```
  Relevant facts from long-term memory:
  - 사용자는 Python으로 백엔드를 만든다 [score: 0.87]
  - 프로젝트 마감은 3월 20일 [score: 0.72]
  ```
- 에이전트는 이 기억을 보고 응답

### 성능 (논문 기준, LOCOMO 벤치마크)
- **+26% 정확도** vs OpenAI Memory
- **91% 낮은 레이턴시** vs full-context
- **90% 토큰 절감** vs full-context

---

## 2. Mem0 아키텍처 구성 요소

| 컴포넌트 | 역할 | 기술 |
|----------|------|------|
| **Extractor** | 대화에서 사실 추출 | LLM (gpt-4.1-nano) + function calling |
| **Updater** | 기존 기억과 비교/병합/삭제 | LLM + 벡터 유사도 검색 |
| **Retriever** | 관련 기억 검색 | 벡터 임베딩 + top-k |
| **Memory Store** | 저장소 | 벡터DB (ChromaDB/Qdrant/Pinecone) |
| **Graph Memory** (선택) | 관계 저장 | Neo4j — 엔티티 간 관계 그래프 |

### 저장 구조 (MemoryItem)
```json
{
  "id": "uuid",
  "memory": "사용자는 Python으로 백엔드를 만든다",
  "user_id": "abel",
  "agent_id": "friday",
  "metadata": {
    "created_at": "2026-03-11T09:00:00Z",
    "updated_at": "2026-03-11T14:00:00Z",
    "source": "conversation"
  },
  "embedding": [0.123, -0.456, ...]
}
```

---

## 3. OpenClaw 플러그인 (@mem0/openclaw-mem0)

### 동작 방식
```
Agent
 ├── [before_agent_start] → 자동 recall → GET /memories/search → 관련 기억 주입
 ├── [agent 실행] → 에이전트가 기억을 보고 응답
 └── [agent_end] → 자동 capture → POST /memories → LLM 추출 → 벡터DB 저장
```

### 제공하는 것
- **Agent 도구**: memory_recall, memory_store, memory_forget
- **CLI**: `openclaw mem0 search/list/forget`
- **자동화**: autoCapture (대화 후 자동 저장), autoRecall (대화 전 자동 주입)

### 셀프호스팅 가능 (serenichron/openclaw-memory-mem0)
- MIT 라이선스 오픈소스
- REST API 서버만 띄우면 됨
- 필요 엔드포인트: `/health`, `/memories/search`, `/memories` (CRUD)

---

## 4. 우리가 직접 만들 수 있는가?

### Mem0 핵심 = 4개 기능
1. **Fact Extraction** — LLM function calling으로 사실 추출
2. **Deduplication** — 벡터 유사도로 기존 기억과 비교 → ADD/UPDATE/DELETE
3. **Vector Storage** — 임베딩 저장 + 검색
4. **OpenClaw Hook** — before_agent_start / agent_end 훅

### 우리가 이미 가진 것
- ✅ QMD (BM25 + 벡터 하이브리드 검색) — 검색 인프라
- ✅ LLM API (Claude, OpenAI) — fact extraction용
- ✅ OpenClaw 플러그인 시스템 — 훅 가능
- ✅ SQLite — 구조화 저장

### 만들어야 하는 것
- Fact Extraction 프롬프트 + function calling 스키마
- Deduplication 로직 (벡터 유사도 비교 + LLM 판단)
- REST API 서버 또는 OpenClaw 플러그인
- 멀티 에이전트 파티셔닝 (agent_id별 격리)

### 비용 추정 (셀프호스트)
- Fact extraction: Haiku로 하면 턴당 ~$0.001
- 임베딩: OpenAI text-embedding-3-small — 턴당 ~$0.00002
- 저장: 로컬 Qdrant/ChromaDB — $0
- **월 추정: 14 에이전트 × 100턴/일 × 30일 = 42,000턴 × $0.001 ≈ $42/월**
  - vs Mem0 Pro $249/월 → **83% 절감**

### 오픈소스로 풀 때의 가치
- OpenClaw 유저들에게 **무료 Mem0 대안** 제공
- Mem0 공식 플러그인은 유료 API 의존 → 셀프호스트 대안 수요 높음
- serenichron/openclaw-memory-mem0가 이미 있지만, 우리가 더 잘 만들 수 있음:
  - 멀티 에이전트 지원 (agent_id 파티셔닝)
  - 한국어 최적화
  - QMD 통합 (기존 OpenClaw 메모리와 공존)
  - Graph memory 지원
