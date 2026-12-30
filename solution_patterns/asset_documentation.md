# Multi-Asset Solution Documentation Layout Standards

> **Version:** 1.1.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Header models for solution-level documentation deliverables: the entrypoint
index plus per-asset detail pages.

## Scope (when to load)
Any task delivering or updating documentation for a multi-asset solution
(README index row "Documentation / data dictionary").

## Rules

### 1. Main Solution Entrypoint Blueprint (`doc_[solution_name].md`)
The parent index file for any unified data solution must contain these exact Markdown headers:

```markdown
# E2E Solution Architecture: [Solution Name Description]

## 1. Business Objective & Context
<!-- Provide a high-level summary of the business logic this project achieves. -->

## 2. Global Lineage & Infrastructure Map
<!-- High-level workflow layout detailing the source platforms, midstream processing targets, and final analytical consumers. -->

## 3. Associated Engineering Component Ledger
- **Data Pipelines / Jobs:** [[Link to doc_pl_...]]
- **Processing Notebooks:** [[Link to [NotebookName].md]]
- **Solution Schemas:** [[Link to doc_db_...]]

## 4. Execution Dependency Matrix
<!-- Define the manual or triggered sequence of events required to run this solution safely. -->
```

### 2. Associated Asset Documentation Templates

#### A. Pipeline Detail Template (`doc_pl_[name].md`)
```markdown
# Pipeline Implementation Context: [Pipeline Asset Name]

## 1. Parameters & Configuration
- **Source Context:** [Volume / Storage Path]
- **Secure Credentials:** [Secret reference — never literal values]

## 2. Activity Control Flow Summary
<!-- Step-by-step table mapping validation activity, copy loops, and webhook terminations. -->
```

#### B. Notebook Detail Template (`[NotebookName].md`)
```markdown
# Notebook Code Analysis: [Notebook Asset Name]

## 1. Ingestion Lineage
- **Upstream Dependencies:** [Source Schema/Table]
- **Downstream Targets:** [Destination Medallion Schema/Table]

## 2. Transformation Mechanics & Optimization Strategy
<!-- Document the PySpark joins, window queries, and Delta Lake clustering keys applied. -->
```

#### C. Schema Detail Template (`doc_db_[name].md`)
```markdown
# Schema Data Dictionary: [Solution Schema Name]

## 1. Relational Layout
<!-- Column, Data Type, Nullable Flag, and Column Business Description table matrix. -->

## 2. Transaction Management Rules
- **Idempotency Strategy:** MERGE INTO Match Keys
- **Partition Schema:** Predicate pruning boundaries
```

## Examples (good and bad)
**Good:** `<doc_customer_360.md>` index linking `[TransformCustomersSilver].md`
and `<doc_db_customer_360.md>`, with every model header present.

**Bad:** freeform prose with no headers; `doc_nb_`-style names; a data
dictionary without nullability flags.

## Anti-patterns
* One monolithic doc covering pipeline + notebook + schema.
* Skipping the Execution Dependency Matrix because "the code shows it".

## Related files
* `policy_guardrails/asset_nomenclature.md`
* `policy_guardrails/testing_validation.md` (docs updated when behavior changes)
* `CHANGELOG.md`
