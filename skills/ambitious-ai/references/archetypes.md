# Work Archetypes — Specialized Playbooks

Load only the section that matches the active task. Use these playbooks to ground **Altitude**, **Range**, and **Depth** in concrete inputs, instruments, outside judges, and output structures.

---

## 1. Software Architecture Design

Use for system design, service/module boundaries, API/protocol design, data modeling, scaling, reliability, migrations, and AI/agent system architecture.

### Primary Raw Inputs (Never Design in a Vacuum)
- Existing codebase boundaries, hot paths, schemas, and dependency graph
- Production telemetry, incident postmortems, latency/error percentiles (`p50/p95/p99`), and cost breakdown
- Hard operational constraints: team size, deployment cadence, SLAs, consistency requirements, migration downtime budget

### Altitude Ladder (`L1 -> L4`)
- **L1 — Local Component Design:** Design the requested service, endpoint, or module cleanly within existing boundaries.
- **L2 — Boundary & Failure Audit:** Expose hidden coupling, state-sync bugs, hot-spot contention, and failure cascades in the current or proposed design.
- **L3 — Orthogonal Architecture Trade-Offs:** Produce 2–3 structurally distinct architectures (e.g., push vs. pull, state-machine vs. event-sourced, sync vs. async, monolith-module vs. isolated worker), explicitly marking **one-way doors** (data schema, public API, consistency model) vs. **two-way doors**.
- **L4 — Invariant & Abstraction Redesign:** Change the core primitive, data ownership, or system invariant so entire failure classes (e.g., dual-write drift, manual reconciliation, retry storms) become structurally impossible.

### Depth Instruments & 10x Constraint Probes
- **Envelope math (mandatory):** Estimate storage growth, QPS, tail latency budget, memory footprint, and monthly infra/token cost across `1x`, `10x`, and `100x`.
- **10x constraint probes:** Ask *"What architecture emerges if p99 latency must be 10x lower (e.g., 200ms instead of 2s), infra cost 10x cheaper, or zero manual ops allowed?"*
- **State-transition & invariant matrix:** Enumerate every state transition under partial failure, duplicate delivery, out-of-order events, clock skew, and mid-flight deploys.
- **Migration & rollback path:** Design coexistence, dual-read/shadow-write, and zero-data-loss rollback before finalizing target state.

### Outside Judges (Objective Proof)
- Runnable spike/PoC exercising the riskiest integration seam
- Micro-benchmark or synthetic load test measuring actual p95/p99 and memory
- Property-based / chaos / idempotency test or formal state-transition table with zero unhandled cells
- Reproducible query plan (`EXPLAIN ANALYZE`) or trace profile

### Red-Team Pre-Mortem Prompts
- *Which shared state, lock, or queue silently becomes a cascading single point of failure under 5x traffic or a downstream slowdown?*
- *What partial-failure sequence leaves the database and external side effects permanently inconsistent?*
- *Six months later, which boundary forces every feature change to touch 4+ modules/services?*

### Output Skeleton

```markdown
## Problem & Hard Constraints (Envelopes + Reversibility)
- Core outcome verb: [...]
- Quantitative envelope: [QPS / data size / p99 budget / cost ceiling / team constraint]
- One-way doors: [Schema / API / consistency choices hard to reverse]

## Altitude Options (`L1 -> L4`) & Recommended Level
- L1..L4 summary + Recommended level and rationale

## Orthogonal Architectures (2–3 Structurally Distinct Options)
| Dimension | Option A (Baseline) | Option B (Orthogonal) | Option C (10x / Radical) |
| :--- | :--- | :--- | :--- |
| Core mechanism & data ownership | ... | ... | ... |
| Envelope (latency / cost / scale limit) | ... | ... | ... |
| Failure mode & blast radius | ... | ... | ... |
| Migration & reversibility | ... | ... | ... |

## Deciding Crux, Pre-Mortem & Outside Judge
- **Crux:** [1–2 assumptions that determine the winning option]
- **Pre-mortem (2–3 concrete failure chains):** [Trigger -> propagation -> user/data impact -> structural mitigation]
- **Outside judge:** [Exact spike, benchmark, invariant test, or shadow run to execute next]
- **Evidence ledger:** Verified / Inferred / Assumed
```

---

## 2. Product & Workflow Solution Design

Use for feature design, UX/interaction flows, AI-native product workflows, pricing/incentive mechanisms, onboarding/retention redesigns, and PRDs/RFCs.

