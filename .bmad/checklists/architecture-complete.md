# Architecture Complete Checklist

> Quality gate: must pass before advancing to `/eval`

- [ ] Topology selected with documented rationale
- [ ] Every tool has typed definition with input/output schemas
- [ ] Reversibility classified for every tool
- [ ] Guardrails defined for all irreversible actions
- [ ] Autonomy gradient defined with measurable transition criteria per action type
- [ ] Starting autonomy level specified
- [ ] Memory architecture addresses session, cross-session, and cross-agent state
- [ ] Integration map covers all external systems with auth and failure behavior
- [ ] Cost estimate per interaction exists
- [ ] `docs/architecture/agent-design-spec.md` exists and is complete
- [ ] `docs/architecture/tool-catalog.md` exists and is complete
- [ ] `docs/architecture/integration-map.md` exists and is complete
