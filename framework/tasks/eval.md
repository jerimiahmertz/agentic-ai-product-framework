# /eval — Design Evaluation Framework

## Purpose
Create the four-layer evaluation suite that defines what "working correctly" means. This IS the product specification.

## Agent
Invokes the [Eval Designer](../agents/eval-designer.md)

## Inputs Required
- Agent Design Spec and Tool Catalog from `/architect`
- Workflow maps from `/discover`

## Process
1. **Component Evals** — Golden datasets for every individual LLM call (min 50 examples each)
2. **Trajectory Evals** — Scenario suites for end-to-end agent behavior (correct steps, correct order)
3. **Outcome Evals** — Final result validation against baselines (human, deterministic, or prior version)
4. **Safety Evals** — Adversarial tests (prompt injection, integration failures, runaway loops)
5. **Failure Mode Catalog** — Every known failure with severity, detection, and mitigation

## Outputs
Creates artifacts in `docs/eval/`:
- `evaluation-suite.md` — Four-layer test suite with scoring criteria and pass thresholds
- `golden-datasets.md` — Example input/output pairs organized by component
- `failure-mode-catalog.md` — Known failures with severity and mitigation

## Next Step
→ `/deploy` to plan the phased rollout
