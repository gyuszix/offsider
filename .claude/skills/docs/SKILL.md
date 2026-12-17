---
name: docs
description: Standards for README and docstrings. Use when writing or updating documentation.
---

# Docs

## README

- What offsider is (2–3 lines), setup, how to run, config files, manual setup steps.
- Commands copy-pasteable. No marketing language.
- Update in the same PR as the change it describes.

## Docstrings

- Only where intent isn't obvious from the name and signature. One line preferred.
- Never restate the signature or the code.
- MCP tool docstrings are model-facing and must be complete (see the mcp-server skill).

## Plan

- Decisions go in the `PLAN.md` decision log, not the README.
