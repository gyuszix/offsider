# offsider: Plan

Status: v0.1 MVP in progress. This file is the source of truth for scope and decisions.

## 1. Goal

A personal task agent. Mate sends a Telegram message, a local LLM turns it into a tool call, the harness checks policy and asks for approval on writes, an MCP server runs the tool, and the result goes back on Telegram.

- Tasks only, not Q&A.
- Free: no paid AI APIs. The model runs locally.
- Portable: the brain is any OpenAI-compatible endpoint, chosen in config.

## 2. MVP scope

### In

- Telegram channel: long polling, chat ID allowlist, inline approval buttons
- Harness: loop, context, brain, MCP client, policy, approvals, audit
- MCP servers: `notes`, `calendar`, `docker`
- Brain smoke test in `tests/`
- Dev workflow: issue board, CI, pre-commit hooks

### Done when

1. **Primary:** "note: buy biltong spices" → approval tap → line appended to `data/notes.md` → confirmation on Telegram.
2. "what's on tomorrow" → events listed from Google Calendar.
3. "chuck dentist in for tues arvo, an hour" → approval → event created → confirmation.
4. "restart the test container" → approval → `offsider-test` restarted → confirmation.
5. Ambiguous request → the model replies with a clarifying question, sent to Telegram.
6. Message from any other chat ID → silently dropped, never reaches the model.

### Out (deferred)

Obsidian, slash commands, `/pause` kill switch, evals, scheduler and proactive alerts, MQTT, email/iMessage channels, multi-brain fallback and health checks, Pi deployment, containerising offsider, Q8 model, ESP32-C6 projects.

## 3. Architecture

| Component | Role |
| --- | --- |
| Telegram adapter | Front door. Only Mate's chat IDs get in |
| Harness | Floor manager: builds context, calls the brain, enforces policy, runs approvals, calls tools, logs everything |
| Brain (LLM) | Waiter: turns Mate's message into a tool call, or replies with text |
| MCP servers | Kitchen: do the actual work. The model never touches anything directly |

### Per-message flow

```
1. Telegram update arrives
2. Gate: chat ID not in allowlist → drop
3. context.py builds messages: system prompt (with current NYC date/time) + user message
4. brain.complete(messages, tools) → BrainReply
5. If text only → send to Telegram, done
6. For each tool call:
   a. policy.py → auto | ask | deny  (unknown tool → deny; taint upgrades auto→ask for writes)
   b. ask → approvals.py sends Yes/No buttons, awaits tap (TTL 600s)
   c. run via mcp_client.py
   d. audit.py logs call, args, decision, result
   e. append tool result to messages
7. Repeat from 4 until the model returns text or MAX_STEPS is hit
8. Send the final text to Telegram
```

### Async rule

Async for runtime I/O in the harness (Telegram, brain, MCP client, audit, approvals). Sync for startup and pure logic (config loading, policy checks). MCP server tool functions may be sync.

## 4. Stack

| Area | Choice |
| --- | --- |
| Language | Python 3.12 |
| Package manager | uv (`pyproject.toml`, `uv.lock`, `[tool.uv] package = false`) |
| LLM backend | Ollama, OpenAI-compatible `/v1` API |
| LLM client | `openai` SDK (`AsyncOpenAI`) |
| Model | `qwen3.5:4b` (Q4_K_M), thinking off, temperature 0.2 |
| Tool protocol | MCP, official `mcp` SDK (2.x), stdio transport |
| Telegram | `python-telegram-bot` (22.x), long polling |
| Audit store | SQLite via `aiosqlite`, `data/audit.db` |
| Config | YAML (`pyyaml`), secrets in `.env` (`python-dotenv`) |
| Lint/format | ruff |
| Tests | pytest |
| Hooks | pre-commit |
| CI | GitHub Actions |
| Calendar | Google Calendar API, primary calendar |
| Timezone | `America/New_York` |

## 5. Rigs and brain

| Rig | Specs | Role |
| --- | --- | --- |
| MacBook | M2, 8 GB | Dev now. Q4 only (Q8 too tight) |
| PC (Omarchy) | i5-4460, 16 GB DDR3 dual channel, GTX 950 2 GB | Later dev/test |
| piNAS | Raspberry Pi 5, 16 GB | Production later |

Hot-swap rule: the harness never names a model. `config/brains.yaml` picks the active brain. Swapping models or rigs is a YAML change. Same model on every rig; rigs differ only in speed.

Ollama notes for this model:

- Thinking is on by default. Disabled per request with `reasoning_effort: "none"` (the `think` flag is ignored on `/v1`).
- Ollama's default temperature is 1. Set 0.2 per brain.

## 6. Repository layout

