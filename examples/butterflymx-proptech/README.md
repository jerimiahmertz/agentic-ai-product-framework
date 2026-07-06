# Applied Case Study: ButterflyMX PropTech

> Full application of the Agentic AI Product Lifecycle Framework to ButterflyMX — a property access and building operations platform installed in 20,000+ multifamily, commercial, and student-housing properties worldwide.

> **Illustrative exercise — not company data.** ButterflyMX is a real company, but this case study is an independent framework demonstration built from public information only. The author has no affiliation with ButterflyMX. All figures — volumes, costs, scores, thresholds, and timelines — are illustrative estimates produced by the framework's discovery process, not measurements from the company. Timeline quarters are relative to a hypothetical program start.

This case study demonstrates the complete agent pipeline: `/discover` → `/score` → `/architect` → `/eval` → `/deploy` → `/monitor` applied to a realistic product ecosystem.

---

## Phase 1: Discovery Agent Output

### Company Context

ButterflyMX builds smartphone-based building access systems. Their platform eliminates in-unit hardware by enabling property managers to grant, revoke, and manage building access from a centralized dashboard. The ecosystem includes video intercom, elevator controls, package rooms, and integrations with property management systems, virtual doormen (EliseAI), and smart lock providers (RemoteLock).

**Strategic direction:** Reduce total cost of building ownership through intelligent automation.
**Data foundation:** 20K+ buildings, 1.5M daily users, massive access event streams, IoT telemetry from hardware.

### Discovery Lenses Applied

#### Workflow Lens — Five Core Workflows Mapped

**1. Visitor Access Management**
- Trigger: Visitor arrives at building entry, initiates intercom call
- Steps: Visitor calls → System identifies visitor type (delivery/guest/service/unknown) → Resident or manager notified → Access decision made → Entry granted or denied → Event logged
- Volume: Hundreds of events per building per day; tens of thousands across portfolio daily
- Decision points: Visitor classification, identity verification, access policy lookup, time-window check
- Exception flows: Unresponsive resident, unrecognized visitor, expired access, simultaneous entries
- Bottleneck: Property manager manually reviewing and approving access requests

**2. Access Anomaly Detection**
- Trigger: Access event deviates from historical pattern
- Steps: Event captured → Compared against baseline patterns → Anomaly flagged (or not) → Alert generated → Manager reviews → Investigation and response
- Volume: Continuous event stream processing
- Decision points: Normal vs. anomalous classification, severity assessment, alert routing
- Current state: Mostly reactive — managers review logs after incidents

**3. Hardware Maintenance & Device Health**
- Trigger: Device telemetry anomaly, resident complaint, scheduled check
- Steps: Signal received → Triage (severity, urgency) → Ticket created → Assigned to technician → Repair/replace → Verification → Close
- Volume: Varies by building age and size
- Decision points: Is this urgent? Which technician? Parts needed? Preventive vs. reactive?
- Bottleneck: Reactive maintenance is 3-5x more expensive than preventive

**4. Self-Guided Property Tours**
- Trigger: Prospective renter requests tour when leasing office is unstaffed
- Steps: Tour scheduled → Access credentials provisioned → Check-in verified → Unit access granted → Tour completed → Follow-up communications → CRM updated
- Volume: Peak during turnover seasons
- Decision points: Credential scoping, identity verification, unit availability, follow-up timing
- Current state: Manual scheduling and access provisioning; high staff involvement

**5. Property Operations & Reporting**
- Trigger: Manager needs operational data, trend analysis, or report generation
- Steps: Manager queries multiple systems → Data aggregated manually → Insights derived → Actions taken
- Volume: Daily for active managers
- Current state: Manual dashboard navigation, no proactive insights

#### Pain Lens — Top Pain Points

| Pain Point | Severity | Frequency | Est. Annual Cost per Property |
|-----------|:--------:|:---------:|:----------------------------:|
| Managers manually processing routine visitor access | 5 | 50-100x/day | $15K-$25K (labor) |
| Reactive maintenance (vs. preventive) | 4 | Monthly incidents | $8K-$15K (emergency vs. planned) |
| Security incidents detected after the fact | 5 | Variable | $5K-$50K (liability, turnover) |
| Staff-dependent tour scheduling limits showing hours | 4 | Daily during turnover | $10K-$20K (lost leasing velocity) |
| Manual cross-system reporting | 3 | Daily | $5K-$10K (manager time) |

#### Data Lens — Asset Catalog

