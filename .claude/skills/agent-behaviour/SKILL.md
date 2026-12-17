---
name: agent-behaviour
description: What the coding agent may and may not do in this repo. Use before any action with side effects (git, GitHub, files, external services).
---

# Agent behaviour

## Never

- Credit Claude anywhere: no Co-Authored-By trailers, no "Generated with" lines, no mentions in commits, PRs, issues, comments or code.
- Merge PRs, push to `main`, force-push, or rewrite published history.
- Bypass hooks or checks (`--no-verify`, disabling CI steps, skipping tests).
- Set up external accounts or credentials (BotFather, Google Cloud, GitHub settings). These are Mate's manual steps. Ask.
- Delete files outside the current task's scope.

## Always

- Work within the scope of the current issue. Unrelated problems become a new issue.
- Ask before design choices (see design-decisions).
- Ask before destructive operations: deleting files, dropping data, resetting branches.
- If blocked or unsure, stop and ask rather than guessing.
- Keep `PLAN.md` in sync: a changed decision is updated in the same PR.

## Allowed on GitHub (via `gh`, as Mate)

- Create issues, branches and PRs. Push its own feature branches.
