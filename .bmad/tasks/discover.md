# /discover — Run Structured Discovery

## Purpose
Map an organization's workflows, pain points, data assets, and agentic AI opportunities through systematic inquiry using the Five Discovery Lenses.

## When to Use
- Starting a new agentic AI initiative at any company
- Evaluating a new domain or product area for agent opportunities
- Re-running discovery after significant organizational or product changes

## Agent
Invokes the [Discovery Agent](../agents/discovery-agent.md)

## Inputs Required
- **Company/product context**: What does the company do? What's the product?
- **Target domain**: Which part of the business are we exploring? (or "all")
- **Stakeholder access**: Who can answer questions about workflows and systems?

## Process

### Phase A: Context Gathering (15 min)
The Discovery Agent asks:
1. "What does the company do, and who are the primary users?"
2. "What's the product portfolio? Describe the core systems."
3. "What's the company's stated strategic direction?"
4. "What AI capabilities exist today, if any?"
5. "What triggered this exploration of agentic AI?"

### Phase B: Workflow Mapping (30-60 min per workflow area)
For each major workflow area, cycle through:
1. **Workflow Lens** — Map the end-to-end process with decision points
2. **Pain Lens** — Identify where people waste time or make errors
3. **Data Lens** — Catalog available data, systems, and integrations
4. **Trust Lens** — Assess risk tolerance and failure severity
5. **Value Lens** — Quantify the business impact of automation

### Phase C: Opportunity Synthesis (15 min)
1. Cluster related pain points and workflow gaps
2. Identify 5-10 candidate opportunities
3. Apply preliminary agent-fit signal (high/medium/low)
4. Document open questions and assumptions

## Outputs
Creates four artifacts in `docs/discovery/`:

| Artifact | Contents |
|----------|----------|
| `workflow-inventory.md` | Step-by-step process maps with decision points, volumes, and timing |
| `pain-point-map.md` | Ranked pain points with severity, frequency, and cost estimates |
| `data-asset-catalog.md` | Systems, APIs, data sources with quality and access assessments |
| `opportunity-candidates.md` | Preliminary candidate list with agent-fit signals and open questions |

## Completion Checklist
See [discovery-complete.md](../checklists/discovery-complete.md)

## Next Step
→ `/score` to evaluate and rank the opportunity candidates
