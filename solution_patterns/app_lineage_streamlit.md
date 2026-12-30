# Databricks App (Streamlit) Lineage Visualization Pattern

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Pattern for the portfolio's lineage visualization Databricks App: naming,
data flow, cold-start behavior and platform limits.

## Scope (when to load)
Databricks App tasks (README index row "Databricks App (Streamlit)") and any
lineage-visualization design work.

## Rules
1. **Naming.** App name `app-lineage-viz` (kebab-case, `app-` prefix —
`policy_guardrails/asset_nomenclature.md` §3); the app's solution schema is `lineage_viz`.
2. **Data source.** The app reads a curated lineage table in its solution
schema (e.g. `lineage_viz.lineage_edges`), built by the DDL engine from its
`deployment_log` audit trail and table metadata. Never render by scanning
system lineage tables live at request time.
3. **Cold-start tolerance.** Apps auto-stop after 24h (`platform_blueprints/target_edition.md`
rule 10): initialize lazily, cache reads (`@st.cache_data`), and never rely
on background threads, polling loops or schedulers.
4. **Scoped queries.** Every data access filters by solution/schema and uses
bounded result sets (`platform_blueprints/target_edition.md` rules 3, 5).
5. **Synthetic data only.** Lineage data is generated from portfolio
solutions on `samples`-derived data — no real sources (`policy_guardrails/privacy_cleanroom.md`
rule 4).
6. **App budget.** Max 3 apps per account (`platform_blueprints/target_edition.md` rule 10); one
app covers one visualization scope — do not create per-view apps.
7. **Configuration.** Schema/table names via environment variables; no
secrets, no real hostnames in app code.
8. **Structure.** `<app.py>` entrypoint, optional `pages/` for multi-page,
pinned dependencies in the app's requirements file.

## Examples (good and bad)
**Good:** `st.graphviz_chart` or an edges DataFrame rendered from
`lineage_viz.lineage_edges` filtered to one solution, cached per session.

**Bad:** a `while True` refresh loop (rule 3); querying `system.access`
lineage tables on every render (rule 2); a second app for "table view"
(rule 6).

## Anti-patterns
* Long-running state in memory (auto-stop loses it).
* Building lineage by crawling information_schema per request.
* Hardcoding the schema name in queries (rule 7).

## Related files
* `solution_patterns/ddl_deployment.md` (deployment_log — lineage source)
* `policy_guardrails/programming_python.md`
* `platform_blueprints/target_edition.md`
* `CHANGELOG.md`
