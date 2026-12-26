# The full layout 2026.12.26.1

A ready-made copy of this layout, with a README.md in each folder, is `agent/` at the top of this repo.

**Always** = every agent has it. **Optional** = only when there is something to put in it; an empty folder is clutter. **Auto** = Claude Code or a tool makes it.

## Top level
```
~/agents/                     one folder per agent, named for the agent
├─ CLAUDE.md                  Optional. Loads for every agent in every session: under 20 lines or none.
├─ rex/  vera/  biscuit/ ...
~/team/                       shared rules, the launcher, boards; one owner
```
Group agents by name, not by team (`~/agents/biscuit/`, not `~/design-team/styles/`): one folder per agent makes permission rules one line per agent.

## Inside an agent
```
<agent>/
├─ CLAUDE.md                 Always. Identity, rules that always hold, "Where knowledge lives" index.
│                            Every limit and correction from the human. No project facts, no @ import of a project file.
├─ HANDOFF.md                Always. One screen: what is active and where to look.
├─ .gitignore                Always. projects/*/repos/, .env, scratch/.
├─ .env                      Optional. Keys; never committed, never copied into a project.
├─ .mcp.json                 Optional. Connections for home sessions; check /mcp in a project session before relying on one.
├─ .claude/
│  ├─ skills/<skill>/        Always. Core skills.
│  ├─ agents/<helper>.md     Optional. Subagents.
│  ├─ rules/<topic>.md       Optional. File-type rules with paths:. A rule without paths: loads every time; use CLAUDE.md.
│  ├─ settings.json          Optional. Applies only to sessions started in this exact folder.
│  ├─ settings.local.json    Auto. "Don't ask again" answers.
│  └─ worktrees/             Auto. Gitignore it.
├─ playbooks/<kind>.md       Always. One per kind of work: launch-a-product.md, render-a-reel.md.
│  ├─ ref/<kind>/            Optional. Long detail behind a playbook.
│  └─ ref/README-REORG-YYYY-MM-DD.md   One per reorg pass. The record: what moved, changed or was removed, and what waits on whom.
├─ ops/STATE.md              Always. The agent's own open work across projects.
├─ ops/WAITING-ON-HUMAN.md   Optional. Questions and approvals waiting for the human.
├─ references/               Optional. Data tools write; no instructions.
├─ tools/                    Optional. Scripts used on more than one project, with tests.
├─ templates/  library/      Optional. Starting points; shared assets.
├─ brand/                    Optional. House styles no single product owns (a designer agent).
├─ scratch/                  Optional. Gitignored throwaway files.
└─ projects/                 Always, once there are two projects.
   └─ <project>/             Tracked in the agent's repo.
      ├─ CLAUDE.md           Always. 10-30 lines. Loads at start for sessions in this project.
      ├─ STATE.md            Always. What is open now; done items removed.
      ├─ DECISIONS.md        Optional. Decisions in force, dated, with Why and How to apply.
      ├─ RULES.md            Optional. Only if the rules outgrow CLAUDE.md.
      ├─ references/ assets/ tools/    Optional. This project only.
      ├─ .claude/settings.json, .claude/skills/   Optional. Only when the project has no repo.
      └─ repos/<repo>/       Optional, gitignored by the agent. The product, with its own remote.
         ├─ CLAUDE.md        How to build, test and ship, for anyone who works on it.
         ├─ DESIGN.md        Optional. The product's style guide, read by every agent.
         ├─ docs/            Optional. Architecture and specs; point to them, don't import them all.
         └─ .claude/         Optional. The product's own skills, agents, rules, settings, worktrees.
```

## Why the notes sit outside the product repo
A product can ship to customers. The agent's plans and notes must not ship with it. `projects/<name>/STATE.md` sits beside `repos/`, out of the product's history, and `projects/<name>/CLAUDE.md` still loads at start because it is a parent folder of the repo.

## Two shapes of project
| | Project with its own repo | Project without one |
|---|---|---|
| Example | a product sold to customers; a comic series with its own Remotion repo | video series sharing one workspace; a home-server project that is mostly notes |
| Session starts in | `projects/<name>/repos/<repo>/` | `projects/<name>/` |
| Agent's core skills | need `--add-dir <agent home>` | load by themselves |
| Memory | point it at the agent's | the agent's (same repo) |
| Use when | it ships, has its own history, or another agent works on it | it is mostly notes or content on shared parts |

## Special cases
- **A designer across many products.** Each product's style guide lives in the product repo as `DESIGN.md`, so every agent reads the same one. The designer keeps the craft in playbooks and `brand/`, and each `projects/<name>/CLAUDE.md` points to that product's guide. A one-product architecture file is imported only from that project's CLAUDE.md.
- **A product someone else owns.** Work in your own clone under `projects/<name>/repos/`, on a branch the owner merges. Not a worktree of the owner's repo.
- **An agent cloned to keep projects apart.** Fold it back. The clone's repo becomes a project with a repo; leave a link at its old path while readers are updated.
- **A production checkout.** Don't move it or commit to it in a reorg. Give the agent a separate home and add the checkout to its sessions.
