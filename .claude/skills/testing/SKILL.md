---
name: testing
description: How tests are written, organised and run. Use when writing or running tests.
---

# Testing

## Layout

- `tests/` mirrors `harness/` and `mcp_servers/`: `tests/test_policy.py`, `tests/test_notes_server.py`.
- Brain smoke test: `tests/test_brain_smoke.py`.

## Unit vs integration

- Unit tests: no network, no Ollama, no Docker, no Google. Use fakes (e.g. a fake `Brain` returning canned tool calls). Run in CI.
- Integration tests: anything needing a live service. Mark with `@pytest.mark.integration`. Excluded from CI, run locally.

## What must be tested

- Policy: auto, ask, deny, default deny, taint upgrade.
- Approvals: approve, reject, TTL expiry.
- Audit: rows written, `data/` created when missing.
- MCP servers: allowlist rejection, argument validation, happy path.
- Brain smoke test: a text reply and a real tool call (not a text claim of an action).

## Rules

- A bug fix includes a test that fails without the fix.
- Never delete or weaken a failing test to make CI pass.
