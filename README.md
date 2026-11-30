# MESA

**Card games inside Discord, without flooding the channel.**

Discord bot that turns a text channel into a shared card table. One public panel shows the table state, each player sees their hand privately, and game rules live in an engine fully isolated from Discord. Truco Paulista is playable today.

`Python 3.12` · `discord.py` · `SQLAlchemy 2 (async)` · `PostgreSQL` · `pytest`

> Source code is private. This page describes the design. I'm happy to walk through the implementation in an interview.

---

## Highlights

- **Clean architecture.** Domain and game engines have no dependency on Discord, so full matches are tested without a Discord connection.
- **One canonical panel.** Updates replace the public message instead of posting new ones; private hands are never exposed to opponents or spectators.
- **Restart-safe.** Table panels are restored after a restart, and Discord updates are published through a transactional outbox.
- **Table lifecycle.** Persistent lobby and seats, a dedicated channel per table with live status, read-only spectators.
- **Authorization** by user, server and channel, with protected admin actions.
- **Quality gates.** 186 unit and flow tests, Ruff linting and CI on every push; reproducible environment with uv.

## Architecture

```mermaid
flowchart LR
  D[Discord] --> P[Presentation]
  P --> A[Application / use cases]
  A --> G[Domain / game engines]
  A --> I[Infrastructure]
  I --> DB[(SQLite dev / PostgreSQL prod)]
  I --> O[Transactional outbox]
  O --> D
```

## Stack

Python 3.12 · discord.py 2.7 · SQLAlchemy 2 async · Alembic · Pydantic Settings · PostgreSQL / asyncpg · pytest · Ruff · uv · GitHub Actions
