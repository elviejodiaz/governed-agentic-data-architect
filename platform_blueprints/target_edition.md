# Target Platform Blueprint — Databricks Free Edition

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Defines the platform every generated asset MUST be able to run on: the
current target Databricks edition and its limits. Any pattern that cannot run
here is reference architecture and MUST be labeled as such.

## Scope (when to load)
Load for EVERY task, before writing or reviewing any code, DDL, DABs,
dashboard or app. This file wins over any conflicting platform assumption in
other files.

## Rules
1. **Edition.** The target platform is Databricks Free Edition (serverless
   only). If the edition changes, update this file only — no other file names
   an edition.
2. **Compute.** Notebooks, jobs and pipelines run on serverless compute only.
   There are no classic clusters; code MUST be Spark Connect compatible (no
   RDD APIs, no `spark._jvm`, no `SparkContext`, `dbutils` limited to the
   supported subset).
3. **SQL warehouse.** Exactly one 2X-Small SQL warehouse exists. All SQL
   queries, alerts and dashboard datasets MUST assume a single, small
   warehouse: queries MUST be scoped (partition/date filters, LIMIT for
   exploration) and avoid full-table scans on large sources.
4. **Languages.** Python and SQL only. R and Scala MUST NOT be generated.
5. **Catalog topology.** One workspace, one metastore, one catalog (the
   workspace default). Each solution MUST get exactly one schema named after
   the solution in snake_case (e.g. `ddl_engine`, `lineage_viz`). Medallion
   layers are expressed by the table prefixes defined in
   `policy_guardrails/asset_nomenclature.md` (`brz_`, `slv_`, `gld_`), not by
   separate schemas. A solution MAY split into layer-prefixed schemas
   (`brz_<solution>`, `slv_<solution>`, ...) only when it exceeds 10 tables
   in one layer. Environment separation (dev/qa/prd) MUST NOT be modeled in
   the catalog topology; if needed, it belongs in DAB deployment targets
   (`policy_guardrails/dabs_conventions.md`).
6. **Synthetic data.** Demo and sample data MUST come from the public
   `samples` catalog (e.g. `samples.tpch.orders`, `samples.nyctaxi.trips`) or
   from explicitly generated synthetic data. Real/production data MUST NOT be
   referenced.
7. **Jobs.** Lakeflow Jobs on serverless compute, max 5 concurrent tasks per
   job run. Job task graphs MUST NOT require more than 5 simultaneous tasks.
8. **Pipelines.** Lakeflow Spark Declarative Pipelines on serverless compute;
   one active pipeline per pipeline type.
9. **Dashboards.** AI/BI dashboards; datasets query the single SQL warehouse
   (rule 3 limits apply).
10. **Apps.** Max 3 Databricks Apps, each auto-stops after 24h. App code
    MUST tolerate cold starts and MUST NOT assume a persistent process.
11. **Governance limits.** No account console, no account-level APIs, no
    service principals, no SSO/SCIM. Code MUST NOT depend on account-level
    features.
12. **Reference architecture.** Any design requiring features outside rules
    1–11 (multi-catalog environment isolation, external event routers,
    service-principal deployments, classic clusters) MUST be placed under
    `platform_blueprints/reference_azure/` or tagged `reference` in the file
    header, and MUST NOT be used as the default for generated assets.

## Examples (good and bad)
**Good:** `spark.read.table("ddl_engine.slv_customers_master")` with a
widget-driven `processing_date` filter, run on serverless; a dashboard
dataset with `WHERE order_date >= :start_date` against `samples.tpch.orders`.

**Bad:** `spark.sparkContext.parallelize(...)` (rule 2); a job DAG with 8
parallel tasks (rule 7); a notebook writing to `prod_catalog.slv_orders`
(rules 5, 12); a Scala `%scala` cell (rule 4).

## Anti-patterns
* Assuming classic-cluster APIs (RDDs, `sc`, JVM access) — serverless will
  reject them.
* Unbounded `SELECT *` exploration on the 2X-Small warehouse.
* Hardcoding any assumption of a second catalog or environment separation.
* Generating an app that polls continuously (24h auto-stop kills it).

## Related files
* `policy_guardrails/asset_nomenclature.md` (object naming)
* `policy_guardrails/programming_python.md` (Spark Connect rules)
* `platform_blueprints/reference_azure/` (enterprise stack, reference only)
* `CHANGELOG.md`
