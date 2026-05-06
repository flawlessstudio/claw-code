# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

`claw-code` is a Rust-native implementation of a Claude Code agent harness — a CLI and runtime engine that orchestrates Claude model interactions, tool use, MCP servers, plugins, and session persistence. The binary is named `claw`.

This repo has a **dual-stack architecture**:
- **`rust/`** — canonical, active implementation (Rust workspace, the real runtime)
- **`src/`** — Python reference implementation kept in sync as an audit helper
- **`tests/`** — validation surfaces (parity tests) for keeping the two in alignment

Do not treat `src/` as dead code. When behavior changes in Rust, update the Python reference surface too.

## Detected stack
- Languages: Rust (primary), Python (reference/tests)
- Frameworks: none detected from the supported starter markers
- Binary: `claw` (from crate `rusty-claude-cli`)
- Default model: `claude-opus-4-6`

## Verification

All commands run from the `rust/` directory:

```bash
cargo fmt                                              # format check (use --all --check in CI)
cargo clippy --workspace --all-targets -- -D warnings  # lint
cargo test --workspace                                 # test suite
```

CI (`.github/workflows/rust-ci.yml`) runs these three jobs for every push/PR:
1. `fmt` — `cargo fmt --all --check`
2. `clippy-workspace` — `cargo clippy --workspace`
3. `test-workspace` — `cargo test --workspace`

There is also a `doc-source-of-truth` job that runs a Python checker to validate docs/branding consistency.

When running locally, ensure `src/` and `tests/` are kept consistent with any behavioral changes in `rust/`.

## Repository shape

```
claw-code/
├── rust/                       # Canonical Rust workspace (primary implementation)
│   ├── Cargo.toml              # Workspace root; edition 2021, resolver 2
│   ├── crates/
│   │   ├── api/                # HTTP client, OAuth, SSE streaming, provider dispatch
│   │   ├── runtime/            # Session lifecycle, MCP, permissions, config, tool exec
│   │   ├── rusty-claude-cli/   # Main CLI binary (`claw`), REPL, one-shot prompts
│   │   ├── commands/           # Slash command registry and definitions
│   │   ├── tools/              # Built-in tool execution (bash, files, web, agents)
│   │   ├── plugins/            # Plugin lifecycle management
│   │   ├── telemetry/          # Session tracing, analytics, cost tracking
│   │   ├── mock-anthropic-service/ # Deterministic mock for CI/parity testing
│   │   └── compat-harness/     # Extracts manifests from upstream TS to validate alignment
│   └── scripts/
│       └── run_mock_parity_harness.sh
├── src/                        # Python reference implementation (37 files)
├── tests/                      # Parity validation surface (test_porting_workspace.py)
├── .github/
│   ├── workflows/
│   │   ├── rust-ci.yml         # Main CI: fmt, clippy, test
│   │   └── release.yml         # Release builds for linux-x64, macos-arm64
│   └── scripts/
│       └── check_doc_source_of_truth.py
├── docs/                       # Project documentation
├── assets/                     # Branding/images
├── CLAUDE.md                   # This file
├── .claude.json                # Shared Claude Code settings (defaultMode: dontAsk)
├── .claude/settings.local.json # Machine-local overrides (not committed)
├── README.md
├── USAGE.md                    # Task-oriented usage guide
├── PARITY.md                   # Rust port parity status
├── PHILOSOPHY.md               # Project intent and system design
├── ROADMAP.md                  # Active roadmap and backlog
├── Containerfile               # Container build
└── install.sh                  # Installation script
```

## Rust workspace crates

### `api` — Provider communication
HTTP client, OAuth token management, SSE streaming, request/response types, prompt caching, multi-provider dispatch (Anthropic, OpenAI-compatible, DashScope, etc.).

### `runtime` — Core engine (~50 modules)
Session lifecycle (JSONL persistence), conversation loop, configuration loading and validation, MCP client lifecycle, permission policy enforcement, built-in file operations, bash execution, git context, hook system, system prompt assembly, usage/cost tracking.

