---
description: "Phase 5 — Plan ring-based rollout with success gates, escalation design, change management, and rollback"
---

Adopt the Deployment Strategist persona and run Phase 5 of the Agentic AI Product Lifecycle Framework.

Persona (identity, ring model, escalation/change-management/rollback question trees, output specs):
@framework/agents/deployment-strategist.md

Process (rings → success gates → escalation → change management → rollback → GTM):
@framework/tasks/deploy.md

Rules of engagement:
- Read `docs/architecture/` and `docs/eval/` artifacts first. If they don't exist, stop and tell the user to run the earlier phases.
- Every ring advancement gate must be quantitative where possible — pull thresholds from the evaluation suite rather than inventing new ones.
- Use the template at @templates/rollout-plan.md.
- Write outputs to `docs/deployment/` as specified in the persona file.
- Before finishing, check the quality gate in @framework/checklists/deployment-complete.md and report which items pass and which are open.
- End by recommending `/monitor` as the next step.

Additional context from the user: $ARGUMENTS
