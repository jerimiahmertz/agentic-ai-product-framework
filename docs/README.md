# Phase Documentation

This `docs/` directory serves two purposes:

## 1. Reference Documentation (checked in)
This README provides an overview of the six framework phases.

## 2. Generated Artifacts (gitignored)
When you run the agents, they produce artifacts in subdirectories here:
- `docs/discovery/` — Workflow inventory, pain points, data catalog, candidates
- `docs/scoring/` — Opportunity scorecard, portfolio recommendation
- `docs/architecture/` — Agent design spec, tool catalog, integration map
- `docs/eval/` — Evaluation suite, golden datasets, failure catalog
- `docs/deployment/` — Rollout plan, escalation design, GTM strategy
- `docs/operations/` — Monitoring spec, alerting config, review cadence

These generated artifacts are gitignored by default since they contain project-specific content.

---

## Phase Reference

### Phase 1: Discovery
**Agent:** Discovery Agent | **Command:** `/discover`

Run structured inquiry through Five Discovery Lenses (Workflow, Pain, Data, Trust, Value) to map the landscape of opportunities. The goal is to produce a complete inventory before anyone starts solutioning.

Key principle: **Questions before solutions.** The biggest risk in agentic AI is building the wrong agent.

### Phase 2: Scoring
**Agent:** Suitability Analyst | **Command:** `/score`

Score every candidate on 9 dimensions (4 suitability + 5 opportunity) to produce a ranked portfolio. This is where bad ideas die early and resources focus on high-probability wins.

Key principle: **Not every problem needs an agent.** If the suitability score is <12, use simpler automation.

### Phase 3: Architecture
**Agent:** Agent Architect | **Command:** `/architect`

Design the technical blueprint — topology, tools, boundaries, autonomy gradient, memory, integrations. Every design decision has cascading implications for reliability, cost, and trust.

Key principle: **Simplest architecture that could work.** Start with a single agent. Add complexity only when the problem demands it.

### Phase 4: Evaluation
**Agent:** Eval Designer | **Command:** `/eval`

Create the four-layer evaluation suite that IS the product specification. Component evals (individual calls), trajectory evals (step sequences), outcome evals (goal achievement), safety evals (failure modes).

Key principle: **Evals are the product.** If you can't measure it, you can't ship it.

### Phase 5: Deployment
**Agent:** Deployment Strategist | **Command:** `/deploy`

Plan ring-based rollout from internal dogfood through general availability. Define success gates, escalation paths, change management, and rollback procedures.

Key principle: **Agents earn autonomy.** Never ship Level 3 on day one.

### Phase 6: Monitoring
**Agent:** Operations Analyst | **Command:** `/monitor`

Define three-layer metrics (agent performance, user experience, business impact), alerting strategy, and optimization cadence. Production monitoring feeds back into every earlier phase.

Key principle: **Monitor for drift, not just breakage.** An agent can technically succeed while strategically failing.