```
offsider/
├── CLAUDE.md
├── PLAN.md
├── .claude/{settings.json, skills/}
├── .github/workflows/ci.yml          # to build
├── .pre-commit-config.yaml           # to build
├── config/{brains,mcp_servers,policy}.yaml
├── prompts/system.md
├── harness/
│   ├── main.py  loop.py  context.py  brain.py
│   ├── mcp_client.py  policy.py  approvals.py  audit.py
│   └── channels/telegram.py
├── mcp_servers/{notes,calendar,docker}.py   # obsidian.py parked
├── tests/                             # to build
├── data/                              # gitignored, created at startup
├── docker-compose.yml                 # socket proxy + offsider-test
├── .env.example
└── pyproject.toml  uv.lock  .python-version
```

## 7. Configuration

### `config/brains.yaml`

```yaml
active: qwen4b
brains:
  qwen4b:
    url: http://localhost:11434/v1
    model: qwen3.5:4b
    thinking: false
    temperature: 0.2
```

### `config/mcp_servers.yaml`

```yaml
servers:
  notes:
    transport: stdio
    command: uv
    args: [run, python, mcp_servers/notes.py]
    env: []
  calendar:
    transport: stdio
    command: uv
    args: [run, python, mcp_servers/calendar.py]
    env: [CALENDAR_CREDENTIALS]
  docker:
    transport: stdio
    command: uv
    args: [run, python, mcp_servers/docker.py]
    env: [DOCKER_HOST]
```

`env` lists the only variables passed to that server.

### `config/policy.yaml`

```yaml
default: deny
tools:
  add_note: ask
  list_events: auto
  create_event: ask
  list_containers: auto
  container_logs: auto
  restart_container: ask
taint_sources: [container_logs]
approval_ttl_s: 600
```

### `.env.example`

```bash
TELEGRAM_BOT_TOKEN=
TELEGRAM_ALLOWED_CHAT_IDS=
DOCKER_HOST=tcp://127.0.0.1:2375
CALENDAR_CREDENTIALS=
```

## 8. Harness modules

| File | Responsibility | Status |
| --- | --- | --- |
| `brain.py` | `Brain` class: `from_config()`, `complete(messages, tools) -> BrainReply`, `close()`. `AsyncOpenAI`, fixed timeout 120s, 2 retries (SDK), thinking off via `reasoning_effort`, all errors → `BrainError` | Written. Needs: read `temperature` from YAML; move smoke test to `tests/` |
| `context.py` | Builds the message list: `prompts/system.md` with the NYC date/time filled in, then the user message. Keeps the system prompt prefix stable | To build |
| `prompts/system.md` | Role, rules, slang glossary ("arvo" = afternoon, "chuck in" = add). Must say: you can only act by calling tools; never claim an action happened unless a tool result confirms it; ask when info is missing | To build |
| `mcp_client.py` | Spawns servers from `mcp_servers.yaml` over stdio with their env allowlist, lists tools, converts MCP tool schemas to OpenAI `tools` format, routes calls | To build |
| `policy.py` | Loads `policy.yaml`, returns auto/ask/deny. Default deny. Per-request taint flag | To build |
| `approvals.py` | Pending approvals in memory with TTL, Yes/No inline buttons, resolves on tap or expiry. Restart cancels all pending | To build |
| `audit.py` | Creates `data/` if missing, writes every tool call to `data/audit.db` | To build |
| `channels/telegram.py` | Long polling, chat ID gate, send text, approval buttons, callback handling | To build |
| `loop.py` | Per-message flow (section 3), MAX_STEPS | To build |
| `main.py` | Loads `.env`, wires components, starts polling, graceful shutdown closes the brain, MCP sessions and DB | To build |

## 9. MCP servers and tools

| Server | Tool | Args | Policy | Notes |
| --- | --- | --- | --- | --- |
| notes | `add_note` | `text: str` | ask | Appends a timestamped line to `data/notes.md`. Text passed verbatim, never rewritten |
| calendar | `list_events` | date range | auto | Google Calendar primary, NYC time |
| calendar | `create_event` | `title`, `start` (as the user said it), `duration_min` | ask | Date parsing in code, not by the model |
| docker | `list_containers` | none | auto | Via socket proxy |
| docker | `container_logs` | `name` (allowlist) | auto | Taint source |
| docker | `restart_container` | `name` (allowlist) | ask | Allowlist: `offsider-test` only |

`docker-compose.yml`: a Docker socket proxy bound to `127.0.0.1:2375` with only container read + restart enabled, plus a throwaway `offsider-test` container.

## 10. Security model

| Layer | Measures |
| --- | --- |
| Network | Telegram is outbound-only long polling. No inbound ports. Everything binds to `127.0.0.1` (or the Tailscale IP across rigs). Never `0.0.0.0` |
| Host | MCP servers via stdio (no ports). Per-server env allowlist. Docker access only through the socket proxy |
| Harness | Chat ID gate before the model. Default-deny policy. Approvals for writes with TTL. Taint tracking. MAX_STEPS. Audit log |
| MCP servers | Allowlists and input validation inside each tool, enforced even if the harness is bypassed. No shell tool, ever |
| Secrets | `.env` only, never committed, never logged |
| Principle | Policy is enforced in code, never by the prompt |

