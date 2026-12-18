# Agent folder template

This folder is one agent's home: everything the agent knows about how it works, and its private notes on each project it works on. Copy it, rename it to the agent's name (`rex`, `vera`), make it a git repo, and fill in `CLAUDE.md`.

Every folder here has a README.md that says what goes in it. README files never load into Claude's context; only files named CLAUDE.md do. Delete a folder the agent doesn't need yet, and add it back when it does.

## What goes where

| Folder or file | What it holds |
|---|---|
| `CLAUDE.md` | who the agent is and the rules that always hold. Loads in every session. Keep it short. |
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
- **Home session**, started in this folder: mail, planning, questions across projects, improving playbooks.
- **Project session**, started in `projects/<project>/repos/<repo>/` (or `projects/<project>/` when it has no repo): building, fixing and shipping that one project. `project-session` in `skills/reorg/` starts one.

Start a new session for each project. A session started here loads a project's CLAUDE.md as soon as it opens a file in that project, and keeps it.
