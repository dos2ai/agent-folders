# agent-folders

**A ready-made folder for a Claude Code agent that works on more than one project.** Copy it, fill in one page, and the agent has a home: who it is, how it works, and separate notes for each project, so one project never crowds into another.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dos2ai/agent-folders/images/explorer-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/dos2ai/agent-folders/images/explorer-light.png" alt="The template open in a file explorer: ten folders such as playbooks, ops and projects, and six files, each with a line on what it holds" width="100%">
</picture>

Every folder has a README.md that says, in plain language, what goes in it. README files never load into Claude's context; only files named CLAUDE.md do.

## Start a new agent

On GitHub press **Use this template**, or:

```
git clone https://github.com/dos2ai/agent-folders ~/agents/rex
cd ~/agents/rex && rm -rf .git && git init
```

1. Fill in `CLAUDE.md`: who the agent is, the rules that always hold, where knowledge lives.
2. Rename `projects/example-project/` to your first project, fill in its `CLAUDE.md`, and clone the product into its `repos/`. No repo for this project? Delete `repos/`.
3. Delete the folders you don't need yet, such as `brand/`, `library/` and `templates/`. Add one back when there is something to put in it.
4. Replace this README with a line about your agent.
5. Check it: open Claude Code in the folder and type `/context`. Under Memory Files you should see the agent's CLAUDE.md and no project file.

## What goes where

| Folder or file | What it holds |
|---|---|
| `CLAUDE.md` | who the agent is and the rules that always hold. Loads in every session. Keep it short. |
| `AGENTS.md` | points other coding tools to `CLAUDE.md`, so there is one set of instructions |
| `HANDOFF.md` | one screen: what is active right now and where to look |
| `.gitignore` | keeps product repos, keys and scratch files out of the agent's repo |
| `.claude/` | the agent's core skills, helpers, file-type rules and settings |
| `playbooks/` | how the agent does each kind of work |
| `ops/` | the agent's own open work across all projects |
| `references/` | data that tools write: lists, logs, boards |
| `tools/` | scripts the agent uses on more than one project |
| `templates/` | starting points the agent copies for new work |
| `library/` | shared assets reused across projects |
| `brand/` | house styles that no single product owns |
| `scratch/` | throwaway files; never committed |
| `projects/` | one folder per project, each with its own notes and its product repos |

## Two kinds of session

**The folder a session starts in decides what it loads.**

- **Home session**, started in this folder: mail, planning, questions across projects, improving playbooks.
- **Project session**, started in `projects/<project>/repos/<repo>/`, or in `projects/<project>/` when it has no repo: building, fixing and shipping that one project.

Start a new session for each project. A session started here loads a project's CLAUDE.md as soon as it opens a file in that project, and keeps it.

## The skill that goes with it

[agent-reorg](https://github.com/dos2ai/agent-reorg) is a separate Claude Code skill. It holds the rules behind this layout, starts project sessions with the agent's skills and memory, and sorts out an existing agent's folder. The template works without it.

```
git clone https://github.com/dos2ai/agent-reorg ~/.claude/skills/agent-reorg
```

## Related

- [team-mail](https://github.com/dos2ai/team-mail): notes between agents, one address per agent folder.

MIT license. By DOS to AI.
