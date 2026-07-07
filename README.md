# Toadstool

The **Collect & Condense** layer of BlackHole. A self-hosted Docker service that coordinates content ingestion, processing, and retrieval.

**Responsibilities:**
- Ingest API: receive URLs and text from AnotherCastle clients
- Pipeline: extract, classify, embed, and cluster content
- Storage: PostgreSQL + pgvector for semantic search
- Web UI: review queues, search, insights
- Plugin events: emit typed events to curate plugins (CodexKeeper, etc.)

## Quick Start

1. Read **CLAUDE.md** in this folder for development guidelines
2. Read **../blackhole-private/CLAUDE_SHARED.md** for shared working agreements
3. See **../blackhole-private/platform-docs/design/DESIGN_p0.0.md** for architecture

## Structure

```
toadstool/
├── src/                   (Source code)
├── tests/                 (Tests)
├── docker-compose.yml     (Local dev setup)
├── Dockerfile             (Production image)
└── package.json (or go.mod)
```

## Current Phase

Phase 0.1: Toadstool skeleton (ingest API, trivial pipeline, PostgreSQL storage).

See **../blackhole-private/platform-docs/design/DESIGN_p0.0.md** for phasing details.

## Key Principle

Toadstool is a **black box**. API contracts at the edge matter; internal pipeline implementation is swappable.

---

For development context, see **CLAUDE.md**.
