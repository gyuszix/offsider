---
name: ci
description: GitHub Actions CI and pre-commit hooks. Use when creating or changing workflows, checks or hook config.
---

# CI

## GitHub Actions (`.github/workflows/ci.yml`)

- Triggers: `pull_request` and `push` to `main`.
- Steps: checkout, set up uv, `uv sync --locked`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run pytest -m "not integration"`.
- Python version comes from `.python-version`.
- Pin action versions explicitly.

## pre-commit (`.pre-commit-config.yaml`)

- ruff lint and format on commit.
- `commit-msg` check: reject messages without `(#N)`.

## Rules

- Never weaken, skip or disable a check to make CI pass. Fix the cause.
- Integration tests (Ollama, Docker, Google) are excluded from CI and run locally.
- Branch protection on `main` is Mate's manual step.
