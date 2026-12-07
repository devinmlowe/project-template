# project-template

The operator's manual for spinning up a new Devin-fleet project: repo + CI +
Claude Code Project + backlog, from zero to "PM connected, backlog live."

This repo is the distilled pattern from **dustin-simulator** (the reference),
**nova-voice**, and **disk-watchdog** (2026-12-07 sprint). It ships a minimal
skeleton (`.github/workflows/`, `docs/wiki/`, `.env.example`) and a README
that is the actual product. It is documentation + skeleton, not a framework —
don't add tooling here.

Every step below is tagged:

- **[MANUAL]** — web UI / interactive, cannot be scripted.
- **[AUTO]** — one exact command, run it as written.

Replace `<name>` with your repo name throughout.

---

## Phase 0 — Decisions before you type anything

| Decision | Default | Notes |
|---|---|---|
| Cloud project? | Yes | claude.ai Claude Code Project (Phase 5) |
| Test lanes | cloud fast / hardware slow | Anything needing real hardware (Metal, launchd, live devices) stays OUT of CI; excluded lane lives in `perf/` (nova-voice precedent) |
| Bare-metal vs container | Split it | Metal-critical model processes: bare-metal launchd. Protocol/orchestration layer: containerizable. This is a **decision point per project**, not a hard rule |
| Repo visibility | public | Pulls the 2026-12-02 `pull_request_target` event-policy requirement — plan for Phase 3 |
| Local clone path | `~/src/<name>` | **Never** `~/Documents/...` — macOS TCC wall blocks Claude/agents there |

## Phase 1 — Repo skeleton [AUTO]

```bash
gh repo create devinmlowe/<name> --public --clone --remote origin   # SSH remote per gh config
cd <name>            # or clone later at ~/src/<name>
# drop in the skeleton: .github/workflows/, docs/wiki/Home.md, .env.example, .gitignore
git checkout -b chore/seed && git add -A && git commit -m "chore: seed repo from project-template"
git push -u origin chore/seed && gh pr create --fill
gh pr merge --squash --auto
```

Committing the seed PR before rules exist is intentional — required checks can
only be added after their first green runs (Phase 3).

## Phase 2 — Workflows [AUTO, ship with the seed]

Five files under `.github/workflows/` (all included in this template):

