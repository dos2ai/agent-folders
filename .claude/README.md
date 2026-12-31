# .claude

Claude Code's own folder for this agent. What is here applies to sessions started in the agent's folder, and the skills also reach project sessions started with `--add-dir <agent folder>`.

| Folder or file | What goes in it |
|---|---|
| `skills/<skill>/SKILL.md` | core skills: steps the agent repeats on any project. One folder per skill. |
| `agents/<helper>.md` | subagents the agent hands work to. One file per helper. |
| `rules/<topic>.md` | rules for one kind of file, with `paths:` at the top so they load only when such a file is opened. A rule without `paths:` loads every session; put it in CLAUDE.md instead. |
| `settings.json` | permissions and hooks. They apply only to sessions started in this exact folder, not to project sessions. |
| `settings.local.json` | made by Claude Code from "don't ask again" answers. Not committed. |
| `worktrees/` | made by Claude Code. Not committed. |

`agents/` and `rules/` hold only a `.gitkeep`: every `.md` file in them is read by Claude Code as a helper or a rule, so a README there would load as one.

A product's own skills, helpers, rules and settings go in the product repo's `.claude/`, not here.
