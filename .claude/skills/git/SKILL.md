---
name: git
description: Branching, commit and PR workflow. Use for any git or pull request operation.
---

# Git

## Branches

- Trunk-based. Branch off an up-to-date `main`.
- Name: `<issue#>-<short-desc>`, e.g. `7-notes-server`.
- One issue per branch. Delete after merge.

## Commits

- Conventional Commits with the issue number:
  `feat: add notes server (#7)`
- Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`.
- Subject in imperative mood, under ~72 chars, no trailing period.
- Small, focused commits. Commit only when ruff and tests pass.
- No attribution trailers of any kind.

## Pull requests

- Title in the same format as a commit (it becomes the squash commit).
- Body: what changed, why, how it was tested, and `Closes #N`.
- Open the PR, then stop. Mate reviews and merges.
- Squash merge only.

## Never

- Push to `main`, merge, force-push, `--no-verify`, or commit `.env` / `data/`.