| File | Event | Jobs (check names) |
|---|---|---|
| `ci.yml` | push + PR | `test` (add `container` / `release` jobs as the project earns them) |
| `pr-title.yml` | PR | `pr-title` — Conventional Commits gate |
| `pii-guard.yml` | push + PR | `scan` — no hostnames/IPs/tokens/personal emails in committed files |
| `agent-review.yml` | **pull_request_target** | `agent-review` — Claude reviews the diff |
| `wiki-sync.yml` | push to main (docs/wiki) | `wiki` — publishes `docs/wiki/*.md` to the GitHub wiki (needs `WIKI_PAT` secret; **soft-skips with a warning until it's set**) |

Publisher helper: `.github/scripts/wiki-publish.mjs`; agent-review needs
`.github/scripts/agent-review.mjs` + `.github/review-guidelines.md` (all ship
with this skeleton) and the `OPENROUTER_API_KEY` secret.

**Do not skip `agent-review.yml`.** It uses `pull_request_target`, which is
**blocked by default in public repos since GitHub's 2026-12-02 policy**. See
Phase 3 — without the event policy, every PR's agent-review run ends
`startup_failure` with zero jobs and no logs. The fix is the policy, never the
workflow YAML.

Wiki convention: edit `docs/wiki/*.md`, the workflow publishes. No Pages
deploys unless a project genuinely needs one.

## Phase 3 — Protection: ruleset + event policy [AUTO]

Wait until every workflow has at least one **green** run (seed push runs
`ci` + `pii-guard` on main; open a scratch PR to prove `pr-title` /
`agent-review`). Then:

**1. Actions event policy for `pull_request_target`** (required in public
repos post-2026-12-02; `-f` array encoding 422s — use raw JSON):

```bash
gh api -X POST repos/devinmlowe/<name>/actions/policies --input - <<'EOF'
{"name":"agent-review","target":"actions","enforcement":"active",
 "conditions":{"workflow_path":{"include":[".github/workflows/agent-review.yml"],"exclude":[]}},
 "rules":[{"type":"restrict_action_events","parameters":{"allowed_events":["pull_request_target"]}}]}
EOF
```

Scope `workflow_path.include` to the specific workflow — never repo-wide.
Verify: `gh api repos/devinmlowe/<name>/actions/policies`.

**2. Branch ruleset on `main`** — PRs only, no direct pushes, no deletions,
no force-pushes. **Do NOT add required status checks at seed** — a check that
has never gone green can never satisfy the ruleset, and you lock yourself out
of your own merge. Add checks in Phase 6.

```bash
gh api -X POST repos/devinmlowe/<name>/rulesets --input - <<'EOF'
{"name":"main","target":"branch","enforcement":"active",
 "conditions":{"ref_name":{"include":["~DEFAULT_BRANCH"],"exclude":[]}},
 "rules":[{"type":"deletion"},{"type":"non_fast_forward"},
  {"type":"pull_request","parameters":{"allowed_merge_methods":["merge","squash","rebase"],
   "dismiss_stale_reviews_on_push":false,"require_code_owner_review":false,
   "require_last_push_approval":false,"required_approving_review_count":0}}]}
EOF
```

Note: `required_approving_review_count: 0` — the gate is the CI suite +
agent-review, not human approvals.

## Phase 4 — Secrets, variables, env [AUTO + MANUAL]

```bash
# [AUTO] CI secrets — fine to set via gh CLI
gh secret set WIKI_PAT -R devinmlowe/<name>          # wiki-sync PAT
gh secret set OPENROUTER_API_KEY -R devinmlowe/<name> # only if agent-review/CI calls an LLM

# [AUTO] repo variable pinning the reviewer model
gh variable set REVIEW_MODEL -R devinmlowe/<name> --body "anthropic/claude-sonnet-4.6"

# [AUTO] workflow permissions (least privilege)
gh api -X PUT repos/devinmlowe/<name>/actions/permissions/workflow \
  -F default_workflow_permissions=read -F can_approve_pull_request_reviews=false
```

- **[MANUAL] Real endpoints stay OFF GitHub.** Secrets in Actions are fine
  (tokens, API keys), but live endpoints — LAN IPs, hostnames, service URLs —
  live **only** in the gitignored `.env.local` on the mini. LAN IP preferred
  over Tailscale names. `.env.example` carries placeholders; pii-guard
  enforces nothing endpoint-shaped lands in a commit.

## Phase 5 — Claude Code Project [MANUAL — mostly]

- **[MANUAL] Create the project on claude.ai** — New project, give it a short
  description prompt. Then configure **four** surfaces (all web-UI):
  1. **Repo linkage** — connect the GitHub repo as the project repo; add
     related repos (e.g. `dustin-simulator` as the pattern reference).
  2. **Project instructions** — Settings → Memory → Project instructions
     (16,000-char box). Start from
     [`PROJECT-INSTRUCTIONS.template.md`](PROJECT-INSTRUCTIONS.template.md):
     common fleet core is canonical there; append the project's own section.
  3. **Goal field** — "What do you want to work on?" gets the current
     objective (e.g. a burndown queue pointer). Keep it to priorities, not
     instructions — instructions live in Project instructions.
  4. **Local folder access** — grant the cloud project access to the
     `~/src/<name>` folder on the mini.
- **[MANUAL] Remote Control approval card** — the first time the agent opens
  the local workspace folder, an approval card appears. **Press Allow.**
- **[MANUAL] Claude Code trust dialog** — on the first `claude` in a fresh
  clone, the cursor **defaults to "No, exit."** Arrow **Down** to
  "Yes, I trust this folder" and press Enter.
- **[MANUAL] Local clone** — `git clone git@github.com:devinmlowe/<name>.git
  ~/src/<name>`. SSH-only auth, everywhere. Never under `~/Documents`.

## Phase 6 — Backlog + hardening [AUTO]

```bash
# [AUTO] Label taxonomy: area:* + pipeline labels
gh label create area:core -R devinmlowe/<name>; gh label create area:ci -R devinmlowe/<name>
gh label create area:docs -R devinmlowe/<name>; gh label create area:infra -R devinmlowe/<name>
gh label create pipeline -R devinmlowe/<name>; gh label create no-pipeline -R devinmlowe/<name>

# [AUTO] Seed the backlog as Conventional-Commits-titled issues
gh issue create -R devinmlowe/<name> -t "feat: <first capability>" -b "<one-paragraph brief>"

# [AUTO] NOW add required checks to the ruleset (after first green runs)
gh api -X PATCH repos/devinmlowe/<name>/rulesets/<RULESET_ID> --input - <<'EOF'
{"rules":[{"type":"deletion"},{"type":"non_fast_forward"},
 {"type":"pull_request","parameters":{"allowed_merge_methods":["merge","squash","rebase"]}},
 {"type":"required_status_checks","parameters":{"strict_required_status_checks_policy":false,
  "required_status_checks":[{"context":"test"},{"context":"agent-review"},
   {"context":"scan"},{"context":"pr-title"}]}}]}
EOF
```

Drop `{"context":"..."}` entries for checks the project doesn't ship (e.g.
`container`). Reference set from nova-voice ruleset 28959882:
`test, agent-review, container, scan, pr-title`.

