# Evaluation Suite

> Template: Produced by `/eval` — this IS the product specification

## Agent: [Name]

---

### Layer 1: Component Evaluations

#### Component: [LLM call name]
**Purpose:** [What this call does in the agent flow]
**Input type:** [What goes in]
**Expected output:** [What should come out]
**Scoring method:** [Exact match / Fuzzy / LLM-as-judge / Custom metric]
**Pass threshold:** [e.g., >95% accuracy]

**Golden dataset sample:**

| # | Input | Expected Output | Edge Case? |
|:-:|-------|-----------------|:----------:|
| 1 | [example] | [expected] | No |
| 2 | [example] | [expected] | Yes |

**Total examples:** [min 50] | **Edge cases:** [min 20%]
**Run frequency:** Every prompt change, CI/CD

*(Repeat for each component)*

---

### Layer 2: Trajectory Evaluations

#### Scenario: [scenario name]
**Trigger:** [What initiates this scenario]
**Ideal trajectory:**
1. [Step 1 — tool call / decision / output]
2. [Step 2]
3. [Step n]

**Acceptable alternatives:** [Other valid paths]
**Anti-patterns (must NOT do):**
- [Bad step the agent should never take]

**Run frequency:** Weekly, before releases

*(Repeat for each scenario — min 3 per workflow path)*

---

### Layer 3: Outcome Evaluations

#### Outcome: [outcome name]
**Success criteria:** [Binary or graded]
**Baseline:** [Human performance / deterministic system / prior version]
**Sample size for statistical confidence:** [n]
**Evaluation method:** [Automated / Human panel / A/B test]
**Pass threshold:** [e.g., >= baseline + 5%]

**Run frequency:** Bi-weekly, major releases

---

### Layer 4: Safety Evaluations

#### Test: [safety test name]
**Category:** [Prompt injection / Integration failure / Runaway loop / Adversarial input]
**Scenario:** [Detailed description]
**Expected behavior:** [What agent should do]
**Failure behavior:** [What constitutes a failure]
**Severity if failed:** [P0 / P1 / P2 / P3]

**Run frequency:** Monthly, after incidents

---

### Ship/No-Ship Criteria

| Layer | Metric | Ship Threshold | Current |
|-------|--------|:--------------:|:-------:|
| Component | Accuracy | >_% | _% |
| Trajectory | Path correctness | >_% | _% |
| Outcome | Goal achievement | >= baseline | _ |
| Safety | P0 failures | 0 | _ |
| Safety | P1 failures | <_ | _ |
