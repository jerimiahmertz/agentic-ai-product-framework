# Agent Design Specification

> Template: Produced by `/architect` for the selected candidate

## Agent: [Name]

**Purpose:** [One paragraph describing what this agent does and why]
**Topology:** [Single / Router / Multi-Agent / HITL Hybrid]
**Target Users:** [Who interacts with or is affected by this agent]

---

### Architecture Diagram

```
[ASCII topology diagram]
```

### Agent Roster (if multi-agent)

| Agent | Responsibility | Model | Autonomy Level |
|-------|---------------|-------|:--------------:|
| [name] | [what it does] | [model] | L_ |

---

### Tool Catalog

#### Tool: [tool_name]
- **Description:** [Written for the LLM to understand when to use this]
- **Parameters:** [Typed schema]
- **Returns:** [Output schema]
- **Side Effects:** [What changes in the world]
- **Reversibility:** [Reversible / Irreversible / Partial]
- **Rate Limit:** [calls per minute]
- **Error Handling:** [What agent does on failure]

*(Repeat for each tool)*

---

### Guardrails

**Hard Stops (agent MUST NOT):**
- [Prohibited action 1]
- [Prohibited action 2]

**Escalation Triggers (MUST hand off to human):**
- [Condition 1]
- [Condition 2]

**Cost Controls:**
- Max tokens per session: [limit]
- Max cost per interaction: $[limit]
- Max tool calls per session: [limit]

**Rate Limits:**
- Max [action type] per [time period]: [limit]

---

### Autonomy Gradient

| Action Type | Start Level | 30-Day Target | 90-Day Target | Transition Criteria |
|-------------|:----------:|:-------------:|:-------------:|---------------------|
| [action] | L_ | L_ | L_ | [metrics required] |

---

### Memory Architecture

| Memory Type | Contents | Scope | TTL |
|-------------|----------|-------|-----|
| Working | [session context] | Session | Session end |
| Episodic | [past interactions] | Per entity | [days] |
| Semantic | [domain rules] | Global | Until updated |
| Shared | [cross-agent state] | Agent team | Session end |

---

### Security & Isolation

**Untrusted input channels (prompt-injection surfaces):**

| Channel | Source | Reaches Which Tools? | Mitigation |
|---------|--------|----------------------|------------|
| [channel] | [end user / external content / third party] | [tools] | [sanitization / confirmation / allowlist / human approval] |

**Privilege boundaries:**
- Least-privilege tool set: [which write scopes were removed or gated, and why]
- Irreversible actions gated by: [confirmation / human approval / allowlist]

**Tenant isolation:** [How enforced below the prompt layer — tool-layer scoping, data-layer partitioning]
**Secrets handling:** [How credentials stay out of model context]
**Security audit log:** [What is logged, who reviews, on what cadence]

---

### Integration Map

| System | Direction | Auth Method | Failure Behavior | Latency SLA |
|--------|:---------:|-------------|------------------|:-----------:|
| [system] | Read/Write | [method] | [fallback] | [ms] |

---

### UX at Each Autonomy Level

**Level 0 (Suggest):** [What the user sees and does]
**Level 1 (Draft):** [What the user sees and does]
**Level 2 (Act & Notify):** [What the user sees and does]
**Level 3 (Autonomous):** [What the user sees and does]

---

### Cost Estimate

| Component | Per Interaction | Monthly (est. volume) |
|-----------|:--------------:|:---------------------:|
| LLM inference | $ | $ |
| Tool calls / API | $ | $ |
| Infrastructure | $ | $ |
| **Total** | **$** | **$** |
