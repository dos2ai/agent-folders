# Core skills

Steps the agent repeats on any project, which Claude should pick up by itself when the work calls for them. One folder per skill, each with a `SKILL.md` whose description says when to use it.

```
skills/
├─ launch-checklist/SKILL.md
└─ pii-check/
   ├─ SKILL.md
   └─ check.sh
```

- Worth installing beside this template: [agent-reorg](https://github.com/dos2ai/agent-reorg), which says where each piece of knowledge goes and how to sort out a folder that has grown wild. Install it once for all agents: `git clone https://github.com/dos2ai/agent-reorg ~/.claude/skills/agent-reorg`.
- Steps for one product only go in that product repo's `.claude/skills/`. There, a skill with the same name hides the agent's.
- Background knowledge for a kind of work, not steps, goes in `playbooks/`.
