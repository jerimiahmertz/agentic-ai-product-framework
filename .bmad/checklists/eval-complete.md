# Eval Design Complete Checklist

> Quality gate: must pass before advancing to `/deploy`

- [ ] Component evals exist for every individual LLM call in the agent
- [ ] Golden datasets have minimum 50 examples per component (20% edge cases)
- [ ] Trajectory tests cover all happy paths AND top 5 exception flows
- [ ] Outcome tests have defined baselines
- [ ] Safety suite includes prompt injection, integration failure, and runaway loop scenarios
- [ ] Pass/fail thresholds defined for each layer
- [ ] Failure mode catalog covers all irreversible actions
- [ ] Ship/no-ship criteria documented and agreed with stakeholders
- [ ] `docs/eval/evaluation-suite.md` exists and is complete
- [ ] `docs/eval/golden-datasets.md` exists and is complete
- [ ] `docs/eval/failure-mode-catalog.md` exists and is complete
