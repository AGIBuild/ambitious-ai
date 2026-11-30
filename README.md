# Ambitious AI (`更有野心地使用 AI`)

An open Agent Skill for **GitHub Copilot**, **Cursor**, **Codex**, **Claude Code**, and other `SKILL.md`-compatible coding agents.

Reframe and execute non-trivial tasks beyond mere execution speed across three orthogonal dimensions:

- **Depth (`深度`)**: Start from raw, undigested inputs, apply real domain instruments, and verify outcomes via an independent outside judge instead of superficial persona roleplay.
- **Altitude (`高度`)**: Climb from artifact completion (`L1`) to problem discovery (`L2`), decision support (`L3`), or ongoing mechanism redesign (`L4`).
- **Range (`广度`)**: Reframe deliverable nouns into outcome-oriented verbs and apply concrete methods from 2–3 outside disciplines.

## Structure

- [`skills/ambitious-ai/SKILL.md`](./skills/ambitious-ai/SKILL.md) — Core skill instructions, guardrails, and routing protocols
- [`skills/ambitious-ai/references/templates-and-cases.md`](./skills/ambitious-ai/references/templates-and-cases.md) — Copy-pasteable bilingual prompt templates and benchmark case walkthroughs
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
