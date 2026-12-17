---
name: python
description: Python, uv and async conventions for this repo. Use when writing Python or managing dependencies.
---

# Python

## Environment

- Python 3.12, pinned in `.python-version`.
- uv only: `uv add <pkg>`, `uv sync`, `uv run <cmd>`. Never pip or bare python.
- Commit `pyproject.toml`, `uv.lock` and `.python-version`.

## Commands

- Run the agent: `uv run python -m harness.main`
- Tests: `uv run pytest` (unit only: `-m "not integration"`)
- Lint: `uv run ruff check . && uv run ruff format --check .`

## Async rule

- Async for runtime I/O in the harness: Telegram, brain, MCP client, audit, approvals.
- Sync for startup and pure logic: config loading, policy checks.
- Never call blocking I/O inside async code. Use the async library (`aiosqlite`, `AsyncOpenAI`).

## Conventions

- `pathlib.Path` for paths, resolved relative to the repo root.
- `dataclasses` for simple data containers.
- Config from YAML in `config/`, secrets from `.env`.
- Imports sorted by ruff.
