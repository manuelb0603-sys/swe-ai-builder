# Changelog

One version covers every file in this framework. Tags: `vX.Y.Z`. Bump rules: README, *Versioning and updates*.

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
