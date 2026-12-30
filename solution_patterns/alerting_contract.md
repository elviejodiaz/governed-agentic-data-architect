# Alerting & Event Telemetry Contract

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
The canonical, engine-agnostic contract for pipeline alerting and telemetry
events on the target platform. Single source for the alerting rule referenced
by `config_engine/core_orchestrator.md` rule 5.

## Scope (when to load)
Any task whose code writes to or modifies a table (README index row "Any task
writing to a table").

## Rules
1. **Decoupling.** Processing code stays agnostic of notification delivery
channels; it emits contract-shaped events to a contract-defined destination
only.
2. **Payload.** Events carry: `orchestration_engine`, `environment`,
`pipeline_id`, `asset_name`, `event_timestamp`, `event_type`,
`records_affected`, `execution_duration_sec`, `error_code`, `error_summary`.
3. **Event types.** `PIPELINE_START`, `PIPELINE_SUCCESS`, `PIPELINE_WARNING`,
`CRITICAL_FAULT` — no other values.
4. **Target-platform destination.** Events are appended to
`<solution_schema>.execution_log` (a Delta table deployed as its own DDL
object, `<tbl_execution_log.sql>`, per `solution_patterns/ddl_deployment.md`); stdout printing is
acceptable in demos. Remote webhook delivery is reference architecture
(`platform_blueprints/reference_azure/alerting_router_azure.md`).
5. **Parameterization.** The dispatch helper receives schema/table/engine as
parameters. Hardcoded URLs, environment labels or durations are forbidden.
6. **Wrapping.** Every table-modifying asset wraps its main block in
try/except and dispatches `PIPELINE_SUCCESS` or `CRITICAL_FAULT`
(`policy_guardrails/programming_python.md` §6).
7. **Verification.** `execution_log` rows are part of the definition of done
(`policy_guardrails/testing_validation.md` rule 7).

## Reference implementation (target platform)
```python
import traceback
from datetime import datetime, timezone

def dispatch_event(spark, target_table: str, event_type: str, asset: str,
                   records: int = 0, duration_sec: float = 0.0,
                   err: Exception = None, pipeline_id: str = "interactive"):
    """Append one telemetry event to the execution_log table."""
    row = {
        "event_timestamp": datetime.now(timezone.utc).isoformat(),
        "event_type": event_type,
        "orchestration_engine": "databricks_serverless",
        "pipeline_id": pipeline_id,
        "asset_name": asset,
        "records_affected": records,
        "execution_duration_sec": duration_sec,
        "error_code": type(err).__name__ if err else None,
        "error_summary": str(err) if err else None,
    }
    spark.createDataFrame([row]).write.mode("append").saveAsTable(target_table)

# Main notebook loop (target_table = f"{solution_schema}.execution_log")
try:
    ...  # main transformations
    dispatch_event(spark, target_table, "PIPELINE_SUCCESS",
                   asset="TransformCustomersSilver", records=records_processed)
except Exception as e:
    dispatch_event(spark, target_table, "CRITICAL_FAULT",
                   asset="TransformCustomersSilver", err=e)
    raise
```

## Examples (good and bad)
**Good:** `dispatch_event(spark, "ddl_engine.execution_log", "PIPELINE_SUCCESS", ...)` with all context from parameters.

**Bad:** `requests.post("https://example-router.com", ...)` hardcoded in a notebook (rules 4–5); event type `"pipeline done"` (rule 3); success-only logging with no failure path (rule 6).

## Anti-patterns
* Writing telemetry to a remote endpoint from target-platform code.
* One-off payload shapes per notebook (rule 2).
* Logging events without wrapping the main block (rule 6).

## Related files
* `solution_patterns/ddl_deployment.md` (execution_log DDL object)
* `policy_guardrails/testing_validation.md` (definition of done)
* `platform_blueprints/reference_azure/alerting_router_azure.md` (reference)
* `CHANGELOG.md`
