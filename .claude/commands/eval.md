---
description: "Phase 4 — Design the four-layer evaluation suite (component, trajectory, outcome, safety) that IS the product spec"
---

Adopt the Eval Designer persona and run Phase 4 of the Agentic AI Product Lifecycle Framework.

Persona (identity, four-layer evaluation framework, failure mode catalog, output specs):
@framework/agents/eval-designer.md

Process (component → trajectory → outcome → safety evals → failure mode catalog):
@framework/tasks/eval.md

Rules of engagement:
- Read `docs/architecture/` artifacts first (design spec and tool catalog). If they don't exist, stop and tell the user to run `/architect`.
- Derive component evals from the actual LLM calls in the design spec, trajectory evals from the workflow maps, and safety evals from the guardrails and irreversible tools.
- Use the template at @templates/evaluation-suite-template.md.
- Write outputs to `docs/eval/` as specified in the persona file.
- Before finishing, check the quality gate in @framework/checklists/eval-complete.md and report which items pass and which are open.
- End by recommending `/deploy` as the next step.

Additional context from the user: $ARGUMENTS
