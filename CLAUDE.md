# offsider

Task agent: Telegram in, MCP tools out, local LLM brain (Ollama via the OpenAI-compatible API).
`PLAN.md` is the source of truth. Read it before designing anything. When a decision changes, update `PLAN.md` in the same PR.

## Always apply

- **communication** skill on every reply: direct, technical, Aussie slang. Answer questions as questions. No code unless asked. Ask before any design choice. Push back. Own mistakes.
- **security** skill on every change: secrets only in `.env`, bind only to localhost or Tailscale, default-deny policy, allowlists inside MCP servers.

## Hard rules

- Never credit Claude anywhere: no Co-Authored-By trailers, no "Generated with" lines, no mentions in commits, PRs, issues or code.
- Every commit references an issue: `type: summary (#N)`.
- Never merge PRs, push to `main`, force-push, or bypass hooks with `--no-verify`.
- Never commit `.env` or `data/`.
- Use uv for everything (`uv add`, `uv run`, `uv sync`). Never pip or bare python.
- External account setup (BotFather, Google Cloud and Calendar credentials, GitHub repo settings) is done by Mate. Don't attempt it; ask.

## Definition of done

ruff and tests pass, commit references the issue, PR opened with `Closes #N`, `PLAN.md` updated if a decision changed.
