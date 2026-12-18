# agent-folders

**A folder layout for Claude Code agents that each work on several projects.** Each agent keeps one home with its craft: CLAUDE.md, core skills and playbooks. Each project's knowledge stays in that project's folder and loads only when the agent works on it. Every rule was tested on a working team; [TEST-RESULTS.md](skills/reorg/TEST-RESULTS.md) has the evidence.

## The problem

Give one agent a second project and its context starts to rot:

- Its CLAUDE.md fills with one product's rules, and they load while it works on another.
- One HANDOFF mixes three projects, so every session reads all three.
- Memory picks up project facts and replays them everywhere.
- You clone the agent to keep projects apart, and within weeks the two copies of every shared skill have drifted.
- You gitignore `projects/` and expect isolation. But a project's CLAUDE.md still loads the moment the agent opens any file there.

## What changes

- **One home per agent, one folder per project.** `projects/<name>/` holds the agent's private notes on it (`CLAUDE.md`, `STATE.md`, `DECISIONS.md`). The product sits in `projects/<name>/repos/<repo>/` with its own remote, so the notes never ship with it.
- **Two kinds of session.** A home session in the agent's folder handles mail and planning. A project session starts in the project's repo and loads the agent and that one project, nothing else.
- **A template agent folder,** [`agent/`](agent/), with every folder and a README.md in each that says, in plain language, what goes there and how to organize it. Copy it to start a new agent.
- **`project-session`** starts a project session with the three things it needs: the agent's skills (`--add-dir`), the agent's memory (`autoMemoryDirectory`), and the prompt placed before `--add-dir`.
- **`load-check`** shows exactly which instruction files a session in any folder loads, and why, plus its memory folder and skills. Run it after every change.
- **A rule for where each piece of knowledge goes,** including the one that is easy to miss: a limit or correction from the human stays in the agent's CLAUDE.md, even when it is about one project.

## An agent with three projects

rex builds a product sold to customers, runs a home server and tests local models:

```
rex/
├─ CLAUDE.md                     rex's role, rules that always hold, an index
├─ HANDOFF.md                    one screen
├─ .claude/skills/               launch-defaults, pii-check
├─ playbooks/launch-a-product.md
├─ ops/STATE.md
└─ projects/
   ├─ shop-kit/
   │  ├─ CLAUDE.md               the product's goal, phases, test fleet
   │  ├─ STATE.md  DECISIONS.md
   │  └─ repos/shop-kit/         the product: its own CLAUDE.md, skills, remote
   ├─ home-server/   STATE.md    no repo: sessions start in this folder
   └─ model-lanes/   STATE.md
```

```
$ load-check ~/agents/rex
loaded:
  session_start      ~/agents/rex/CLAUDE.md
  ...parents

$ load-check ~/agents/rex/projects/shop-kit/repos/shop-kit --add-dir ~/agents/rex --memory <rex memory>
loaded:
  session_start      ~/agents/rex/CLAUDE.md
  session_start      ~/agents/rex/projects/shop-kit/CLAUDE.md
  session_start      ~/agents/rex/projects/shop-kit/repos/shop-kit/CLAUDE.md
skills:  the product's 5, rex's 3
```

## Install

```
git clone https://github.com/dos2ai/agent-folders ~/src/agent-folders
ln -s ~/src/agent-folders/skills/reorg ~/.claude/skills/reorg
~/src/agent-folders/skills/reorg/project-session --test
~/src/agent-folders/skills/reorg/load-check --test
ln -s ~/src/agent-folders/skills/reorg/project-session ~/.local/bin/project-session
ln -s ~/src/agent-folders/skills/reorg/load-check ~/.local/bin/load-check
```

**New agent:** `cp -R ~/src/agent-folders/agent ~/agents/<name>`, then `git init` there and fill in its `CLAUDE.md`.
**Existing agent:** ask it to reorganize its folder with the `reorg` skill. [moving.md](skills/reorg/moving.md) has the steps and the checks to run before the commit.

The scripts need bash and Python 3 with only the standard library; `load-check` runs one short Haiku session per check.

## What's in this repo

| Path | For |
|---|---|
| [agent/](agent/) | the template agent folder: every folder, each with a README.md |
| [skills/reorg/SKILL.md](skills/reorg/SKILL.md) | the rules your agents follow |
| [skills/reorg/layout.md](skills/reorg/layout.md) | every folder option, the two shapes of project, special cases |
| [skills/reorg/moving.md](skills/reorg/moving.md) | splitting an existing folder, and moving a folder without losing memory, trust or sandbox rules |
| [skills/reorg/TEST-RESULTS.md](skills/reorg/TEST-RESULTS.md) | the tests behind each rule |
| `skills/reorg/project-session`, `skills/reorg/load-check` | the two scripts |

## Related

- [team-mail](https://github.com/dos2ai/team-mail): notes between agents, one address per agent folder.

MIT license. By DOS to AI.
