# Ambitious AI

An open Agent Skill for **GitHub Copilot**, **Cursor**, **Codex**, **Claude Code**, and other `SKILL.md`-compatible coding agents.

Built for high-leverage **Software Architecture Design**, **Product & Workflow Design**, **Technology & Business Exploration**, and **Root-Cause & Strategic Analysis**—pushing past surface-level AI output via a compounding **`Altitude -> Range -> Depth`** protocol inspired by Felix Rieseberg's [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/):

- **Altitude (`L1 -> L4`)**: Question whether the requested deliverable is a local maximum, run deletion/inversion checks, weigh decision reversibility (one-way vs. two-way doors), and climb from literal artifacts to system, workflow, or experiment redesign.
- **Range (Structural Transfer)**: Replace deliverable nouns with constrained outcome verbs, abstract the structural problem core, and import concrete mechanisms from outside disciplines (with explicit analogy failure boundaries) to generate 2–3 orthogonal options.
- **Depth (Primary Reality & Proof)**: Ground in raw artifacts, replace vague adjectives with quantitative envelopes, run 10x constraint probes, identify the deciding crux, conduct a 6-month pre-mortem, and bind conclusions to an independent outside judge and an explicit `Verified / Inferred / Assumed` evidence ledger.

## Structure

Designed with progressive disclosure so the core prompt stays compact while deep domain references load only on demand:

- [`skills/ambitious-ai/SKILL.md`](./skills/ambitious-ai/SKILL.md) — Core `Altitude -> Range -> Depth` engine, 9 failure-mode gotchas, mode/archetype routing, tool-verified evidence ledger, and verification gate
- [`skills/ambitious-ai/references/archetypes.md`](./skills/ambitious-ai/references/archetypes.md) — Specialized playbooks (`L1–L4` ladders, raw inputs, 10x probes, outside judges, pre-mortems, and output skeletons) for Software Architecture Design, Product & Workflow Design, Tech & Business Exploration, and Root-Cause Analysis
- [`skills/ambitious-ai/references/cross-domain-atlas.md`](./skills/ambitious-ai/references/cross-domain-atlas.md) — Structural isomorphism atlas mapping 10 core problem patterns to proven outside disciplines, concrete mechanisms, and analogy boundaries
- [`skills/ambitious-ai/references/templates-and-cases.md`](./skills/ambitious-ai/references/templates-and-cases.md) — Copy-pasteable prompt templates and before/after benchmark cases across all four work archetypes
- [`skills/ambitious-ai/agents/openai.yaml`](./skills/ambitious-ai/agents/openai.yaml) — Agent interface metadata

## Installation

Install globally via the [`skills`](https://skills.sh/) CLI:

```bash
# Install ambitious-ai globally for Codex, Cursor, and GitHub Copilot
npx skills add AGIBuild/ambitious-ai -g -s ambitious-ai -a codex cursor github-copilot -y

# Upgrade to the latest version
npx skills update ambitious-ai -g -y
```

## License

[MIT](./LICENSE)
