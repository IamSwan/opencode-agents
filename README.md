# opencode-agents

Custom [OpenCode](https://opencode.ai) agents: one orchestrator and the workers it delegates to.

## Agents

| Agent | Model | Purpose |
| --- | --- | --- |
| [Orchestrator](agents/Orchestrator.md) | `claude-agent/opus#high` | Primary agent. Plans, splits the request, briefs the workers below, checks their results. |
| [design](agents/design.md) | `claude-agent/opus#high` | Architecture, API and data design, UX flows, plans and specs. No code. |
| [dev](agents/dev.md) | `claude-agent/sonnet#high` | Features, bug fixes, debugging, refactors, tests. |
| [frontend](agents/frontend.md) | `claude-agent/opus#high` | Work judged by its look, in code: websites, UI styling and polish, design systems, shaders, motion. |
| [audit](agents/audit.md) | `claude-agent/opus#high` | Reviews a diff, branch, PR or repo: bugs, security, load, tests, structure, cuts. Read-only. |
| [chores](agents/chores.md) | `claude-agent/haiku` | Commits, pushes, pulls, merges, conflict resolution, doc rewrites. |
| [web](agents/web.md) | `claude-agent/haiku` | Searches the web, reads pages, reports findings with links. Changes no files. |
| [writer](agents/writer.md) | `claude-agent/opus#low` | Writes or rewrites texts so they read human, or lists the AI writing tics in a text. |

Models follow cost per task times quality: Opus where judgment is the product (planning, design, and reviewing, since
a missed bug costs more than the extra tokens); Sonnet at high for the token-heavy work of writing code, except code judged by its look, where taste is the product
and `frontend` runs Opus; Haiku for
mechanical git and doc work and for web lookups. The writer runs Opus at low: prose quality needs the larger model,
not long reasoning.

`writer` loads the [`human-writing`](skills/human-writing/SKILL.md) skill. `install.ps1` installs it with the agents.

## Use

Pick `Orchestrator` as the session's agent and ask for the whole task. It sends each part to the worker whose
description fits, and does a part itself when none fits or when it is too small to brief (a one-line edit, the commit).
The workers are subagents only, so the agent picker shows just `Orchestrator`.

## Install

Copy the agent files and the skills they use into your global OpenCode folder:

```powershell
./install.ps1
```

Or by hand: copy `agents/*.md` to `~/.config/opencode/agents/` and each folder in `skills/` to
`~/.config/opencode/skills/`. OpenCode picks them up without a restart.

Models use the `claude-agent` provider. Edit the `model:` line in each file if you use another provider.

## Add an agent

1. Write `agents/<name>.md` (frontmatter + system prompt, see the [agents docs](https://opencode.ai/v2/docs/agents)).
   Its `description` is what the orchestrator routes by: say what it does and its model.
2. Add a row to the table above.
3. Run `./install.ps1`. It adds the agent to the orchestrator's allowed subagents, then installs everything.
