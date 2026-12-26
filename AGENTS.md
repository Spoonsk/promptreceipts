# AGENTS.md — promptreceipts

Capture, redact, and review the prompts behind AI-assisted code. Read
`docs/architecture.md` first; decisions live in `docs/adr/`.

## Non-negotiables

- **Never store a raw prompt.** Redaction happens at capture time, before
  anything is written. Only the redacted prompt exists. Typed placeholders
  (`[REDACTED:api-key]`) preserve review signal without values.
- **Aggressive redaction, no quarantine.** Known formats, context keywords,
  and entropy-only opaque strings all redact; over-redacting SHAs/UUIDs is
  acceptable loss. Entry always attaches, push never blocks. If redaction
  cannot run at all, warn loudly and attach nothing — never store raw.
- **Recall over precision** in redaction. A false positive mangles a prompt;
  a false negative leaks a credential into git history.
- Findings/reviews never quote a secret — type and location only.
- Prompt review is advisory: it never blocks a PR and never replaces code
  review. Authors may edit their own log (trust-based, no tamper-proofing).

## Process (deliberately lean)

This is a build-well-then-maintain tool, not a continuously
feature-developed product. Keep process proportional:

- ADRs in `docs/adr/` for decisions that are expensive to reverse.
- Plain GitHub issues; no elaborate label/orchestration machinery.
- Rigor lives in tests, especially the redaction corpus: synthetic
  secret-bearing prompts plus near-misses. Every redaction miss found in the
  wild becomes a permanent corpus case.
- CI: build, test, cross-compile release binaries + wrappers.

## Architecture in one breath

Single static Go binary core (ADR 0001); thin pinned wrappers per ecosystem
(npm dev dependency, pip, config pin). One capture integration (per-harness field mappers, behind an internal
interface) normalizes harness session data (VS Code/Copilot, OpenCode,
Claude Code planned) into one schema; post-commit hook attaches redacted
logs to commits via trailer + git notes; optional PR pipelines (Azure DevOps, GitHub) render
the prompt/model table; review evaluates prompt + model against acceptance
criteria.
