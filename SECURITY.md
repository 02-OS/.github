# Security Policy

## Reporting a Vulnerability

**Do not open public GitHub issues for undisclosed security vulnerabilities.**

Please report security issues privately using **GitHub Private Vulnerability Reporting** on the affected repository:

- `https://github.com/02-OS/<repository>/security/advisories/new`

If you are unsure which repository owns the issue, open a private security advisory on [`02-OS/02_OS`](https://github.com/02-OS/02_OS/security/advisories/new) and include:

1. The affected repository, branch/tag, and commit SHA.
2. A clear description of the trust boundary violated and potential impact.
3. Minimal reproduction steps or a proof-of-concept test case.
4. Any suggested remediation or mitigation.

### Response Expectations

- **Acknowledgement**: within **72 hours** of report receipt.
- **Triage & Assessment**: within **7 days**, including severity classification and coordinated disclosure timeline.
- **Remediation**: P1 vulnerabilities (RCE, privilege escalation, sandbox escape, secret exfiltration, IPC auth bypass) are prioritized ahead of feature work.

---

## Scope & Trust Boundaries

The `02-OS` organization maintains a local-first operating system and developer tooling stack. Security reports are in scope across all maintained repositories:

| Repository | Key Security Surfaces |
| :--- | :--- |
| **`02_OS`** | Archiso live/installed system configuration, `archinstall` plugin, `02os-updater` signed repository validation & recovery state, systemd unit sandboxing, package signing and keyring handling |
| **`agent-runtime`** | `02-agentd` Unix socket (`0600` + `SO_PEERCRED`), MCP vs. GNOME desktop approval separation, `args_hash` / `confirmation_nonce` binding, secret redaction (`[REDACTED]`), SQLite telemetry hygiene, bundled SQLite CVEs, symlink containment |
| **`agt`** | `agtd` loopback-only control plane, `git-worktree` hook/env isolation, `search_code` / policy rule enforcement, offline Docker verification containers (`--network none`), `verify.v1` SHA-256 content-addressed evidence integrity |
| **`avi`** | Tauri IPC commands and capabilities, external URL handling, desktop OAuth loopback CSRF protection, FFmpeg argument/filtergraph escaping, media path allowlisting, and token/path sanitization before cloud sync or LLM calls |
| **`premium-taste`** | Installer (`install.py` / `install.sh`) symlink & config safety, URL/CDP inspection, MCP resource path containment |
| **`02_OS-website`** | Release download URL validation, generated shell/Windows verification command escaping, static integrity |

For architectural details on the agent runtime threat model and automated refusal proofs, see [`agent-runtime-security.md`](https://github.com/02-OS/agent-runtime/blob/HEAD/docs/agent-runtime-security.md).

---

## Safe Harbor & Disclosure Guidelines

- Test only against local repositories, disposable VMs, or environments you own.
- Avoid destructive actions or exposing real credentials in reports.
- Give maintainers a reasonable coordinated disclosure window before publishing exploit details publicly.
