---
name: repo-standard
description: One structure for every repo that uses the SWE AI Builder: layout, AGENTS.md sections, a private folder with a prioritized change list and a status file, branches and PRs, worktrees and delegated agent builds with handoffs, LLM ops, testing and security baselines. Scaffolds a new repo or lists an existing repo's gaps as prioritized one-offs. Companion to swe-ai-builder and system-review. Works in Claude Code, GitHub Copilot (VS Code agent mode), and OpenAI Codex.
version: 1.3.0 (2026-12-17)
---

# Repo Standard: one shape for every project

## PART 1 — FOR YOU (2-minute read)

Every project looks and works the same way, so any agent (or you, months later) finds things in the same place and
picks up work where it stopped, without re-reading another project's history.

**Three layers. Each rule lives in exactly one:**

| Layer | Where | Holds |
|---|---|---|
| **Framework** | This file (copied into each repo, or installed once as a skill) | Everything below: same for every repo |
| **Personal** | Your user-level agent settings (Claude Code: `~/.claude/CLAUDE.md`) | How *you* like to work in any project: reply style, how you check work, model and cost limits |
| **Project** | The repo's `AGENTS.md` | Its commands, modules, data rules, and any exception to this file (with the reason) |

Agent memory keeps only live state (what's in flight, dates), never rules.

**Picking work from the queue:** every item in a project's change list has a **priority** and a **size**. Say
"work the top item" for the most important ready item, or "pick off quick wins" for the small ready ones.

### The checklist (new repo: scaffold all of it; existing repo: each missing line becomes a one-off)
- [ ] `README.md` for a stranger: what it is, setup, run, test, config keys
- [ ] `AGENTS.md` in the standard section order (§2), with the principles block; `CLAUDE.md` = `@AGENTS.md`;
      `.github/copilot-instructions.md` carries the principles block
- [ ] Framework copies with their `version:` line (`docs/swe-ai-builder.md`, `docs/system-review.md`,
      `docs/repo-standard.md`), or the skills installed at user level
- [ ] `private/` gitignored, with `change-list.md` (§3) and `STATUS.md` (§4)
- [ ] `.gitignore` baseline (Appendix B); `.env.example` listing every key with no values
- [ ] Branch flow chosen (§5) and written in `AGENTS.md`; `.github/pull_request_template.md` (Appendix C)
- [ ] CI: unit tests with fakes on every PR (no network, keys or private files); secret scan (Appendix D)
- [ ] LLM features: `evals/*.jsonl` per step, model IDs from config, a spend guard (§7)
- [ ] Anything shipped or public: the public checklist (§8)

---

## PART 2 — FOR THE AGENT

### When to use this file
- **New repo:** scaffold every checklist line, then hand over to the builder's Phase 0.
- **Existing repo, first time:** read-only check against the checklist; file each gap as a one-off in the change
  list (priority and size set, §3). Don't fix gaps in the same step unless the owner says so.
- **Every session start:** read `private/STATUS.md`, then the change list's Queue. Say in one line what's in flight
  and what's next.
- **Framework version:** if this copy's `version:` is older than the framework's latest release, say so once and
  offer a sync branch (README: *Versioning and updates*). Never edit this copy in place.

### §1. Layout
```
README.md  AGENTS.md  CLAUDE.md  .gitignore  .env.example
.github/   copilot-instructions.md  pull_request_template.md  workflows/ci.yml
docs/      swe-ai-builder.md  system-review.md  repo-standard.md     framework copies (read-only)
           brief.md decision.md rules.md llm-contracts.md review.md ownership.md   first feature's phase docs
           <slice>/  brief.md decision.md rules.md llm-contracts.md review.md tasks.md   one folder per later slice
src/       code; LLM adapters, prompts and output checks in one package (src/<pkg>/llm/)
tests/     unit tests with fakes; no network, keys or private files
evals/     <step>.jsonl labeled examples per LLM step (public-safe only)
scripts/   e2e check, replays, task tooling
config/    tracked, non-secret settings; *.example for anything a user edits
private/   gitignored: change-list.md  STATUS.md  reviews/  evals/ (private cases)  personal data
data/      gitignored: databases, run archives, demo home
```
Language-specific layouts (`Scripts/`, `app/`) are fine: say so in `AGENTS.md` Architecture.

### §2. `AGENTS.md` section order
1. **Status** — one line: active, parked, or maintenance; points at `private/STATUS.md`.
2. **Principles** — the LLM feature principles block (builder, Appendix G).
3. **Boundaries** — hard rules: what data the app may touch, what never leaves the machine, external actions.
4. **Commands** — install, test, evals, e2e, run, demo. Exact lines.
5. **Architecture** — modules and sources of truth, briefly.
6. **Workflow** — branch flow (§5), private folder, framework version.
7. **Reviews** — "For a system review, follow docs/system-review.md."
8. **Project exceptions** — any rule here that differs from this file, and why.

### §3. Change list and priorities (`private/change-list.md`)
Queued work that isn't started. Private, so every session reads it from the main checkout and it never enters git
history. Template: Appendix A.

**One table, the Queue, sorted by priority then size.** Each row: id, item, type, priority, size, ready, branch.
Details for each item (the prompt to run it, evidence, file:line) go in a section below the table.

| Field | Values |
|---|---|
| **Type** | `one-off` (one prompt, one branch, one PR) · `slice` (follows the builder phases, own worktree and `docs/<slice>/`) · `decision` (the owner's call, no code) · `check` (a dated keep-or-stop or review) |
| **Priority** | **P1** now: broken, wrong data, security, or blocks other work · **P2** next: planned value · **P3** later: nice to have, ideas |
| **Size** | **XS** under 15 min · **S** under 1 h · **M** half a day to a day · **L** several days (slice) |
| **Ready** | `yes`, or `blocked: <id or reason>` |

**Rules:**
- The agent proposes priority and size when it files an item, in one line with the reason; the owner can change
  either. Never raise an item's priority without saying so.
- **"Work the top item"** = the first ready row (lowest P, then smallest size). **"Quick wins"** = ready XS and S
  rows, P1 first. Several quick wins can share one branch only if they touch the same area; otherwise one branch each.
- A finding from a review, a test failure or the owner becomes a row the same day; nothing lives only in chat.
- Done items move to **Done** with the PR, the merge commit and the real size, so size estimates get calibrated.
- Keep-or-stop checks are `check` rows with their date.
- **Framework proposals:** a separate section for practices that would hold in any repo (README: *Versioning and
  updates*). Project-specific rules go in `AGENTS.md`.
- Work that spans repos goes in one cross-repo queue the owner names (one place, not one per repo), with a pointer
  line in each affected project.

### §4. Status and handoff (`private/STATUS.md`)
The state any agent or tool needs to resume, so it doesn't live only in one tool's memory. Update it after every
gate, merge, dispatch, QA verdict and before stopping. Template: Appendix A.
- **Now:** branch, phase or task, last commit, what's running.
- **Next:** ordered steps.
- **Waiting on the owner:** decisions and merges, each one line.
- **Takeover log:** when another tool continued the work, what it did; the returning agent reads it first and
  re-checks anything the other tool passed.

### §5. Git, branches and PRs
- **Flow, picked per repo and written in `AGENTS.md`:**
  - **Apps with users or a deploy:** feature → `dev` (end-to-end check of all merged features) → release PR to
    `main` (stable). Never commit directly on `dev` or `main`.
  - **Scripts, libraries, pipelines, docs:** feature → `main`.
- **Branch names:** `new_feature_<name>`, `bugfix_<name>`, `chore_<name>` (tooling, docs, syncs),
  `integration/<name>` (combining stacked slices), task branches `<branch>--<task-id>`. Names are neutral: nothing
  personal in branch names, commit messages or PR text (personal details live only in `private/`).
- **PRs:** a specific title and a body listing what a reviewer will find (modules, rules, UI, config, evals and test
  counts, docs). Release PRs too. Template: Appendix C.
- **Review:** a separate reviewer agent reads every agent-built PR's diff (correctness, regressions), besides QA
  against the spec. The owner merges; agents never merge to `dev` or `main`.
- **Stacks:** a branch may build on an unmerged one; its PR targets that branch. A stack merges in order with
  merge commits (no squash or rebase), so later branches stay in line.
- **Private repo with sensitive history:** never flip it public; publish a separate public copy made from one fresh
  commit with private values removed.

### §6. Worktrees and delegated builds
- **One worktree per branch:** `.claude/worktrees/<branch>` (gitignored). The main checkout stays on its default
  branch; `private/` edits go to the main checkout's copy, which is the source of truth.
- **Roles:**

| Role | Does | Never |
|---|---|---|
| Lead (the session that opened the slice) | Phases and gates, splits Build into tasks, writes each task brief, merges tasks after QA PASS, runs the full suite, opens the PR, brings the owner only their calls | Hands a gate decision to another agent |
| Developer | One task, tests first, in its task folder, commits on its task branch | Touches files outside its owned list, reads `private/` or `.env`, pushes or merges |
| QA | Reviews the task diff against the brief, runs the tests itself, adds missing tests, writes PASS or FIX | Changes product code; passes a claim it couldn't reproduce |
| Reviewer | Reads the finished branch diff for bugs (§5) | Fixes code itself |

- **Task folders:** `<slice worktree>/.tasks/<id>/` (gitignored) with `TASK.md` (brief, owner, model, branch,
  status, agent ids), `LOG.md`, `QA.md` (append-only rounds), `DONE.md`, and `code/`: a nested git worktree on
  `<slice>--<id>`. Each task has its own branch, so parallel agents never run each other's half-written code.
  The committed record is `docs/<slice>/tasks.md` (task, owner, model, QA rounds, merge commit).
- **Briefs and reports:** each agent gets a self-contained brief of 15–25 lines (folder, branch, spec path,
  decisions, owned files, tests to write first), not the whole conversation. Reports come back in 25 lines or fewer:
  verdict, counts, findings, decisions needed.
- **Context:** an agent keeps its task until it's merged; QA rounds go back to the same agent. Past a large context,
  start a fresh agent from TASK/LOG/QA and the task branch.
- **Model per task:** the smallest model that does the job. Small and fast for mechanical work (renames, fixtures,
  docs sync, re-runs); mid-size for specified builds and routine reviews; the strongest for design, migrations,
  security, and QA of risky areas. Anything handling secrets, auth, outbound URLs or the rules core stays with the
  strongest tier and is never handed to a second tool.
- **Waves and limits:** at most about 4 agents at once; don't start a new wave until the current one reports.
  Agents commit work in progress to their task branch at each milestone, so a usage limit or crash loses nothing;
  after a stop, resume from the task branch.
- **A second agent tool** (another vendor's IDE agent) works from a queue file in the repo that the owner points it
  at; the lead never drives another tool through undocumented local APIs. Its work gets the same QA.

### §7. LLM ops baseline
- The principles block, phase docs and evals from the builder apply to every LLM step.
- **One package** for model access (`llm/`: backends, prompts, steps, output checks); every model call goes through
  one client.
- **Model per step from config:** provider, model and options per step, with a backup where a step matters. Model
  IDs and keys never in source.
- **Spend guard** on paid APIs: check each call's worst-case cost against a per-run and per-day budget before the
  call, record every billed call in a ledger, fail closed if the ledger can't be read. Tests never make paid or
  network calls (inject fakes).
- **Traces:** every LLM call logs step, model, latency, tokens or cost, check results and retries.
- **Untrusted input** (pages, posts, emails, uploads, visitor questions) is wrapped and labeled as data before any
  model sees it; tool or action classes are allow-listed in code.
- **Evals:** `evals/<step>.jsonl`; evals that need a local model or sign-in run locally, unit tests run in CI.
  After a prompt or rule change, run the step on about 10 real inputs, read every output, and bring the owner only
  the calls that are theirs.

### §8. Testing, demo, security
- **Tests:** unit tests with fakes on every PR (CI); an end-to-end check before each release; every bug or complaint
  becomes a test or an eval case.
- **Checking the work:** ask the owner once how they check (commands or the app). If the app, the agent runs every
  test and eval, reports real output in plain words, and gives a preview (link and what to try) at each gate.
- **Demo:** the same app and code on its own data home with made-up data; no demo-only code paths.
- **Secrets:** `.env` gitignored, `.env.example` tracked; a secret scan in CI (Appendix D); never log secrets.
- **Anything shipped (images, packages):** a check that no private file or personal value is inside.
- **Public repo checklist:** license; README for strangers; demo or synthetic data only; history checked for
  secrets and personal values before the first push; secret scan on.
- **Shared UI and LLM ops code** (one UI kit, one trace schema, one eval runner) are separate cross-repo items,
  decided once and then referenced here.

---

## APPENDIX A — Templates for `private/`

**`private/change-list.md`**
```markdown
# Change list (private, not tracked)
Queued work. Priority: P1 now · P2 next · P3 later. Size: XS <15 min · S <1 h · M ≤1 day · L slice.
"Work the top item" = first ready row. "Quick wins" = ready XS/S rows, P1 first.

## Queue
| # | Item | Type | P | Size | Ready | Branch |
|---|---|---|---|---|---|---|
| 1 | Example: range with one shared "k" fails the evidence check | one-off | P1 | S | yes | `bugfix_range-suffix` |

## Details
### 1. <item>
Prompt: "<self-contained prompt an agent can run>"
Evidence: <file:line, date, example>

## Decisions for the owner

## Framework proposals
- (<date>, <source>) <rule> — <why>

## Done
- #<n> <item>: PR #<pr> (<merge commit>), real size <S/M/…>, <date>
```

**`private/STATUS.md`**
```markdown
# Status
Updated: <date time> by <agent/tool>
## Now
## Next
## Waiting on the owner
## Takeover log
```

## APPENDIX B — `.gitignore` baseline
```
.env
.env.*
!.env.example
private/
data/
.claude/worktrees/
.claude/settings.local.json
.tasks/
__pycache__/
node_modules/
.venv/
.DS_Store
```

## APPENDIX C — `.github/pull_request_template.md`
```markdown
<!-- Title: say what changed, specifically. No personal details anywhere in this PR. -->
## What changed and why

## What reviewers will find
- Modules / rules:
- UI / CLI / config:
- Tests and evals (counts):
- Docs:

## How it was checked
- [ ] Unit tests (count):
- [ ] Evals (scores), or "no LLM change":
- [ ] End-to-end / preview:

## Owner calls made in this PR
```

## APPENDIX D — Secret scan in CI (GitHub Actions)
```yaml
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: gitleaks/gitleaks-action@v2
        env: { GITHUB_TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
```
The action is free for personal accounts; organization accounts need a `GITLEAKS_LICENSE` secret. Also worth running locally (`gitleaks detect`) before the first push of any repo that goes public.

## BEFORE EVERY SESSION (the short version)
Read `private/STATUS.md` and the Queue · say what's in flight and next · file every new finding as a row with P and
size · update STATUS after each gate, merge or dispatch · never edit framework copies; propose upstream.
