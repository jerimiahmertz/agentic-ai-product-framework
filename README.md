# Agentic AI Product Lifecycle Framework

**An agent-driven methodology for product leaders building autonomous AI systems — from discovery through production.**

---

## What This Is

This framework helps product teams answer the hardest question in enterprise AI: **"Where should we build agents, and how do we get them to production safely?"**

It combines a structured six-phase lifecycle with a **multi-agent orchestration system** — specialized AI agents that guide you through each phase, ask the right questions, and produce the artifacts you need. Instead of reading documentation and filling in templates manually, you invoke agents that run structured discovery sessions, score opportunities, design architectures, and plan deployments.

Each phase is owned by a specialist agent with deep domain expertise. The agent-persona structure takes inspiration from [BMAD-METHOD](https://github.com/bmadcode/BMAD-METHOD); the lifecycle, scoring model, and phase content are original to this framework.

## Who This Is For

- **Product Managers** evaluating where agentic AI fits in their product
- **Product Leaders** defining agentic AI strategy and investment priorities
- **Founders and Technical PMs** at the intersection of strategy and implementation
- **Teams transitioning** from copilot/assistant AI to fully autonomous agents

## The Agent Team

Six specialist agents collaborate to move you from "we should do something with AI agents" to a scored, architected, deployment-ready plan:

| Agent | Role | Invoked Via | Primary Output |
|-------|------|------------|----------------|
| [Discovery Agent](framework/agents/discovery-agent.md) | Structured inquiry to map workflows, pain points, and data assets | `/discover` | Workflow Inventory, Pain Point Map, Data Asset Catalog |
| [Suitability Analyst](framework/agents/suitability-analyst.md) | Scores candidate problems against agent-fit and business value criteria | `/score` | Opportunity Scorecard with ranked candidates |
| [Agent Architect](framework/agents/agent-architect.md) | Designs agent topology, boundaries, autonomy gradient, and memory | `/architect` | Agent Design Specification |
| [Eval Designer](framework/agents/eval-designer.md) | Creates the four-layer evaluation framework that IS the product spec | `/eval` | Evaluation Suite with golden datasets |
| [Deployment Strategist](framework/agents/deployment-strategist.md) | Plans phased rollout, escalation paths, and go-to-market | `/deploy` | Rollout Plan with success gates |
| [Operations Analyst](framework/agents/operations-analyst.md) | Defines monitoring, metrics, and continuous optimization cadence | `/monitor` | Monitoring Dashboard Spec and Review Cadence |

### Orchestration Flow

```
/discover → /score → /architect → /eval → /deploy → /monitor
    │          │          │          │         │          │
    ▼          ▼          ▼          ▼         ▼          ▼
 Workflow   Opportunity  Agent     Eval     Rollout   Monitoring
 Inventory  Scorecard   Design    Suite     Plan      Dashboard
    │          │        Spec        │         │        Spec
    │          │          │         │         │          │
    └──────────┴──────────┴─────────┴─────────┴──────────┘
                          │
                    docs/ artifacts
```

Each agent:
- Has a defined **persona** with expertise and communication style
- Runs a **structured question tree** to elicit the right information
- Produces **typed artifacts** that downstream agents consume
- Includes **quality gates** that must pass before advancing

## The Discovery Engine

The framework's most distinctive feature is its **question-driven discovery process**. Instead of assuming you know what agents to build, the Discovery Agent runs a structured inquiry that illuminates opportunities you might miss:

### The Five Discovery Lenses

| Lens | Core Question | What It Reveals |
|------|--------------|-----------------|
| **Workflow Lens** | "Walk me through what happens when [trigger event] occurs." | Step-by-step processes with decision points, handoffs, and failure modes |
| **Pain Lens** | "Where do people spend time on tasks a machine could handle?" | High-volume repetitive work, error-prone decisions, bottleneck delays |
| **Data Lens** | "What data exists, where does it live, and who can access it?" | Available signals, integration readiness, privacy constraints |
| **Trust Lens** | "What happens when this goes wrong? Who bears the consequence?" | Risk tolerance, failure severity, regulatory exposure, user readiness |
| **Value Lens** | "If this were automated perfectly, what would change for the business?" | Revenue impact, cost savings, competitive differentiation, strategic alignment |

The Discovery Agent cycles through these lenses for each candidate workflow, producing a structured inventory that the Suitability Analyst can score. See [Discovery Questions](framework/tasks/discover.md) for the full question tree.

## The Six Phases

| Phase | Agent | Core Question | Key Deliverable |
|:-----:|-------|---------------|-----------------|
| 1 | Discovery Agent | What workflows exist and where are the pain points? | Workflow Inventory + Data Asset Catalog |
| 2 | Suitability Analyst | Which problems are suited for agents vs. simpler automation? | Ranked Opportunity Scorecard |
| 3 | Agent Architect | What should the agent do, and where are its boundaries? | Agent Design Spec + Autonomy Gradient |
| 4 | Eval Designer | How do we know the agent is working correctly? | Four-Layer Evaluation Suite |
| 5 | Deployment Strategist | How do we roll out safely and drive adoption? | Phased Rollout Plan + GTM Strategy |
| 6 | Operations Analyst | Is the agent delivering business value? | Monitoring Dashboard + Review Cadence |

Detailed phase documentation lives in [docs/](docs/).

## Key Concepts

### The Autonomy Gradient

| Level | Mode | Agent Behavior | Human Role | Transition Criteria |
|:-----:|------|---------------|------------|---------------------|
| 0 | **Suggest** | Recommends actions | Executes decisions | Default start |
| 1 | **Draft** | Prepares complete actions | Reviews and approves | >90% suggestion accuracy, 2+ weeks |
| 2 | **Act & Notify** | Executes and reports | Monitors and audits | >95% approval rate, <5% override |
| 3 | **Fully Autonomous** | Operates independently | Periodic review | >98% accuracy, zero critical failures 30 days |

### Evals Are the Product

In agentic AI, **the evaluation suite IS the specification**. The Eval Designer agent doesn't just create tests — it creates the definitive description of what the agent should do. Four layers: Component (individual LLM calls), Trajectory (step sequences), Outcome (goal achievement), Safety (failure modes).

### Three-Layer Metrics

| Layer | What It Measures | Why It Matters |
|-------|-----------------|----------------|
| **Agent Performance** | Task completion, latency, escalation rate | Technical health — early warning |
| **User Experience** | Override rate, CSAT, time saved | Trust and adoption — product-market fit |
| **Business Impact** | Cost per interaction, labor saved, revenue influenced | ROI — investment justification |

## Quick Start

### Option 1: Run with Claude Code
```bash
git clone https://github.com/jerimiahmertz/agentic-ai-product-framework.git
cd agentic-ai-product-framework
claude
# Type: /discover
```

The six phase commands (`/discover` through `/monitor`) are wired up as Claude Code slash commands in `.claude/commands/`. Each command loads the corresponding agent persona and task workflow, runs the structured interview conversationally, and writes its artifacts to `docs/`. Other AI IDEs (Cursor, Windsurf) can use the framework by pointing the assistant at the persona and task files in `framework/`.

### Option 2: Manual Framework Application
1. Start with [Discovery Questions](framework/tasks/discover.md) — interview stakeholders using the five lenses
2. Score opportunities using the [Opportunity Scorecard](templates/opportunity-scorecard.md)
3. Design agents using the [Agent Design Spec](templates/agent-design-spec.md)
4. Build evals using the [Evaluation Suite Template](templates/evaluation-suite-template.md)
5. Plan deployment using the [Rollout Plan](templates/rollout-plan.md)
6. Define monitoring using the [Dashboard Spec](templates/monitoring-dashboard-spec.md)

## Applied Examples

| Case Study | Industry | Description |
|-----------|----------|-------------|
| [ButterflyMX PropTech](examples/butterflymx-proptech/) | Property Access & Security | Full agent portfolio for a 20K+ building property access platform — scored, architected, with 90-day execution plan |

## Repo Structure

```
agentic-ai-product-framework/
├── .claude/
│   └── commands/                  # Claude Code slash commands (/discover ... /monitor)
├── framework/
│   ├── agents/                    # Agent personas with system prompts
│   │   ├── discovery-agent.md
│   │   ├── suitability-analyst.md
│   │   ├── agent-architect.md
│   │   ├── eval-designer.md
│   │   ├── deployment-strategist.md
│   │   └── operations-analyst.md
│   ├── tasks/                     # Structured phase workflows
│   │   ├── discover.md
│   │   ├── score.md
│   │   ├── architect.md
│   │   ├── eval.md
│   │   ├── deploy.md
│   │   └── monitor.md
│   └── checklists/                # Quality gates between phases
│       ├── discovery-complete.md
│       ├── scoring-complete.md
│       ├── architecture-complete.md
│       ├── eval-complete.md
│       └── deployment-complete.md
├── docs/                          # Phase reference documentation + generated artifacts
├── templates/                     # Output templates for each phase
├── examples/                      # Applied case studies
├── CHANGELOG.md
├── LICENSE
└── CONTRIBUTING.md
```

## Core Principles

1. **Questions before solutions.** The Discovery Agent exists because the biggest failure mode is building the wrong agent. Structured inquiry prevents solutioning bias.
2. **Agents earn autonomy.** Never ship Level 3 on day one. Use data from lower levels to justify each promotion.
3. **Evals are the spec.** If you cannot measure whether the agent is working, you cannot ship it.
4. **Monitor for drift, not just breakage.** An agent can technically succeed while strategically failing.
5. **Prompts are product specs.** Version them. Review them. Test them. Document why each instruction exists.

## License

[MIT License](LICENSE)

---

*Built by [Jerimiah Mertz](https://github.com/jerimiahmertz) — product leader working at the intersection of AI systems and business strategy. For complementary engineering-side guidance, see Anthropic's [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).*
