# Helix pack

Drop these files at the root of a repo. One harness, many agents.

Enabled for: Gemini CLI

## Install Graphify (once per machine)

```
uv tool install graphifyy
graphify install
```

Then inside the assistant: `/graphify .` (Codex: `$graphify`).

## What you just installed

- `AGENTS.md` — always-on, short, vendor-neutral
- `.helix/gate.mjs` — one command for every agent, git hook and CI job: `node .helix/gate.mjs` (exit 0 pass, 1 a check failed, 2 usage error; `--all`, `--dry`, `--json`)
- Skills — progressive disclosure, Agent Skills format
- Crew roles (main session orchestrates; no dispatcher file) — none
- MCP — Graphify, Context7, Playwright
- Hooks — format/lint + graph-first hint + Stop test gate + secret denies

Secret denies block Read/Edit/Write/Glob and recognized shell readers (cat,
head, …) on .env and secrets/ — not subprocess reads (a script opening files
itself). OS sandbox is the only enforcement there.

Vendor files (CLAUDE.md, GEMINI.md, CONVENTIONS.md, …) are pointers. Edit AGENTS.md only.

## Default to one agent

Fan-out multiplies tokens when the work is coupled (Anthropic reports a large multiple; Helix has not measured one). Helix fans out when the Scout cannot name the files, or when Builder and Reviewer must not share a window.
