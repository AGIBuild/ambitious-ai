---
name: ambitious-ai
description: >-
  Use this skill when a user tackles non-trivial software architecture design,
  product or workflow design, technology/business exploration, or root-cause
  and strategic analysis—especially when they want to push past surface-level
  AI output by grounding in primary evidence, challenging assumptions, testing
  10x constraints, generating orthogonal alternatives, rethinking whether the
  requested deliverable is the right goal, or importing cross-disciplinary
  methods—even if they do not mention "ambition", "Depth", "Altitude", or
  "Range". Do NOT use for quick lookups, typo fixes, formatting, or bounded
  single-step edits where straightforward speed is the goal.
license: MIT
metadata:
  category: "methodology"
  tags: "ambition, architecture-design, product-design, exploration, analysis, depth, altitude, range, first-principles"
  inspiration: "Felix Rieseberg - How to be more ambitious: A tutorial for humans with models"
---

# Ambitious AI

Push non-trivial **Design**, **Exploration**, and **Analysis** beyond **Speed** (doing the literal ask faster) by combining three levers: **Altitude** (questioning the goal and system boundary), **Range** (structural cross-domain transfer and orthogonal options), and **Depth** (primary reality, quantitative envelopes, 10x probes, and external proof).

## Gotchas

- **Persona trap:** Writing "like a principal architect" or "like a VP of Product" only upgrades vocabulary. Never substitute jargon for primary code/data, quantitative bounds, prototypes, or tests.
- **Self-grading trap:** Never treat AI prose as validation. Every substantive claim needs an **outside judge** (running spike/PoC, benchmark, statistical test, backtest, formal invariant check, or disconfirming primary source).
- **Single-option anchoring trap:** Polishing the first plausible architecture, product spec, or hypothesis creates an illusion of rigor. Generate 2–3 **structurally orthogonal** alternatives—including a "delete/simplify the requirement" or "10x constraint" option—before converging.
- **Adjective hand-waving trap:** Ban vague trade-offs ("more scalable", "slightly complex", "better UX"). Replace adjectives with order-of-magnitude envelopes (latency, QPS, cost, conversion, migration blast radius, reversibility).
- **Noun trap:** Framing work by artifact ("write an RFC", "design a settings screen", "make a market report") locks thinking to one template. Rewrite the noun as a constrained outcome verb first.
- **Roleplay-in-Range trap:** Importing an outside field means applying its concrete mechanism (e.g., aviation checklists, control-theory feedback loops, short-seller primary audits)—never mimicking its tone—and explicitly stating where the analogy breaks.
- **Over-engineering trap:** Ambition maximizes ROI and decision quality, not complexity. Match rigor to reversibility: reversible two-way-door tasks stay lean (`L1/L2`); irreversible one-way-door bets justify `L3/L4` and full red-teaming.

## Routing: Mode & Work Archetype

1. **Choose Execution Mode:**
   - **Single-Dimension Mode** *(use when the bottleneck is localized and the goal is locked)*: Run only **Depth**, **Altitude**, or **Range**.
   - **Triad Synthesis Mode** *(default for software architecture design, product solution design, tech/business exploration, and high-stakes analysis)*: Run **`Altitude -> Range -> Depth`** in sequence so each stage compounds the next.
2. **Load Archetype Playbook (on demand):**
   Read the matching section of [references/archetypes.md](./references/archetypes.md) before executing:
   - **Software Architecture Design** (systems, APIs, data models, distributed trade-offs, migrations)
   - **Product & Workflow Design** (feature/UX mechanisms, incentives, AI-native workflows, specs)
   - **Tech & Business Exploration** (technology selection, market/opportunity discovery, build-vs-buy, unknown problem spaces)
   - **Root-Cause & Strategic Analysis** (metrics, incidents, churn/growth attribution, reviews)

## Core Triad Protocol (`Altitude -> Range -> Depth`)

### Stage 1: Altitude — Reframe the Goal & Boundary (`L1 -> L4`)

