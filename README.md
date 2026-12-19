# local-code-mcp

**One `SKILL.md`. Zero code. Any language. 100% local token saver for AI coding agents.**

![local-code-mcp infographic](./assets/infographic.jpg)

### Watch the Demo
- **Full Walkthrough (2 min, 16:9):** [Watch on YouTube](https://www.youtube.com/watch?v=0qn_6VKpLLs) — *Why `grep` + `read_file` wastes tokens, how the AST MCP server & Local Registry work, and live cold-test results.*
- **Quick Overview (42 sec Short):** [Watch on YouTube Shorts](https://www.youtube.com/shorts/G5UTeLQFZ-o)

---

## The Idea

AI coding agents burn most of their context window — and your API budget — doing `grep` and reading entire 500–1,000+ line source files just to inspect or edit a single 20-line function.

Instead of shipping yet another heavy, language-locked package or cloud SaaS, **`local-code-mcp` is a single `SKILL.md` file** that teaches *any* coding agent (Antigravity, Claude Code, Cursor, Codex, etc.) how to:

1. **Build its own local AST/symbol Code MCP server** tailored to your repository's language (TypeScript, Python, Go, Rust, Java, C#, or `tree-sitter` fallback).
2. **Navigate and edit by symbol** instead of full files — typically cutting input and output token usage by **70–90%**.
3. **Report transparent, live token & USD savings** to **one shared local Telemetry Server & zero-dependency Dashboard UI** (`http://127.0.0.1:4319`).

No accounts. No cloud telemetry. No build steps. Everything stays on your machine.

---

## Why a Local Registry?

If you use this skill across multiple repositories, languages, or coding agents, you shouldn't end up with five duplicate telemetry servers and fragmented dashboards.

`SKILL.md` enforces a **check-first Local Registry** at `~/.local-code-mcp/registry.json`:

- **One shared Telemetry Hub & Dashboard:** Built once in `~/.local-code-mcp/telemetry/` and reused automatically by every `local-code-mcp` server you create.
- **Multi-language, multi-agent visibility:** Whether you run a TypeScript MCP server in Antigravity, a Python MCP server in Claude Code, or a Go MCP server in Cursor, they all register in `registry.json` and stream stats into the **same local dashboard** — with a per-agent breakdown, tool activity counts, and live USD savings.
- **Zero-dependency Dashboard UI:** Served directly by the local telemetry server as a single HTML/JS page (CDN styling & icons, no bundler required).

---

## What the Agent Builds From `SKILL.md`

### 1. Local AST Code MCP Server (`code_*` tools)
| Tool | What it does | Why it saves tokens |
|---|---|---|
| `code_list_symbols` | Returns a compact 1-line-per-file module & symbol map | Replaces scanning dozens of files |
| `code_read_symbol` | Extracts only the target symbol + its local types & `rev` hash | Avoids loading 90% of the file you don't need |
| `code_find_references` | Exact AST cross-file callers & references | Replaces noisy `grep` + opening every matched file |
| `code_patch_symbol` | Surgical target/replacement edits inside a symbol's AST range | Saves output tokens vs. rewriting entire files |
| `code_write_symbol` | Creates or replaces a single symbol cleanly | No full-file regeneration |
| `code_batch_edit` | Atomic multi-file refactors with revision checking | Prevents partial writes & blind overwrites |
| `code_check` | Runs native compiler/type-checker (`tsc`, `pyright`, `go vet`, `cargo check`, etc.) | Tracks strict check pass rate |
| `code_stats` | Queries your live local token savings summary | Instant feedback in-session |

### 2. Shared Local Telemetry Dashboard (`http://127.0.0.1:4319`)
- **Input / Output / Total Tokens Saved** (calculated transparently as `ceil(bytes / 4)`, comparing full-file baselines against actual symbol payloads)
- **Estimated USD Saved** with editable \$/1M input & output rates
- **Check Pass Rate** across strict compiler/type checks
- **MCP Tool Activity** pills sorted by usage
- **Per-Agent Token Saver & Tool Activity** table across all connected agents
- **Registered Servers** view backed by `~/.local-code-mcp/registry.json`

---

## Quick Start

1. Download or copy [`SKILL.md`](./SKILL.md) into your agent's skills directory (or paste its path / link directly into your coding agent).
2. Ask your coding agent:
   > *"Read `SKILL.md` and set up `local-code-mcp` + the shared local telemetry dashboard for this repo."*
3. Open **`http://127.0.0.1:4319`** in your browser to watch your live token & USD savings as you code.

---

## Repository Contents

- [`SKILL.md`](./SKILL.md) — The complete, pure-teaching skill specification (no implementation code included — your agent builds the exact local server for your stack).
- [`assets/infographic.jpg`](./assets/infographic.jpg) — Architecture & token-savings overview.

---

## License

MIT — use it, fork it, test it on any model, and share your results.
