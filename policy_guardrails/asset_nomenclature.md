# Enterprise Data Platform Naming & Nomenclature Standards

> **Version:** 1.1.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Single source of truth for naming every asset, file and documentation
artifact the context layer produces.

## Scope (when to load)
Load for any task that creates, names, renames or documents an asset:
notebooks, DDL, DABs, dashboards, apps, jobs, docs.

## Rules

### 1. Medallion Storage Layer Namespaces
All relational tables must follow the lower_snake_case pattern utilizing specific layer prefixes. Schemas are NOT layer-prefixed: one schema per solution, named in snake_case (see `platform_blueprints/target_edition.md` rule 5):
- **Bronze (Ingestion):** `brz_[source_system]_[entity_name]` (e.g., `brz_sap_billing_items`)
- **Silver (Conformed):** `slv_[business_domain]_[entity_name]` (e.g., `slv_customers_master`)
- **Gold (Reporting):** `gld_[mart_name]_[fact_or_dim]_[entity]` (e.g., `gld_finance_fct_monthly_pnl`, `gld_sales_dim_stores`)

### 2. Microsoft Fabric & Azure Data Factory Components
- **Data Pipelines:** `pl_[source]_to_[sink]_[domain]` using snake_case (e.g., `pl_blob_to_lakehouse_inventory`).
- **Trigger Mechanisms:** `trig_[pipeline_name]_[schedule_type]` (e.g., `trig_pl_blob_to_lakehouse_inventory_daily`).

### 3. Databricks Asset Paradigms
- **Notebooks:** PascalCase indicating action and layer (e.g., `IngestBillingToBronze`, `TransformCustomersSilver`). This is the canonical rule — the historical `nb_` prefix is dropped (wiki docs keep `doc_nb_`).
- **Workflows / Jobs:** UPPERCASE-KEBAB-CASE containing the run frequency, without an environment prefix (e.g., `DAILY-FINANCIAL-INGESTION`).
- **Queries:** `qry_[description]` in snake_case (e.g., `qry_monthly_revenue_by_region`).
- **Dashboards:** `dash_[description]` in snake_case (e.g., `dash_sales_overview`).
- **Alerts:** `alert_[description]` in snake_case (e.g., `alert_freshness_slv_orders`).
- **Databricks Apps:** kebab-case starting with `app-` (e.g., `app-lineage-viz`).
- **DAB bundles:** project and folder names in kebab-case (e.g., `portfolio-deployment`); resources inside follow their own paradigms above.
- **Python files:** lowercase snake_case (e.g., `run_agent.py`).

### 4. Technical Wiki Directory Architecture
When documenting components, the agent must output files into a strictly segregated, hierarchical directory tree rather than a flat layout. The base structure of the documentation directory is defined below:

```text
Wiki/
 ┣ 📁 solutions/           # Complex E2E setups crossing multiple technologies
 ┃ ┗ 📁 [solution_name]/   # Multi-asset folder isolated by functional project name
 ┣ 📁 pipelines/           # Standalone or shared workflow pipeline docs
 ┣ 📁 notebooks/           # Standalone processing/transformation notebooks
 ┗ 📁 databases/           # Catalog schemas, data dictionaries, and table layouts
```

### 5. File Nomenclature Within the Wiki Tree
- **Within `Wiki/solutions/[solution_name]/`:**
  * **Main Entrypoint Document:** Must use the prefix `doc_` followed by the exact solution directory name. Pattern: `doc_[solution_name].md` (e.g., `<doc_financial_settlement_e2e.md>`).
  * **Associated Notebooks Docs:** Pattern: `doc_nb_[notebook_name].md`.
  * **Associated Database Docs:** Pattern: `doc_db_[catalog_or_database].md`.
  * **Associated Pipeline Docs:** Pattern: `doc_pl_[pipeline_name].md`.
- **Within `Wiki/pipelines/`:**
  * Standalone pipeline summaries must match the exact asset name: `[pipeline_name].md` (e.g., `<pl_blob_to_lakehouse_inventory.md>`).
- **Within `Wiki/notebooks/`:**
  * Standalone notebook guides must match the exact asset name: `[notebook_name].md` (e.g., `<TransformCustomersSilver.md>`).
- **Within `Wiki/databases/`:**
  * General catalog definitions must map directly to the target storage database: `[database_or_layer_name].md` (e.g., `<slv_customers_master.md>`).

## Examples (good and bad)
**Good:** schema `sales_demo` with table `sales_demo.slv_customers_master`; notebook `TransformCustomersSilver`; app `app-lineage-viz`; query `qry_monthly_revenue_by_region`.

**Bad:** schema `dev_savings` (environment prefix — schemas carry solution names only); `nb_transform_customers` (dropped notebook prefix); `My Dashboard 2024` (dashboard naming paradigm).

## Anti-patterns
* Encoding environments or layers in schema names.
* Using the dropped `nb_` prefix on notebooks.
* Naming doc files outside the `doc_` patterns.

## Related files
* `platform_blueprints/target_edition.md` (schema topology)
* `solution_patterns/ddl_deployment.md` (DDL file naming)
* `solution_patterns/asset_documentation.md` (doc templates)
* `CHANGELOG.md`
