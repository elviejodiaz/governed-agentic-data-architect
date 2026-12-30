# Git Workflow & Commit Conventions

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
How changes to this repository are branched, committed, reviewed and merged.

## Scope (when to load)
Any task that changes repository files, prepares a commit, or designs DABs
deployment flows.

## Rules
1. **Branches.** `feature/<kebab-desc>`, `fix/<kebab-desc>`,
`docs/<kebab-desc>`. No environment names and no informal/scratch branch
names.
2. **main only.** `main` is the only long-lived branch; every change lands
via a branch merged into `main`.
3. **Commits.** Conventional commits — `feat:`, `fix:`, `docs:`, `refactor:`,
`chore:` — imperative subject line ≤ 72 characters, one logical change per
commit.
4. **Privacy applies to Git too.** No secrets, forbidden terms or real IDs in
diffs OR commit messages (`privacy_cleanroom.md` rules 1, 5).
5. **Agent gate.** The AI agent MUST NOT commit, push or merge without
explicit user approval; it proposes, the user (or an approved job) executes.
6. **Deprecation flow.** A superseded file gets a redirect stub, then is
deleted in the next commit; content moves to its successor file first.
7. **Naming.** Repository name spelling is exactly
`governed-agentic-data-architect` (folder, remote, GitHub) in every
reference.

## Examples (good and bad)
**Good:** `feature/ddl-engine-audit-log` → commits `feat: add deployment_log audit table pattern` and `docs: update README index`.

**Bad:** branch `feature/Changefromdatabricks` (rule 1); commit "update stuff" (rule 3); a commit message containing a real hostname (rule 4).

## Anti-patterns
* Committing directly to `main`.
* Mixing guideline edits and generated artifacts in one commit.
* Deleting a superseded file before its successor exists (rule 6).

## Related files
* `policy_guardrails/privacy_cleanroom.md`
* `policy_guardrails/dabs_conventions.md`
* `CHANGELOG.md`
