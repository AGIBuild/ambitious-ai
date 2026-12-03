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
- **Ceremony trap (cut repetition, never cut evidence):** Never restate the same risks, mitigations, or analogies across sections just to fill a template; weave borrowed mechanisms directly into the options and spell out any `L1–L4` label in plain language. **Never compress away primary facts:** every concrete defect, incident metric, subgroup breakdown, vendor caveat, and hard constraint from the input artifacts must appear explicitly once where it informs the decision.
- **Epistemic & constraint fidelity:** Preserve exact observed figures (never round small nonzero rates like `0.8%` to "none"), preserve hard SLA/security mandates verbatim (never silently relax a strict requirement to `99%`), and state physical/security limits honestly.
- **Over-engineering trap:** Ambition maximizes ROI and decision quality, not complexity. Match rigor to reversibility: reversible two-way-door tasks stay lean (`L1/L2`); irreversible one-way-door bets justify `L3/L4` and full red-teaming.

## Routing: Mode & Work Archetype

1. **Choose Execution Mode:**
   - **Single-Dimension Mode** *(use when the bottleneck is localized and the goal is locked)*: Run only **Depth**, **Altitude**, or **Range**.
   - **Triad Synthesis Mode** *(default for software architecture design, product solution design, tech/business exploration, and high-stakes analysis)*: Run **`Altitude -> Range -> Depth`** in sequence so each stage compounds the next.
2. **Load Archetype Playbook (targeted read):**
   Read only the matching section of [references/archetypes.md](./references/archetypes.md) (check its top index for line ranges) before executing:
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
4. **Tiered ladder (`L1 -> L4`):** Map only the relevant levels using the archetype ladder in [references/archetypes.md](./references/archetypes.md), spelling out what each level means in plain language. State prerequisites and recommend **one** highest-ROI level.

### Stage 2: Range — Orthogonal Options & Structural Transfer

Widen the solution or hypothesis space before evaluating:
1. **Noun -> Verb:** Rewrite the deliverable as an outcome verb with hard constraints (time, budget, users, failure tolerance).
2. **Abstract the structural core:** Name the underlying pattern (e.g., *delayed feedback*, *irreversible choice under sparse data*, *adversarial gaming*, *coordination across untrusted boundaries*).
3. **Import 1–3 isomorphic mechanisms (only if genuinely additive):** Read [references/cross-domain-atlas.md](./references/cross-domain-atlas.md) only when single-role options feel conventional or stuck. Integrate each borrowed mechanism directly into the proposed design/options (no separate filler prose), noting the exact condition where the transfer breaks.
4. **Synthesize 2–3 orthogonal alternatives:** Options must differ in core mechanism, not parameter tweaks.

### Stage 3: Depth — Primary Reality, 10x Probe & Adversarial Proof

Stress-test the leading options and ground execution:
1. **Primary inputs & tool-verified math:** Inspect the rawest available artifacts (source code, schemas, git/incident history, raw logs, RFCs, benchmarks, user verbatims). Whenever local data, logs, or code exist, run actual scripts/queries/tests to verify calculations or reproduce defects instead of doing mental math—and cite the reproducible check in your output. Name exact data gaps rather than guessing.
2. **10x constraint probe:** Force one "unreasonable" target (10x tighter latency/cost, 10x load, zero-touch onboarding, or 10x smaller scope) to expose structural bottlenecks that incremental fixes hide.
3. **Single #1 crux & disconfirming search:** Rank the uncertainties and declare **one #1 highest-Value-of-Information crux** that decides between options (list a secondary crux only if strictly independent). Actively search for **disconfirming evidence** against the leading choice.
4. **Pre-mortem (Red Team):** Assume the chosen design, bet, or conclusion failed catastrophically 6 months from now. Trace 2–3 concrete, **non-redundant** failure chains from real constraints—do not recycle risks already covered in the option table.
5. **Outside judge:** Specify—and execute when local files/runtime permit—an objective verification (working spike, benchmark, invariant/state check, statistical test, backtest, or decisive low-cost experiment).

## Output Contract & Verification Gate

- **Framing vs. Execution:** If the user asks to rethink first or `L3/L4` changes scope, present the compact framing and recommendation before heavy build work (or execute the recommended option directly when operating autonomously). When raw code/data is present and scope is clear, state the redesigned plan concisely and execute with real tools.
- **High-signal, complete evidence:** Keep structure tight—state each fact, risk, or mitigation once without cross-section padding—while retaining every concrete defect, subgroup stat, hard SLA, and verifiable acceptance gate from primary inputs.
- **Evidence Ledger (required on non-trivial conclusions):** Give a concise `Verified` list of primary artifacts/scripts/commands checked (do not re-copy full tables), followed by `Inferred` leaps and `Assumed / Unresolved` gaps that could flip the decision.

Before finalizing, check:
- [ ] Every concrete defect, key subgroup figure, vendor caveat, and hard SLA from primary artifacts is explicitly accounted for, and local code/data was verified with real tools/scripts (cited reproducibly).
- [ ] At least 2 truly orthogonal options/hypotheses are contrasted with explicit quantitative envelopes—no adjective hand-waving or overlapping options.
- [ ] **One #1 deciding crux**, non-redundant **pre-mortem failure chains**, and an **outside judge** with strict pass/fail gates are stated without cross-section repetition.
- [ ] Recommended altitude matches decision reversibility—no `L4` overkill on a reversible `L1/L2` task.

## References (Load Only When Triggered)

- [references/archetypes.md](./references/archetypes.md) — Load **only the matching section** (see its top line-range index) for **Software Architecture Design**, **Product & Workflow Design**, **Tech & Business Exploration**, or **Root-Cause & Strategic Analysis**.
- [references/cross-domain-atlas.md](./references/cross-domain-atlas.md) — Load **only** when single-role options feel conventional or stuck during **Range**; skip if strong orthogonal mechanisms already emerged.
- [references/templates-and-cases.md](./references/templates-and-cases.md) — Load **only** when the user requests reusable external prompt templates or when calibrating output quality against before/after examples.
