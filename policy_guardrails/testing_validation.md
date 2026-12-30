# Testing & Validation Standards

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Defines how generated assets are verified before delivery and what "done"
means for this repository.

## Scope (when to load)
Before delivering or publishing any generated asset (README index row "Any
task before publishing").

## Rules
1. **End-to-end run.** Every notebook, pipeline or script MUST run to
completion on serverless (or the single SQL warehouse) against `samples` or
synthetic data before it is delivered.
2. **Post-write assertions.** After each table write, the asset MUST assert:
row count > 0 for full loads, primary-key uniqueness, and null rates below
stated thresholds on critical columns. Assertion failures MUST raise, not
log-and-continue.
3. **DDL verification.** DDL follows the plan→apply flow and MUST verify a
`deployment_log` row exists for every applied object
(`solution_patterns/ddl_deployment.md` rules 3, 4, 8).
4. **Unit tests.** Pure-Python helpers (non-Spark functions) get pytest
tests under `tests/`, runnable as a job task or locally. Spark
transformations are validated by assertion queries (rule 2), not unit
tests.
5. **Policy self-review.** Before delivery: check asset names
(`policy_guardrails/asset_nomenclature.md`), code rules (`policy_guardrails/programming_python.md` /
`policy_guardrails/programming_sql.md`), and platform limits (`platform_blueprints/target_edition.md`). Every
violated rule is fixed, or explicitly flagged to the user.
6. **Privacy scan.** Apply `policy_guardrails/privacy_cleanroom.md` rules 1–6 to every
deliverable before publishing.
7. **Definition of done.** An asset is done when: it runs clean end-to-end
(rule 1), assertions pass (rule 2), audit rows exist where applicable
(rule 3), self-review passes or deviations are flagged (rule 5), privacy
is clean (rule 6), docs are updated if behavior changed, and a CHANGELOG
entry exists.

## Examples (good and bad)
**Good:** a notebook that writes `slv_customers_master`, then asserts
`count > 0`, `countDistinct(customer_id) == count(*)`, and null rate on
`customer_name` < 1%, raising on failure.

**Bad:** "It ran without errors" delivered without assertions (rule 2);
validation against real/production data (rule 1); a DDL apply with no
`deployment_log` check (rule 3).

## Anti-patterns
* Log-and-continue on failed assertions.
* Unit-testing Spark logic by collecting to pandas.
* Declaring done without a CHANGELOG entry.

## Related files
* `solution_patterns/ddl_deployment.md` (plan/apply, audit log)
* `policy_guardrails/privacy_cleanroom.md`
* `platform_blueprints/target_edition.md`
* `CHANGELOG.md`