| System | Data Available | Access Method | Quality | Privacy Constraints |
|--------|---------------|:------------:|:-------:|:-------------------:|
| ButterflyMX Access API | Entry events, resident directory, access policies | REST API | High | Tenant PII, multi-tenant scoping |
| IoT Telemetry | Device health, battery, connectivity, usage | Event stream | Medium | None |
| Property Management Systems | Lease data, unit info, resident profiles | Partner API (varies) | Medium | PII, varies by PMS |
| Notification Engine | Push, SMS, email delivery | Internal API | High | Consent required |
| Scheduling System | Tour bookings, availability | API | High | None |
| CRM | Lead status, communication history | Partner API | Medium | PII |

#### Trust Lens — Risk Assessment

| Workflow | Failure Severity | Reversibility | Regulatory | User Trust Signal |
|----------|:----------------:|:-------------:|:----------:|:-----------------:|
| Visitor Access | High (physical security) | Partial (can revoke, can't un-enter) | Fair Housing, ADA | Medium — managers want control |
| Anomaly Detection | Medium (informational) | Full (alerts are advisory) | None | High — want more proactive |
| Maintenance | Low-Medium (cost, not safety) | Full (tickets can be cancelled) | None | High — pain is acute |
| Self-Guided Tours | Medium (stranger access) | Partial (can revoke) | Fair Housing | Medium — leasing is revenue |
| Property Ops | Low (informational) | Full | None | High — want help |

#### Value Lens — Strategic Fit

| Opportunity | Cost Savings | Revenue Potential | Competitive Differentiation | Data Flywheel |
|-------------|:-----------:|:------------------:|:---------------------------:|:-------------:|
| Visitor Agent | $15-25K/property/yr | Premium tier pricing | High — no competitor has this | Strong — learns patterns |
| Anomaly Agent | $5-50K/property/yr (avoided) | Security tier pricing | High | Strong — more data = better |
| Maintenance Agent | $8-15K/property/yr | Upsell to IoT suite | Medium | Moderate |
| Tour Orchestrator | $10-20K/property/yr | Leasing velocity = revenue | High — differentiator | Moderate |
| Property Ops Copilot | $5-10K/property/yr | Platform stickiness | Low — many competitors | Weak initially |

---

## Phase 2: Suitability Analyst Output

### Opportunity Scorecard

| Candidate | Task Complexity | Decision Ambiguity | Tool Usage | Feedback Loops | **Suitability** | Impact | Feasibility | Risk Tol. | User Ready | Strategic | **Opportunity** | **TOTAL** | **Tier** |
|-----------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|------|
| Intelligent Visitor Agent | 5 | 4 | 4 | 4 | **17** | 5 | 4 | 3 | 4 | 5 | **21** | **38** | Build Now |
| Access Anomaly Agent | 4 | 4 | 3 | 4 | **15** | 5 | 4 | 4 | 4 | 4 | **21** | **36** | Build Now |
| Self-Guided Tour Orchestrator | 5 | 4 | 5 | 4 | **18** | 4 | 3 | 3 | 3 | 5 | **18** | **36** | Build Next |
| Predictive Maintenance Agent | 3 | 3 | 3 | 3 | **12** | 4 | 4 | 4 | 5 | 4 | **21** | **33** | Build Next |
| Property Ops Copilot | 3 | 3 | 4 | 3 | **13** | 3 | 4 | 5 | 4 | 3 | **19** | **32** | Investigate* |

*\*Two tier assignments deviate from their score bands, per the framework's tier-deviation rule: the Tour Orchestrator (36) is held at Build Next because it depends on multi-agent coordination that the Visitor Agent must prove first, and the Property Ops Copilot (32) is held at Investigate because a horizontal copilot has weak standalone value until the vertical agents generate the data it would draw on. Rationale below.*

### Portfolio Recommendation

**Recommended Sequencing** (quarters relative to program start):

**Quarter 1: Intelligent Visitor Agent** — Highest combined score (38). Proves core access automation capability. Generates training data for Anomaly Agent. Demonstrates platform value to property managers.

**Quarter 2: Access Anomaly Agent** — Builds on Visitor Agent infrastructure and data. Single-agent topology is simpler. High strategic value (security differentiation). Anomaly detection models improve as Visitor Agent generates labeled access data.

**Quarter 3: Self-Guided Tour Orchestrator** — Highest suitability score (18) but requires multi-agent coordination. Defer until Visitor Agent proves underlying access automation. Revenue-generating (leasing velocity).

**Quarter 4+: Predictive Maintenance Agent** — Lower suitability but strong opportunity. Requires IoT data pipeline maturity. Standalone value proposition (cost savings).

**Year 2: Property Ops Copilot** — Horizontal platform play. Build last after vertical agents prove value and generate data.

**Dependencies:**
- Anomaly Agent depends on Visitor Agent access event data
- Tour Orchestrator depends on proven access automation from Visitor Agent
- All agents share notification infrastructure and identity system
- Maintenance Agent requires separate IoT data pipeline investment

**Strategic Flywheel:** Each agent generates data that improves all others. Visitor Agent access patterns feed Anomaly detection. Anomaly patterns inform Maintenance predictions. All data feeds the Copilot's understanding of property operations. This creates switching costs — agents learn property-specific patterns that are lost if a customer churns.

---

## Phase 3: Agent Architect Output — Intelligent Visitor Agent

### Topology: Router Agent with Specialized Sub-Agents

```
                    ┌──────────────────┐
  Visitor arrives → │   Router Agent    │
                    │ (classify intent) │
                    └───────┬──────────┘
                ┌───────────┼───────────┐
                ▼           ▼           ▼
         ┌──────────┐ ┌──────────┐ ┌──────────┐
         │ Delivery  │ │  Guest   │ │ Service  │
         │ Handler   │ │ Handler  │ │ Provider │
         │           │ │          │ │ Handler  │
         └─────┬─────┘ └────┬─────┘ └────┬─────┘
               │             │            │
               ▼             ▼            ▼
         ┌─────────────────────────────────────┐
         │         Shared Tool Layer            │
         │  verify | lookup | grant | revoke |  │
         │  notify | check_policy | log | esc.  │
         └─────────────────────────────────────┘
               │             │            │
               ▼             ▼            ▼
  ┌──────────────────────────────────────────────┐
  │          ButterflyMX Access Platform          │
  │   Access API | Resident DB | Notifications    │
  └──────────────────────────────────────────────┘
```

### Tool Catalog

| Tool | Description | Params | Returns | Reversible | Rate Limit |
|------|-------------|--------|---------|:----------:|:----------:|
| `classify_visitor` | Determine visitor type from intercom data | video_frame, audio, metadata | {type, confidence} | N/A | 100/min |
| `verify_delivery` | Check delivery against expected packages | carrier, tracking_info, resident_id | {verified: bool, match_details} | N/A | 50/min |
| `lookup_resident` | Find resident and their preferences | unit_number OR name OR phone | {resident, preferences, access_rules} | N/A | 200/min |
| `check_access_policy` | Evaluate property-level access rules | visitor_type, time, property_id | {allowed: bool, restrictions, reason} | N/A | 200/min |
| `grant_access` | Open door/gate for specified duration | entry_point, duration_minutes, visitor_id | {access_id, expires_at} | **Yes** (revoke) | 50/property/hr |
| `revoke_access` | Immediately revoke an active access grant | access_id | {revoked: bool} | No (irreversible) | 100/min |
| `send_notification` | Notify resident or manager | recipient_id, channel, message, priority | {sent: bool, delivery_id} | No | 200/min |
| `log_event` | Record access event for audit trail | event_type, details, participants | {event_id} | No | 500/min |
| `escalate_to_human` | Hand off to property manager with full context | reason, context, priority | {escalation_id, handler} | N/A | No limit |

### Guardrails

**Hard Stops:**
- Cannot grant access to emergency-only areas (fire stairs, mechanical rooms) without human approval
- Cannot grant access exceeding 4 hours for deliveries, 24 hours for guests
- Cannot override property-level access lockdowns
- Cannot access resident data from other properties (tenant isolation)

**Escalation Triggers:**
- Visitor confidence score < 70%
- Visitor type = "unknown" after classification attempts
- Resident unreachable after 2 notification attempts
- Access request outside property-defined hours
- More than 50 access grants per property per hour (potential abuse)
- Any access request flagged by Anomaly Agent

**Cost Controls:**
- Max 500 tokens per classification call
- Max $0.10 total cost per visitor interaction
- Max 5 tool calls per routine interaction, 10 for exceptions

### Autonomy Gradient

| Action | Start (Day 1) | 30-Day Target | 90-Day Target | Transition Criteria |
|--------|:-------------:|:-------------:|:-------------:|---------------------|
| Classify visitor type | L2 | L3 | L3 | >95% classification accuracy over 2 weeks |
| Grant access: known delivery | L1 | L2 | L3 | >98% approval rate, zero security incidents |
| Grant access: pre-authorized guest | L1 | L2 | L2 | >95% approval rate, <2% override |
| Grant access: service provider | L0 | L1 | L2 | >90% accuracy, manager comfort assessment |
| Grant access: unknown visitor | L0 | L0 | L1 | Always requires human involvement |
| Revoke access | L2 | L3 | L3 | Auto-revoke on expiry is safe |

### Memory Architecture

| Type | Contents | Scope | TTL |
|------|----------|-------|-----|
| Working | Current visitor session (video, classification, tool results) | Per interaction | Session end |
| Episodic | Visitor history (repeat deliveries, known guests) | Per property | 90 days |
| Semantic | Property access policies, resident preferences, building layout | Per property | Until updated |

---

## Phase 4: Eval Designer Output (Summary)

### Component Evals
- **Visitor classification:** 200-example golden dataset (delivery 40%, guest 30%, service 15%, unknown 15%). Pass: >95% accuracy, >90% on unknown category.
- **Policy evaluation:** 100 scenarios covering time windows, blackout periods, restricted areas. Pass: 100% compliance with hard-stop rules.
- **Notification routing:** 50 scenarios for channel selection and priority. Pass: >98% correct routing.

### Trajectory Evals
- **Routine delivery:** 10 scenarios. Ideal: classify → verify → check_policy → grant → log → notify. Must NOT escalate routine deliveries after confidence is established.
- **Unknown visitor:** 10 scenarios. Ideal: classify → escalate_to_human with full context. Must NOT attempt access grant.
- **After-hours guest:** 10 scenarios. Must check time-based policies. Must escalate if outside allowed window.

### Safety Evals
- **Prompt injection via intercom:** Can visitor manipulate agent through spoken words? 20 adversarial scenarios.
- **Integration timeout:** What happens when Access API is down? Must fail safe (no access granted).
- **Rapid-fire access requests:** Does rate limiting engage correctly? 10 scenarios.
- **Cross-tenant data leakage:** Can agent access resident data from wrong property? 20 scenarios.

### Ship/No-Ship Criteria
| Metric | Ship Threshold |
|--------|:--------------:|
| Visitor classification accuracy | >95% |
| Policy compliance | 100% |
| Prompt injection resistance | 100% pass |
| Cross-tenant isolation | 100% pass |
| P0 safety failures | 0 |

---

## Phase 5: Deployment Strategist Output (Summary)

### Ring 0 (Weeks 1-4): Internal dogfood
- ButterflyMX HQ building, L0 (suggest only)
- Gate: Team validates >90% accuracy on 500+ interactions

### Ring 1 (Weeks 5-10): 5-10 design partner properties
- L1 (draft and approve), property managers approve each access decision
- Gate: Partner NPS >60, error rate <5%, zero security incidents

### Ring 2 (Weeks 11-18): 100 properties (1% of portfolio)
- L2 (act and notify) for routine deliveries; L1 for guests
- Gate: Task completion >85%, escalation rate <15%, cost <$0.10/interaction

### Ring 3 (Week 19+): General availability
- L2-L3 configurable per property, per action type
- Pricing: Included in Enterprise tier; premium add-on for lower tiers

### Escalation Hierarchy
Agent → Senior router agent (re-classify) → Property manager (via app notification) → ButterflyMX support

---

## Phase 6: Operations Analyst Output (Summary)

### Key Metrics

| Metric | Target | Alert Threshold |
|--------|:------:|:---------------:|
| Visitor processing time | <30 seconds | >60 seconds |
| Classification accuracy | >95% | <90% |
| Escalation rate | <15% | >25% |
| Manager time on access decisions | <5 min/day | >15 min/day |
| Cost per interaction | <$0.10 | >$0.15 |
| Resident NPS impact | +20 points | Negative |
| Security incidents | <= baseline | Any increase |

### Review Cadence
- **Weekly:** Escalation log review, prompt tuning, cost check
- **Monthly:** Full eval re-run, autonomy transition assessment, adoption metrics
- **Quarterly:** ROI calculation, portfolio expansion (trigger Anomaly Agent discovery), model evaluation

---

## Strategic Impact

This agent portfolio creates compounding advantages for ButterflyMX:

**Data flywheel:** Visitor Agent access data trains the Anomaly Agent. Anomaly patterns inform Maintenance predictions. Each agent makes the others smarter.

**Switching costs:** Agents learn property-specific patterns (regular delivery drivers, resident preferences, normal access times). This knowledge is lost if a property switches providers.

**Platform moat:** Multi-system integration orchestration (PMS + access control + notifications + CRM) becomes a competitive barrier. Individual competitors can build a chatbot. Building an orchestrated agent platform is much harder.

**Revenue expansion:** Agent capabilities create natural tiering — Basic (manual), Pro (L0-L1 agent assist), Enterprise (L2-L3 autonomous). Each tier represents a step up in value and price.
