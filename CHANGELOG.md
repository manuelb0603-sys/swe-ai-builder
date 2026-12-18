# Changelog

One version covers every file in this framework. Tags: `vX.Y.Z`. Bump rules: README, *Versioning and updates*.

## 1.3.0 — 2026-12-17
- New companion file **`Repo Standard Copilot.md`** (skill `repo-standard`), harvested from practices proven in real projects:
  - three layers (framework, personal user-level settings, project `AGENTS.md`); agent memory keeps state only
  - layout, `AGENTS.md` section order, gitignored `private/` folder (one name for every repo)
  - **prioritized change list:** priority P1/P2/P3 and size XS–L per item, "work the top item" and "quick wins" rules, Done with real size, Framework proposals section, one cross-repo queue
  - `private/STATUS.md` for status and handoff between agents and tools
  - branch flow by repo kind (apps: feature → dev → main; scripts, libraries, docs: feature → main), branch names, PR template, reviewer agent per PR, stacked PRs with merge commits, public copies of private repos
  - worktrees per branch; delegated builds with lead/developer/QA/reviewer roles, `.tasks/<id>` folders with nested worktrees, short briefs and reports, model tier per task, waves of about 4 agents, WIP commits, second-tool queue
  - LLM ops baseline (one model package, model per step from config, spend guard, traces, untrusted input, evals) and testing, demo, secrets and public-repo baselines
  - templates: change list, status file, `.gitignore`, PR template, secret scan
- Builder Phase 0 checks the repo against the Repo Standard checklist (scaffold a new repo; file an existing repo's gaps as prioritized one-offs). Appendix C points at it.

## 1.2.0 — 2026-12-17
- Versioning: one framework version in each file's `version:` line, this changelog and git tags; major/minor/patch rules.
- Upstream loop: copies in projects are read-only; general practices found in a project go under *Framework proposals* in its private change list, project-specific ones in its `AGENTS.md` (builder: *What to hold to throughout*).
- Downstream loop: each project records the version it copied and syncs with one small branch when next worked on; security fixes everywhere right away.
- User-level skill install for Claude Code, so projects need fewer copies.

## 1.1.0 — 2026-11-05 (PR #2)
- Nine practice rules folded in from a real build: app-only checks, real-output review, solo release flow through `dev`, after-release changes, and others. The files' `version:` line wasn't bumped at the time and still read 1.0.

## 1.0.0 — 2026-10 (initial commit, PR #1)
- SWE AI Builder workflow guide and agent instructions.
- System Review workflow as a separate skill, with hooks from the builder.
