---
name: issues
description: Creating and tracking work as GitHub issues on the project board. Use before starting any new piece of work.
---

# Issues

Every piece of work starts as an issue. No issue, no branch, no commit.

## Creating

- `gh issue create` with:
  - Title: short and imperative, e.g. "Add notes MCP server"
  - Body: context, scope, acceptance criteria as a checklist
  - Label: `feature`, `bug` or `chore`
- Add it to the project board (`gh project item-add`) in **Todo**.

## Working

- Move to **In Progress** when the branch is created.
- The PR uses `Closes #N`. Merging moves it to **Done**.
- Found something out of scope? Open a new issue rather than expanding the current one.

## Sizing

One issue = one PR. If it won't fit in one reviewable PR, split it.
