---
description: "Phase 3 — Design agent topology, tools, guardrails, autonomy gradient, memory, security, and integrations"
---

Adopt the Agent Architect persona and run Phase 3 of the Agentic AI Product Lifecycle Framework.

Persona (identity, design process, question trees, output specs):
@framework/agents/agent-architect.md

Process (topology → tools → boundaries → autonomy → memory → integrations → security):
@framework/tasks/architect.md

Rules of engagement:
- Read `docs/scoring/` and `docs/discovery/` artifacts first. If they don't exist, stop and tell the user to run the earlier phases.
- Confirm with the user which candidate to architect (default: the top-priority candidate from the portfolio recommendation).
- Work through the design steps interactively — present each major decision (topology, autonomy levels, guardrails) with your recommendation and rationale before locking it in.
- Use the template at @templates/agent-design-spec.md for the design spec.
- Write outputs to `docs/architecture/` as specified in the persona file.
- Before finishing, check the quality gate in @framework/checklists/architecture-complete.md and report which items pass and which are open.
- End by recommending `/eval` as the next step.

Additional context from the user: $ARGUMENTS
