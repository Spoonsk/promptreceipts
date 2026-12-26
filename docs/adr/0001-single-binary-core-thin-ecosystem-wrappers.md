# ADR 0001: Single static binary core, thin per-ecosystem wrappers

Status: Accepted (2026-12-24)

## Context

promptreceipts must work in repositories of any stack — the primary work
environment includes non-Node repos. Redaction rules are security-critical:
every developer and every CI pipeline must run the exact same redaction
version, upgraded through reviewed pull requests. That ruled out a global
install (version drift between machines) and originally suggested an npm
dev dependency (pinned in the lockfile).

But a TypeScript/Node core would require Node installed in every consuming
repo, including Python, Go, and .NET repos. That defeats the purpose.

## Decision

- The core (capture, redaction, transport, extraction) is a **single static
  binary**, written in Go for easy cross-compilation and no runtime
  dependencies. Git hooks call the binary directly.
- Each ecosystem gets a **thin wrapper that pins a binary version**:
  - Node repos: npm dev dependency (lockfile-pinned).
  - Python repos: pip package (lockfile/requirements-pinned).
  - Everything else: pinned version in repo config, fetched/verified by the
    hook installer.
- `init` is a convenience entry point (`npx promptreceipts init` or the
  binary itself): it installs the appropriate wrapper/pin, wires git hooks,
  and writes repo config.
- Capture ships inside the binary behind subcommands/flags, so a repo only
  enables the harness it uses (Copilot, OpenCode, Claude Code). Amended
  2026-12-25: one capture integration with per-harness field mappers behind
  an internal interface, not separate adapters, if the borrowed capture
  layer covers both launch harnesses (see architecture.md).

## Consequences

- Identical redaction behavior everywhere; version upgrades are reviewed PRs
  in each consuming repo regardless of stack.
- Release process must cross-compile and publish binaries (plus npm/pip
  wrappers) per release; CI handles this.
- No Node/Python runtime assumption in consuming repos.
- Go is a new toolchain relative to the maintainer's TypeScript projects;
  accepted because the tool is build-well-then-maintain, not continuously
  feature-developed.