## 11. Dev workflow

Details in `.claude/skills/`. Summary:

- Trunk-based: branch `<issue#>-<short-desc>` off `main`
- Conventional Commits with the issue: `feat: add notes server (#7)`
- PRs: `Closes #N`, squash merge only, CI must pass, Mate merges
- `main` protected: no direct pushes
- CI: `uv sync --locked`, `ruff check`, `ruff format --check`, `pytest -m "not integration"`
- pre-commit: ruff + commit-msg check for `(#N)`
- Board: GitHub Projects, Todo / In Progress / Done. Labels `feature`, `bug`, `chore`
- The agent may create issues, branches and PRs via `gh`; never merges, pushes `main`, or force-pushes
- No Claude attribution anywhere: `CLAUDE.md` + skills + the `attribution` setting in both `.claude/settings.json` (repo) and `~/.claude/settings.json` (personal)

## 12. Manual steps (Mate only)

| Step | For |
| --- | --- |
| Create bot with BotFather, get token + chat ID | Telegram |
| Google Cloud project, enable Calendar API, OAuth credentials | Calendar |
| `gh auth login` | Agent GitHub access |
| Create the GitHub Projects board | Issues |
| Branch protection on `main` (require PR + CI) | Workflow |
| Fill `.env` | Secrets |

## 13. Build order

Each step is one issue → one branch → one PR.

| # | Issue | Done when |
| --- | --- | --- |
| 1 | Dev workflow: pre-commit, CI workflow, ruff config | CI runs green on a PR |
| 2 | Brain: temperature support, smoke test to `tests/` | Integration test passes locally |
| 3 | `context.py` + `system.md` | Smoke test makes a real tool call instead of hallucinating |
| 4 | `audit.py` | Rows written to `data/audit.db` |
| 5 | `policy.py` | Unit tests for auto/ask/deny/default/taint |
| 6 | `notes` MCP server | Works standalone via MCP Inspector |
| 7 | `mcp_client.py` | Lists and calls notes tools |
| 8 | `channels/telegram.py` | Echo bot that ignores other chat IDs |
| 9 | `approvals.py` | Buttons, tap, expiry |
| 10 | `loop.py` + `main.py` | **MVP criterion 1 passes** |
| 11 | `docker-compose.yml` + `docker` MCP server | Criterion 4 passes |
| 12 | `calendar` MCP server | Criteria 2 and 3 pass |

## 14. Findings

- **Smoke test 1:** given a fake `create_event` tool and no system prompt, the model replied "I have created a calendar event..." without calling the tool, and read "chuck" as a name. Cause: no system prompt, temperature 1, small Q4 model. Fix order: system prompt (issue 3), temperature 0.2 (issue 2), then repeat runs to check consistency.
- The architecture already prevents harm: only tool calls execute, never text claims. The risk is a misleading message.

## 15. Open decisions (ask Mate at build time)

| Decision | Proposed default |
| --- | --- |
| Conversation context across messages (so "3pm" answers a prior "What time?") | Short in-memory per-chat history (last few exchanges, expires) |
| MAX_STEPS | 5 |
| Async test support | `pytest-asyncio` vs the `anyio` pytest plugin |
| Date parsing library | `dateparser` |
| Google Calendar client | `google-api-python-client` + `google-auth-oauthlib` |
| Calendar credentials shape in `.env` | Paths to credentials and token files |
| Docker client in the MCP server | Docker SDK for Python vs raw HTTP to the proxy |
| `offsider-test` image and socket proxy version | Small pinned images |
| Audit table schema | `id, ts, chat_id, tool, args_json, decision, result, error` |

## 16. Decision log

| Decision | Choice |
| --- | --- |
| Project name | offsider, harness package `harness/` |
| Channel | Telegram, long polling |
| Brain | OpenAI-compatible endpoint via `brains.yaml`, same model on every rig |
| Model | Qwen3.5 4B Q4_K_M, thinking off, temp 0.2 |
| Brain client | `openai` SDK, native tool calling, async, `Brain` class |
| Brain errors | Fixed timeout + 2 retries, then error to Telegram |
| Text replies | Sent back to Mate on Telegram |
| MCP transport | stdio |
| Package manager | uv |
| DB | SQLite via `aiosqlite` |
| Pending approvals | In memory, TTL 600s |
| MVP tools | notes (`data/notes.md`), calendar (Google, primary), docker (local test container) |
| Obsidian | Parked |
| Timezone | America/New_York |
| Workflow | Trunk-based, Conventional Commits, squash merge, CI on PRs, pre-commit, GitHub Projects board |
| Attribution | Off: `CLAUDE.md` + skills + `attribution` setting in repo and personal settings |
