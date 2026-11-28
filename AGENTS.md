# Working Principles

These instructions apply repository-wide.

## Request Handling

- Understand the user's goal and relevant code flow before acting.
- Write new or modified code comments and docstrings in Korean.
- Keep all product UI text in English, including headings, labels, help text, placeholders, notifications, validation messages, and API errors shown to users. Korean belongs only in source comments and docstrings, not in rendered interface copy.
- Stay read-only for investigation, review, or design-only requests. Ask and wait if implementation intent is unclear; when changes are clearly requested, proceed within scope using reasonable defaults for minor details.

## Execution and Context

- For nontrivial work, establish scope, invariants, acceptance checks, and dependency order before editing. Keep planning proportional to uncertainty and risk; skip separate planning documents for small tasks.
- Use deterministic tools for mechanical edits and generated files, and review their output. Read relevant code and documentation progressively, and inspect actual failure details without hiding errors.
- Lookup routes (open on demand, not a mandatory reading list):
  - `README.md` — architecture overview, setup, and core operational workflows
  - `docs/compose-apps.md` — Compose app management and deployment behavior
  - `docs/proxy-setup.md` — reverse proxy and routing configuration
  - `docs/github-app-setup.md` — GitHub App integration and authentication setup
  - `portal/`, `scripts/`, `docker-compose*.yml` — web portal source, operational scripts, and container stacks

## Subagents

- Handle small, sequential, tightly coupled, or 1–2 turn tasks directly (batching parallel reads/searches rather than spawning subagents).
- Use subagents selectively for bounded, independent work where isolation helps: broad read-only codebase exploration, independent parallel investigation, or implementation with agreed contracts, disjoint owned paths, and clear acceptance checks.
- Do not hardcode specific model names or runtime-specific presets. Use runtime defaults (inherit the current model for implementation and high-risk review; lighter tiers may be used for bounded read-only exploration or simple lookups).
- Send a compact task brief: objective, current snapshot (including relevant uncommitted changes), owned paths/symbols, contracts, exclusions, acceptance criteria, and validation commands. Reuse an existing subagent for closely related follow-ups.
- Ownership and safety:
  - The root agent owns architecture, data integrity, security, compatibility, concurrency, cross-cutting decisions, and final integration.
  - Avoid parallel edits to shared files or coupled code; keep a single owner for shared contracts, migrations, dependency locks, and generated outputs.
  - Use isolated workspaces or worktrees when concurrent edits are needed. Keep concurrency small (default 1–2 subagents unless the user requests more), and prohibit recursive subagent spawning unless explicitly authorized by the root.
  - Subagents must escalate contract conflicts, decision changes, or repeated failures without new evidence instead of guessing or looping.
  - Use an independent, focused review for high-risk changes; do not require review agents for routine edits.

## Verification and Reporting

- Define required checks before implementation. Run focused checks while iterating, then required integration and regression checks on the final integrated snapshot.
- Do not weaken tests, assertions, fixtures, or resource limits merely to obtain a pass.
- The root agent reviews the integrated diff and critical evidence directly, not just subagent summaries. Reuse passing checks only while their tested inputs and environment remain valid, and serialize builds or checks that share output directories.
- Keep updates concise. Completion reports should state actual changes/findings, affected files, material decisions, verification actually run (commands, exit status, and limitations), and unresolved risks. Never report unrun checks as passed.

## Git Workflow

Explicit user instructions about branches, commits, or pushes override these defaults. The root agent owns branch/worktree setup, staging, commits, and pushes unless explicitly delegated.

- **Before editing**:
  - Inspect `git status --short --branch`, `git worktree list`, and recent commits. Preserve all pre-existing uncommitted and staged changes; never overwrite or include them in task commits.
  - Create a descriptive task branch from freshly fetched `origin/devel` (if fetch is unavailable, use local `devel` and report the limitation). Never work directly on `main` or `devel`. Use a dedicated worktree for concurrent editing or when the primary checkout must be preserved.
  - Ensure any related subagent work uses the root's agreed snapshot, including required parent changes.
- **Committing and pushing**:
  - Commit each complete unit with related documentation only after required verification passes. If verification fails or is blocked, do not commit; report the cause.
  - Do not commit or push test code unless the user explicitly requests it.
  - Stage only task-owned changes by explicit path or hunk, and inspect the entire staged diff before committing.
  - Push when the remote and authentication are available (setting upstream for new branches). If pushing fails, preserve the commit and report why.
- **Integrating into `devel` and cleanup**:
  - Once complete and verified, fetch `origin/devel`, integrate the task branch into `devel` with `git merge --ff-only`, and push `devel` rather than leaving completed work only on a task branch.
  - Never create merge commits on `devel` and never rewrite or force-push `main` or `devel`. If branches diverge, rebase only task-owned commits onto the latest `origin/devel`, resolve conflicts, rerun affected checks, then fast-forward.
  - After `devel` push succeeds, switch the retained checkout to `devel`, remove any temporary task worktree, and delete the merged task branch locally and on `origin`. Preserve the primary checkout, user-owned changes, and any unmerged work; if integration or cleanup fails, preserve the work and report the failure.
