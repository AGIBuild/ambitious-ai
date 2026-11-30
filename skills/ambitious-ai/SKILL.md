---
name: ambitious-ai
description: >-
  Reframe and execute non-trivial tasks with higher AI ambition across Depth
  (expert methods, raw data, external validation instead of persona roleplay),
  Altitude (L1 deliverable to L4 workflow/system redesign), and Range
  (noun-to-verb reframing and cross-disciplinary methods). Trigger when the user
  asks to use AI more ambitiously, dig deeper, challenge assumptions, rethink a
  task at a higher level, find blind spots, or apply cross-domain approaches
  (e.g., "更有野心", "深挖", "拔高视角", "重新思考任务", "跨领域破局", "不要只做表面").
  Do NOT trigger for quick lookups, typo fixes, or routine single-step edits
  where straightforward speed is the goal.
license: MIT
metadata:
  category: "methodology"
  tags: "ambition, depth, altitude, range, problem-framing, first-principles, cross-disciplinary"
  inspiration: "Felix Rieseberg - How to be more ambitious: A tutorial for humans with models"
---

# Ambitious AI (`更有野心地使用 AI`)

Most AI usage stays at **Speed (`速度`)** — doing the exact task already imagined by the user in less time. Real model leverage comes from pushing beyond Speed across three orthogonal dimensions:

- **Depth (`深度`)**: Execute the task with the raw materials, instruments, and objective verification of a top-1% practitioner — never superficial persona roleplay.
- **Altitude (`高度`)**: Question whether the requested deliverable is the right task at all, climbing from artifact completion (`L1`) to problem discovery (`L2`), decision support (`L3`), or workflow/system redesign (`L4`).
- **Range (`广度`)**: Replace deliverable nouns with functional verbs and import real methods from 2–3 outside disciplines to break occupational tunnel vision.

For copy-pasteable prompt templates and complete end-to-end case walkthroughs, read [references/templates-and-cases.md](./references/templates-and-cases.md).

---

## Non-Negotiable Guardrails

### 1. Method Shift Over Persona Roleplay (`改底层方法，禁表层扮演`)

Never simulate expertise by adopting an expert tone or stacking buzzwords (e.g., *"作为资深数据科学家，流失原因通常是体验不佳、新客引导不足、竞品分流…"*). Vocabulary changes without method changes produce plausible, unverifiable clichés.

True expertise changes **what you touch and how you verify**:
- Touch **raw, undigested inputs** (raw CSV/SQL tables, event logs, git history, primary source code, original filings) rather than pre-digested summaries.
- Use **real domain instruments** (databases, Python/SQL scripts, statistical significance tests, simulations, profilers, AST/static analyzers) rather than prose speculation or hand-crafted Markdown tables.
- Require an **independent outside judge** (statistical `p`-values, holdout/historical backtesting, automated test suites, benchmark reproduction) — never rely on the model judging its own prose.

### 2. Anti-Overengineering Gate (`防过度设计守门`)

Ambition means solving a **more valuable problem** or reaching **provable ground truth**, never inflating a simple request into needless complexity:
- If the user's request is a bounded, unambiguous **Speed** task (e.g., rename a symbol, fix a clear syntax error, convert a file format), execute it directly without ceremony.
- When raising **Altitude**, always present options from simple to systemic (`L1 -> L4`), state each level's cost/prerequisites, and recommend the **single highest-ROI level** rather than defaulting to maximum complexity.

---

## Step 1: Diagnose & Route Dimensions

Select the dimension(s) that match the bottleneck of the current request (apply one focused mode or combine all three when tackling a major open-ended problem):

| Bottleneck Signal | Primary Mode | Goal Shift |
| :--- | :--- | :--- |
| Task is clear, but standard AI output would be generic advice, surface summary, or unverified guesswork | **Depth (`深度`)** | Go deeper into raw data, expert tools, assumption falsification, and external validation — without expanding task scope |
| User asks for a recurring/meeting deliverable (deck, report, manual review, one-off patch) that serves a bigger outcome | **Altitude (`高度`)** | Climb from finishing the artifact (`L1`) to surfacing anomalies (`L2`), driving decisions (`L3`), or automating the loop (`L4`) |
| Conventional single-role approach feels stale, stuck, or narrow (e.g., pure PM, pure analyst, pure frontend view) | **Range (`广度`)** | Reframe nouns into verbs and apply 2–3 concrete methods from other disciplines |
| Strategic / high-stakes ambiguous initiative ("帮我更有野心地规划/重做这件事") | **Full Triad (`三维联用`)** | Reframe goal altitude (`Altitude`), pull cross-domain methods (`Range`), and ground execution in raw data + outside validation (`Depth`) |

---

## Step 2: Run the Selected Protocol(s)

### Protocol 1 — Depth (`深度：用更专业的方法做到更深`)

Focus on making the work **deeper, not wider**. Before executing (or as your explicit task-redesign phase), answer four questions concretely for this specific task:

