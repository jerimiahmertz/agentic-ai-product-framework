# /monitor — Define Production Monitoring

## Purpose
Design the three-layer metrics model, alerting strategy, optimization cadence, and model management procedures.

## Agent
Invokes the [Operations Analyst](../agents/operations-analyst.md)

## Inputs Required
- Agent Design Spec from `/architect`
- Evaluation Suite from `/eval`
- Rollout Plan from `/deploy`

## Process
1. **Three-Layer Metrics** — Agent Performance, User Experience, Business Impact with targets
2. **Alerting Configuration** — P0-P3 severity definitions with automatic responses
3. **Observability Architecture** — Trace logging, anomaly detection, session replay, cost tracking
4. **Review Cadence** — Weekly tactical, monthly operational, quarterly strategic
5. **Optimization Loops** — Escalation → eval datasets → prompt improvements → re-evaluation
6. **Model Management** — Version pinning, upgrade testing, A/B deployment

## Outputs
Creates artifacts in `docs/operations/`:
- `monitoring-spec.md` — Three-layer metrics with targets and dashboards
- `alerting-config.md` — Severity definitions, thresholds, automatic responses
- `review-cadence.md` — Templates for weekly/monthly/quarterly reviews

## Cycle Complete
→ Monitoring data feeds back into `/discover` for portfolio expansion
