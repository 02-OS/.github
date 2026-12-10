# Contributing to 02-OS

Thank you for contributing to **`02-OS`**! This organization builds local-first OS, agent-runtime, verification, and developer tooling components where reliability and fail-closed security matter more than velocity.

Please read our [Code of Conduct](./CODE_OF_CONDUCT.md) and [Security Policy](./SECURITY.md) before participating.

---

## Core Workflow

1. **Branch from the repository's default branch** (`master` or `main` depending on the repo) using a descriptive branch name (`fix/...`, `feat/...`, `chore/...`).
2. **Keep changes focused** — separate bug fixes, refactors, and release metadata bumps into reviewable commits.
3. **Add regression tests** for every bug fix and security hardening change so the issue cannot silently reoccur.
4. **Sync upstream first** — `agent-runtime`, `appearance`, and `boot-animation` are upstream component repos synced into `02_OS`. Fix bugs upstream first, verify them there, and then sync once into `02_OS` to avoid bidirectional drift.
5. **Never commit secrets or build artifacts** (e.g., `.env*`, private keys, `target/`, `wasm/target/`, `node_modules/`).

---

## Mandatory Double-Test & PR Verification Policy

**No pull request may be merged without verified test proof.** Before marking a PR ready for review or merging:

1. **Run the repository's complete verification suite TWICE back-to-back** (two clean consecutive runs) to catch flaky tests, dirty-tree side effects, or non-deterministic ordering.
2. **Paste the exact commands and observed pass results** in the pull request description.
3. **Do not bypass or weaken failing checks** — if a test or static audit fails, fix the underlying code or update the contract deliberately with explanation.
4. **Real VM / Hardware Gates for `02_OS`**: PRs modifying the installer (`archinstall_plugin.py`), boot splash, UKI presets, Plymouth, packaging (`02os-updater`), or desktop defaults must run the unit/profile test suites AND must not close release-gate issues without real UEFI VM (ext4 and LUKS2) or bare-metal proof.

### Per-Repository Verification Commands

| Repository | Required Verification Commands (Run Twice) |
| :--- | :--- |
| **`02_OS`** | `python3 -m unittest discover -s scripts/tests -v`<br>`python3 -m unittest discover -s packages/02os-updater/tests -v`<br>`bash -c 'shopt -s nullglob; files=(scripts/*.sh packages/*/PKGBUILD packages/*/*.install); (( ${#files[@]} > 0 )) \|\| exit 1; for f in "${files[@]}"; do bash -n "$f" \|\| exit 1; done'`<br>*(Plus `cargo test --locked --workspace --manifest-path components/02-agent/Cargo.toml` when syncing `02-agent`, and real UEFI VM tests for boot/installer changes)* |
| **`agent-runtime`** | `cargo fmt --all -- --check`<br>`cargo clippy --locked --workspace --all-targets -- -D warnings`<br>`cargo test --locked --workspace` |
| **`agt`** | `go test -race ./...`<br>`go vet ./...`<br>`bash -n scripts/package.sh` |
| **`avi`** | `node --experimental-strip-types --test app/src/lib/*.test.ts`<br>`npm run build`<br>`npx --prefix api tsc -p api/tsconfig.json --noEmit`<br>`cargo test --manifest-path src-tauri/Cargo.toml` |
| **`appearance`** | `bash -n apply.sh`<br>`python3 -m unittest discover -s tests -p "test_*.py" -v`<br>`node tests/desktop_js_regressions.mjs` |
| **`boot-animation`** | `python3 -m json.tool portal-spec.json >/dev/null`<br>`bash -n install-into.sh`<br>`bash tests/test_install_into.sh`<br>`node --check airootfs/usr/share/gnome-shell/extensions/02-zero-portal@02os/extension.js`<br>`node --check airootfs/usr/share/gnome-shell/extensions/02-zero-portal@02os/motion.js`<br>`python3 generate_assets.py --check`<br>`gcc -Wall -Wextra -Iinclude/plymouth-script check_native.c -ldl -lm -o /tmp/check_native && /tmp/check_native` |
| **`premium-taste`** | `python3 scripts/check_catalog.py`<br>`python3 scripts/audit.py site/ examples/*-after.html`<br>`python3 -m unittest discover -s tests -v`<br>`python3 scripts/build_site_data.py --check`<br>`bash -n install.sh`<br>`node --check site/app.js && node --check site/auditor.js` |
| **`02_OS-website`** | `node scripts/check-site.js`<br>`node scripts/check-release-regression.js`<br>`node --check` on all `.js` files |

### Default-Branch Enforcement Model

Default branches across the core `02-OS` repositories are protected with required status checks and disallow force pushes and branch deletion:

| Repository | Default Branch | Required Status Checks | Notes |
| :--- | :--- | :--- | :--- |
| **`02_OS`** | `master` | `os-profile`, `runtime-smoke`, `check`, `build` | `Validate native packages` (`build`) runs its path-scope check inside the job so both in-scope and out-of-scope PRs always report a deterministic check status. `image.yml` is intentionally manual (`workflow_dispatch` only) because GitHub-hosted runners cannot build the full Arch ISO. |
| **`appearance`** | `master` | `validate` | Runs shell syntax, Python unit tests, and GNOME Shell JS regression checks on every PR and push. |
| **`boot-animation`** | `master` | `verify` | Runs spec, `install-into.sh` transactional tests, JS, asset, and native C verification on every PR and push. |
| **`agent-runtime`** | `master` | `check` | Runs `cargo fmt --check`, `cargo clippy -D warnings`, and `cargo test --locked --workspace` on every PR and push. |
| **`.github`** | `main` | *(deliberate exception: no CI workflow)* | Organization profile and policy markdown only; branch protection blocks force pushes and deletion. |

Non-OS sibling repositories (`agt`, `avi`, `premium-taste`, `02_OS-website`) follow their own independent release cadences and required checks.

---

## Security & Code Quality Standards

- **Fail closed**: If a peer check, manifest parse, path validation, or JSON parse fails, return an error instead of falling back to permissive defaults or silently overwriting user files.
- **Escape untrusted inputs**: Never interpolate remote API strings, filenames, URLs, or tags unescaped into shell commands, `cmd.exe`, SQL, HTML, or FFmpeg filtergraphs.
- **No silent telemetry or network egress**: Components must honor offline/loopback guarantees and avoid adding third-party network calls or analytics.
- **Keep docs synchronized**: Whenever CLI commands, supported languages, release metadata, or security guarantees change, update the matching README, docs, and website copy in the same PR.
