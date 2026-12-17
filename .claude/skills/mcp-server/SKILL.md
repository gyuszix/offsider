---
name: mcp-server
description: How to build or change an MCP server in mcp_servers/. Use when adding tools or editing a server.
---

# MCP servers

## Structure

- One file per server in `mcp_servers/`, using the official `mcp` SDK (2.x). Check the SDK README for current APIs; older tutorials may be outdated.
- Transport: stdio.
- Register in `config/mcp_servers.yaml` with its env allowlist.
- Add every tool to `config/policy.yaml`. Unlisted tools are denied.

## Tools

- Narrow and typed. `restart_container(name)`, never `run_command(cmd)`.
- Validate arguments inside the tool. Allowlists for names.
- The docstring and argument descriptions are what the model reads: state what the tool does, when to use it, and the expected arg formats.
- Return short, plain results the harness can relay.
- Pass user content verbatim (e.g. note text). Never let the model rewrite it.

## stdio rules

- Never write to stdout except through the SDK. stdout carries the protocol.
- Logs go to stderr via `logging`.

## Testing

- Test standalone with the MCP Inspector before wiring it into the harness.
- Unit-test validation and allowlists.
