---
name: reorg
description: Folder layout and session rules for Claude Code agents that each work on several projects: one home folder per agent with its core skills, CLAUDE.md and playbooks, one folder per project with its own CLAUDE.md, STATE.md and DECISIONS.md, product repos under projects/<name>/repos/, and a project session per piece of work so one project never loads into another. Use when setting up a new agent from the template, reorganizing an agent's folder, deciding where a piece of knowledge goes, starting work on one project, or moving an agent's folder.
---

# reorg 2026.12.26.1

One agent, one home folder, many projects, with the agent's craft shared and each project's knowledge kept out of the others. Every rule here comes from a test on a working team; `TEST-RESULTS.md` has them.

## The rule that makes it work
**The folder a session starts in decides what it loads.** Folders and `.gitignore` do not keep projects apart: Claude Code loads a project's CLAUDE.md as soon as any file in that folder is opened, and keeps it for the rest of the session. So:
- **Home session**: starts in the agent's folder. Mail, planning, cross-project questions, improving playbooks.
- **Project session**: starts in the project's repo. Building, fixing and shipping one project. Start it with `project-session AGENT_HOME PROJECT`.
- **New project, new session.** `/cd` keeps the whole conversation, so the old project comes along.

## The layout
```
<agent>/                      the agent's own git repo
├─ CLAUDE.md                  who the agent is, rules that always hold, an index. ~60 lines.
├─ HANDOFF.md                 one screen: what is active, where to look
├─ .gitignore                 projects/*/repos/, .env, scratch/
├─ .claude/skills/            core skills: steps repeated on any project
├─ playbooks/<kind>.md        how the agent does a kind of work, free of project facts
├─ ops/STATE.md               the agent's own open work across projects
└─ projects/<project>/        the agent's private notes on one project
   ├─ CLAUDE.md               10-30 lines: what it is, owner, repo, limits, "read STATE.md first"
   ├─ STATE.md                what is open now
   ├─ DECISIONS.md            decisions in force, dated, with why
   └─ repos/<repo>/           the product, its own remote; project sessions start here
```
**Start a new agent** by copying `agent/` at the top of this repo: every folder is there with a README.md that says what goes in it (README files never load into context). Every option, the two shapes of project and the special cases: `layout.md`.

## Where a piece of knowledge goes
1. **True on a different project too?** The agent's: CLAUDE.md, a playbook or a core skill. Otherwise the project's.
2. **Must it hold every time?** That level's CLAUDE.md, in one or two lines.
3. **Steps Claude should pick up by itself?** A skill. Background for a kind of job? A playbook.
4. **Would anyone else on the product need it?** The product repo (its CLAUDE.md, `DESIGN.md`, docs). Otherwise the agent's project notes, so they never ship with the product.
5. **A limit, a "never" or a correction from the human?** The agent's CLAUDE.md, word for word, even when it is about one project. Home sessions and other projects never load a project file, a status file can be trimmed, and auto mode's safety check reads only CLAUDE.md files loaded at start.

## Project sessions need three things
`project-session` does all three; by hand:
```
cd ~/agents/rex/projects/shop-kit/repos/shop-kit
claude --settings "{\"autoMemoryDirectory\":\"$HOME/.claude/projects/-Users-me-agents-rex/memory\"}" \
  "Read ../../STATE.md, then tell me what is open." --add-dir ~/agents/rex
```
The memory folder's name is the agent home's real path with every character that is not a letter or digit turned into `-`.
1. **`--add-dir <agent home>`**: skills search stops at the repo's top folder, so without it the agent's core skills don't load.
2. **The agent's memory**: memory is kept per repo; point `autoMemoryDirectory` at the agent's so corrections follow it. Project facts still go to `DECISIONS.md`, not memory.
3. **The prompt before `--add-dir`**: that flag takes a list and would swallow the prompt.
The agent's `.claude/settings.json` does not apply in a project session: put a product's permissions and hooks in the product repo.

## Rules
- **Never `@`-import a project file from the agent's CLAUDE.md.** An import loads in every session.
- **An `@../../file` import from a project CLAUDE.md** is skipped until the human approves outside imports once for that folder. Say so in the file, with a line to open it by hand meanwhile.
- **A product several agents work on has one owner.** Every other agent uses its own clone under its own `projects/<name>/repos/`, on a branch the owner merges. Not a worktree of the owner's repo: worktrees of one repo share saved approvals and auto memory.
- **One product only?** Stay in the product repo. Add `projects/` when a second appears.
- **Two agents that are really one?** Fold them: copies of shared skills drift within weeks. The second agent's repo becomes a project with a repo.
- **This isolates context, not file access.** `--add-dir` lets a project session read the agent's other projects. A hard wall needs deny rules or a sandbox.

## Check an agent
`load-check FOLDER [--add-dir HOME] [--memory DIR]` starts one tiny read-only session and lists each instruction file it loaded and why, its memory folder and its skills. Run it only on folders you trust: their project hooks run during the check. After any change:
- `load-check <agent home>`: the agent's CLAUDE.md, no project file.
- `load-check <project repo> --add-dir <agent home> --memory <agent memory>`: the agent's, that project's and the repo's CLAUDE.md, no other project's; the agent's skills are listed.

## Reorganizing or moving a folder
Steps to split an existing agent's folder into this layout, and what breaks when a folder moves (memory, trust, worktrees, sandbox rules, scripts that compare real paths): `moving.md`.

Every reorg pass keeps its record in the agent's own `playbooks/ref/README-REORG-YYYY-MM-DD.md`: the plan as a table before anything moves, then what was done and what waits on whom.
