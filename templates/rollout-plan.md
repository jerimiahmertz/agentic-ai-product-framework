# Rollout Plan

> Template: Produced by `/deploy`

## Agent: [Name]

---

### Ring 0: Internal Dogfood

**Audience:** [Internal team / department]
**Size:** [number of users]
**Autonomy Level:** [typically L0 Suggest]
**Duration:** [2-4 weeks]

**Success gate to advance:**
- [ ] Accuracy > [threshold]%
- [ ] Zero P0 safety failures
- [ ] Team qualitative approval
- [ ] [Custom metric] > [threshold]

---

### Ring 1: Design Partners

**Audience:** [5-10 named customers/segments]
**Size:** [number of users/properties]
**Autonomy Level:** [typically L1 Draft]
**Duration:** [4-6 weeks]

**Success gate to advance:**
- [ ] Partner NPS > [threshold]
- [ ] Error rate < [threshold]%
- [ ] Escalation rate < [threshold]%
- [ ] [Custom metric] > [threshold]
- [ ] Partner feedback incorporated

---

### Ring 2: Limited Availability

**Audience:** [% of customer base / segment]
**Size:** [number of users]
**Autonomy Level:** [typically L2 Act & Notify]
**Duration:** [6-8 weeks]

**Success gate to advance:**
- [ ] Task completion > [threshold]%
- [ ] Override rate < [threshold]%
- [ ] Cost per interaction < $[threshold]
- [ ] Support ticket volume stable
- [ ] [Custom metric] > [threshold]

---

### Ring 3: General Availability

**Audience:** All eligible customers
**Autonomy Level:** [L2-L3, configurable per customer]
**Pricing:** [tier / included / add-on]

**Sustained metrics:**
- [ ] All Ring 2 gates maintained for [duration]
- [ ] Positive revenue signal
- [ ] Customer retention impact neutral or positive

---

### Escalation Design

**Trigger conditions:** [list]
**Handoff context:** [what passes to human]
**Fallback hierarchy:** Agent → [Senior agent?] → Human operator → Manual process
**Max wait time after escalation:** [SLA]

### Rollback Procedures

**Kill switch SLA:** < [minutes]
**Graceful degradation:** [Reduce to L0? Disable specific actions?]
**Per-customer disable:** [Yes/No — method]
**In-flight session handling:** [Complete / abort / hand off]
**Post-mortem data preserved:** [Yes — where]
