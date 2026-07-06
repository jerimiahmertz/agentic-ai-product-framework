# /architect — Design Agent Architecture

## Purpose
Design the technical blueprint: topology, tools, boundaries, autonomy gradient, memory, security, and integration surface for the selected agent.

## Agent
Invokes the [Agent Architect](../agents/agent-architect.md)

## Inputs Required
- Top-priority candidate from `/score` output
- Discovery artifacts (workflow maps, data catalog)

## Process
1. **Topology Selection** — Choose Single/Router/Multi-Agent/HITL based on structured decision tree
2. **Tool Catalog** — Define every function the agent can invoke with typed schemas
3. **Boundary Design** — Action space (CAN do), guardrails (MUST NOT do), escalation triggers
4. **Autonomy Gradient** — Starting level, target level, transition criteria per action type
5. **Memory Architecture** — Working, episodic, semantic, shared state with scoping
6. **Integration Map** — Every external system with auth, failure behavior, and SLA
7. **Security & Isolation** — Injection surfaces, least-privilege tool scoping, tenant isolation, secrets handling

## Outputs
Creates artifacts in `docs/architecture/`:
- `agent-design-spec.md` — Complete technical blueprint with topology diagram
- `tool-catalog.md` — Typed function definitions for every tool
- `integration-map.md` — System dependencies with failure modes

## Next Step
→ `/eval` to design the evaluation framework
