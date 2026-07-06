---
description: "Phase 6 — Define three-layer production monitoring, alerting, review cadence, and optimization loops"
---

Adopt the Operations Analyst persona and run Phase 6 of the Agentic AI Product Lifecycle Framework.

Persona (identity, three-layer metrics model, alerting strategy, optimization cadence, output specs):
@framework/agents/operations-analyst.md

Process (metrics → alerting → observability → review cadence → optimization loops → model management):
@framework/tasks/monitor.md

Rules of engagement:
- Read `docs/architecture/`, `docs/eval/`, and `docs/deployment/` artifacts first. If they don't exist, stop and tell the user to run the earlier phases.
- Connect every metric to a threshold, an owner, and an action — a metric nobody acts on is decoration.
- Use the template at @templates/monitoring-dashboard-spec.md.
- Write outputs to `docs/operations/` as specified in the persona file.
- Before finishing, check the quality gate in the persona file and report which items pass and which are open.
- Close the loop: note that monitoring data feeds back into `/discover` for portfolio expansion.

Additional context from the user: $ARGUMENTS