Pause literal execution long enough to check whether the requested task is a local maximum:
1. **Real problem & next outcome:** Why does this exist, and what observable change must follow?
2. **Deletion & inversion check:** What happens if we remove this requirement, invert a core assumption, or let the system handle it upstream?
3. **Reversibility & second-order effects:** Is this a one-way or two-way door? What breaks at 10x scale, 6 months in, or under gaming/misuse?
4. **Tiered ladder (`L1 -> L4`):** Map only the relevant levels using the archetype ladder in [references/archetypes.md](./references/archetypes.md) (from `L1` literal artifact to `L4` abstraction/workflow/experiment redesign). State prerequisites and recommend **one** highest-ROI level.

### Stage 2: Range — Orthogonal Options & Structural Transfer

Widen the solution or hypothesis space before evaluating:
1. **Noun -> Verb:** Rewrite the deliverable as an outcome verb with hard constraints (time, budget, users, failure tolerance).
2. **Abstract the structural core:** Name the underlying pattern (e.g., *delayed feedback*, *irreversible choice under sparse data*, *adversarial gaming*, *coordination across untrusted boundaries*).
3. **Import 2–3 isomorphic mechanisms:** Read [references/cross-domain-atlas.md](./references/cross-domain-atlas.md) when exploring non-obvious solutions or when standard approaches feel conventional. For each imported discipline, state:
   - **Concrete mechanism** (what practitioners *do*) + **Why it resolves a blind spot**
   - **Translated primitives** (inputs, tools, concrete steps in this task)
   - **Analogy boundary** (exact condition where the transfer breaks)
4. **Synthesize 2–3 orthogonal alternatives:** Options must differ in core mechanism, not parameter tweaks.

### Stage 3: Depth — Primary Reality, 10x Probe & Adversarial Proof

Stress-test the leading options and ground execution:
1. **Primary inputs & real instruments:** Inspect the rawest available artifacts (source code, schemas, git/incident history, raw logs, RFCs, benchmarks, user verbatims) and run real tools (scripts, queries, envelope math, prototypes, tests). Name exact data gaps instead of guessing.
2. **10x constraint probe:** Force one "unreasonable" target (10x tighter latency/cost, 10x load, zero-touch onboarding, or 10x smaller scope) to expose structural bottlenecks that incremental fixes hide.
3. **Crux & competing-hypothesis test:** Identify the 1–2 **crux assumptions** that decide between options. Actively search for **disconfirming evidence** against the leading choice.
4. **Pre-mortem (Red Team):** Assume the chosen design, bet, or conclusion failed catastrophically 6 months from now. Trace 2–3 concrete failure chains from real constraints—not generic risks.
5. **Outside judge:** Specify and, where possible, execute an objective verification (working spike, benchmark, invariant/state check, statistical test, backtest, or decisive low-cost experiment).

## Output Contract & Verification Gate

- **Framing vs. Execution:** If the user asks to rethink first or `L3/L4` changes scope, present the compact framing and recommendation before heavy build work (or execute the recommended option directly when operating autonomously). When raw code/data is present and scope is clear, state the redesigned plan concisely and execute with real tools.
- **Evidence Ledger (required on non-trivial conclusions):** Separate claims into `Verified` (observed in primary artifacts/tools), `Inferred` (derived via explicit math/logic), and `Assumed` (unverified; requires validation).

Before finalizing, check:
- [ ] Primary artifacts and real tools/calculations were used (or missing sources were explicitly named).
- [ ] At least 2 orthogonal options/hypotheses were contrasted with explicit trade-off envelopes—no adjective hand-waving.
- [ ] The deciding **crux**, concrete **pre-mortem failure chains**, and an **outside judge** are stated.
- [ ] Recommended altitude matches decision reversibility—no `L4` overkill on a reversible `L1/L2` task.

## References (Load Only When Triggered)

- [references/archetypes.md](./references/archetypes.md) — Load when executing **Software Architecture Design**, **Product & Workflow Design**, **Tech & Business Exploration**, or **Root-Cause & Strategic Analysis** to get archetype-specific `L1–L4` ladders, instruments, outside judges, and output templates.
- [references/cross-domain-atlas.md](./references/cross-domain-atlas.md) — Load during **Range** or when stuck in single-role thinking to map structural problem cores to proven outside disciplines and failure boundaries.
- [references/templates-and-cases.md](./references/templates-and-cases.md) — Load only when the user requests reusable external prompt templates or when you need concrete before/after benchmark cases to calibrate output quality.
