# Ambitious AI

An open Agent Skill for **GitHub Copilot**, **Cursor**, **Codex**, **Claude Code**, and other `SKILL.md`-compatible coding agents.

Reframe and execute non-trivial tasks beyond mere execution speed across three orthogonal dimensions—inspired by Felix Rieseberg's [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/):

- **Depth**: Start from raw, undigested inputs, apply real domain instruments, falsify existing assumptions, and verify outcomes via an independent outside judge instead of superficial persona roleplay.
- **Altitude**: Question whether the requested artifact is the highest-ROI goal, climbing from deliverable completion (`L1`) to problem discovery (`L2`), decision support (`L3`), or ongoing mechanism redesign (`L4`).
- **Range**: Reframe deliverable nouns into outcome-oriented verbs and operationalize concrete methods from 2–3 outside disciplines.

## Structure

- [`skills/ambitious-ai/SKILL.md`](./skills/ambitious-ai/SKILL.md) — Core skill instructions, failure-mode gotchas, dimension routing, output templates, and validation loop
- [`skills/ambitious-ai/references/templates-and-cases.md`](./skills/ambitious-ai/references/templates-and-cases.md) — Reusable prompt templates and before/after benchmark case walkthroughs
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
