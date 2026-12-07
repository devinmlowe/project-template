# <Project Name> — Project Instructions

> Paste into the Claude Code web project: Settings → Memory → Project
> instructions (16,000-char box). This template holds the common fleet core;
> append the project's own sections under "What this is" and after.

## What this is
<One paragraph: what the project does, the platform, the goal.>

## Development flow (fixed)
- Work in issues: Conventional-Commits-style titles (`feat(scope): ...`,
  `fix(scope): ...`, `perf/infra/docs`). Close work via PRs; never push to
  main directly (branch ruleset enforces).
- Every PR passes: test, pr-title, scan, agent-review. If agent-review fails
  with `startup_failure`, the repo's explicit Actions event policy for
  `pull_request_target` is missing (GitHub 2026-12-02 policy) — fix the
  policy, don't chase the workflow code.
- Reviewer model is pinned via the `REVIEW_MODEL` repo variable. Don't change
  it without asking Devin.
- pii-guard must pass: never commit hostnames, IPs, tokens, or personal
  emails. Real endpoints live only in the gitignored `.env.local` on the Mac
  (LAN IP preferred over Tailscale names).
- GitHub auth is SSH-only, everywhere.
- Wiki: edit `docs/wiki/*.md`; the wiki-sync workflow publishes to the GitHub
  wiki. No Pages deploys.

## Coordination
- Devin's Hermes fleet (Atlas is the orchestrator) runs the surrounding
  automation and sends status updates via `/send-to-project`. Replies land in
  this project's sessions.
- Cross-repo requests are normal — when another repo copies a pattern from
  here, prefer documenting the pattern over special-casing.
- Any destructive or account-level change (repo visibility, secrets rotation,
  ruleset deletion) requires Devin's explicit approval first.

## On the Mac (Remote Control lane)
- Never modify `~/.claude/` or any `CLAUDE-*.md` in the home directory.
- Local clones live under `~/src/<repo-name>` (not `~/Documents/git` — that
  path is TCC-restricted).
- When opening a fresh clone, the trust dialog defaults to "No, exit" — trust
  must be selected explicitly.

---
## Project-specific (append per project)

### Architecture (fixed decisions — do not relitigate)
<e.g. nova-voice: Metal-critical model processes bare-metal launchd,
protocol layer containerizable. Or: deliberately tiny, resist scope creep.>

### Test lanes
<Cloud fast lane vs hardware/slow lane — what runs in CI, what never does.>

### Known noise
<e.g. dustin-simulator: `retro-note: dispatch` spam issues are pipeline
artifacts, not triage targets.>

### Backlog
<Numbered priority queue with gates.>

### Production infrastructure (read-only)
<Names of live services on the mini the agent may read status of but never
restart or reconfigure without explicit approval.>
