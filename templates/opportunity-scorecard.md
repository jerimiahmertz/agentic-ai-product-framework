# Opportunity Scorecard

> Template: Fill in for each candidate identified during `/discover`

## Candidate: [Name]

**One-line description:** [What would this agent do?]
**Workflows addressed:** [List from workflow inventory]
**Pain points addressed:** [List from pain point map]

---

### Agent Suitability Score (max 20)

| Dimension | Score (1-5) | Evidence |
|-----------|:-----------:|----------|
| Task Complexity | _ | [Why this score — cite workflow map] |
| Decision Ambiguity | _ | [How much judgment is required?] |
| Tool Usage | _ | [How many systems does it touch?] |
| Feedback Loops | _ | [Can the agent self-correct?] |
| **Suitability Total** | **_/20** | |

**Interpretation:** 4-8 = Deterministic automation. 9-14 = Copilot. 15-20 = Strong agent candidate.

### Business Opportunity Score (max 25)

| Dimension | Score (1-5) | Evidence |
|-----------|:-----------:|----------|
| Business Impact | _ | [Revenue, cost savings, or differentiation value] |
| Feasibility | _ | [Data readiness, API maturity, team capability] |
| Risk Tolerance | _ | [Failure severity, reversibility, compliance — 5 = mistakes are safe, 1 = mistakes are not] |
| User Readiness | _ | [Pain level, trust, change management burden] |
| Strategic Alignment | _ | [Platform strategy, data flywheel, competitive] |
| **Opportunity Total** | **_/25** | |

*Scale anchors (1/3/5) for each dimension are defined in the [Suitability Analyst methodology](../framework/agents/suitability-analyst.md). All dimensions score higher-is-better-for-building.*

### Combined Score

| Component | Score |
|-----------|:-----:|
| Suitability | _/20 |
| Opportunity | _/25 |
| **Total** | **_/45** |

**Tier:** [ ] Build Now (36-45) / [ ] Build Next (28-35) / [ ] Investigate (20-27) / [ ] Don't Build (<20)

**Tier deviation:** [If the assigned tier differs from the score band — e.g., deferred for a dependency — state the portfolio rationale here. Otherwise "None."]

### Preliminary Architecture Signal

**Likely topology:** [ ] Single Agent / [ ] Router / [ ] Multi-Agent / [ ] HITL Hybrid
**Starting autonomy level:** [ ] L0 Suggest / [ ] L1 Draft / [ ] L2 Act & Notify
**Key data dependencies:** [List critical data sources]
**Biggest risk:** [Single most important risk]

### ROI Estimate

| Metric | Estimate | Basis |
|--------|:--------:|-------|
| Current cost per occurrence | $ | [time x rate x frequency] |
| Estimated agent cost per interaction | $ | [model + tool + infra] |
| Annual volume | _ | [from workflow inventory] |
| **Estimated annual savings** | **$** | |
| Implementation investment | $ | [team + timeline + infra] |
| **Payback period** | **_ months** | |
