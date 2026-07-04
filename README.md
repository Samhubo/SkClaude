# SkClaude

All the skills needed for a better Claude experience — a collection of handcrafted
[Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) that enhance
Claude's capabilities, improve workflows, and unlock new ways to work with the model.

Each skill is self-contained, reusable, and focused on a single purpose.

## Skills

| Skill | What it does |
|---|---|
| [`commit`](commit/) | Stage the right changes and create a clean conventional-commit from the actual diff. |
| [`compare`](compare/) | Evaluate two or more options against what matters and end with a clear recommendation. |
| [`debug`](debug/) | Find and fix a bug through disciplined hypothesis-testing instead of trial-and-error. |
| [`triage`](triage/) | Turn a stack trace, failing test, or CI log into a root cause and minimal fix plan. |
| [`skill-smith`](skill-smith/) | Author or refine a Claude Code skill in a compact, token-lean style. |
| [`fable-mode`](fable-mode/) | Work in Claude Fable 5's style — decisive, token-lean, verified end-to-end. |
| [`sysfix`](sysfix/) | System troubleshooting on CachyOS/Arch (Hyprland, NVIDIA, Steam/Proton). |
| [`SiteAutomation`](SiteAutomation/) | End-to-end workflow for building & deploying static customer landing pages. |

## Install

Each skill is a folder containing a `SKILL.md`. To install one, copy its folder into your
skills directory:

```bash
# user-level (available in every project)
cp -r <skill> ~/.claude/skills/

# or project-level
cp -r <skill> .claude/skills/
```

Claude Code auto-discovers skills there and loads a skill when its description matches
what you're doing.

## Contributing

Community feedback and suggestions are welcome — open an issue or PR. New skills should
stay modular, self-contained, and focused on one job.
