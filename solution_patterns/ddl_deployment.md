# DDL Deployment Pattern — Database-as-Code with Plan/Apply

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Defines how DDL is organized, deployed, evolved and audited on the target
platform. Replaces `<schema_ddl.md>` (v1.0 carried the directory layout only).

## Scope (when to load)
SQL DDL tasks (README index row "SQL DDL") and any DDL-engine design work.

## Rules
1. **One object per file.** Every state change is an isolated, deployable
artifact; consolidating unrelated objects is forbidden. All definitions
MUST be idempotent (`CREATE OR REPLACE` or `IF NOT EXISTS`).
2. **Directory layout.** DDL for a solution lives under `ddl/<solution>/`:
`security/` (credentials, roles), `schemas/` (`sch_*.sql`), `tables/`
(`tbl_*.sql`), `views/` (`vw_*.sql`), `functions/scalar_valued/` and
`functions/table_valued/` (`fn_*.sql`), `stored_procedures/` (`sp_*.sql`).
3. **Plan phase.** Before any change: resolve existing objects and
dependencies (DESCRIBE/SHOW), produce an ordered execution list
(security → schemas → tables → views → functions → stored procedures) and
show it to the user. The plan makes no changes.
4. **Apply phase.** Execute exactly the approved plan, in dependency order.
Apply MUST NOT run without a successful, approved plan.
5. **Destructive guard.** DROP, TRUNCATE or any data-losing change requires
explicit user approval. Generated scripts MUST default to additive changes;
rollback = drop objects created by the current apply.
6. **Type evolution (widening).** Widening changes (e.g. INT → BIGINT) MAY be
applied with ALTER. Narrowing or type-family changes MUST NOT be applied
inline: add a new column, backfill, switch the read path, deprecate the old
column — every step recorded in the deployment log.
7. **Explicit metadata.** Every table declares explicit type lengths,
nullability, and footer configuration (`USING DELTA`, clustering or
partitioning). TVFs declare explicit output column signatures; scalar
functions declare determinism where the engine supports it.
8. **Audit log.** Every apply writes one row per object to
`<solution_schema>.deployment_log`: object_name, object_type, action,
version, file_checksum, applied_at, status, applied_by.
9. **Platform constraints.** Deployment runs on the single 2X-Small SQL
warehouse or serverless compute; demo data comes from the `samples` catalog
or synthetic sources (`platform_blueprints/target_edition.md` rules 3, 6).

## Examples (good and bad)
**Good:** a plan listing `sch_sales_demo` → `tbl_slv_customers` →
`vw_gld_monthly_sales` in dependency order; user approves; apply writes
three `deployment_log` rows.

**Bad:** `DROP TABLE` inside an idempotent deploy script (rule 5); narrowing
a column with a single ALTER (rule 6); two tables in one file (rule 1);
applying without showing the plan (rule 4).

## Anti-patterns
* Delete-and-recreate to "change" a column (rules 5–6).
* Skipping the audit log (rule 8).
* Environment-specific DDL files (target_edition rule 5).

## Related files
* `policy_guardrails/programming_sql.md`
* `policy_guardrails/asset_nomenclature.md`
* `platform_blueprints/target_edition.md`
* `CHANGELOG.md`