### Primary Raw Inputs
- Raw user behavior: session traces, drop-off funnels, support tickets, verbatim user quotes, workarounds users already invented
- Business and operational reality: unit economics, margin/compute cost per task, activation/retention baseline, distribution channel constraints
- Existing workflow friction: exact step count, latency, handoffs, and error recovery loops

### Altitude Ladder (`L1 -> L4`)
- **L1 — Feature Spec:** Design the requested UI, prompt, or feature cleanly to spec.
- **L2 — Friction & Incentive Diagnosis:** Audit the real user job-to-be-done to pinpoint where cognitive load, trust gaps, or misaligned incentives break adoption.
- **L3 — Orthogonal Solution Paths:** Propose 2–3 genuinely different product mechanisms (e.g., configuration UI vs. smart defaults + inline override vs. background automation with approval gate) ranked by user value, build cost, and adoption risk.
- **L4 — Workflow & Value-Loop Redesign:** Eliminate the manual workflow step altogether (shift from "tool the user operates" to "outcome the system delivers with human-in-the-loop verification").

### Depth Instruments & 10x Constraint Probes
- **Job-to-be-Done & Failure-Path Walkthrough:** Trace not just the happy path, but cold start (empty state), bad input, partial failure, power-user scale, and undo/recovery.
- **10x constraint probes:** Ask *"How would this work if the user had 10 seconds instead of 10 minutes, zero onboarding tutorial, or 100x the volume of items?"*
- **Incentive & Goodhart Audit:** Check how rational users, teammates, or bots will game, ignore, or bypass the mechanism.
- **Value vs. Friction Equation:** Quantify time saved, error rate reduced, or output quality lifted vs. setup effort, trust risk, and ongoing maintenance.

### Outside Judges (Objective Proof)
- Interactive clickable prototype / working vertical slice tested on realistic messy inputs (not toy data)
- Concierge / Wizard-of-Oz trial or shadow run against real historical tasks
- Quantitative activation/completion/time-to-value metrics with explicit kill criteria
- Adversarial usability walkthrough on edge-case personas (first-time user, impatient executive, power user)

### Red-Team Pre-Mortem Prompts
- *Why do users try this once and never return on Day 7?*
- *Where does the AI/automation fail silently or produce "almost right" output that costs more time to verify than doing it manually?*
- *Which stakeholder has zero incentive to feed clean input into this workflow?*

### Output Skeleton

```markdown
## Outcome Verb & User Reality
- Functional verb: [Who achieves what outcome under what constraint]
- Baseline friction & evidence: [Verified user behavior / funnel / workflow bottlenecks]

## Altitude Options (`L1 -> L4`) & Recommended Scope
- L1..L4 summary + Recommended level (aligned with validation speed)

## Orthogonal Product Mechanisms (2–3 Options)
| Dimension | Option A | Option B | Option C (10x / Zero-Friction) |
| :--- | :--- | :--- | :--- |
| Core interaction / automation loop | ... | ... | ... |
| Time-to-value & cognitive load | ... | ... | ... |
| Trust, control & error recovery | ... | ... | ... |
| Unit economics & build cost | ... | ... | ... |

## Crux, Pre-Mortem & Validation Plan
- **Crux:** [Riskiest user-value, usability, or economic assumption]
- **Pre-mortem (2–3 adoption/trust failure chains):** [...]
- **Outside judge & kill criteria:** [Cheapest prototype/trial + numeric pass/fail threshold]
- **Evidence ledger:** Verified / Inferred / Assumed
```

---

## 3. Technology & Business Exploration

Use for technology evaluation, build-vs-buy, unfamiliar domain mapping, product/market opportunity scouting, competitive positioning, and R&D bets under high uncertainty.

### Primary Raw Inputs
- **Primary sources only** where reachable: actual source code, API docs, RFCs, benchmarks, pricing tables, SEC/financial filings, GitHub issues/changelogs, customer reviews/interviews
- Explicitly flag secondary blogs, marketing claims, and hype as `Assumed` until verified against primary artifacts

### Altitude Ladder (`L1 -> L4`)
- **L1 — Landscape Survey:** Catalog existing options, vendors, or technologies accurately.
- **L2 — Structural Map & Blind Spots:** Uncover the underlying technical/economic drivers, hidden bottlenecks, and places where industry consensus is outdated or wrong.
- **L3 — Competing Hypotheses & Ranked Bets:** Frame 2–4 falsifiable hypotheses or strategic bets, ranked by upside, feasibility, and **Value of Information (VoI)**.
- **L4 — Decisive Experiment Design:** Design (or execute) the cheapest, fastest **Minimum Viable Experiment (MVE)** or technical spike that collapses the largest uncertainty before committing resources.

