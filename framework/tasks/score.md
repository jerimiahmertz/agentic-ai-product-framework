# /score — Evaluate & Rank Opportunities

## Purpose
Score candidate workflows against agent suitability and business value criteria. Produce a ranked portfolio with build/no-build recommendations and sequencing.

## Agent
Invokes the [Suitability Analyst](../agents/suitability-analyst.md)

## Inputs Required
- Discovery artifacts from `/discover` (all four documents in `docs/discovery/`)

## Process

### Step 1: Agent Suitability Scoring
For each candidate, score across Task Complexity, Decision Ambiguity, Tool Usage, and Feedback Loops (1-5 each, max 20). Evidence must come from Discovery artifacts.

### Step 2: Business Opportunity Scoring
Score across Business Impact, Feasibility, Risk Tolerance, User Readiness, and Strategic Alignment (1-5 each, max 25). Every score requires cited evidence.

### Step 3: Portfolio Construction
- Rank all candidates by combined score
- Assign tier: Build Now / Build Next / Investigate / Don't Build
- Identify dependencies between candidates
- Recommend sequencing with rationale

### Step 4: Investment Estimation
For top 3 candidates, estimate team size, timeline, infrastructure needs, and ongoing operational cost.

## Outputs
Creates artifacts in `docs/scoring/`:

| Artifact | Contents |
|----------|----------|
| `opportunity-scorecard.md` | All candidates scored with evidence and tier assignments |
| `portfolio-recommendation.md` | Sequencing, dependencies, investment estimates, risk register |

## Completion Checklist
See [scoring-complete.md](../checklists/scoring-complete.md)

## Next Step
→ `/architect` for the top-priority candidate
