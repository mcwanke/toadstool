# CLAUDE.md — Toadstool Component

This file defines the Toadstool component within BlackHole. Start every session by reading **CLAUDE_SHARED.md** in blackhole-private/, then read this file.

---

## What Toadstool Is

Toadstool is the **Collect & Condense layer** of BlackHole. It's the black box coordinator service that:

1. **Receives ingested content** via REST API from AnotherCastle clients
2. **Runs a pipeline** that extracts text, classifies content, generates embeddings, and clusters by topic
3. **Stores everything** in PostgreSQL with vector embeddings (pgvector)
4. **Serves a web UI** for review queues, search, and insights
5. **Emits plugin events** to Curate layer plugins (CodexKeeper, etc.)
6. **Exposes REST API + WebSockets** for real-time updates

**Core principle:** The pipeline is a **black box**. What matters are the **API contracts at the edges**. Internal implementation can be swapped without changing what clients or plugins see.

---

## Repository Structure

```
toadstool/
├── CLAUDE.md                  (This file)
├── src/                       (Source code)
├── tests/
├── docker-compose.yml         (Local dev setup)
├── Dockerfile                 (Production image)
├── package.json (or go.mod)   (Dependency manifest)
└── README.md
```

This is a **standalone service**. It runs in Docker. AnotherCastle clients communicate with it via HTTP/WebSockets.

---

## Tech Stack

### Core
- **Runtime:** Node.js + TypeScript **OR** Go (decision TBD)
- **Database:** PostgreSQL 14+ with pgvector extension
- **Message Queue:** Redis Streams (v1 abstraction; Kafka-compatible interface for future)
- **ORM (if Node):** Prisma
- **Web Framework (if Node):** Express or Fastify

### Key Decisions (TBD)
- Node.js + TypeScript (faster dev, easier to iterate) vs Go (lean image, better performance, compiled)
  - This decision should be made early in phase 0.1
- Ollama (local LLM, fully private) vs external API keys (OpenAI, Anthropic, user-provided)
  - Both should be supported; implementation pluggable

### Optional
- OpenAI/Anthropic API (if user provides API key)
- Ollama (self-hosted LLM, default for AI processing)

---

## Architecture & Design

### Ingest API (Entry Point)

**Endpoint:** `POST /api/ingest`

**Request:**
```json
{
  "url": "https://example.com/article",
  "raw_text": "optional plain text input",
  "content_type": "url | note | todo",
  "source": "anothercastle-android | anothercastle-desktop | manual",
  "tags": ["example", "tag"],
  "collection_id": "uuid (optional)"
}
```

**Response:**
```json
{
  "snapshot_id": "uuid",
  "status": "queued"
}
```

Ingest creates a snapshot record and queues it for processing. Response is immediate; pipeline runs asynchronously.

### Pipeline (Black Box)

```
Ingest → Queue → Extract → Classify → Embed → Storage
```

**Phase 0.1 (Skeleton):**
- Queue receives message
- Trivial pipeline: just pass-through (no extraction)
- Store URL in database
- Mark as complete

**Later phases:**
- Extract: fetch URL, extract text (crawl4ai or similar)
- Classify: tag, cluster, score confidence (Ollama or API)
- Embed: generate vectors for semantic search (pgvector)
- Emit plugin events to subscribers

**Key principle:** Pipeline never blocks. Everything is stored, regardless of success. Low-confidence work goes to review queue. High-confidence flows through.

### Data Model (Canonical Snapshot)

```sql
snapshot {
  id UUID PRIMARY KEY,
  user_id UUID,
  raw_url TEXT (nullable),
  raw_text TEXT (nullable),
  content_type ENUM('url', 'note', 'todo'),
  source VARCHAR(255),
  captured_at TIMESTAMP,
  extraction_status ENUM('success', 'failed', 'skipped', 'pending'),
  tags TEXT[] (array),
  confidence_score FLOAT (0.0 - 1.0),
  cluster_id UUID (nullable),
  embedding_id UUID (nullable, references pgvector record),
  todo_state ENUM('open', 'complete', null),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
}
```

This is the canonical record. Everything else (embeddings, classifications, plugin events) references this.

### Web UI (Placeholder in v1)

Toadstool serves a basic web UI with five jobs:

1. **Pipeline visibility** — real-time view of data flowing through the system
2. **Review queue** — low-confidence classifications and plugin signals
3. **Failure log** — extraction failures, classification errors
4. **Insights surface** — proactively surfaced patterns
5. **Query interface** — plain-language search across captured content

In phase 0.1, this is minimal. Expand in later phases.

### Plugin Event Bus

After classification, emit typed events for subscribers:

