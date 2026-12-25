# promptreceipts — Architecture & Implementation Strategy

*Status: design settled enough to build a v1 proof of concept. Human-driven work review is the primary use case; the agent-orchestrated use case extends it later.*

## The idea in one paragraph

Capture every prompt a human types into a coding agent, redact anything sensitive before it is stored, attach the resulting log to the commits it produced so it travels with the code, surface it on the pull request, and review it — prompt and model first — against the acceptance criteria for the work. The review never blocks a PR and never replaces code review. It is a triage gate: does this warrant a follow-up code review, or a suggestion to rework? The point is coaching and signal — did the person give the agent the context it needed, point it at the right systems, and pick an appropriate model?

## Design principles

- **Human work first.** Build for reviewing human prompts at work. The agent-orchestrated home use case reuses the same machinery, treating the orchestrator as the "human" when it prompts subagents.
- **Security beats detail.** The raw prompt is never stored. Only the redacted prompt exists. Losing some prompt detail is fine; leaking a credential into a repo is not.
- **Deterministic where possible.** Capture, redaction, transport, and extraction are scripts and hooks, not agent judgment. The agent only does the review itself.
- **Transport travels with commits; presentation is optional.** The log lives in git, attached to commits. Rendering it into a PR is a presentation layer that can differ per platform — or be skipped entirely, since the review skill can read the log directly.
- **Advisory, trust-based.** Authors can edit their own log (useful for self-redaction; you can't fake knowledge the review would catch). No tamper-proofing machinery in v1.

## Architecture

### 1. Capture adapters (both platforms, one schema)

There are two environments to support, so capture is an adapter layer rather than a single integration:

- **VS Code / GitHub Copilot**, with Azure DevOps as a hosting/PR platform.
- **OpenCode.**
- **Also planned:** Claude Code (needs a tester who uses it).

Each adapter reads its harness's local session data and normalizes it into one shared schema. Existing open-source capture tools (Entire, SpecStory) already solve much of the capture half and both redact secrets by default; the adapter layer is designed so it can sit on top of either rather than reinventing session parsing. Upstream contributions for extra metrics are explicitly *not* a v1 dependency (see Back pocket).

**What counts as a prompt:** anything a human types in — initial requests, follow-ups, corrections, retries. Prompts from the same conversation stay grouped together, because the conversational chain is the context: a follow-up like "you used the wrong database" only makes sense after the prompt that pointed at a server and asked the agent to find the database.

**Core schema** (every adapter must produce):

- Redacted prompt text
- Model, human-readable name + version (e.g. Sonnet vs Opus, 5.5 vs 5.6)
- Conversation/session grouping and ordering, timestamps

**Optional fields** (filled in when the harness exposes them): reasoning effort, files changed, token/context metrics, outcomes. The schema leaves room for these from day one so adding them later is an extension, not a redesign. Model *availability* doesn't need capturing — in both environments we know exactly which models people can pick, so "used a weak model" is a fair, checkable critique.

### 2. Redaction — before anything is stored

This is the load-bearing security decision. Prompts routinely contain passwords, API keys, connection strings, and sensitive usernames, and anything written into a repo should be treated as permanent: git notes are mutable at the tip, but old versions persist in history and in every clone. A leaked secret means rotate first, scrub second.

So redaction happens at capture time, before the log is written anywhere:

- **Typed placeholders** preserve the review signal without the value: `[REDACTED:connection-string]` still shows the person knew where the database lives; `[REDACTED:api-key]` still shows they set the agent up to test locally. The reviewer never needs the secret itself.
- **Fail-closed:** if redaction can't run or can't classify something, the log entry doesn't get written — it quarantines locally and warns the human. Never "store anyway."
- **Recall over precision:** a false positive slightly mangles a prompt; a false negative means a credential rotation.
- **Hammered test corpus:** many, many synthetic prompts containing fake secrets in every shape people actually paste them — bare passwords, "the password is…", `.env` dumps, JSON config, curl headers, base64, tool output echoing environment variables — plus near-misses (commit SHAs, UUIDs, example keys) to measure false positives. Every miss found later becomes a permanent corpus case.
- **Defense in depth:** capture-time redaction, a second independent scan at push time, server-side secret scanning as backstop, and sensitive-information detection as a review criterion (below). Audit logging records *that* something was redacted and its type — never the value.

### 3. Transport — the log travels with the commits

- A **post-commit hook** (installed per repo) takes the prompt log entries since the author's previous commit on the branch and attaches them to the new commit. The commit message itself stays clean: a trailer carries identifiers (session IDs, model, prompt count, hash), and the full redacted transcript lives in **git notes / shadow refs** alongside the commit.
- Notes/shadow refs are pushed and fetched explicitly (configured refspecs from the install step), so the log is available wherever the code is, without polluting branch history.
- **Missing log = a finding.** If a PR arrives with no prompt log, that's something to follow up on with the engineer — usually an install/hook problem. The hook should at minimum warn in the terminal when prompts aren't being stored. Company-wide this is opt-in culture; a team can enforce it manually at review time.
- Session-to-commit linking edge cases (squash merges, rebases, amends, multiple sessions per commit, commits with no session) are handled by the deterministic collector, with the trailer hash as the anchor.

### 4. PR presentation — example pipelines per platform

Rendering into the PR is optional presentation, provided as example pipeline files people can adopt:

- **Azure DevOps:** a pipeline YAML template (kept in its own generally-available repo, attachable to any repository) that runs on PR creation/update, reads the log for the PR's commit range via the deterministic script, and creates or updates a PR comment with the prompt/model table.
- **GitHub:** the equivalent example as a GitHub Actions workflow that posts/updates the same table as a PR comment.

No server-side install or webhook service to authenticate across hosting providers — the pipeline runs inside each platform's own CI, with that platform's own credentials. And because the review skill can read the log straight from git, the whole presentation layer can be skipped without losing the review.

### 5. Review — prompt + model first, human in the loop

A review skill reads the log for a PR (via the deterministic extractor script, not by scraping the PR description) and produces:

- An **easily reviewable table**: prompt (redacted), model + version, conversation grouping — the human-scannable summary.
- Evaluation against **acceptance criteria**: the skill resolves criteria from the PR's linked user story (Azure DevOps at work) using other skills/context available to it, and **asks the human directly** if it cannot resolve them.
- **Sensitive-information detection as a criterion:** if something slipped through redaction, the reviewing agent flags it — type and location only, never quoting the secret into a finding (that would copy it somewhere more visible) — triggering the rotate-and-scrub workflow, and the shape becomes a new redaction test case.
- A **triage verdict**: no action / follow-up code review / suggest rework. Code review still happens regardless; prompt review decides where extra scrutiny pays off.
- In the agent-orchestrated case, the same review produces follow-up findings for the human owner when prompts need enhancing, with a specialized orchestration-aware skill later.

## Distribution

promptreceipts is a **single static binary** (Go; see ADR 0001) so it works in repos of any stack with no runtime assumptions. Redaction rules are security-critical, so the version is **pinned per repo** — never a global install — and upgraded through reviewed pull requests. Thin wrappers carry the pin per ecosystem: npm dev dependency for Node repos, pip package for Python, config pin for everything else. `init` (`npx promptreceipts init` or the binary) installs the wrapper/pin, wires the git hooks, and writes repo config. Capture adapters live in the binary behind subcommands, so a repo only enables the harness it uses.

## V1 scope

**In:** the capture adapters (Copilot/Azure DevOps and OpenCode), redaction with test corpus, post-commit hook + notes/shadow-ref transport, deterministic extractor, example PR pipelines (Azure DevOps + GitHub), review skill with prompt/model table, acceptance-criteria evaluation, sensitive-info criterion, triage verdicts.

**Out (back pocket, post-v1):**

- **Reasoning capture.** Potentially useful for explaining where a model misunderstood, but lots of stored text and review tokens, and it widens the redaction surface (reasoning repeats secrets back). If/when added: store only the *tail* of the reasoning (e.g. last ~180 characters, configurable; 0/−1 = whole message) — often enough to recover what question a follow-up prompt is answering.
- **Peak-context / compaction metrics** and upstream PRs to capture tools to get them. The motivating pattern (one session forever, repeated auto-compaction) is real, but v1 doesn't pin the build on other maintainers merging anything. Prompts and models are what matter first.
- **Tools-available capture** — useful in theory, noise risk in practice with ~100 always-loaded tools.
- **Outcome linking** (tests passed, merged clean, rework) — only if it comes free and bite-size; prompt review isn't a code-review replacement.

## Decisions (2026-12-24)

- **Adapters:** build both OpenCode and Copilot adapters in parallel; test
  with OpenCode first. While speccing, capture the nuances of both use cases
  — including orchestrated workflows where multiple coders work in different
  worktrees/branches (similar to multiple PRs under one story).
- **Build vs borrow:** borrow capture where possible. Sit on existing capture
  technology (Entire/SpecStory class tools) rather than parsing every
  harness ourselves, to avoid maintaining many format skews and to inherit
  upstream features. Package/bundle it with the binary if feasible.
- **Redaction:** categories include passwords, keys, connection strings,
  usernames, hostnames. Typed placeholders where formats are standard and
  easily distinguished; a generic type is acceptable where they are not —
  typing is helpful, not the core feature. Testing bar is high: a large
  corpus of secret-bearing prompts; exact threshold to be set once the
  corpus exists.
- **Hook when capture is missing:** warn only, never fail the commit (small
  manual commits from another machine must not be blocked). Two warnings in
  tandem: a terminal banner on commit, and the PR showing "no prompt log
  attached" (visible to the reviewer, not just the author).
- **Schema:** derive from overlaps between supported capture tools; where
  they disagree is where real decisions are needed and should be escalated
  to the maintainer. Agent proposes, maintainer approves.
- **Squash/rebase:** losing some log linkage on squash merge is acceptable
  in v1 — prompts still live in the PR. Repointing references to the
  squashed commit is a phase-2 nicety if feasible.
- **Retention:** local logs need not live longer than ~30 days.
- **Visibility:** anyone who can read the repo can read the prompts — that
  is precisely why redaction is critical, and adopters must be ready for it.
  Privacy/opt-out concerns are understood but explicitly deferred; no
  policy needed before proof of concept.
- **Review table:** short conversation identifier, the prompt, agent/model
  (effort level in parentheses), and optionally reasoning-tail info.

## Open questions

- Exact redaction corpus threshold required before trusting at work.
- Normalized schema details where capture tools disagree.
