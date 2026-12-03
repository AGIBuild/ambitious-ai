# Cross-Domain Structural Atlas (Range Reference)

Load this reference during **Range** (Stage 2) or whenever single-discipline thinking stalls.

**How to use:**
1. Strip away domain nouns and identify the **structural core** of the problem below.
2. Pick **2–3 disciplines** whose practitioners stake their lives or capital on solving that exact structure.
3. Import their **concrete mechanism** (what they *do*, never how they *talk*), translate it into your task's primitives, and explicitly state **where the analogy breaks**.

---

| Structural Problem Core | High-Leverage Outside Disciplines | Concrete Mechanism to Import | Typical Analogy Failure Boundary |
| :--- | :--- | :--- | :--- |
| **Irreversible / high-cost failure in complex systems** | Aviation CRM & Nuclear Defense-in-Depth; SRE Incident Command | Independent safety layers (Swiss-cheese model), pre-flight checklists, explicit abort criteria, blameless causal-tree postmortems, blast-radius bulkheads | Breaks when applied to low-stakes reversible experiments (creates bureaucratic drag where fast iteration wins) |
| **System instability under delayed feedback** | Control Theory (PID loops); Supply-Chain Dynamics (Bullwhip Effect) | Measure feedback lag before tuning response gain; add damping/hysteresis to prevent oscillation; shorten sensing loops rather than over-correcting amplitude | Breaks when the environment is non-stationary or adversarial rather than governed by stable physical dynamics |
| **Users/actors gaming rules or metrics** | Mechanism Design & Auction Theory; Game Economy Balancing; Security Threat Modeling | Incentive-compatibility checks (assume rational strategic actors); sink/faucet equilibrium modeling; red-team exploit trees before launch | Breaks when behavior is driven primarily by habit, confusion, or social norms rather than rational payoff maximization |
| **High-stakes decisions under sparse or biased evidence** | Intelligence Analysis (ACH); Short-Selling & Forensic Accounting; Investigative Journalism | Competing-hypotheses matrix weighting disconfirming evidence; primary-record triangulation (cash flow vs. reported claims, logs vs. narratives); adversarial source verification | Breaks when ground truth does not yet exist (e.g., greenfield creative taste) and must be created via prototypes rather than uncovered |
| **Information overload & slow executive/user decisions** | Cognitive Psychology (Decision Load); Emergency Triage (Epidemiology/ER); Cartography | Progressive information hierarchy capped to working memory; severity-first triage (act now / watch / ignore); strip detail that does not change the decision | Breaks for audit, legal, or compliance artifacts where exhaustive traceability outweighs speed of comprehension |
| **Long-term architecture erosion & multi-team coupling** | Compilers & Type Systems; Urban Planning; Evolutionary Biology | Make illegal states unrepresentable via strict interfaces/invariants; zoning/clear public contracts with autonomous interiors; small evolvable modules with explicit fitness tests | Breaks when premature rigid zoning freezes a domain whose boundaries are still actively discovering product-market fit |
| **Overwhelming queue, congestion, or resource contention** | Queueing Theory & Network Congestion Control (TCP); Air Traffic Control | Explicit admission control and backpressure at the edge; priority lanes with hard shedding thresholds; Little's Law capacity envelopes before scaling hardware | Breaks when requests cannot be dropped, delayed, or degraded (hard real-time safety constraints require over-provisioning) |
| **Cold-start adoption, trust & behavior change** | Behavioral Economics (Default Architecture); Industrial Design (Affordances); Film Editing (Pacing) | Zero-config safe defaults with progressive disclosure; make reversible actions obvious and destructive ones high-friction; deliver first proof-of-value in the opening seconds | Breaks for expert power tools where users explicitly want dense keyboard-first control over guided simplicity |
| **Resource allocation & R&D bets under uncertainty** | Portfolio Theory & Venture Capital (Real Options); Clinical Trials (Staged Gating) | Staged capital release tied to kill/scale milestones; fund cheap high-variance probes to buy information before scaling; pre-register success/kill thresholds to prevent sunk-cost bias | Breaks when execution requires indivisible upfront commitment (e.g., core schema migration or regulatory launch) that cannot be staged cleanly |
| **Ambiguous goals or hidden root causes** | Physics (First-Principles Conservation & Limiting Cases); Litigator Cross-Examination | Test extreme boundary conditions (`0`, `1`, `infinity`, `10x`); trace conserved quantities (money, time, bytes, attention); isolate the single load-bearing premise and attack it directly | Breaks when emergent multi-factor interactions cannot be reduced to a single bottleneck variable |

---

## Transfer Checklist (Per Imported Discipline)

When writing a Range option, fill all four slots concisely:
1. **Structural match:** Which row/pattern connects this discipline to our task?
2. **Operational mechanism:** Exact technique/artifact/check from that field (action, not tone).
3. **Target translation:** Concrete inputs, tools, and steps in our system/product/analysis.
4. **Boundary condition:** Where this borrowed mechanism would mislead or over-constrain us.
