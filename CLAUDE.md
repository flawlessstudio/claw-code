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