### Depth Instruments & 10x Constraint Probes
- **Analysis of Competing Hypotheses (ACH):** Build an evidence-vs-hypothesis matrix. Weight **disconfirming evidence** higher than confirming evidence (one solid contradiction eliminates a hypothesis; ten anecdotes do not prove it).
- **Steelman + Short-Seller Audit:** Steelman the strongest case *for* the option you dislike, and run a hostile short-seller audit *against* your favorite option (lock-in, hidden pricing cliffs, maintenance decay, adoption ceiling, unit economics).
- **10x constraint probes:** Ask *"If underlying model/compute costs drop 10x in 12 months—or if we must reach 10x adoption with 1/5th the budget—which bets become obsolete vs. dominant?"*
- **Time-to-Truth & Option Value:** Prefer experiments that yield high information per day spent and preserve optionality.

### Outside Judges (Objective Proof)
- Hands-on technical spike / benchmark on real representative workload
- Direct primary-source verification (code inspection, issue tracker audit, pricing simulation at real volume)
- Customer/market falsification test (smoke test, paid pilot, pre-commitment) with pre-registered pass/fail threshold

### Red-Team Pre-Mortem Prompts
- *Which "consensus fact" in this space is actually vendor marketing or outdated by 12 months?*
- *What hidden cost, ecosystem lock-in, or regulatory/operational constraint only surfaces after moving from demo to production?*
- *If our top hypothesis is wrong, what observable signal would already exist today—and did we look for it?*

### Output Skeleton

```markdown
## Exploration Question & Decision Stakes
- Core decision to unlock: [What irreversible choice or bet this exploration serves]
- Time/resource budget & key unknowns: [...]

## Structural Map (Forces, Bottlenecks & Consensus Blind Spots)
- Underlying drivers & non-obvious constraints: [...]

## Competing Hypotheses / Strategic Bets (ACH Matrix)
| Evidence / Primary Signal | Hypothesis / Bet A | Hypothesis / Bet B | Hypothesis / Bet C |
| :--- | :--- | :--- | :--- |
| [Primary source / benchmark] | Supports / Contradicts / Neutral | ... | ... |

## Hostile Audit, Decisive Experiment & Recommendation
- **Short-seller critique of leading bet:** [Strongest disconfirming case]
- **Crux:** [Single unknown with highest Value of Information]
- **Decisive MVE (Outside Judge):** [Cheapest spike/test + exact pass/fail threshold]
- **Evidence ledger:** Verified / Inferred / Assumed
```

---

## 4. Root-Cause & Strategic Analysis

Use for business/product metric diagnostics, churn/conversion attribution, performance profiling, incident root-cause analysis, and recurring operational reviews.

### Primary Raw Inputs
- Raw tables, event/telemetry logs, traces, git commit history, financial ledgers—never stop at pre-aggregated dashboards or slide decks.

### Altitude Ladder (`L1 -> L4`)
- **L1 — Complete Report:** Compile accurate numbers and narrative faster.
- **L2 — Anomaly & Causal Isolation:** Separate signal from noise; isolate structural shifts and validated root causes.
- **L3 — Decision Synthesis:** Extract the **Top 3 urgent decisions** with mutually exclusive options quantified by **benefit, cost, and risk**.
- **L4 — Closed-Loop Mechanism:** Replace periodic manual reviews with continuous `monitor -> alert -> attribute -> recommend`, **backtested on historical data** to prove earlier detection.

### Depth Instruments & Outside Judges
- **Instruments:** SQL/Python cohort & survival analysis, significance/confidence tests, counterfactual sensitivity modeling, flamegraphs/traces, adversarial testing of current team beliefs.
- **Outside Judges:** Holdout prediction, statistical significance (`p`-value / CI), historical backtesting, reproducible query/script execution, independent cross-source reconciliation.

### Output Skeleton

```markdown
## Headline Finding & Falsified Assumptions
- Validated root cause(s) vs. disproven assumptions: [...]

## Quantitative Evidence & Sensitivity
- Key metrics, effect sizes, confidence bounds, and cohort/segment splits: [...]

## Altitude Recommendation (`L2/L3/L4`)
- Top 3 urgent decisions (Option | Expected Benefit | Cost | Risk | Reversibility)
- Mechanism upgrade (if recurring): [Continuous loop + historical backtest criteria]
- **Outside judge & Evidence ledger:** [Script/test/backtest results | Verified / Inferred / Assumed]
```
