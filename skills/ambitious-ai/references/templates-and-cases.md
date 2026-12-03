# Ambitious AI — Prompt Templates & Benchmark Cases

Load this reference only when the user wants copy-pasteable prompt templates for reuse outside this session, or when calibrating output quality against concrete before/after examples.

---

## 1. Reusable Prompt Templates

### Full Triad Prompt (Design / Exploration / High-Stakes Analysis)

```text
Do not jump straight into a surface-level answer. Work through this task in three stages:
1. Altitude: Identify the real underlying problem, check if any requirement can be deleted or inverted, and map tiered options (L1 literal output -> L4 system/workflow/experiment redesign) with reversibility noted. Recommend the single highest-ROI level.
2. Range: Rewrite the deliverable noun as a constrained outcome verb, abstract its structural core, and import 2–3 concrete mechanisms from outside disciplines (plus where each analogy breaks) to generate 2–3 structurally orthogonal options.
3. Depth: Ground in primary inputs/constraints, quantify envelopes (no vague adjectives), run one 10x constraint probe, name the deciding crux, run a 6-month pre-mortem with concrete failure chains, and define an independent outside judge. Separate Verified facts, Inferred logic, and Assumed premises.
```

### Depth Prompt (Method Shift Over Roleplay)

```text
I want a deeper version of this task, not a bigger one. Before executing, answer four questions:
1. What would a top-1% practitioner do here that I am not asking for?
2. What rawest primary material (code, logs, schemas, filings, verbatims) would they start from instead of summaries?
3. Which concrete instruments, quantitative envelopes, or 10x constraint probes would they run?
4. Other than your judgment or mine, what independent outside judge proves the result holds?
Then redesign the task based on these four answers and execute it.
```

### Altitude Prompt (`L1 -> L4` Task Reframing)

```text
I am about to do the following task: [TASK]. Pause execution and help me rethink it:
1. What underlying problem is this trying to solve, and what observable outcome should follow?
2. What happens if we delete a constraint, invert an assumption, or solve it upstream?
3. Present tiered options from simple to systemic (L1 -> L4), note reversibility (one-way vs. two-way door), prerequisites, and second-order effects, and recommend the single highest-ROI option without adding complexity for novelty's sake.
```

### Range Prompt (Structural Isomorphism Across Disciplines)

```text
Step outside single-role thinking. First rewrite this deliverable noun as a constrained outcome verb and name its underlying structural pattern. Then find 2–3 outside disciplines whose practitioners solve that exact pattern:
1. What concrete mechanism do they perform (not tone/roleplay), and what blind spot does it resolve here?
2. Specify the translated inputs, tools, execution steps, objective verification, and the boundary where the analogy breaks.
```

---

## 2. Benchmark Before/After Cases

### Case 1 — Software Architecture Design (Webhook & Billing Event Sync)

| Dimension | Shallow Default Output | Ambitious Triad Output |
| :--- | :--- | :--- |
| **Altitude** | Designs a retryable webhook handler (`L1`) with exponential backoff. | Recognizes billing drift is a **one-way door**. Compares `L1` webhook retries vs. `L3` idempotent outbox + reconciliation worker vs. `L4` making ledger state derive from immutable payment events with periodic provider-snapshot diffing. Recommends `L3` now + clean seam to `L4`. |
| **Range** | Pure backend CRUD mental model. | Imports **Double-Entry Accounting** (immutable ledger entries, never overwrite balances) + **TCP Congestion / Admission Control** (per-tenant backpressure & dead-letter isolation) + **Compiler Invariants** (unique idempotency key constraint enforced at DB layer). Notes accounting analogy breaks on ephemeral UI preview state. |
| **Depth & Judge** | "More scalable and reliable; slightly higher complexity." | Quantifies `10x` burst envelope (5k webhooks/min, DB lock contention threshold), runs a **10x probe** (*zero manual billing tickets under 30-min downstream outage*), traces a **Pre-Mortem** (out-of-order `refund` arriving before `charge.succeeded`), and verifies via an executable **idempotency + out-of-order property test** as the outside judge. |

