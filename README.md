# opencode-agents

Custom [OpenCode](https://opencode.ai) agents: one orchestrator and the workers it delegates to.

## Agents

| Agent | Model | Purpose |
| --- | --- | --- |
| [Orchestrator](agents/Orchestrator.md) | `claude-agent/opus#high` | Primary agent. Plans, splits, briefs the workers below, checks and polishes the result. |
| [design](agents/design.md) | `claude-agent/opus#high` | Architecture, API and data design, UX flows, plans and specs. No code. |
| [dev](agents/dev.md) | `claude-agent/sonnet#high` | Features, bug fixes, debugging, refactors, tests. |
| [frontend](agents/frontend.md) | `claude-agent/opus#high` | Work judged by its look, in code: websites, UI, design systems, shaders, motion, scripted art. |
| [chores](agents/chores.md) | `claude-agent/haiku` | Commits, pushes, merges, conflict resolution, doc rewrites. |
| [web](agents/web.md) | `claude-agent/haiku` | Searches the web, reports findings with links. Changes no files. |
| [writer](agents/writer.md) | `claude-agent/opus#low` | Posts in your own voice, NPC lines in the character's. Uses [writing-style-skills](https://github.com/NoxLoveYa/writing-style-skills) (install it separately) and [human-writing](skills/human-writing/SKILL.md). |
| [audit](agents/audit.md) | `claude-agent/opus#high` | Reviews everything before a release. Read-only. |

Opus where judgment or taste is the product, Sonnet for the token-heavy work of writing code, Haiku for mechanical work.

## Use

Pick `Orchestrator` as the session's agent and ask for the whole task.

1. **Build**: it splits the task and runs the parts in parallel. Workers check themselves with the linter and type
   checker.
2. **Finish**: it compiles the whole, tries it, has the problems polished, then stops and delivers it to you.
3. You say what to change, and it goes through 1 and 2 again.
4. **Release**, when you say so: audit, fixes, full test suite, then the release itself.

In OpenChamber, the agents can also make the images a task needs, with the image model you chose in its settings.

Tests are written only where a break would be costly or go unnoticed. The rules are in [dev](agents/dev.md);
when tests run, and how often, is in the [Orchestrator](agents/Orchestrator.md).

## Install

```powershell
./install.ps1
```

It copies `agents/*.md` and `skills/*` to `~/.config/opencode/`. An agent that was removed or renamed here stays there
until you delete it. The agents need no global `AGENTS.md`: use yours for what is
specific to your machine, such as where builds run.

## Add an agent

1. Write `agents/<name>.md` ([docs](https://opencode.ai/v2/docs/agents)). The orchestrator picks agents by their
   `description`.
2. Add a row to the table above.
3. Run `./install.ps1`: it also adds the agent to the orchestrator's allowed subagents.
