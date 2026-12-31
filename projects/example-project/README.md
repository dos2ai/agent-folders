# Example project

The agent's private notes on one project. Rename the folder to the project's name.

| File or folder | What it holds |
|---|---|
| `CLAUDE.md` | 10-30 lines: what the project is, who owns it, where the repo and design doc are, its limits, "read STATE.md first". Loads at the start of every session for this project. |
| `STATE.md` | what is open right now and who it waits on. Remove finished items. |
| `DECISIONS.md` | decisions in force, dated, each with why and how to apply it |
| `references/` | data for this project only |
| `assets/` | images, audio and other files for this project only |
| `tools/` | scripts for this project only |
| `repos/` | the product's own git repo, cloned here. Not part of the agent's repo. |

A limit or correction from the human that lands here is also copied, word for word, into the agent's `CLAUDE.md`. Sessions for other projects never read this folder.

When the project has no repo, sessions start here, and a `.claude/` folder here can hold the project's own skills and settings.
