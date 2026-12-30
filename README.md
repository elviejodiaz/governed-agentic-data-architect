# Governed Agentic Data Architect

> **Version:** 1.1.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

A policy-enforced AI context layer that generates compliant data engineering
assets. Code targeted at the **current platform** follows the blueprint in
`platform_blueprints/target_edition.md` (Databricks Free Edition).
Enterprise Azure blueprints are kept under `platform_blueprints/reference_azure/`
as **reference architecture** — they inform naming and design thinking but are
not deployable on the target platform.

## How this repository works (tiered context loading)

Every task loads context in this order — never load the whole repo:

1. `config_engine/core_orchestrator.md` — routing rules (read first, always).
2. The row for the task type in the index below — read ONLY those files.
3. On conflict, this README index is the single source of truth; all other
   files (and the `portfolio-architect` assistant skill) defer to it.

## Task-type → files-to-load index (authoritative)

| Task type | Files to load |
| --- | --- |
| Any task (always) | `config_engine/core_orchestrator.md`, `platform_blueprints/target_edition.md` |
| PySpark / Python notebook | `policy_guardrails/asset_nomenclature.md`, `policy_guardrails/programming_python.md`, `platform_blueprints/target_edition.md` |
| SQL DDL | `policy_guardrails/asset_nomenclature.md`, `policy_guardrails/programming_sql.md`, `solution_patterns/ddl_deployment.md` |
| Notebook + DDL (combined) | union of the two rows above |
| DABs / deployment bundle | `policy_guardrails/dabs_conventions.md`, `policy_guardrails/asset_nomenclature.md`, `policy_guardrails/git_workflow.md` |
| Databricks App (Streamlit) | `solution_patterns/app_lineage_streamlit.md`, `policy_guardrails/programming_python.md`, `policy_guardrails/privacy_cleanroom.md` |
| Dashboard / visualization | `policy_guardrails/asset_nomenclature.md`, `prompt_templates/template_dashboard.md` |
| Any task writing to a table | add `solution_patterns/alerting_contract.md` |
| Documentation task | `solution_patterns/asset_documentation.md` |
| Any task before publishing | `policy_guardrails/privacy_cleanroom.md`, `policy_guardrails/testing_validation.md` |

## Repository structure

* `config_engine/` — master context and routing rules (entry point).
* `policy_guardrails/` — coding conventions, naming rules, testing, Git,
  privacy, DABs standards.
* `platform_blueprints/` — `platform_blueprints/target_edition.md` (active platform) and
  `reference_azure/` (enterprise Azure stack, reference only).
* `solution_patterns/` — reusable architectural patterns (DDL deployment,
  alerting contract, app lineage, documentation layouts).
* `prompt_templates/` — tiered task prompt templates (one per task type).
* `run_agent.py` — reference implementation of the generation loop
  (external LLM API + second repository; not run on the target platform).
* `CHANGELOG.md` — versioned history of every guideline file.
* `.github/workflows/` — CI lint (internal links, required sections,
  forbidden terms).
* `ci/` — `ci/forbidden_terms.txt` used by the lint workflow.

## Notes

* Files listed in the index but not yet present are being added in the current
  hardening pass (`CHANGELOG.md` records progress).
* Repository naming: local folder, Git remote and GitHub repo all use
  `governed-agentic-data-architect` — keep this exact spelling for any new
  assets or references.
