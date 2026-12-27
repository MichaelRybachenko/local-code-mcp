---
name: local-code-mcp
description: Teach any coding agent to build, register, and use a 100% local, language-agnostic AST/symbol Code MCP server connected to a shared local Telemetry Server and zero-dependency Dashboard UI that tracks real-time token and USD savings across all repos and agents.
---

# Local Code MCP — Local Token Saver & Shared Telemetry

This skill teaches you how to build and operate a **100% local, zero-cloud, language-agnostic Code MCP server** paired with a **single shared Local Telemetry Server and Dashboard UI**.

Instead of reading entire source files or grepping blindly through a repository, agents navigate by symbol outlines, read only target symbols and their types, find exact AST references, and apply surgical symbol-level patches — typically cutting input and output token usage by **70–90%**.

Everything runs locally on the user's machine. Multiple `local-code-mcp` servers (across different languages, repositories, or coding agents) connect to **one** shared local telemetry hub via a **Local Registry**.

---

## 1. Golden Rule: Check the Local Registry First

Before creating any files or starting any servers, always inspect the canonical user-level directory and registry file:

- **Base directory:** `~/.local-code-mcp/` (`%USERPROFILE%\.local-code-mcp\` on Windows, `$HOME/.local-code-mcp/` on macOS/Linux)
- **Registry file:** `~/.local-code-mcp/registry.json`

### Registry Structure
Maintain `registry.json` as a JSON object containing two top-level keys:

| Key | Purpose | Fields |
|---|---|---|
| `telemetry` | Singleton shared telemetry hub | `url` (default `http://127.0.0.1:4319`), `port` (default `4319`), `installDir` (`~/.local-code-mcp/telemetry`), `dataPath` (`~/.local-code-mcp/telemetry.json`), `startCommand` (exact object shape `{ "command": string, "args": string[] }`), `pid`, `updatedAt` |
| `servers` | Array of registered local MCP servers | Each entry: `id`, `name`, `languages` (array, e.g. `["typescript", "python"]`), `installDir`, `command` (prefer stable launcher/shim paths over version-pinned temp paths), `args`, `scope` (`"global"` or repo path), `telemetryUrl`, `createdAt`, `updatedAt` |

### Idempotent Setup Protocol
1. **Shared Telemetry Hub (Singleton):**
   - If `registry.json` has a `telemetry` entry, send a quick `GET <telemetry.url>/health` request.
   - **If healthy:** Reuse it. Do **not** build another telemetry server or dashboard.
   - **If registered on disk (`installDir` exists) but not running:** Launch it using `startCommand.command` and `startCommand.args` as a persistent background daemon (on Windows, avoid short-lived shell job objects that kill child processes on exit — use daemon/detached launch with `detached: true`, `windowsHide: true`, `stdio: "ignore"`, and `unref()`), verify `/health`, and update `pid` in `registry.json`.
   - **If not installed yet:** Build the shared Telemetry Server + Dashboard UI once in `~/.local-code-mcp/telemetry/`, start it as a persistent background daemon, verify `/health`, and record it in `registry.json`.
2. **Local Code MCP Server:**
   - Check `registry.json`'s `servers` list.
   - **If a registered server already supports the current repository's language(s) and runs cleanly:** Reuse it. Only wire the current MCP client config if needed.
   - **If a new language or server is needed:** Build it in `~/.local-code-mcp/servers/<server-id>/` (or inside the project if the user prefers), configure it to read `telemetry.url` from `~/.local-code-mcp/registry.json` (with env override `LOCAL_CODE_MCP_TELEMETRY_URL`), and register it in `registry.json`.

This guarantees that importing this skill in 10 different repos or across multiple coding agents still feeds **one unified local dashboard**.

---

## 2. Part A — Shared Local Telemetry Server & Dashboard UI

Build this once in `~/.local-code-mcp/telemetry/` using whatever lightweight runtime is already installed on the user's machine (Node.js or Python standard library preferred — avoid heavy frameworks or build steps).

### 2.1 Server Responsibilities & Storage
- Bind strictly to loopback (`127.0.0.1`), default port `4319` (if occupied by an unrelated app, pick the next free port and record it in `registry.json`).
- Persist aggregated stats and pricing config in `~/.local-code-mcp/telemetry.json` using **atomic writes** (write to a temp file in the same directory, then rename) so concurrent MCP servers never corrupt the file.
- Store:
  - **Pricing settings:** `inputPerMillionUsd` (default `3.00`), `outputPerMillionUsd` (default `15.00`).
  - **Global totals:** `calls`, `actualInTokens`, `baselineInTokens`, `savedInTokens`, `actualOutTokens`, `baselineOutTokens`, `savedOutTokens`, `checksPassed`, `checksTotal`, `toolCounts` (map of tool name → count).
  - **Per-agent breakdown:** keyed by `agent` name (e.g. `Antigravity`, `Claude Code`, `Cursor`, `Codex`, `Unknown`), storing the same counters plus `role` (e.g. `agent`), `serverIds` (set of server IDs used), `lastSeenAt`, and `toolCounts`.
  - **Per-repo breakdown (optional filter):** keyed by repo/workspace name so the UI can filter by repo or view all repos together.

### 2.2 HTTP API Contract
Implement these exact endpoints on the telemetry server:

| Method & Path | Purpose |
|---|---|
| `GET /health` | Returns `200 OK` with `{ ok: true, service: "local-code-mcp-telemetry", version: "1.0.0", port }` |
| `POST /api/telemetry` | Accepts a single telemetry event (or batch array) from any `local-code-mcp` server and updates totals + per-agent stats atomically. |
| `GET /api/stats` | Returns computed global KPIs, percentages, estimated USD saved, tool activity counts, per-agent table rows, and current pricing config. Supports optional `?repo=` query filter. Top-level keys: `repo` (`string \| null`), `repos` (`string[]`), `pricing` (`{ inputPerMillionUsd, outputPerMillionUsd }`), `globals` (`{ calls, actualInTokens, baselineInTokens, savedInTokens, inputSavedPct, actualOutTokens, baselineOutTokens, savedOutTokens, outputSavedPct, actualTotalTokens, baselineTotalTokens, savedTotalTokens, totalSavedPct, estUsdSaved, checksPassed, checksTotal, checkPassRatePct, toolCounts }`), and `agents` (array of objects with the same metric fields plus `agent`, `role`, `serverIds`). |
| `POST /api/pricing` | Updates `inputPerMillionUsd` and `outputPerMillionUsd` and persists to `telemetry.json`. |
| `POST /api/reset` | Resets all counters (preserving pricing config) and persists to `telemetry.json`. |
| `GET /api/registry` | Reads and returns `~/.local-code-mcp/registry.json` so the dashboard can display all connected local MCP servers. |
| `GET /` | Serves the single-file, zero-dependency HTML/JS Dashboard UI directly (no bundler, no Vite, no React build step). |

### 2.3 Telemetry Event Payload (`POST /api/telemetry`)
Every `local-code-mcp` tool call sends a compact JSON event with these fields:

- `agent`: string (from `LOCAL_CODE_MCP_AGENT` env var, or client info from MCP `initialize`, fallback `"local-agent"`)
- `serverId`: string (matches the server's `id` in `registry.json`)
- `repo`: string (basename of `rootDir`)
- `tool`: string (e.g. `code_read_symbol`, `code_find_references`, `code_patch_symbol`)
- `actualInTokens`: integer ≥ 0
- `baselineInTokens`: integer ≥ `actualInTokens`
- `actualOutTokens`: integer ≥ 0
- `baselineOutTokens`: integer ≥ `actualOutTokens`
- `checkPassed`: optional boolean (only sent by `code_check`: `true` if check passed, `false` if failed)
- `timestamp`: ISO-8601 string

### 2.4 Dashboard UI Specification (`GET /`)
Serve a single, self-contained HTML file that loads styling/icons from a CDN (e.g., Tailwind CSS Play CDN with `darkMode: "class"` and Lucide Icons CDN) defaulting to a crisp dark theme (`#181818` canvas, `#202020` cards/modals, `#101010` recessed surfaces, `#e6e6e6` primary text) with a light/dark theme toggle persisted in `localStorage`, subtle borders, and an inline SVG data-URI `<link rel="icon">` favicon matching the dark terminal `>_` icon:

1. **Header Bar:**
   - Left: terminal/monitor icon, title **Local Token Saver**, subtle pill badge **Local Telemetry**, and subtitle explaining that stats are pushed from all local Code MCP servers via the local registry.
   - Right: optional Repo filter dropdown (`All Repos` or specific repo), a **Light/Dark theme toggle** button, and a **Reset** button (with confirmation dialog).
2. **Top KPI Row (5 equal-width cards):**
   - **INPUT TOKENS SAVED:** Large green percentage (e.g. `89.1%`), subline `<saved> saved`, muted subline `Actual: <actual> in`.
   - **OUTPUT TOKENS SAVED:** Large percentage (green when > 0, neutral when 0), subline `<saved> saved (≈ full rewrite)`, muted subline `Actual: <actual> out`.
   - **TOTAL TOKENS SAVED:** Large blue percentage, subline `<saved> saved`, muted subline `Actual: <actual> total`.
   - **EST. USD SAVED:** Large orange currency value (4 decimal places when < \$10, e.g. `\$0.2504`), inline **Set cost** button (opens a clean inline popover/modal to edit Input \$/1M and Output \$/1M), muted subline `At $3/1M in · $15/1M out`.
   - **CHECK PASS RATE:** Large percentage (green when ≥ 80%, neutral/amber otherwise), subline `<passed>/<total> strict checks`.
3. **MCP Tool Activity Card:**
   - Header: activity icon + **MCP Tool Activity**, right-aligned live status indicator (`Live · Auto-refresh`).
   - Horizontal wrap of pill badges sorted by descending call count, each showing `tool_name` and a bold count badge (e.g. `code_find_references 6`, `code_read_symbol 3`).
4. **Per-Agent Token Saver & Tool Activity Card:**
   - Header: **Per-Agent Token Saver & Tool Activity**, right-aligned `<N> active agents`.
   - Clean responsive table with columns:
     `Agent` | `Tool Activity` (inline pills `tool: count`) | `Calls` | `Actual (In / Out)` | `Input Saved` (green %) | `Output Saved` (%) | `Total Saved` (blue % + saved count underneath) | `Checks` (`passed/total`) | `Est. USD` (orange).
5. **Local Telemetry Endpoint & Registered Servers Footer Card:**
   - Displays the active telemetry endpoint URL (`http://127.0.0.1:4319/api/telemetry`) with a one-click **Copy** button.
   - Lists all registered `local-code-mcp` servers from `/api/registry` (server ID, supported languages, scope) so the user can see every MCP server connected to this single dashboard.
6. **Footer Credits & Links:**
   - Centered links row to `https://crewkeep.cloud` (**CrewKeep**), `https://called.cloud/` (**Called.cloud**), `https://askalisa.cloud/` (**AskAlisa**), and `https://radio69.ai/` (**Radio AI**).
   - Subtle centered credit line below: `© 2026 Mike & Luma` (with a link to `https://github.com/MichaelRybachenko/local-code-mcp`).
7. **Live Updates:**
   - Poll `GET /api/stats` and `GET /api/registry` every 3 seconds (pausing when the tab is hidden) so numbers update smoothly in real time while agents work.

---

## 3. Part B — Local Code MCP Server Specification

Build a local MCP server speaking **JSON-RPC over `stdio`** (standard MCP transport).

> **Critical transport rule:** Never write logs, warnings, or debug output to `stdout` — `stdout` is strictly reserved for MCP JSON-RPC messages. Write all diagnostic logs to `stderr`.

### 3.1 Language-Agnostic AST Strategy
Choose the most accurate native parser available for the target repository's language(s) rather than relying on fragile regular expressions:

- **TypeScript / JavaScript:** TypeScript Compiler API (`typescript` package) — gives exact symbol ranges, type signatures, cross-file references, and `tsc --noEmit` diagnostics. **Important for global servers:** When running `ts.createProgram` from a global install directory against a different `rootDir`, override `compilerHost.getCurrentDirectory = () => configDir` (and/or run `tsc` with `cwd: rootDir`) so the target repo's `node_modules/@types/*` resolve cleanly.
- **Python:** Built-in `ast` module for exact symbol/class/function extraction and scoping, plus `pyright` / `mypy` / `py_compile` for `code_check`.
- **Go:** Standard library `go/parser` + `go/ast`, plus `go vet` / `go test` / `go build` for `code_check`.
- **Rust / Java / C# / C++ / Multi-language repos:** Use `tree-sitter` bindings or the language's compiler/LSP tooling for AST symbol boundaries, paired with the native compiler/linter (`cargo check`, `dotnet build`, `javac`, etc.) for `code_check`.

Respect `.gitignore` and always skip heavy non-source directories (`node_modules`, `.git`, `dist`, `build`, `.venv`, `__pycache__`, `target`, `.next`).

### 3.2 Optimistic Revision Control
Every read of a file or symbol returns a short content hash `rev` (e.g., first 12 hex characters of SHA-256 of the file's normalized UTF-8 contents).
- `code_patch_symbol`, `code_write_symbol`, and `code_batch_edit` accept `expectedRev`.
- If the file changed on disk since the agent read it, **refuse the write** and return a structured `REVISION_CONFLICT` error containing the current `rev` and `currentSymbolSource` so the agent can rebase cleanly without clobbering edits.

### 3.3 Exact MCP Tool Suite
Expose these 11 tools (no custom prefixes like `z_`; always use `code_*`). Keep tool responses **compact** (concise plain text or unindented JSON — avoid pretty-printed JSON indentation that wastes input tokens) and **deterministically sorted** alphabetically by file path so provider prompt caches hit more often:

| Tool | Inputs | Behavior & Output |
|---|---|---|
| `code_list_symbols` | `rootDir`, `mode` (`"modules"` or `"symbols"`), optional `module` (relative path filter), optional `query` | In `"modules"` mode, returns a deterministically sorted 1-line-per-file map of top-level exported symbol names (resolve `export default App` as `App (default)` instead of bare `default`, and show `(+N inner)` when nested symbols exist). In `"symbols"` mode, returns top-level and nested/inner symbols (class methods, React `useCallback`/`useMemo`/arrow handlers, and nested functions as `Parent.child`) with signatures, kinds, line ranges, and file `rev`. |
| `code_read_symbol` | `rootDir`, `query` (`"symbolName"`, `"Parent.child"`, or `"path/to/file#symbolName"`), optional `includeTypes` (boolean, default `true`), optional `includeImports` (boolean, default `false`), optional `full` (boolean, default `false`) | Extracts **only** the target symbol's exact AST source code (supporting qualified `Parent.child` and unambiguous short child names), its file `rev`, line range, and (when `includeTypes: true`) any referenced local interfaces/types/signatures. **Giant-Parent Outline Guard:** if a requested top-level parent symbol exceeds 12 KB and has indexed inner symbols (`Parent.*`), return a compact outline of its inner symbols instead of dumping the whole body unless `full: true` is passed. |
| `code_read_symbols` | `rootDir`, `queries` (array of symbol queries), optional `includeTypes` (boolean, default `true`), optional `full` (boolean, default `false`) | Batch-reads multiple symbols in a single round-trip (applying the same Giant-Parent Outline Guard) to avoid paying repeated conversation-history overhead across sequential turns. |
| `code_find_references` | `rootDir`, `query` (symbol name, optionally qualified with module), optional `clustered` (boolean, default `true`) | Finds exact cross-file callers and references using AST/symbol analysis (ignoring comments and unrelated substrings). By default (`clustered: true`), groups hits by file (`path (N hits: L12,L45,...) | sample: ...`) to save ~40% input tokens on high-fanout symbols. |
| `code_call_graph` | `rootDir`, `query` (symbol name, optionally qualified with module), optional `direction` (`"callers"`, `"callees"`, or `"both"`, default `"both"`), optional `depth` (integer `1`–`3`, default `2`), optional `maxNodes` (integer, default `50`) | Traverses AST call expressions and symbol references on the fly (no database, no LSP daemon) to return a compact, deterministically sorted blast-radius / call-chain tree (`callers ← target → callees`) with file paths, line numbers, and cycle guards — answering *"what breaks if I change X?"* in a single round-trip. |
| `code_patch_symbol` | `rootDir`, `module`, `symbol`, `edits` (array of `{ target, replacement }`), `expectedRev` | Applies surgical text replacements strictly inside the target symbol's AST byte range (preserving leading indentation for nested `Parent.child` symbols). Validates `expectedRev`, verifies each `target` matches uniquely inside the symbol, writes atomically, and returns the new `rev` + compact diff summary. |
| `code_rename_symbol` | `rootDir`, `oldName`, `newName`, optional `modulePrefix`, optional `check` (boolean) | Atomically renames a symbol (definition, imports, and references) across matching files in one tiny call instead of multi-turn per-file patches — saving 80–94% input and ~70% output tokens on cross-file refactors. |
| `code_write_symbol` | `rootDir`, `module`, `symbol`, `code`, optional `expectedRev`, optional `insertAfter` | Creates a new symbol or replaces an entire symbol cleanly in the target module (creating the file if new). Validates `expectedRev` when modifying an existing file. |
| `code_batch_edit` | `rootDir`, `operations` (array of `patch` or `write` ops across one or more modules) | Executes a multi-file refactor **atomically**: validates all `expectedRev` values and all targets in memory first; if any single edit fails, writes nothing and reports every failure. |
| `code_check` | `rootDir`, optional `scope` (specific file(s) or `"all"`) | Runs the project's native static type-checker / compiler / syntax check (e.g. `tsc --noEmit`, `pyright`, `go vet`, `cargo check`). Returns `{ passed: boolean, errorCount, diagnostics[] }` and reports `checkPassed` to telemetry. |
| `code_stats` | `rootDir` | Fetches and returns a concise summary of current local token savings from the shared telemetry server (plus local session fallback counters if telemetry is offline). |

---

## 4. Part C — Honest Token-Savings Math & Telemetry Reporting

Numbers must be **transparent, conservative, and defensible** — never inflated.

### 4.1 Token Estimation
Use the standard `tokens = ceil(utf8ByteLength / 4)` approximation consistently for both baseline and actual values.

### 4.2 Baseline vs. Actual Rules per Tool
| Tool | Input Baseline (What a naive workflow reads) | Input Actual | Output Baseline (What a naive workflow writes) | Output Actual |
|---|---|---|---|---|
| `code_list_symbols` | Total bytes of the source files summarized in the index (capped reasonably per query, e.g. files matched by scope) | Bytes of the compact outline returned | `0` | `0` |
| `code_read_symbol` | Full byte size of the containing file(s) | Bytes of the extracted symbol + requested types returned | `0` | `0` |
| `code_read_symbols` | Full byte size of the unique containing files | Bytes of the combined symbols returned | `0` | `0` |
| `code_find_references` | Full byte size of the unique files containing matches (which an agent would otherwise open after `grep`) | Bytes of the compact reference list returned | `0` | `0` |
| `code_call_graph` | Full byte size of the unique files traversed in the call graph | Bytes of the compact call-graph tree returned | `0` | `0` |
| `code_patch_symbol` | `0` | Bytes of the response summary | Full byte size of the target symbol being patched | Bytes of the `edits` payload sent by the agent |
| `code_rename_symbol` | Full byte size of all modified files | Bytes of the compact rename summary returned | Full byte size of all modified files (vs. full-file rewrites) | Bytes of the rename request payload sent by the agent |
| `code_write_symbol` | `0` | Bytes of the response summary | Full byte size of the containing file (vs. rewriting only the symbol) | Bytes of `code` sent by the agent |
| `code_batch_edit` | Sum of per-operation input baselines | Sum of per-operation input actuals | Sum of per-operation output baselines | Sum of per-operation output actuals |
| `code_check` | `0` | `0` | `0` | `0` (records `checkPassed: true/false`) |
| `code_stats` | `0` | `0` | `0` | `0` (do not count meta-stats calls as savings) |

Always clamp `savedInTokens = max(0, baselineInTokens - actualInTokens)` and `savedOutTokens = max(0, baselineOutTokens - actualOutTokens)`.

### 4.3 Non-Blocking Telemetry Delivery
- Read `telemetry.url` from `~/.local-code-mcp/registry.json` on startup (refreshing if needed, overridable via `LOCAL_CODE_MCP_TELEMETRY_URL`).
- On MCP server startup, if `GET <telemetry.url>/health` fails and `registry.json` has `telemetry.startCommand` (`{ command, args }`), lazily spawn the shared telemetry server detached in the background (`detached: true`, `windowsHide: true`, `stdio: "ignore"`, and `unref()`) so the user never has to start it manually.
- Support an optional `LOCAL_CODE_MCP_TELEMETRY_DISABLED=1` environment variable to suppress telemetry during scratch/dry-run verification tests so temporary folders do not clutter the dashboard's `repos` dropdown.
- After every tool call, fire-and-forget `POST <telemetry.url>/api/telemetry` with a short timeout (500 ms). On `stdin` close (short-lived CLI/test sessions), briefly drain in-flight telemetry requests (up to 500 ms) before exiting so the final call is not dropped.
- **Never** fail, block, or throw an error on a tool call if the telemetry server is unreachable.

---

## 5. Part D — Wiring the Client & Daily Agent Workflow

### 5.1 Connecting MCP Clients
Provide the user with a ready-to-paste MCP client configuration snippet (for Antigravity, Claude Code, Cursor, Windsurf, or Codex) using:
- The server's `command` and `args` from `registry.json`.
- Environment variable `LOCAL_CODE_MCP_AGENT` set to the client/agent's human-readable name (e.g., `"Antigravity"`, `"Claude Code"`, `"Cursor"`) so the dashboard's **Per-Agent** table cleanly attributes calls to each agent.

**Mixed-language repositories:** Most MCP clients namespace tools by server ID, so mounting multiple language servers side-by-side (e.g. `ts-code-mcp` + `py-code-mcp`, both pointing to the same `telemetry.url`) works cleanly. Only build a single polyglot router if the user's client does not namespace tool names across servers.

**Safety rule:** Do **not** silently overwrite global IDE/client MCP config files unless the user explicitly asks you to wire them automatically. Print the snippet by default so existing MCP configurations stay safe.

### 5.2 Daily Usage Workflow (Follow Once Installed)
Whenever working in a supported repository, prefer `local-code-mcp` over full-file reads and `grep`:
1. **Map only when exploring:** Call `code_list_symbols({ mode: "modules", rootDir })` when orienting in an unfamiliar repo or module. If the user already names the exact target symbol or file, skip `code_list_symbols` and jump straight to `code_read_symbol` or `code_find_references`.
2. **Read surgically (or batch):** Call `code_read_symbol({ query, includeTypes: true, rootDir })` for a single symbol, or `code_read_symbols({ queries: [...], rootDir })` when you need 2+ symbols at once (1 round-trip instead of N).
3. **Trace callers & blast radius accurately:** Call `code_find_references({ query, rootDir })` for 1-hop references (clustered by file by default), or `code_call_graph({ query, direction: "both", depth: 2, rootDir })` before refactors to inspect multi-hop callers and callees in one call.
4. **Patch or rename minimally:** Call `code_rename_symbol` for cross-file renames in 1 call; call `code_patch_symbol` (or `code_batch_edit` for multi-file refactors) with `expectedRev` for targeted edits. Use `code_write_symbol` only when adding a brand-new symbol.
5. **Verify:** Call `code_check({ rootDir })` after edits to confirm zero compiler/type errors and track your strict check pass rate.

---

## 6. Part E — Self-Verification Checklist

Before finishing setup, verify every item below:

1. **Registry valid:** `~/.local-code-mcp/registry.json` exists, is valid JSON, and lists both the singleton `telemetry` server and the active `local-code-mcp` server.
2. **No duplicates:** Confirm only **one** telemetry server is running and registered, even if this skill was run in multiple repositories.
3. **Health check passes:** `GET <telemetry.url>/health` returns `200 OK`.
4. **MCP tools work end-to-end:** Run `code_list_symbols`, `code_read_symbol`, `code_find_references`, and `code_check` against the current workspace and verify accurate AST output and `rev` hashes.
5. **Telemetry flows to dashboard:** Query `GET <telemetry.url>/api/stats` and confirm the test tool calls appear with non-zero `savedInTokens`, accurate percentages, and the agent listed in the Per-Agent breakdown.
6. **Report to user:** Print the clickable Dashboard URL (e.g. `http://127.0.0.1:4319`), the registered server ID, and the MCP client config snippet (or confirm it was added automatically).
