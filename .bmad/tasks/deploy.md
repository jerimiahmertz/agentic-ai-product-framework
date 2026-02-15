# /deploy — Plan Phased Deployment

## Purpose
Plan the ring-based rollout, escalation paths, change management, GTM strategy, and rollback procedures.

## Agent
Invokes the [Deployment Strategist](../agents/deployment-strategist.md)

## Inputs Required
- Agent Design Spec from `/architect`
- Evaluation Suite from `/eval`
- Portfolio Recommendation from `/score`

## Process
1. **Ring Definitions** — Ring 0 (dogfood) → Ring 1 (partners) → Ring 2 (limited) → Ring 3 (GA)
2. **Success Gates** — Quantitative and qualitative criteria for each ring advancement
3. **Escalation Design** — Trigger conditions, handoff context, fallback hierarchy
4. **Change Management** — User communication, training, feedback collection
5. **Rollback Procedures** — Kill switch, graceful degradation, per-customer disable
6. **GTM Strategy** — Pricing, positioning, sales enablement

## Outputs
Creates artifacts in `docs/deployment/`:
- `rollout-plan.md` — Four-ring deployment with success gates and timelines
- `escalation-design.md` — Trigger conditions, handoff specs, fallback hierarchy
- `gtm-strategy.md` — Pricing, positioning, launch communications

## Next Step
→ `/monitor` to define production monitoring
