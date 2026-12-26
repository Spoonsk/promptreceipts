# promptreceipts

**Capture, redact, and review the prompts behind AI-assisted code.**

Code review shows *what* changed. It doesn't show what the human asked the
agent to do, what context they gave it, or whether they picked an appropriate
model. promptreceipts keeps the receipts:

1. **Capture** every prompt a human types into a coding agent (VS Code /
   GitHub Copilot, OpenCode, Claude Code planned), grouped by conversation,
   with the model name and version.
2. **Redact before anything is stored.** Passwords, API keys, connection
   strings, and other secrets are replaced with typed placeholders like
   `[REDACTED:api-key]` at capture time. The raw prompt is never written
   anywhere — the signal (they knew where the database lives, they set the
   agent up to test locally) survives; the secret does not.
3. **Attach the log to the commits it produced** via a post-commit hook:
   identifiers in a commit trailer, the full redacted transcript in git
   notes. The log travels with the code, and the commit
   message stays clean.
4. **Surface it on the pull request** with example pipelines for Azure
   DevOps and GitHub — an easily reviewable prompt/model table. Presentation
   is optional; the review tooling reads the log straight from git.
5. **Review prompt + model first**, against the acceptance criteria for the
   work. The verdict is advisory triage — no action, follow-up code review,
   or suggest rework. Prompt review never blocks a PR and never replaces
   code review.

## Status

Design stage. The architecture is settled enough to build a v1 proof of
concept; there is no installable package yet. See
[docs/architecture.md](docs/architecture.md) for the full design: capture,
the redaction policy and its test corpus, git-notes transport,
PR presentation, and the review step.

## Planned installation

promptreceipts will ship as a **single static binary** (Go) with thin
per-ecosystem wrappers **pinned per repo** (npm dev dependency, pip package,
or config pin), so every developer and CI pipeline runs the exact same
redaction rules, upgraded through reviewed pull requests:

```bash
npx promptreceipts init   # adds the dev dependency, wires hooks, writes config
```

## Principles

- **Security beats detail.** Only the redacted prompt exists. Losing some
  prompt detail is fine; leaking a credential into a repo is not.
- **Deterministic where possible.** Capture, redaction, transport, and
  extraction are scripts and hooks, not agent judgment.
- **Advisory and trust-based.** Authors can edit their own log (useful for
  self-redaction). A missing log is a finding, not a merge blocker.
- **Human work first.** Built for reviewing human prompts; agent-orchestrated
  workflows reuse the same machinery.
- **Open source, no monetization.** MIT, build-well-then-maintain.

## License

[MIT](LICENSE)