## Known gotchas (learned the hard way)

| Gotcha | Symptom | Fix |
|---|---|---|
| `pull_request_target` blocked (2026-12-02 policy) | agent-review runs `startup_failure`, 0 jobs, no logs, can't re-run | Phase 3 event policy via API |
| Release tag push | `could not read Username` (nova-voice run 47913216622) | release job needs `permissions: contents: write` + git auth header built from `GH_TOKEN` (`http.<url>.extraheader` basic auth); see nova-voice `ci.yml` release job for the working pattern |
| Ruleset chicken-and-egg | Required check never green → PRs unmergeable | Add required checks AFTER first green runs, never at seed |
| TCC wall | Claude can't read/write the clone | Clone under `~/src/<name>`, never `~/Documents` |
| Trust dialog | First `claude` in fresh clone exits | Cursor defaults to "No, exit" — arrow Down, Enter |
| Hardware tests in CI | Cloud lane red on perf tests | Keep hardware-only tests in `perf/` and `--ignore=perf` in CI |

## Coordination pattern

From a Claude Code REPL in the local clone:

```
/send-to-project "<Project Name>" <payload>
```

- **1,024-byte payload limit per send** — the session transcript rides along,
  so keep the payload to pointers, not content.
- **No synchronous reply.** Replies land in the web project's sessions.
- Verify delivery: `claude -p --continue "what was the last /send-to-project
  payload you received?"` from the local clone.

## House conventions (fixed)

- SSH-only GitHub auth.
- Conventional Commits, enforced by `pr-title.yml`.
- PII / endpoints never committed (pii-guard enforces).
- Wiki = `docs/wiki/*.md` + wiki-sync workflow; no Pages by default.
- Bot attribution on agent-made commits (Co-Authored-By: the bot identity).
- `~/.claude/` and home-dir `CLAUDE-*.md` files are hands-off for agents.
- Issues carry Conventional-Commits titles; work closes via PR, never
  direct-to-main (the ruleset makes that more than a rule).

## Open decision (flagged, not settled)

`.github/` diffs currently can't pass agent-review on the source repos (the
review script's protected-path regex fails any `.github/` change), so merging
CI changes requires a temporary ruleset drop (nova-voice PR #12 workaround on
2026-12-07). Until Devin picks a fix — e.g. excluding `.github/workflows/`
from the protected regex, or a maintainer-bypass — treat `.github/` changes
as high-friction here. Documented as a decision point, not a rule.
