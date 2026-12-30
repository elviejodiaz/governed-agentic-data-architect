# Changelog — governed-agentic-data-architect

All notable changes to the repository's context layer. Dates use YYYY-MM-DD.

## 2026-12-29 — Hardening pass 1 (context-layer bootstrap)

### Added (v1.0.0)
* `platform_blueprints/target_edition.md` — target platform blueprint (Free Edition; schema-per-solution topology).
* `policy_guardrails/privacy_cleanroom.md` — public-portfolio privacy policy.
* `policy_guardrails/testing_validation.md` — verification standards and definition of done.
* `policy_guardrails/git_workflow.md` — branch and commit conventions.
* `policy_guardrails/dabs_conventions.md` — DAB conventions.
* `solution_patterns/ddl_deployment.md` — DDL plan/apply engine, type-widening rules, deployment audit log (successor of `schema_ddl.md`).
* `solution_patterns/alerting_contract.md` — canonical telemetry contract (canonical half of `alerting_system.md`).
* `solution_patterns/app_lineage_streamlit.md` — Streamlit lineage app pattern.
* `platform_blueprints/reference_azure/alerting_router_azure.md` — [REFERENCE] Azure event router (Azure half of `alerting_system.md`).
* `prompt_templates/`: `template_notebook.md`, `template_notebook_ddl.md`, `template_sql_ddl.md`, `template_dabs.md`, `template_app.md`, `template_dashboard.md`.
* `CHANGELOG.md`, `ci/forbidden_terms.txt` (PLACEHOLDER list — owner to supply real terms), `.github/workflows/repo_lint.yml`.

### Changed (v1.1.0)
* `README.md` — authoritative task-type → files-to-load index; corrected repository structure; version header.
* `config_engine/core_orchestrator.md` — routing defers to README index; alerting path fixed to `alerting_contract.md`; standard sections.
* `policy_guardrails/asset_nomenclature.md` — schema-per-solution; notebook PascalCase canonical (`nb_` dropped); naming for queries, dashboards, alerts, apps, DABs, Python files.
* `policy_guardrails/programming_python.md` — added §7 Spark Connect/serverless rules; OPTIMIZE demoted to SHOULD with liquid-clustering preference.
* `policy_guardrails/programming_sql.md` — Databricks SQL semantics (SIGNAL/handlers, `CREATE FUNCTION`); added §4 warehouse query scoping.
* `run_agent.py` — reference-architecture banner; context maps aligned to README index (dangling `template_data_factory.txt` removed); output tree → `ddl/` layout; master→main comments; PascalCase test artifact.

### Moved / tagged (v0.9.0)
* `platform_blueprints/reference_azure/{catalog_topology_azure.md, data_factory.md, event_orchestration.md}` — relocated from `platform_blueprints/` and tagged `[REFERENCE]` (not deployable on the target platform).

### Deprecated (v0.9.0 — delete at next commit)
* `solution_patterns/schema_ddl.md` — replaced by `ddl_deployment.md` (deleted).
* `solution_patterns/alerting_system.md` — split into `alerting_contract.md` + `reference_azure/alerting_router_azure.md`.
* `prompt_templates/template_pyspark_notebook.txt`, `prompt_templates/template_sql_ddl.txt` — replaced by `.md` templates.

### Persistence layer (outside the repo)
* `~/.assistant_instructions.md` and the `portfolio-architect` user skill — both point at this repository as the context source of truth.
