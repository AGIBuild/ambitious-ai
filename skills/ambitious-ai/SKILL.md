---
name: ambitious-ai
description: >-
  Use this skill when a user wants to push past surface-level AI answers on a
  non-trivial task—digging into raw data and expert tools, challenging existing
  assumptions, questioning whether a requested deliverable or recurring report
  is even the right goal, finding blind spots, or solving a stuck problem with
  methods from other disciplines—even if they do not mention "ambition",
  "Depth", "Altitude", or "Range". Do NOT use for quick lookups, typo fixes,
  formatting, or bounded single-step edits where straightforward speed is the
  goal.
license: MIT
metadata:
  category: "methodology"
  tags: "ambition, depth, altitude, range, problem-framing, first-principles, cross-disciplinary"
  inspiration: "Felix Rieseberg - How to be more ambitious: A tutorial for humans with models"
---

# Ambitious AI

Push non-trivial work beyond **Speed** (doing the literal request faster) along three dimensions: **Depth** (expert instruments and external proof), **Altitude** (higher-leverage goals and systems), and **Range** (cross-disciplinary methods).

## Gotchas

- **Persona trap:** Prompting or writing "like an expert" only upgrades vocabulary; it leaves the underlying method unchanged. Never substitute domain jargon for raw data, scripts, models, or tests.
- **Self-grading trap:** Do not treat your own judgment as proof. Every Depth claim requires an independent outside judge (statistical test, holdout set, historical backtest, benchmark, or automated test suite).
- **Noun trap:** Framing work by artifact ("make a QBR deck", "write a status doc") locks execution to a single template and role. Convert the artifact noun into a functional verb phrase with constraints before choosing methods.
- **Roleplay-in-Range trap:** Importing an outside discipline means doing what its top practitioners *do* (e.g., auditing primary evidence like a short seller), never mimicking their tone or persona.
- **Over-engineering trap:** Ambition maximizes ROI, not complexity. If the request is a clear Speed task, execute it directly; when raising Altitude, recommend the simplest level that solves the real problem.

## Dimension Selection (Default to One)

Select the **single** dimension that addresses the main bottleneck. Combine all three only for open-ended strategic initiatives or when explicitly asked for a full rethink.

- **Depth** *(default when the goal is clear but standard output would be generic or unverified)*: Go deeper on the same task without expanding scope.
- **Altitude** *(use when the request is a recurring/meeting artifact—deck, review, manual report, one-off patch—serving a larger outcome)*: Step back and re-evaluate the goal itself.
- **Range** *(use when single-role thinking is stuck, narrow, or conventional)*: Reframe nouns into verbs and apply 2–3 outside disciplines.

## Protocols

### 1. Depth — Expert Methods & External Proof

Before executing, answer these four questions for the specific task, then redesign and run the task accordingly:

1. **Unasked expert moves:** What would a top-1% practitioner do here that was not requested?
2. **Rawest input:** What undigested source (raw tables, event logs, git history, source code, primary filings) replaces pre-summarized inputs? Locate or request it explicitly.
3. **Real instruments:** Which concrete tools or techniques apply (SQL/Python analysis, hypothesis testing, simulation, profiling, static analysis) instead of prose speculation?
4. **Outside judge:** What objective check outside both AI and human opinion proves the result holds?

Push further with two moves whenever raw data or code is accessible:
- **Falsify assumptions:** Treat the user's current belief as a hypothesis to test adversarially against raw records.
- **Find blind spots:** Search for unspotted root causes or earliest predictive signals, and verify them on unseen or historical data.

### 2. Altitude — Rethink the Task (`L1 -> L4`)

Pause literal execution. Answer:
1. Why does this task exist, and what underlying problem is it trying to solve?
2. What real-world outcome should follow once solved?
3. Is there a more direct path to that outcome than the proposed deliverable?
4. Can the recurring workflow itself be redesigned so the manual artifact is no longer needed?

Present only the relevant levels from simple to systemic using this structure, and recommend **one** level:

```markdown
- **L1 — Complete Deliverable:** [Faster artifact production] | Prerequisite: [...]
- **L2 — Surface Problems:** [Analyze raw inputs to isolate anomalies and root causes] | Prerequisite: [...]
- **L3 — Drive Decisions:** [Top 3 urgent decisions with options quantified by benefit, cost, risk] | Prerequisite: [...]
- **L4 — Redesign Mechanism:** [Continuous loop: monitor -> alert -> attribute -> recommend, backtested on history] | Prerequisite: [...]
- **Recommended:** [Single highest-ROI level and why; avoid complexity for novelty's sake]
```

### 3. Range — Cross-Disciplinary Reframing

1. **Replace nouns with verbs:** Rewrite the artifact as an outcome-oriented action with constraints (e.g., *"QBR deck"* -> *"help executives grasp true business causality and commit to decisions under uncertainty within 30 minutes"*).
2. **Select 2–3 outside fields:** Pick disciplines whose practitioners stake their reputation on that exact verb (e.g., statistics, cognitive psychology, investigative journalism, short-selling, SRE incident command).
3. **Operationalize each field:**

```markdown
- **[Discipline] — [Concrete Method]:**
  - *Why it fits:* [Specific blind spot it resolves]
  - *Inputs & tools:* [Exact data/instruments needed]
  - *Execution & verification:* [Step-by-step action + objective check]
```

## Execution Mode & Validation

- **Framing mode** *(user asks to rethink first, or Altitude `L3/L4` changes the deliverable)*: Present the compact redesign and recommended option; align before executing if interactive, or proceed with the recommendation when autonomous.
- **Execution mode** *(default when raw files/code are available and the deliverable is clear)*: State the redesigned plan briefly, then execute directly with real tools.

Before finalizing, verify:
- [ ] Raw inputs and real tools were used (or concrete gaps were named), not generic prose.
- [ ] An independent outside judge validates the conclusion.
- [ ] Complexity matches the problem—no L4 overkill on an L1/L2 task.

## References

Read [references/templates-and-cases.md](./references/templates-and-cases.md) only when the user asks for copy-pasteable prompt templates to reuse outside this session, or when you need concrete before/after benchmark examples to calibrate a Depth, Altitude, or Range rewrite.