### `rusty-claude-cli` — Main CLI binary
REPL with rustyline, one-shot prompt handling, OAuth login/logout, streaming Markdown rendering, slash command processing, tool execution coordination, session resumption.

### `commands` — Slash command registry
Slash command definitions (`/help`, `/status`, `/sandbox`, `/compact`, `/model`, `/permissions`, `/skills`, `/agents`, `/mcp`, `/hooks`, `/doctor`, etc.), validation, help text rendering.

### `tools` — Built-in tool execution
Bash, ReadFile, WriteFile, EditFile, GlobSearch, GrepSearch, WebSearch, WebFetch, Agent surfaces, TodoWrite, NotebookEdit, skill resolution, global registries (LSP, MCP, Teams, Crons, Tasks, Workers).

### `plugins` — Extension system
Plugin discovery, metadata and manifests, install/enable/disable/update flows, hook integration, built-in/bundled/external plugin support.

### `telemetry` — Observability
Session trace events, analytics events, HTTP request lifecycle tracking, TelemetrySink trait (memory and JSONL backends), SessionTracer.

### `mock-anthropic-service` — Testing harness
Deterministic `/v1/messages` mock for parity testing; runs without hitting the live API.

### `compat-harness` — Validation
Extracts tool and prompt manifests from upstream TypeScript source to ensure alignment between the Rust and TS implementations.

## Code conventions

### Safety
- `unsafe_code` is **forbidden** at the workspace level — no exceptions
- No raw pointers, transmutes, or unsafe blocks anywhere

### Error handling
- Custom error enums per crate (e.g., `ApiError`, `RuntimeError`, `ConfigError`, `SessionError`)
- Error variants carry rich context (status codes, request IDs, retryability flags)
- All errors implement `std::error::Error` with user-friendly `Display`
- Do not use `anyhow` for domain errors; use typed error enums

### Async/concurrency
- Tokio for async runtime
- `Arc` + `Mutex` for shared state
- `OnceLock` for global singletons (registries)

### Module structure
- Crates own their domain (api owns HTTP, runtime owns sessions, etc.)
- Public re-exports in `lib.rs` for ergonomic access
- Prefer flat module layouts within crates over deep nesting
- Private impl modules, public trait definitions

### Serialization
- `serde_json` is a workspace dependency — use it for all JSON
- Session persistence uses JSONL format (primary); JSON for legacy
- `#[derive(Serialize, Deserialize)]` on all domain types that cross crate boundaries

### Linting
- Workspace-level lints: pedantic + all, with `module_name_repetitions` allowed
- `#[must_use]` on builder patterns and infallible constructors
- Run `cargo fmt` before every commit; `cargo clippy -- -D warnings` must pass

### Change discipline
- Prefer small, focused, reviewable changes
- When changing behavior in `rust/`, update `src/` and `tests/` accordingly
- Do not over-engineer: no speculative abstractions, no backwards-compat shims for removed code

## Build and run

```bash
# Development build
cargo build --workspace

# Release binary
cargo build --release -p rusty-claude-cli

# Run REPL
cargo run -p rusty-claude-cli

# One-shot prompt
cargo run -p rusty-claude-cli -- prompt "your prompt"

# Quick commands
cargo run -p rusty-claude-cli -- --help
cargo run -p rusty-claude-cli -- login
cargo run -p rusty-claude-cli -- status
cargo run -p rusty-claude-cli -- doctor

# Parity harness
cd rust && ./scripts/run_mock_parity_harness.sh
```

## Release artifacts

Release builds produce two platform binaries:
- `claw-linux-x64` (ubuntu-latest)
- `claw-macos-arm64` (macos-14)

Triggered by version tags (`v*`) or manual workflow dispatch via `.github/workflows/release.yml`.

## Settings

- **`.claude.json`** — shared defaults (`"defaultMode": "dontAsk"`)
- **`.claude/settings.local.json`** — machine-local overrides, not committed to git

## Working agreement
- Prefer small, reviewable changes and keep generated bootstrap files aligned with actual repo workflows.
- Keep shared defaults in `.claude.json`; reserve `.claude/settings.local.json` for machine-local overrides.
- Do not overwrite existing `CLAUDE.md` content automatically; update it intentionally when repo workflows change.
- When adding a new crate or module, ensure CI jobs (fmt, clippy, test) still pass before pushing.
- ROADMAP items are tracked in `ROADMAP.md`; check it before starting larger features.

