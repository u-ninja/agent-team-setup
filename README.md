# agent-team-setup

A Claude Code skill that sets up a team of specialist agents for your project, and keeps the team in step as the project grows.

- **Shaped by your repo.** It reads the project, sizes the team to it (a small app starts with a handful of agents, a platform with many stacks gets full departments), and proposes departments of three to five agents, each owning a named slice of the code. You approve the plan before anything is written.
- **Delegation built in.** It writes `.claude/agents/`, a roster, a charter with a routing table ("the task is about → start with → then bring in"), model tiers, and a `CLAUDE.md` section telling Claude to hand any non-trivial task to the agent that owns the files.
- **Grows with the project.** A read-only audit script compares the team with the repo: directories nobody owns, paths agents claim that no longer exist, departments outside three to five agents, roster mismatches. Grow mode turns that into add, extend, split, retire or fix proposals.

## Install

In Claude Code:

```
/plugin marketplace add u-ninja/agent-team-setup
/plugin install agent-team-setup@agent-team-setup
```

Or copy `skills/agent-team-setup/` into your project's `.claude/skills/` (or `~/.claude/skills/`).

## Use

Ask Claude: "set up an agent team for this project", or later, "audit the agent team" / "add an agent for the new payments service".

To run the audit by hand:

```
python3 -I skills/agent-team-setup/scripts/audit.py /path/to/your/repo
```

## What's inside

| Path | What it is |
| --- | --- |
| `skills/agent-team-setup/SKILL.md` | The workflow: setup mode and grow mode |
| `skills/agent-team-setup/references/agent-template.md` | Template for one agent file |
| `skills/agent-team-setup/references/charter-template.md` | Template for the team charter |
| `skills/agent-team-setup/scripts/audit.py` | Read-only drift report (Python 3, no dependencies) |

## License

MIT
