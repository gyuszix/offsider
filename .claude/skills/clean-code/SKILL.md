---
name: clean-code
description: Code quality standards. Use when writing, editing or reviewing any code.
---

# Clean code

## No slop

- No comments that restate the code ("# increment counter", "# This function returns...").
- No banner or section-divider comments, no emojis, no decorative ASCII.
- No commented-out code, no dead code, no unused imports.
- No speculative abstractions, base classes, or config options for features that don't exist yet.
- No defensive try/except that swallows errors. Catch only what you can handle.
- No TODOs without an issue number.

## Comments

- Comment *why*, never *what*. Most code needs none.
- A docstring only where the intent isn't obvious from the name and signature. One line where possible.
- Exception: MCP tool docstrings are read by the model and must clearly describe the tool and its args.

## Code

- Small functions that do one thing. Clear names over clever ones.
- Type hints on all function signatures.
- Fail loudly with specific errors. No silent fallbacks.
- Logging via `logging`, never `print` (and never stdout in MCP servers).
- Match existing patterns in the repo before introducing new ones.
