# Clinic Voice Booking AI — Project Context

## Goal & Build Order
We are building a production-style Clinic Voice AI & Transactional Booking backend in three strict phases:
1. **Backend Core (Current):** FastAPI, async PostgreSQL (double-booking locks, idempotency, outbox), Redis, and Pytest.
2. **Text Agent:** Deterministic medical safety guardrails (before LLM calls), clinic FAQ RAG, and automated evals.
3. **Voice Layer:** Real-time LiveKit Agents (STT -> LLM -> TTS) with barge-in.

Do NOT jump ahead to later phases unless I explicitly ask.

## Current Tech Stack & Setup
- **Language & Package Manager:** Python 3.12 with `uv` (`pyproject.toml` + `uv.lock`). Always use `uv run ...` and `uv add ...` (never `pip` or Conda).
- **Database:** Cloud PostgreSQL on **Neon** via `sqlalchemy[asyncio]` + `asyncpg`.
  - Keep `connect_args={"statement_cache_size": 0}` on the pooled engine.
  - Note: Alembic migrations will need a direct (non-pooler) Neon URL when we set them up.
- **Cache:** Cloud Redis on **Upstash** (`rediss://...`) via `redis.asyncio`.
- **Docker:** Skip Docker for local development right now; we are running FastAPI directly on Ubuntu with `uv` and cloud Neon/Upstash URLs from `.env`.
- **App Layout:** `backend/app/` (`api/v1`, `core`, `db`, `repositories`, `schemas`, `services`) and `tests/`.

## Useful Commands
- Run API locally: `uv run uvicorn app.main:app --app-dir backend --reload`
- Run Python imports check: `PYTHONPATH=backend uv run python -c "..."`

## Safety & Git Rules
- NEVER write real `.env` secrets into any tracked file (`.env.example` uses placeholders only).
- NEVER commit or push to Git unless I explicitly ask.
- Keep changes small, clean, and scoped to one feature at a time.
