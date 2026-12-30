# [REFERENCE] Azure Event Router & Multi-Channel Alerting

> **Version:** 0.9.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Status:** REFERENCE ARCHITECTURE — enterprise Azure design, NOT deployable
> on the target platform (`platform_blueprints/target_edition.md` rule 12). Preserved from the
> deprecated `<alerting_system.md>`.

## Purpose
Documents the enterprise pattern this portfolio's alerting contract is
derived from: pipelines POST telemetry to a central Event Router, which
routes to delivery channels.

## Scope (when to load)
Only when designing or discussing enterprise/REFERENCE alerting; never as a
default for target-platform assets.

## Design (preserved)
1. Pipelines remain agnostic of delivery systems; they POST the canonical
JSON payload (see `solution_patterns/alerting_contract.md` rules 2–3) to a
central REST endpoint — an Azure Logic App, Azure Function or equivalent.
2. The router evaluates `event_type` + `environment` and fans out:
   * `CRITICAL_FAULT` in PROD → on-call escalation (PagerDuty/Opsgenie),
     high-priority email, Teams adaptive card broadcast.
   * `PIPELINE_WARNING` → engineering channel digest (Teams/Slack), no page.
   * `PIPELINE_SUCCESS` → metadata warehouse logging (durations, row counts).
   * SLA breach (stalled pipeline) → SMS/WhatsApp via aggregator webhooks.
3. In ADF/Fabric (see `platform_blueprints/reference_azure/event_orchestration.md`), the POST is
a terminal Web Activity with Secure Input/Output enabled and a
parameterized router URL.

## Anti-patterns (still true in Azure)
* Hardcoding channel endpoints (Teams URLs, SMS keys) inside data code.
* Skipping secure-input flags on the webhook activity.
* Success-only routing with no failure path.

## Related files
* `solution_patterns/alerting_contract.md` (canonical, target platform)
* `platform_blueprints/reference_azure/` (companion reference blueprints)
* `CHANGELOG.md`
