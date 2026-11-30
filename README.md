# AGIBuild Skills

Reusable Agent Skills authored and maintained by **AGIBuild**, compatible with **GitHub Copilot**, **Cursor**, **Codex**, **Claude Code**, and any agent supporting the open `SKILL.md` specification.

## Available Skills

| Skill | Path | Description |
| :--- | :--- | :--- |
| [`ambitious-ai`](./skills/ambitious-ai/SKILL.md) | `skills/ambitious-ai` | Reframe and execute non-trivial tasks across **Depth** (raw inputs, domain instruments, independent validation), **Altitude** (`L1` deliverable → `L4` mechanism redesign), and **Range** (noun-to-verb reframing & cross-disciplinary methods). |

## Installation

Install globally via the [`skills`](https://skills.sh/) CLI:

```bash
# Install ambitious-ai globally for Codex, Cursor, and GitHub Copilot
npx skills add AGIBuild/skills -g -s ambitious-ai -a codex cursor github-copilot -y

# Upgrade all tracked global skills to the latest version
npx skills update -g -y
```

## Adding New Skills

Place each new skill in `skills/<skill-name>/SKILL.md` (with optional `references/`, `scripts/`, or `agents/` subdirectories) and push to `main`.

## License

[MIT](./LICENSE)
