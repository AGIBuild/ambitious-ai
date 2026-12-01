# Ambitious AI — Prompt Templates & Benchmark Cases

Reusable prompts and concrete before/after examples for **Depth**, **Altitude**, and **Range**.

## 1. Reusable Prompt Templates

### Depth Prompt (Method Shift Over Roleplay)

```text
I want a deeper version of this task, not a bigger one. Before executing, answer four questions:
1. What would a top professional in this field do here that I am not asking for?
2. What rawest material or data would they start from instead of pre-digested summaries?
3. Which specific methods, tools, or techniques would they use?
4. Other than your judgment or mine, what independent, objective way would verify the result?
Then redesign the task based on these four answers and execute it.
```

### Altitude Prompt (L1–L4 Task Reframing)

```text
I am about to do the following task: [TASK]. Do not execute yet—help me rethink it first:
1. Why am I doing this? What underlying problem is it actually meant to solve?
2. Once that problem is solved, what ultimate outcome do we want next?
3. Stepping outside my current approach, is there a more direct, higher-leverage way to achieve that outcome?
4. Looking one level higher, can the existing workflow or mechanism itself be redesigned?
Present tiered options from simple to systemic (L1 deliverable -> L2 problem discovery -> L3 decision support -> L4 mechanism redesign), state each option's value and prerequisites, and recommend the single highest-ROI option without adding complexity for novelty's sake.
```

### Range Prompt (Noun-to-Verb + Cross-Disciplinary Methods)

```text
Do not stay within my current framing. First, restate this task's deliverable noun as the core action and outcome verb we need to achieve. Then search other disciplines for stronger methods to solve it:
1. What concrete techniques do top practitioners in those fields actually perform, and why do they fit this task?
2. Pick the 2–3 highest-leverage approaches and specify the required data, tools, execution steps, and objective verification for each.
```

## 2. Benchmark Cases

### Case A — Customer Churn Analysis (Shallow Roleplay vs. True Depth)

| Approach | Method | Result |
| :--- | :--- | :--- |
| **Anti-pattern: Persona roleplay** | Prompt: *"Act as a senior data scientist and explain why customers churn."* | Upgrades phrasing ("lifecycle attribution", "retention funnel") but produces generic, unfalsifiable guesses: poor UX, weak onboarding, competitor promos. No raw data touched; no tool run. |
| **Ambitious Depth** | 1. Load raw `user_churn_raw.csv` / event logs instead of summary slides.<br>2. Adversarially test the team's hypothesis ("onboarding drives churn") against cohort logs.<br>3. Run Python/SQL survival and significance tests (`p < 0.01`).<br>4. Model historical behavior to surface hidden early signals (e.g., missing the core action within 72h of signup predicts a churn spike) and verify predictive power on holdout data. | Falsifiable, statistically validated root causes and newly discovered early indicators. |

### Case B — Quarterly Business Review (Altitude Ladder & Range Reframing)

#### Altitude Progression (`L1 -> L4`)
- **L1 — Complete Deliverable:** Feed quarterly numbers into a slide template to finish `Q3_QBR.pptx` in 1 hour instead of 1 day. Faster, but strictly clerical.
- **L2 — Surface Problems:** Feed raw operational metrics to isolate structural shifts and anomalies (e.g., core retention dropped 28% in mid-August).
- **L3 — Drive Decisions:** Extract the 3 most urgent leadership decisions (e.g., adjust renewal tiers vs. rebuild 72h activation vs. cut low-ROI ad channels) and quantify each option's benefit, cost, and risk.
- **L4 — Redesign Mechanism:** Recognize that waiting until quarter-end catches early-quarter problems too late. Design an automated loop (`continuous monitoring -> anomaly alerts -> automated attribution -> recommended actions`), backtest it on historical data to prove it catches the August drop weeks earlier, and run it beside the legacy QBR until the manual deck becomes obsolete.

#### Range Reframing (Cross-Disciplinary Methods)
- **Noun -> Verb:** *"Make `Q3_QBR.pptx`"* -> *"Enable executives to understand true business causality and commit to decisions under uncertainty within 30 minutes."*
- **Three Operationalized Methods:**
  1. **Statistics:** Compute confidence intervals and variance tests so leadership ignores random noise.
  2. **Cognitive Psychology:** Restructure information around executive cognitive load and decision gates rather than org-chart silos.
  3. **Investigative Journalism / Short-Selling:** Cross-check primary operational records against reported summaries to expose optimistic bias and buried clues.