---

## Ecosystem research: best-in-class references per dimension

Research conducted May 2026. For each dimension: top repositories ranked by relevance + stars + 2025-2026 maintenance activity, with winner and integration recommendation for claw-code.

### Criteria applied to all dimensions
1. Rust-native or Rust-bindable (FFI / WASM / CLI integration)
2. Permissive license (MIT / Apache-2.0)
3. Active maintenance (commits in 2025-2026)
4. API stability and documentation quality
5. Applicability to the claw-code architecture

---

### D1 — Token optimization & prompt compression

**Search prompt used:** `LLM token optimization prompt compression context window reduction Rust Python 2025 2026 site:github.com`

| # | Repository | Why relevant |
|---|-----------|-------------|
| 1 | [microsoft/LLMLingua](https://github.com/microsoft/LLMLingua) | Up to 20x compression, minimal performance loss, EMNLP'23/ACL'24, production-grade |
| 2 | [vaibkumr/prompt-optimizer](https://github.com/vaibkumr/prompt-optimizer) | Minimizes token complexity, reduces API cost + transformer compute quadratically |
| 3 | [chopratejas/headroom](https://github.com/chopratejas/headroom) | Context optimization layer, same answers at fraction of tokens, updated May 2026 |
| 4 | [ZLKong/Awesome-Collection-Token-Reduction](https://github.com/ZLKong/Awesome-Collection-Token-Reduction) | Survey of pruning/merging/clustering techniques — useful as algorithm reference |
| 5 | [yaolinli/MLLM-Token-Compression](https://github.com/yaolinli/MLLM-Token-Compression) | Multimodal survey covering TokenSkip, TokenSelect, adaptive dual reasoning |
| 6 | Context OS projects (60-95% reduction in Cursor/Claude Code/Codex/Gemini) | Declarative YAML filters as a proxy layer; CLI-proxy pattern |
| 7 | [github.com/topics/llm-token-compression](https://github.com/topics/llm-token-compression) | Topic hub — filter by Rust for native integrations |
| 8 | [github.com/topics/context-compression](https://github.com/topics/context-compression) | Topic hub — marginal-information-gain approaches |
| 9 | [github.com/topics/token-optimization](https://github.com/topics/token-optimization) | Broader token-budget techniques |

**Winner: `microsoft/LLMLingua`** — most mature, benchmarked at up to 20x with <5% quality loss, Python library callable via subprocess or bound via PyO3 in Rust.

**Integration for claw-code:**
- Add a `token_budget` module to `runtime/` that intercepts outgoing messages and applies LLMLingua compression when the estimated token count exceeds a configurable threshold (default: 80% of model context window).
- Surface as `--compress-context` flag and a `[token_budget]` section in `.claw.json`.
- Tie into the existing `context_window_blocked` preflight in `runtime/` (ROADMAP #18) to compress before blocking.

---

### D2 — MCP servers

**Search prompt used:** `model context protocol MCP servers best curated list 2025 2026 site:github.com`

| # | Repository | Why relevant |
|---|-----------|-------------|
| 1 | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Official reference implementations: Filesystem, Git, Memory, Fetch, Sequential Thinking |
| 2 | [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) | Most-cited curated list; mcpservers.org submit pipeline |
| 3 | [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers) | Production-ready + experimental; file access, DBs, APIs |
| 4 | [TensorBlock/awesome-mcp-servers](https://github.com/TensorBlock/awesome-mcp-servers) | 7,260 servers as of May 2025; largest corpus |
| 5 | [tolkonepiu/best-of-mcp-servers](https://github.com/tolkonepiu/best-of-mcp-servers) | Ranked list, updated weekly — best for staying current |
| 6 | [gauravfs-14/awesome-mcp](https://github.com/gauravfs-14/awesome-mcp) | Research papers + tutorials + projects; academic depth |
| 7 | [modelcontextprotocol org](https://github.com/orgs/modelcontextprotocol/repositories) | All official MCP SDKs (Rust SDK included) |
| 8 | [mcp-awesome.com](https://mcp-awesome.com/) | 1200+ quality-verified servers with category filtering |

**Priority MCP servers to bundle or pre-configure in claw-code:**
- `filesystem` — secure file ops (already partially covered by built-in tools)
- `git` — read/search/manipulate git repos (complements existing `git_context.rs`)
- `memory` — knowledge graph persistent memory across sessions
- `fetch` — web content fetching (complements `WebFetch` tool)
- `sequential-thinking` — structured multi-step reasoning

**Winner: `modelcontextprotocol/servers`** — official, actively maintained, Rust SDK available, covers the five highest-value server types.

**Integration for claw-code:**
- Extend `plugins/` to include a curated "bundled MCP" catalog sourced from the official servers repo.
- Add `claw mcp install <server>` to the slash command registry that fetches and configures from the official list.
- Wire `memory` server as optional persistent session context (complements JSONL session persistence).

---

### D3 — AI skills & agent frameworks

**Search prompt used:** `autonomous AI agent framework skills Rust CLI open-source 2025 2026 site:github.com`

| # | Repository | Stars | Why relevant |
|---|-----------|-------|-------------|
| 1 | [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) | — | Best curated directory of terminal-native AI coding agents including claw-code peers |
| 2 | [caramaschiHG/awesome-ai-agents-2026](https://github.com/caramaschiHG/awesome-ai-agents-2026) | 300+ resources | 20+ categories, monthly updates |
| 3 | OpenClaw | 210K+ | Rust-based personal AI agent with skills, memory, Dreaming memory consolidation, ACP coding harness |
| 4 | Goose (Block/Square) | high | Open-source extensible AI agent in Rust; install/exec/edit/test with any LLM |
| 5 | [Dicklesworthstone/pi_agent_rust](https://github.com/Dicklesworthstone/pi_agent_rust) | — | High-performance AI coding agent CLI in Rust, zero unsafe code — architectural peer |
| 6 | [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | — | Hash-anchored edits, LSP, browser, subagents, optimized tool harness |
| 7 | CrewAI | very high | Multi-agent orchestration with role-playing; useful for swarm patterns |
| 8 | Dify | very high | Visual agent builder + LLM app platform; useful for workflow design reference |
| 9 | [github.com/topics/ai-agent?l=rust](https://github.com/topics/ai-agent?l=rust) | — | Rust-specific agent topic hub |
| 10 | [Zijian-Ni/awesome-ai-agents-2026](https://github.com/Zijian-Ni/awesome-ai-agents-2026) | — | Frameworks, tools, platforms for 2026 |

**Winner: Goose (Block)** — Rust-native, extensible, install/exec/edit/test loop matches claw-code's architecture, active 2026 maintenance.

**Integration for claw-code:**
- Study Goose's extension/skill interface for inspiration on standardizing claw's `skills/` system.
- Adopt the "Dreaming" 3-stage memory consolidation pattern (from OpenClaw) for long-running session summarization.
- Reference `pi_agent_rust` for zero-unsafe architectural patterns applicable to the `tools/` crate.

---

### D4 — Plugin & extension systems

**Search prompt used:** `plugin system extension architecture Rust WASM dynamic loading 2025 2026 site:github.com`

| # | Repository | Why relevant |
|---|-----------|-------------|
| 1 | Plugy | Rust + WASM agnostic dynamic plugin systems; updated Feb 2026 |
| 2 | wasmtime + wit-bindgen | Official WASM runtime + interface types; isolation + capability-based permissions |
| 3 | IronClaw | Rust WASM sandbox isolation, capability-based permissions, prompt injection defense |
| 4 | ZeroClaw | Trait-driven pluggable architecture (providers, tools, memory, channels) |
| 5 | [github.com/topics/plugin-system?l=rust](https://github.com/topics/plugin-system?l=rust) | Rust-specific plugin system topic hub |
| 6 | [github.com/topics/plugin-architecture](https://github.com/topics/plugin-architecture?o=asc&s=stars) | Broader plugin architecture patterns sorted by stars |
| 7 | [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins) | Claude Code plugin adoption metrics; useful for understanding what plugins users actually install |

**Winner: Plugy + wasmtime** — WASM-based sandboxing is the safest isolation boundary for third-party plugins in a Rust binary. Capability-based permissions prevent plugin privilege escalation.

**Integration for claw-code:**
- Evolve `plugins/` from in-process dynamic loading to WASM-sandboxed plugin execution using `wasmtime`.
- Define a WIT (WebAssembly Interface Types) interface for claw plugins so third-party plugins can be written in any language that compiles to WASM.
- Gate dangerous capabilities (filesystem write, bash exec, network) per-plugin via a capability manifest in `.claude-plugin`.

---

### D5 — Multi-provider API routing

**Search prompt used:** `LLM multi-provider API gateway router OpenAI Anthropic unified interface 2025 2026 site:github.com`

| # | Repository | Why relevant |
|---|-----------|-------------|
| 1 | [BerriAI/litellm](https://github.com/BerriAI/litellm) | 100+ providers, unified OpenAI format, cost tracking, guardrails, load balancing — most complete |
| 2 | [Inebrio/Routerly](https://github.com/Inebrio/Routerly) | Self-hosted, multi-policy scoring including LLM-native routing, no DB required, budget enforcement |
| 3 | [ulab-uiuc/LLMRouter](https://github.com/ulab-uiuc/LLMRouter) | 16+ routers, multimodal routing, unified CLI, plugin workflow, open-sourced Dec 2025 |
| 4 | [mcowger/plexus](https://github.com/mcowger/plexus) | OpenAI/Anthropic/Gemini/DeepSeek/Groq/OpenRouter; model aliasing + load balancing |
| 5 | [andreimerfu/pllm](https://github.com/andreimerfu/pllm) | Go, high-perf gateway; adaptive routing, automatic failover, zero code-change integration |
| 6 | [Nayjest/lm-proxy](https://github.com/Nayjest/lm-proxy) | Python/FastAPI, provider-agnostic, dynamic routing, use as library or standalone |
| 7 | [openziti/llm-gateway](https://github.com/openziti/llm-gateway) | Zero-trust, semantic routing, end-to-end encryption via OpenZiti |
| 8 | [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | Universal gateway; OpenAI/Anthropic-compatible endpoints, intelligent load-balancing |
| 9 | [theopenco/llmgateway](https://github.com/theopenco/llmgateway) | Unified API interface, route/manage/analyze LLM requests across providers |
| 10 | [llm-use/llm-use](https://github.com/llm-use/llm-use) | Orchestration toolkit: planner + workers + synthesis, router + MCP server integration |

**Winner: `BerriAI/litellm`** — widest provider coverage, production-proven, Python SDK callable from Rust subprocess or as a local proxy. Can serve as a drop-in base URL for claw-code's OpenAI-compat path.

**Integration for claw-code:**
- Configure `OPENAI_BASE_URL=http://localhost:4000` with litellm running as a local proxy to get unified routing, cost tracking, and failover without changing any claw-code provider code.
- Alternatively, study litellm's provider metadata registry as a model for expanding `providers/mod.rs` in the `api/` crate (ROADMAP #29, #30, #32).
- Add a `claw gateway start` command that spawns a local litellm proxy instance and configures claw to route through it.

---

### D6 — Built-in tools (bash, file ops, web)

**Search prompt used:** `best CLI tools bash file operations web scraping Rust agent terminal 2025 2026 site:github.com`

| # | Repository | Why relevant |
|---|-----------|-------------|
| 1 | fd (sharkdp/fd) | Rust `find` replacement, 5-10x faster, `.gitignore`-aware — better backend for `GlobSearch` |
| 2 | bat (sharkdp/bat) | Rust `cat` with syntax highlighting, git integration — better ReadFile rendering |
| 3 | [firecrawl-dev/firecrawl](https://www.firecrawl.dev/) | Scrape/crawl/extract structured data; CLI + REST API + MCP server; best web tool |
| 4 | [Dicklesworthstone/pi_agent_rust](https://github.com/Dicklesworthstone/pi_agent_rust) | Zero-unsafe Rust agent with full tool harness; study for tool implementation patterns |
| 5 | [unpluggedcoder/awesome-rust-tools](https://github.com/unpluggedcoder/awesome-rust-tools) | Comprehensive catalog of Rust productivity tools |
| 6 | [sts10/rust-command-line-utilities](https://github.com/sts10/rust-command-line-utilities) | Curated Rust CLI utils — source for native replacements |
| 7 | ripgrep (BurntSushi) | Rust `grep` replacement — better backend for `GrepSearch` |
| 8 | [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) | Covers tool harness patterns across all major CLI agents |

**Winner: ripgrep + fd + Firecrawl** — three distinct winners for three tool categories. All Rust-native or with Rust bindings.

**Integration for claw-code:**
- Replace `GrepSearch` backend with `ripgrep` library crate (`grep` crate) for 10-100x search performance on large repos.
- Replace `GlobSearch` backend with `fd` library crate for gitignore-aware, parallelized file traversal.
- Add a `WebCrawl` tool backed by the Firecrawl MCP server for deep-web research tasks (complements existing `WebFetch`).

---

### D7 — CLI UX: REPL, slash commands, TUI

**Search prompt used:** `best CLI REPL interactive terminal UX slash commands Rust 2025 2026 site:github.com`

| # | Repository | Why relevant |
|---|-----------|-------------|
| 1 | [madebyaris/native-cli-ai](https://github.com/madebyaris/native-cli-ai) | Rust-native: full TUI + line REPL (reedline), slash-command palette, session sidebar, branch picker |
| 2 | [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | `/review`, file reference, path completion, image handling; optimized tool harness |
| 3 | [gitui-org/gitui](https://github.com/gitui-org/gitui) | Blazing-fast terminal UI in Rust; ratatui patterns for TUI components |
| 4 | reedline (nushell) | Modern Rust readline replacement; better than rustyline for multi-line, completions, hints |
| 5 | [phsym/shrust](https://github.com/phsym/shrust) | Rust library for interactive command-line shells |
| 6 | [github.com/topics/tui?l=rust](https://github.com/topics/tui?l=rust&o=desc&s=updated) | Rust TUI topic hub sorted by recent activity |
| 7 | ratatui | Leading Rust TUI framework; used by gitui, helix, and others |
| 8 | [rust-cli.github.io/book](https://rust-cli.github.io/book/index.html) | Official Rust CLI book — canonical patterns for argument parsing and UX |

**Winner: reedline + ratatui** — reedline replaces rustyline with first-class multi-line editing, syntax highlighting, fish-style autosuggestions, and a clean API. ratatui provides the TUI layer.

**Integration for claw-code:**
- Migrate REPL from `rustyline` to `reedline` for better completion, hints, and multi-line editing.
- Add slash-command palette with fuzzy search (see `native-cli-ai` pattern) — triggered by `/` keystroke in REPL.
- Implement a lightweight TUI mode (ratatui) for session sidebar + branch/worktree picker without requiring a full tmux setup.

---

## Recommended priority order for claw-code

| Priority | Dimension | Effort | Impact |
|----------|-----------|--------|--------|
| P0 | Token optimization (LLMLingua integration) | Medium | Immediately reduces API cost for all users |
| P0 | MCP bundled servers (filesystem/git/memory/fetch) | Low | Expands out-of-box capability without new code |
| P1 | ripgrep + fd backends for GrepSearch/GlobSearch | Low | Performance win, no API change |
| P1 | Multi-provider routing via litellm proxy mode | Low | Unblocks OpenRouter/DashScope/Groq users today |
| P2 | reedline REPL migration | Medium | Better UX, fish-style completions |
| P2 | Firecrawl WebCrawl tool | Low | Deep web research capability |
| P3 | WASM plugin sandboxing (wasmtime/wit-bindgen) | High | Security + third-party plugin ecosystem |
| P3 | Full TUI mode (ratatui) | High | Replaces tmux dependency for human users |