### Case 2 — Product & Workflow Design (AI Code-Review / Approval Assistant)

| Dimension | Shallow Default Output | Ambitious Triad Output |
| :--- | :--- | :--- |
| **Altitude** | Designs a settings page + PR comment bot (`L1`) that posts a 10-bullet summary on every PR. | Challenges the goal: engineers ignore noisy bots. Climbs to `L3` (auto-silence low-risk changes, surface only high-confidence bug/invariant findings inline with one-click fix) and `L4` (pre-PR local verification loop that catches issues before review). Recommends `L3` first (two-way door, fastest signal). |
| **Range** | Generic SaaS dashboard & chatbot framing. | Noun -> Verb: *"Cut median PR defect escape and review wait time without adding alert fatigue."* Imports **ER Triage** (3-tier severity gating: block / warn / silent log) + **Behavioral Default Architecture** (zero-config defaults, opt-in strictness) + **Aviation Checklists** (short, high-signal verification items only). |
| **Depth & Judge** | Lists "pros: faster reviews; cons: false positives." | **10x probe**: *What if the bot is capped to at most 2 comments per PR and must earn >70% accept rate?* **Pre-Mortem**: false-positive fatigue causes engineers to mute the bot by Day 14. **Outside judge**: replay bot against last 100 merged PRs with known production regressions and measure precision/recall before live rollout. |

### Case 3 — Tech & Business Exploration (Adopting Local-First Sync vs. Server-State Architecture)

| Dimension | Shallow Default Output | Ambitious Triad Output |
| :--- | :--- | :--- |
| **Altitude** | Produces a balanced blog-style pros/cons table comparing ElectricSQL, Replicache, and standard REST/GraphQL (`L1`). | Frames the real stakes (`L3/L4`): schema + auth model is a **one-way door**. Shifts goal from "pick a trendy library" to "collapse the top two uncertainties (multi-tenant auth filtering + conflict semantics) in 3 days before committing." |
| **Range** | Pure frontend developer lens ("optimistic UI feels snappy"). | Imports **Intelligence ACH** (evidence-vs-hypothesis matrix) + **Short-Seller Primary Audit** (inspect open GitHub issues, memory limits on 100k rows, egress/hosted pricing cliffs) + **Real Options / Clinical Staged Gating** (define kill criteria before full migration). |
| **Depth & Judge** | Summarizes vendor docs as facts. | Marks vendor benchmarks as `Assumed`. Identifies **Crux**: *Does offline multi-user editing happen in >5% of real sessions, or is sub-100ms read latency the actual need?* **Outside judge**: 2-day spike benchmarking realistic 50k-row dataset with real permission rules + log query on historical offline session rate; if offline edits <1%, adopt simpler read-cache + optimistic mutations instead. |

### Case 4 — Root-Cause & Strategic Analysis (Customer Churn & Quarterly Business Review)

| Dimension | Shallow Default Output | Ambitious Triad Output |
| :--- | :--- | :--- |
| **Altitude** | Updates slide template in 1 hour (`L1`) and lists generic churn guesses ("UX, onboarding, competitors"). | Climbs from `L1` QBR deck -> `L2` raw-data anomaly isolation (mid-August retention drop of 28%) -> `L3` Top 3 urgent decisions quantified by benefit, cost, and risk -> `L4` continuous `monitor -> alert -> attribute -> recommend` loop backtested on history to catch drops weeks earlier. |
| **Range** | Single analyst/PM lens. | Noun -> Verb: *"Enable executives to grasp true causality and decide under uncertainty in 30 minutes."* Imports **Statistics** (confidence tests to filter noise), **Cognitive Psychology** (decision-load hierarchy), and **Investigative Journalism** (triangulate primary logs against summary metrics). |
| **Depth & Judge** | Unfalsifiable prose clichés. | Loads raw `user_churn_raw.csv` event logs, adversarially tests the team's onboarding assumption, runs Python/SQL survival tests (`p < 0.01`), surfaces an unspotted early signal (missing core action within 72h predicts churn spike), and validates on holdout data as the outside judge. |
