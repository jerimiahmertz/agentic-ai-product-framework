# Monitoring Dashboard Specification

> Template: Produced by `/monitor`

## Agent: [Name]

---

### Layer 1: Agent Performance

| Metric | Target | Warning | Critical | Source |
|--------|:------:|:-------:|:--------:|--------|
| Task completion rate | >_% | <_% | <_% | [system] |
| Tool call success rate | >_% | <_% | <_% | [system] |
| Avg steps per task | <_ | >_ | >_ | [system] |
| Escalation rate | <_% | >_% | >_% | [system] |
| Latency p50 | <_ms | >_ms | >_ms | [system] |
| Latency p95 | <_ms | >_ms | >_ms | [system] |
| Cost per interaction | <$_ | >$_ | >$_ | [system] |

### Layer 2: User Experience

| Metric | Target | Warning | Critical | Source |
|--------|:------:|:-------:|:--------:|--------|
| CSAT / NPS | >_ | <_ | <_ | [survey] |
| Override rate | <_% | >_% | >_% | [system] |
| Adoption rate (30d) | >_% | <_% | <_% | [analytics] |
| Time saved per interaction | >_ min | <_ min | — | [system] |

### Layer 3: Business Impact

| Metric | Target | Measurement Method | Cadence |
|--------|:------:|-------------------|:-------:|
| Cost per automated interaction | <$_ | [LLM + tool + infra costs] / completions | Weekly |
| Labor hours saved | >_ hrs/mo | [Before - after time comparison] | Monthly |
| Revenue influenced | $_ | [Attribution method] | Quarterly |
| Customer retention impact | Neutral+ | [Cohort analysis: agent vs. non-agent] | Quarterly |

---

### Alerting Rules

| Severity | Condition | Auto-Response | Human Response |
|:--------:|-----------|---------------|----------------|
| P0 | [condition] | [auto action] | [who + SLA] |
| P1 | [condition] | [auto action] | [who + SLA] |
| P2 | [condition] | None | [who + SLA] |
| P3 | [condition] | None | Next review cycle |

---

### Review Cadence

**Weekly (Tactical):**
- [ ] Review escalation logs — top 5 failure modes
- [ ] Review user feedback and override patterns
- [ ] Triage prompt adjustments
- [ ] Check cost trends

**Monthly (Operational):**
- [ ] Run full eval suite against production data
- [ ] Review adoption and UX metrics
- [ ] Assess autonomy level transitions
- [ ] Evaluate model alternatives / upgrades

**Quarterly (Strategic):**
- [ ] Business impact review with ROI calculation
- [ ] Portfolio assessment — new agent candidates?
- [ ] Competitive landscape update
- [ ] Roadmap planning for next quarter
