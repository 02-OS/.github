<div align="center">
  <img src="https://raw.githubusercontent.com/02-OS/boot-animation/master/02-logo.svg" width="88" alt="02_OS logo" />
  <h1>02_OS</h1>
  <p><strong>Local-first developer operating system &amp; trust boundary for coding agents.</strong></p>
  <p>
    <a href="https://02os.xyz">Website</a> &middot;
    <a href="https://github.com/02-OS/02_OS/releases">Releases</a> &middot;
    <a href="https://github.com/02-OS/02_OS/blob/master/docs/agent-runtime.md">CLI &amp; MCP Docs</a> &middot;
    <a href="https://github.com/02-OS/02_OS/blob/master/docs/agent-runtime-architecture.md">Architecture</a> &middot;
    <a href="https://github.com/02-OS/agent-runtime/blob/HEAD/docs/agent-runtime-security.md">Security Model</a> &middot;
    <a href="https://github.com/02-OS/.github/blob/main/SECURITY.md">Security Policy</a>
  </p>
</div>

---

Coding agents work across local repositories with shell access, credentials, and tight context windows. **`02-OS`** builds the local OS layer, repository context compiler, UI design judgment layer, and policy-gated sandbox around them—with **zero cloud telemetry, no external accounts, and no mandatory LLM APIs**.

### Design Principles

- **OS-Native Agent Intelligence** — `02-agentd` runs locally as a `systemd --user` daemon and serves deterministic, Git-aware repository context over **MCP (JSON-RPC 2.0)** instead of raw file dumps.
- **Evidence Over Guessing** — Combines **Tree-sitter AST** call/test graphs (Rust, Python, Go, C/C++, Dart, Bash, JS/TS), **libgit2** diffs, **SQLite WAL + FTS5** indexing, and symbol-level staleness tracking inside strict token budgets.
- **Fail-Closed Trust Boundaries** — IPC stays on `0600` Unix sockets gated by `SO_PEERCRED`, secret files and credential patterns are stripped (`[REDACTED]`) before indexing, and `agt` verifies changes in offline per-run containers before stopping short of remote side effects.

---

### Stack Overview

```text
Coding Agents (Claude Code · Codex · OpenCode · Cursor · Gemini CLI · Zed)
        │                               │                               │
        │ MCP (JSON-RPC 2.0)            │ Policy-gated calls (args_hash)│ Design judgment / MCP
        ▼                               ▼                               ▼
┌───────────────────────────────┐ ┌─────────────────────────────┐ ┌───────────────────────────┐
│  agent-runtime (02/02-agentd) │ │  agt / agtd (Go + Postgres) │ │  premium-taste            │
│  Tree-sitter · libgit2 · FTS5 │ │  verify.v1 · offline Docker │ │  UI rules · static/CDP    │
└───────────────┬───────────────┘ └─────────────────────────────┘ └───────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  02_OS (archiso · ID_LIKE=arch · GNOME Shell 51 + Pop Shell)                                │
│  appearance (01 / 02 / 03 + 183 SVG icons) · boot-animation (Zero Portal)                   │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

### Repositories

| Repository | Purpose | Stack |
| :--- | :--- | :--- |
| [**`02_OS`**](https://github.com/02-OS/02_OS) | Agent-native developer OS (`archiso` build, GNOME Shell 51 + Pop Shell, `02` &amp; `02-agentd` pre-installed) | Linux &middot; Arch &middot; GNOME &middot; Rust |
| [**`agent-runtime`**](https://github.com/02-OS/agent-runtime) | Local repository context compiler, staleness engine, `02` CLI, `02-agentd` daemon, and MCP server | Rust &middot; Tree-sitter &middot; SQLite &middot; MCP |
| [**`agt`**](https://github.com/02-OS/agt) | Durable agentic terminal with `agtd` loopback control plane, `verify.v1` contracts, and offline sandboxes | Go &middot; Postgres &middot; Docker |
| [**`appearance`**](https://github.com/02-OS/appearance) | Desktop look &amp; feel for `02_OS` (`01`, `02`, `03` chrome/dock variants, `dconf` defaults, 183 SVG icons) | Shell &middot; GTK &middot; dconf &middot; SVG |
| [**`boot-animation`**](https://github.com/02-OS/boot-animation) | Self-contained `02-zero-portal` Plymouth initramfs theme and GDM Shell login handoff | C &middot; Python &middot; GNOME Shell |
| [**`premium-taste`**](https://github.com/02-OS/premium-taste) | UI design judgment layer, 4 `DESIGN.md` token packs, 12 screen/flow patterns, static &amp; Chromium CDP auditors, and MCP server | Python &middot; JavaScript &middot; MCP |
| [**`avi`**](https://github.com/02-OS/avi) | Local-first AI desktop video editor (native window, media stays on machine) | TypeScript &middot; Rust &middot; Tauri &middot; WASM |

---

### Quick Start

#### Connect a coding agent to `02`

```bash
# Index the current repository and watch for changes
02 init

# Compile a budget-capped evidence package from the AST + Git graph
02 context "fix refresh-token rotation race" --budget 8000

# Wire up your agent client over MCP
02 connect claude --write   # also supports: codex, opencode, cursor, gemini, zed

# Inspect secret exclusions, redaction, and daemon status
02 security
02 doctor
```

#### Build the `02_OS` live ISO

```bash
git clone https://github.com/02-OS/02_OS.git
cd 02_OS
./build.sh                  # builds agent-runtime + archiso image via Docker (20 GiB min / 40 GiB recommended free)
```

---

### Status &amp; Security Notes

- **Public Alpha**: `02_OS` is an experimental developer operating system—not a production OS. Prebuilt ISOs are published on [`02_OS/releases`](https://github.com/02-OS/02_OS/releases) (live session auto-logs in; credentials: `live` / `live`).
- **Local-Only Surfaces**: `02-agentd` binds to `$XDG_RUNTIME_DIR/02agent.sock` (`0600`), `02 dashboard` listens on `127.0.0.1`, and `agtd` rejects any non-loopback `AGT_LISTEN` host.
- **No Unreviewed Remote Writes**: `agt` requires hash-bound approvals for sensitive edits/commands and blocks `git push` and PR creation in this build.
- **Security &amp; Governance**: See the [Security Model](https://github.com/02-OS/agent-runtime/blob/HEAD/docs/agent-runtime-security.md), [Security Policy](https://github.com/02-OS/.github/blob/main/SECURITY.md), and [Contributing Guide](https://github.com/02-OS/.github/blob/main/CONTRIBUTING.md).
