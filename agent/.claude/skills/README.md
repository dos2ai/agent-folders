# Core skills

Steps the agent repeats on any project, which Claude should pick up by itself when the work calls for them. One folder per skill, each with a `SKILL.md` whose description says when to use it.

```
skills/
├─ launch-checklist/SKILL.md
└─ pii-check/
   ├─ SKILL.md
   └─ check.py
```

- Steps for one product only go in that product repo's `.claude/skills/`. There, a skill with the same name hides the agent's.
- Background knowledge for a kind of work, not steps, goes in `playbooks/`.