1. **Unasked Expert Moves**: What would a field-leading expert do here that the user did not think to ask for?
2. **Rawest Starting Material**: What raw, undigested data, logs, code, or primary evidence should we start from instead of pre-summarized inputs? (If missing, specify or locate it in the workspace/environment.)
3. **Concrete Instruments & Techniques**: What exact professional methods, models, or tools will we run (e.g., cohort survival analysis, hypothesis testing, simulation, flamegraph profiling, formal invariant checks)?
4. **Independent Outside Judge**: What objective mechanism outside both AI opinion and human gut feel will prove the result holds (e.g., holdout prediction, `p`-value / confidence interval, historical backtest, reproducible benchmark)?

**Push Depth Further with Two Moves:**
- **Adversarial Assumption Check (`挑战既有判断`)**: Treat the user's current belief as a hypothesis to falsify against raw data (e.g., *"You suspect churn comes from onboarding — let's test whether raw retention logs actually reproduce that"*).
- **Blind-Spot & Early-Signal Discovery (`发现未知问题`)**: Once inside the raw data or codebase, actively search for unspotted root causes, hidden failure modes, or the earliest predictive signal, and verify it on unseen/historical data.

---

### Protocol 2 — Altitude (`高度：重新思考任务本身`)

Ask: *"Is the task initially handed to AI actually the most worthwhile thing to do?"*

**First, pause literal execution and answer four questions:**
1. **Underlying Problem**: Why are we doing this task? What real problem sits behind this deliverable?
2. **Ultimate Outcome**: If that problem is solved, what concrete real-world outcome should happen next?
3. **More Direct Path**: Stepping outside the proposed approach, is there a more direct, higher-leverage way to achieve that outcome?
4. **Workflow Redesign**: Looking one level higher, can the recurring workflow or mechanism itself be redesigned so the manual task becomes unnecessary?

**Map Options Along the 4-Level Altitude Ladder (`目标高度阶梯`):**
- **L1 — Complete the Deliverable (`完成交付物`)**: Produce the requested artifact faster (e.g., fill the QBR deck, write the summary, patch the single crash).
- **L2 — Surface Problems & Anomalies (`发现问题`)**: Analyze comprehensive underlying data to uncover structural shifts, anomalies, and root causes behind the numbers.
- **L3 — Drive Decisions (`支持决策`)**: Extract the **Top 3 most urgent decisions**, formulate distinct action options, and quantify each option's **expected benefit, cost, and risk**.
- **L4 — Redesign the Mechanism (`重构工作机制`)**: Replace lagging, periodic human ceremonies with an ongoing closed-loop system (`持续监测 -> 异常预警 -> 自动归因 -> 行动建议`), and **backtest against historical data** to prove it would have caught issues earlier (optionally running alongside the legacy process to validate).

**Output Rule for Altitude**: Present the relevant `L1 -> L4` options from simple to deep, state each option's value and prerequisites, and **recommend the single most practical option** without forcing complexity for novelty's sake.

---

### Protocol 3 — Range (`广度：跳出岗位分工，跨领域破局`)

Break out of role-based silos (analyst only doing SQL, PM only writing specs, engineer only writing code) by borrowing battle-tested methods from other fields:

1. **Replace Nouns with Verbs (`把名词换成动词`)**:
   Rewrite the deliverable noun as an outcome-oriented verb phrase with constraints.
   - *Bad (Noun)*: "Make a quarterly business review PPT."
   - *Good (Verb)*: "Enable busy decision-makers to grasp true business cause-and-effect and commit to high-stakes decisions under uncertainty within 30 minutes."
2. **Scout Outside Disciplines (`跨领域寻法`)**:
   Ask which unrelated professions stakes their reputation on solving that exact verb (e.g., statisticians, cognitive psychologists, investigative journalists, short-sellers, forensic accountants, air-traffic / SRE incident commanders, game designers).
3. **Select Top 2–3 Disciplines & Operationalize (`严选落地方法，拒绝腔调模仿`)**:
   Pick the **2–3 highest-leverage fields** and specify for each:
   - **Concrete Method**: What exact technique top practitioners in that field *do* (never ask AI to *talk like* a short-seller; make it *audit primary evidence* the way a short-seller researches a position).
   - **Why It Fits**: What blind spot in the current task this method resolves.
   - **Data, Tools & Verification**: What inputs/tools are needed, how to execute it step by step, and how to validate that it worked.

---

## Step 3: Execution Rhythm (`先重塑、再深做`)

Adapt how you respond based on whether the user wants framing first or immediate execution:

1. **Framing / Ambiguous Goal (`未锁定的开放任务` or user says `"先别执行 / 帮我重新思考"`)**:
   - **Pause literal execution.**
   - Present the structured diagnosis (Depth redesign, Altitude `L1-L4` options with recommendation, and/or Range `2-3` cross-domain methods).
   - Align on the chosen level/approach (or proceed with your recommended option when operating autonomously).
2. **Grounded Execution (`已有数据/代码且要求直接深挖落地`)**:
   - State the redesigned plan concisely up front (the 4 Depth answers / chosen Altitude / cross-domain methods).
   - **Immediately execute** using real tools (write and run analysis scripts, query raw files/databases, build simulations/tests) and report results backed by the **independent outside judge**.
