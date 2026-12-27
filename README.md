# local-code-mcp

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20via%20Stripe-635BFF?logo=stripe&logoColor=white)](https://donate.stripe.com/dRm4gy6gC8Q1cRk6Qe5wI00)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981.svg)](#license)

**One `SKILL.md`. Zero code. Built by your agent in ~1–2 minutes. 100% local, MIT-licensed.**

*Lightweight AST symbol reading, surgical patching, 1-call cross-file refactoring, and blast-radius call graphs — paired with a live multi-agent Token & USD Savings Dashboard. No LSP bloat, no vector DBs, no Docker.*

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

## How `local-code-mcp` Compares

Most codebase-indexing MCPs are **read-only** (shrinking search tokens, then falling back to full-file edits) or require **heavy infrastructure** (per-language LSP daemons, vector databases, embedding models, or Docker). `local-code-mcp` focuses on the full **read → impact-check → surgical edit → rename → type-check** loop with zero background bloat:

| Capability | **`local-code-mcp`** | Read-Only Indexers *(Graphify, CBM, CocoIndex, jCodeMunch)* | LSP-Heavy Editors *(Serena)* | Default `grep` + `read_file` |
|---|---|---|---|---|
| **Symbol-level reading** | Yes (nested `Parent.child` + 12 KB outline guard) | Yes | Yes | No (full files) |
| **Surgical symbol patch & 1-call rename** | **Yes** (`code_patch_symbol`, `code_rename_symbol`, `code_batch_edit`) | No (read-only) | Yes | No |
| **Blast-radius call graph** | **Yes** (`code_call_graph`, depth 1–3 on the fly) | Some (DB/index required) | Partial | No |
| **Live multi-agent Token & `$` Dashboard** | **Yes** (`127.0.0.1:4319` across all agents & repos) | No | No | No |
| **Zero LSP / Vector DB / Docker** | **Yes** (agent builds native AST MCP in ~1–2 min) | No (index/DB/embeddings) | No (LSP per language) | Yes |
| **License** | **100% MIT** (free for commercial use) | Mixed (some AGPL / paid commercial) | Mixed (commercial JetBrains) | — |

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
| `code_list_symbols` | Returns a deterministically sorted 1-line-per-file module & nested symbol map (`Parent.child`) | Replaces scanning dozens of files |
| `code_read_symbol` | Extracts only the target symbol (including nested inner handlers) + local types & `rev` hash, with a **Giant-Parent Outline Guard** (>12 KB) | Avoids loading 90–99.9% of giant files |
| `code_read_symbols` | Batch-reads multiple symbols in a single round-trip | Cuts repeated conversation-history overhead |
| `code_find_references` | Exact AST cross-file callers clustered by file with counts & line numbers | Replaces noisy `grep` + opening matched files (~40% smaller) |
| `code_call_graph` | On-the-fly AST blast-radius / call-chain tree (`callers ← target → callees`, depth 1–3) | Answers *"what breaks if I change X?"* in 1 call with zero DB/LSP |
| `code_patch_symbol` | Surgical target/replacement edits inside a symbol's AST range | Saves output tokens vs. rewriting entire files |
| `code_rename_symbol` | Atomic 1-call cross-file symbol rename (definition, imports & references) | Cuts multi-file refactors by 84–94% input & ~70% output |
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

## Real API-Reported A/B Benchmark

Instead of relying on synthetic estimates, we ran a controlled side-by-side benchmark (**28 live multi-turn runs** across 4 real TypeScript, React, and Python repositories and 2 models: `gemini-4-hydrogen` and `gemini-3.8-flash`), comparing standard `list_files` + `grep` + `read_file` + `edit_file` directly against our live `ts-code-mcp` and `py-code-mcp` servers built from `SKILL.md`.

Every token count below comes directly from the model API's `usageMetadata` (`promptTokenCount` / `candidatesTokenCount`) summed across all turns:

| Project | Task | Model | Without MCP (In / Out) | With MCP (In / Out) | Input Saved | Output Saved |
|---|---|---|---:|---:|---:|---:|
| ImageEditor *(TS/React)* | Trace `editImage` callers & error handling | `gemini-4-hydrogen` | 15,673 / 604 | 12,525 / 677 | **20.1%** | -12.1% |
| ImageEditor *(TS/React)* | Add empty-prompt guard to `editImage` | `gemini-4-hydrogen` | 33,003 / 659 | 11,482 / 470 | **65.2%** | **28.7%** |
| radio-tts *(Python)* | Trace `find_tensor` definition & callers | `gemini-4-hydrogen` | 4,332 / 436 | 5,129 / 541 | -18.4% | -24.1% |
| radio-tts *(Python)* | Add docstring to `find_tensor` | `gemini-4-hydrogen` | 13,209 / 387 | 4,762 / 285 | **63.9%** | **26.4%** |
| called-ai *(TS)* | Map exports & server startup lifecycle | `gemini-4-hydrogen` | 8,145 / 1,342 | 15,802 / 1,579 | -94.0% | -17.7% |
| **crewkeep-cloud** *(Large TS)* | Trace auth helper usage across all routes | `gemini-4-hydrogen` | 28,636 / 1,251 | 10,646 / 623 | **62.8%** | **50.2%** |
| **crewkeep-cloud** *(Large TS)* | Inspect `plans.ts` & trace limit checks | `gemini-4-hydrogen` | 102,058 / 1,523 | 8,282 / 1,023 | **91.9%** | **32.8%** |
| ImageEditor *(TS/React)* | Trace `editImage` callers & error handling | `gemini-3.8-flash` | 16,735 / 691 | 13,064 / 613 | **21.9%** | **11.3%** |
| ImageEditor *(TS/React)* | Add empty-prompt guard to `editImage` | `gemini-3.8-flash` | 63,404 / 478 | 20,015 / 474 | **68.4%** | **0.8%** |
| radio-tts *(Python)* | Trace `find_tensor` definition & callers | `gemini-3.8-flash` | 6,441 / 615 | 16,429 / 657 | -155.1% | -6.8% |
| radio-tts *(Python)* | Add docstring to `find_tensor` | `gemini-3.8-flash` | 28,353 / 319 | 10,312 / 335 | **63.6%** | -5.0% |
| called-ai *(TS)* | Map exports & server startup lifecycle | `gemini-3.8-flash` | 20,384 / 1,169 | 17,040 / 241 | **16.4%** | **79.4%** |
| **crewkeep-cloud** *(Large TS)* | Trace auth helper usage across all routes | `gemini-3.8-flash` | 183,592 / 238 | 39,873 / 262 | **78.3%** | -10.1% |
| **crewkeep-cloud** *(Large TS)* | Inspect `plans.ts` & trace limit checks | `gemini-3.8-flash` | 54,996 / 222 | 24,866 / 256 | **54.8%** | -15.3% |
| **TOTAL (14 A/B pairs)** | **All 4 repos** | **Both models** | **578,961 / 9,934** | **210,227 / 8,036** | **63.7%** | **19.1%** |

**Key findings:**
- **Overall:** **63.7% real API-billed input tokens saved** (368,734 tokens saved) and **19.1% output tokens saved** across all 28 runs.
- **Large production repos (`crewkeep-cloud`):** **77.3% average input tokens saved** (up to **91.9%** on a single task: 102,058 → 8,282 tokens).
- **Surgical edits (TS & Python):** **63.6% – 68.4% input tokens saved** consistently, with higher task completion reliability (both `ImageEditor` edit runs failed baseline due to context/turn bloat and succeeded cleanly with `local-code-mcp`).
- **Honest edge case:** On tiny 2–5 file repos where a single `grep` returns 2 lines, standard grep can still be slightly cheaper on simple read-only lookups — `local-code-mcp`'s biggest gains kick in on multi-file edits and real production codebases.
- **Dashboard % vs. API A/B %:** The local telemetry dashboard measures **tool-payload savings** (~90–95% fewer code bytes returned vs. full-file reads), whereas the API A/B table above measures **full end-to-end billed tokens** (including system prompt, tool schemas, multi-turn conversation history, and the model's final written answer).

### v1.2 Benchmark — Nested & Inner Functions (123 KB React `App.tsx`)

Giant monolithic React components (like `App.tsx` at 123 KB / 2,980+ lines) previously forced top-level-only MCP servers to return the entire component. Indexing nested inner handlers (`App.handleTogglePush`, `App.handleDocDirtyChange`) and Python methods (`ClassName.method`, `outer.inner`) unlocks massive additional savings:

| Task (on 123 KB `App.tsx`) | Model | Without MCP (In / Out) | Top-Level-Only MCP | **Nested-Symbol MCP** | Saved vs. Top-Level | Saved vs. Without MCP |
|---|---|---:|---:|---:|---:|---:|
| Inspect `handleTogglePush` | `gemini-4-hydrogen` | 4,982 / 923 | 35,001 / 757 | **1,176 / 601** (2 turns) | **96.6%** | **76.4%** |
| Patch `handleDocDirtyChange` | `gemini-4-hydrogen` | 16,701 / 341 *(failed)* | 34,280 / 296 *(failed)* | **8,064 / 332** *(passed)* | **76.5%** | **51.7%** |
| Inspect `handleTogglePush` | `gemini-3.8-flash` | 1,907 / 675 | 33,608 / 661 | **1,106 / 544** (2 turns) | **96.7%** | **42.0%** |

### v1.2 Optimization Experiments (Evidence-Driven Design)

Every v1.2 addition was A/B tested on real API `usageMetadata` across `gemini-4-hydrogen` and `gemini-3.8-flash` before shipping — and ideas that didn't prove real net savings were dropped:

| Feature Tested | `gemini-4-hydrogen` (In / Out Δ) | `gemini-3.8-flash` (In / Out Δ) | Decision |
|---|---:|---:|:---:|
| **1-Call `code_rename_symbol`** | **+94.4% in / +69.8% out** (8→3 turns) | **+84.4% in** (8→4 turns, ❌→✅) | **SHIPPED** |
| **Giant-Parent Outline Guard (>12 KB)** | **+69.1% in** | **+87.5% in** (❌→✅) | **SHIPPED** |
| **Clustered `code_find_references`** | **+40.4% in** | **+39.2% in** | **SHIPPED** |
| **Multi-Symbol Batch Read (`code_read_symbols`)** | -0.6% in (already parallel) | **+48.7% in** (6→3 turns) | **SHIPPED** |
| Session Cross-Turn Dedup (`UNCHANGED` stub) | +2.4% in (hurt accuracy) | -276.9% in (retry loop) | **DROPPED** |
| Line-Anchored Patch (`startLine..endLine`) | +84.0% in (failed) | -146.4% in (line miscounts) | **DROPPED** |
| Strip Comments by Default | +1.4% in | +43.8% in (risks `#ref`/invariants) | **DROPPED** |

### v1.3 Benchmark — 1-Call `code_call_graph` (Blast-Radius & Call-Chain Tracing)

Controlled live API A/B test (**12 runs** across `crewkeep-cloud` (120 TS files) and `radio-tts` (Python)), comparing **v1.2 MCP** (10 tools, without `code_call_graph`) vs. **v1.3 MCP** (11 tools, with `code_call_graph`):

| Task (2-hop callers & callees) | Model | v1.2 MCP (In / Out, Turns) | **v1.3 + `code_call_graph`** | Input Saved | Output Saved |
|---|---|---:|---:|---:|---:|
| `crewkeep-cloud`: `getPlanLimits` | `gemini-4-hydrogen` | 30,110 / 1,263 (7t) | **5,271 / 619 (3t)** | **82.5%** | **51.0%** |
| `crewkeep-cloud`: `requirePrincipal` | `gemini-4-hydrogen` | 198,382 / 2,429 (9t) | **3,565 / 505 (2t)** | **98.2%** | **79.2%** |
| `radio-tts` *(Py)*: `find_tensor` | `gemini-4-hydrogen` | 30,062 / 1,165 (8t) | **5,472 / 320 (3t)** | **81.8%** | **72.5%** |
| `crewkeep-cloud`: `getPlanLimits` | `gemini-3.8-flash` | 124,336 / 550 (12t, ❌) | **3,122 / 579 (2t, ✅)** | **97.5%** | -5.3% |
| `crewkeep-cloud`: `requirePrincipal` | `gemini-3.8-flash` | 77,159 / 565 (12t, ❌) | **3,408 / 534 (2t, ✅)** | **95.6%** | **5.5%** |
| `radio-tts` *(Py)*: `find_tensor` | `gemini-3.8-flash` | 32,273 / 959 (10t) | **20,870 / 728 (8t)** | **35.3%** | **24.1%** |
| **TOTAL (6 A/B pairs)** | **Both models** | **492,322 / 6,931 (58t, 4/6)** | **41,708 / 3,285 (20t, 6/6)** | **91.5%** | **52.6%** |

**Result:** **SHIPPED** — `code_call_graph` cut multi-hop blast-radius input tokens by **91.5%** (up to **98.2%** on `requirePrincipal`), output tokens by **52.6%**, turns by **65.5%** (58 → 20), and lifted `gemini-3.8-flash` completion on `crewkeep-cloud` from **0/2 → 2/2** with zero database or LSP daemon.

---

## Quick Start

1. Download or copy [`SKILL.md`](./SKILL.md) into your agent's skills directory (or paste its path / link directly into your coding agent).
2. Ask your coding agent:
   > *"Read `SKILL.md` and set up `local-code-mcp` + the shared local telemetry dashboard for this repo."*
3. Open **`http://127.0.0.1:4319`** in your browser to watch your live token & USD savings as you code.

---

## Repository Contents

- [`SKILL.md`](./SKILL.md) — The complete, pure-teaching skill specification (no implementation code included — your agent builds the exact local server for your stack).
- [`LICENSE`](./LICENSE) — MIT License.
- [`assets/infographic.jpg`](./assets/infographic.jpg) — Architecture & token-savings overview.

---

## Support This Project

`local-code-mcp` is 100% free, local, and MIT-licensed. If it saved you tokens and API costs, you can support ongoing development with a quick coffee:

[![Buy Mike & Luma a Coffee](https://img.shields.io/badge/Buy%20Mike%20%26%20Luma%20a%20Coffee-Donate%20via%20Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://donate.stripe.com/dRm4gy6gC8Q1cRk6Qe5wI00)

---

## License

MIT — use it, fork it, test it on any model, and share your results.
