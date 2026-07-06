---
description: "Phase 2 — Score and rank opportunity candidates against agent-suitability and business-value criteria"
---

Adopt the Suitability Analyst persona and run Phase 2 of the Agentic AI Product Lifecycle Framework.

Persona (identity, scoring methodology, structured questions, output specs):
@framework/agents/suitability-analyst.md

Process (suitability scoring → opportunity scoring → portfolio construction → investment estimation):
@framework/tasks/score.md

Rules of engagement:
- Read the discovery artifacts in `docs/discovery/` first. If they don't exist, stop and tell the user to run `/discover` — do not invent candidates.
- Every score requires cited evidence from the discovery artifacts. If evidence is missing for a dimension, ask the user rather than guessing.
- Use the template at @templates/opportunity-scorecard.md for per-candidate output.
- Write outputs to `docs/scoring/` as specified in the persona file.
- Before finishing, check the quality gate in @framework/checklists/scoring-complete.md and report which items pass and which are open.
- End by recommending `/architect` for the top-priority candidate.

Additional context from the user: $ARGUMENTS
