# Master Context & Orchestration Routing Rules

> **Version:** 1.1.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Entry point of the repository context layer: read FIRST, before any user
prompt is parsed, to route each task to exactly the files it needs.

## Scope (when to load)
Every task, always first.

## Rules
1. **Execution hierarchy.** Before parsing any user prompt: (a) resolve
routing here; (b) enforce syntax, optimization and naming rules from
`policy_guardrails/`; (c) apply platform parameters from
`platform_blueprints/target_edition.md`; (d) apply directory and alerting
structures from `solution_patterns/`.
2. **Routing matrix.** The README "Task-type → files-to-load index" is the
ONLY routing matrix. Load exactly the files its row lists — never the whole
repository. No second routing matrix may exist anywhere (including
`run_agent.py`).
3. **Precedence.** Routing conflicts: the README index wins. Platform
conflicts: `platform_blueprints/target_edition.md` wins. Other conflicts:
the file whose Scope covers the case wins; if still unclear, pause and ask
the user.
4. **Ambiguity Rule.** If the user request does not state a target layer
(Bronze, Silver, Gold) and it cannot be inferred from the target object
name, pause execution and ask the user to define the storage layer. Do not
guess.
5. **Dependency Rule.** Any data pipeline script that modifies a table MUST
trigger an alert or logging event defined in
`solution_patterns/alerting_contract.md`, and that file MUST be added to the
load set for such tasks.
6. **Reference architecture.** Files under
`platform_blueprints/reference_azure/` inform design only; generated assets
MUST follow `platform_blueprints/target_edition.md`.

## Examples (good and bad)
**Good:** "Create a Silver customers upsert notebook" → README index row →
load `policy_guardrails/asset_nomenclature.md`, `policy_guardrails/programming_python.md`, `platform_blueprints/target_edition.md`,
plus `solution_patterns/alerting_contract.md` (rule 5).

**Bad:** Reading every folder "to be safe" (rule 2); guessing Bronze
(rule 4); keeping a private copy of the routing matrix in code (rule 2).

## Anti-patterns
* Skipping this file and starting at a guardrail.
* Averaging two conflicting rules instead of applying rule 3 precedence.
* Letting reference-architecture files drive generated defaults (rule 6).

## Related files
* `README.md` (authoritative index)
* `platform_blueprints/target_edition.md`
* `solution_patterns/alerting_contract.md`
* `CHANGELOG.md`