```json
PluginEvent {
  event_id: UUID,
  event_type: "book" | "media" | "gift" | "research" | (custom),
  schema_version: "1.0",
  user_id: UUID,
  snapshot_id: UUID,
  confidence: 0.0 - 1.0,
  metadata: {
    title: string,
    description: string,
    url: string (optional),
    extracted_text: string (truncated),
    tags: string[]
  },
  emitted_at: TIMESTAMP
}
```

Plugins subscribe to event types and decide what to do. Toadstool doesn't care what happens downstream.

---

## Current State

**Phase 0.1: Skeleton**

Build a barebones Toadstool:
- ✅ Ingest API endpoint accepts requests
- ✅ Create snapshot record in database
- ✅ Queue message for pipeline
- ✅ Trivial pipeline (pass-through)
- ✅ Store in PostgreSQL
- ✅ Docker Compose for local dev (Toadstool + PostgreSQL)

**What's NOT being built yet:**
- Content extraction (URLs stay as-is)
- Classification / tagging
- Embedding / semantic search
- Web UI (minimal or scaffolded only)
- Plugin event system (contract defined, not implemented)
- Auth (design first, implement later)

---

## Current Phase

**Phase 0.1: Toadstool Skeleton**

Goals:
1. Ingest API accepts requests and returns snapshot IDs
2. Snapshots are stored in PostgreSQL
3. Pipeline exists but is trivial (proves the flow works)
4. Docker Compose runs locally with Postgres + Toadstool
5. API contracts are locked and documented

**Acceptance criteria:**
- [ ] `POST /api/ingest` accepts URL and returns snapshot_id
- [ ] Snapshot record created in database
- [ ] Message queued and processed end-to-end
- [ ] Can retrieve stored snapshot via `GET /api/snapshot/{id}`
- [ ] Docker Compose brings up a working dev environment
- [ ] API schema documented (OpenAPI/Swagger optional but encouraged)

Once this is solid, phase 0.2 focuses on refining the API and making sure clients can talk to Toadstool.

---

## Code Style & Patterns

### Node.js + TypeScript
- **Async/await preferred** over callback-based code
- **Error handling:** Log errors with context; never silently fail
- **Dependency injection:** Keep database, queue, classifier as injectable dependencies
- **Environment variables:** Use `.env` for config (DATABASE_URL, REDIS_URL, etc.)
- **Testing:** Unit tests for business logic; integration tests for pipeline flow

### Go (if chosen)
- **Interfaces first:** Define API contracts as interfaces; swap implementations
- **Goroutines:** Safe concurrency for queue processing and API handlers
- **Middleware:** Use standard middleware pattern for logging, auth, CORS
- **Error handling:** Return errors explicitly; wrap with context
- **Testing:** Table-driven tests for business logic

### General
- **Database queries:** Use ORM or parameterized queries; never string concatenation
- **Logging:** Structured logging (JSON format) with request IDs for traceability
- **API:** RESTful conventions; version endpoints if needed
- **Commits:** Conventional messages (`feat:`, `fix:`, `chore:`)

---

## Key Rules for Toadstool Development

1. **Black box principle** — Internal implementation details don't matter. What matters is the API contract and database schema.

2. **API-first design** — Lock down the ingest API shape early. Clients depend on it.

3. **Nothing blocks the pipeline** — Every request is stored, even if extraction fails. Pipeline is best-effort, never required.

4. **Confidence scoring from the start** — Every classification decision includes a confidence score. Low-confidence → review queue.

5. **Pluggable implementations** — ContentExtractor, EmbeddingModel, AIClassifier are abstraction layers. Implementation is swappable.

6. **Multi-user schema from day one** — Every table includes `user_id`. Auth logic comes later, but schema supports it.

---

## What to Ask Before Doing

- **Changing the ingest API shape:** Ask. Show me the new schema. Clients depend on this.
- **Adding a new table or changing snapshot schema:** Ask. Design impact is broad.
- **Choosing Node.js vs Go:** Ask. This is a foundational decision.
- **Adding authentication/authorization:** Ask. Design needed upfront.
- **Integrating an LLM classifier:** Ask. This is phase 0.4+, not phase 0.1.

---

## What NOT to Do

- Do not build the full extraction/classification pipeline in phase 0.1—skeleton only
- Do not assume you know the API shape without validating with a client request
- Do not add complex validation logic before the API contract is locked
- Do not skip database migrations—version them from the start
- Do not make assumptions about auth—it needs upfront design

---

## Context & References

- **CLAUDE_SHARED.md** — Shared principles and working agreement
- **blackhole-private/platform-docs/BLACKHOLE.md** — System architecture and pipeline
- **blackhole-private/platform-docs/DESIGN_p0.0.md** — Phase strategy and architecture
- **blackhole-private/platform-docs/overviews/ANOTHERCASTLE.md** — How clients will use Toadstool

---

*Update this file when tech stack decisions are finalized or when phase scope changes.*
