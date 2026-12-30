# Declarative Automation Bundle (DAB) Conventions

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
How deployment bundles are structured, named, parameterized and deployed on
the target platform.

## Scope (when to load)
DAB tasks (README index row "DABs / deployment bundle") and any deployment
design work.

## Rules
1. **One bundle per deployment scope.** Kebab-case name (e.g.
`portfolio-deployment`), stored under `dabs/<name>/` in the repo.
2. **Resource naming.** Resources follow `policy_guardrails/asset_nomenclature.md`: jobs
UPPERCASE-KEBAB, dashboards `dash_`, pipelines per platform naming; resource
keys in the bundle are lowercase snake_case.
3. **Parameterization.** Solution names, schemas and table names MUST be
bundle variables (e.g. `var.solution_schema`) with defaults — never
hardcoded in resource definitions.
4. **Single target.** One `default` target; no dev/qa/prd targets
(environment separation is out of scope — `platform_blueprints/target_edition.md` rule 5).
5. **No secrets in bundles.** Placeholders and variables only
(`privacy_cleanroom.md` rule 5).
6. **Concurrency.** Bundled job task graphs MUST NOT require more than 5
simultaneous tasks (`platform_blueprints/target_edition.md` rule 7).
7. **Validate, then deploy.** `bundle validate` MUST pass before every
`bundle deploy`; deploys run from the bundle's Git folder.
8. **Solution isolation.** Each solution's bundle contains only its own
resources — no cross-solution bundles.

## Examples (good and bad)
**Good:** `dabs/portfolio-deployment/` with a job task chain of 3 steps,
schema referenced as `${var.solution_schema}`.

**Bad:** a bundle with `dev` and `prod` targets (rule 4); a hardcoded table name in a job task (rule 3); a 6-parallel-task DAG (rule 6).

## Anti-patterns
* A mega-bundle covering every solution (rule 8).
* Deploying without validate (rule 7).
* Environment-conditional logic inside resource definitions.

## Related files
* `policy_guardrails/asset_nomenclature.md`
* `policy_guardrails/git_workflow.md`
* `platform_blueprints/target_edition.md`
* `CHANGELOG.md`
