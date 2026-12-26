# Reorganizing and moving an agent's folder 2026.12.26.1

## Part 1: split an existing folder into the layout
Do it in place first. The inside gives nearly all the isolation; moving the folder comes last.
1. **Freeze.** Nothing mid-run; commit and push; `git tag pre-reorg-YYYY-MM-DD`. Copy the agent's memory folder (`~/.claude/projects/<key>/memory/`) somewhere safe.
2. **Inventory.** Every file, every HANDOFF section, every memory entry gets a home (`SKILL.md`, "Where a piece of knowledge goes").
3. **Move word for word.** `git mv` files. Split HANDOFF into the project `STATE.md` files, `ops/STATE.md` and `ops/WAITING-ON-HUMAN.md`. A project fact in memory moves into that project's `DECISIONS.md` with its date. Only a path inside a line may change; a cross-reference ("see above") gets the new file named in brackets.
4. **Keep every limit at the agent level.** A limit, "never" or correction that lands in a STATE file or a project CLAUDE.md is also copied, word for word, into the agent's CLAUDE.md, with its source named. On the team these rules came from, a review found eleven limits that had moved where home sessions would never see them.
5. **Slim CLAUDE.md.** Identity, rules that always hold and a "Where knowledge lives" table. Product detail moves to `projects/<name>/CLAUDE.md`.
6. **Check before the commit.**
   - Every non-blank line of each split file at the tag appears verbatim in the new files, except titles and path-only lines.
   - Memory: entries before = moved + kept.
   - `load-check` the home folder and each project.
   - A reviewer that did not do the work reads the diff against this file.
7. **One commit.** Stage files by name. When another session has edits in the same file, stage only your lines.
8. **Keep the record.** Every reorg pass, the first and each later one, writes `playbooks/ref/README-REORG-YYYY-MM-DD.md` in the agent's own folder: a table of each file, its target folder or the archive, and why; then what was done and what waits on whom. Write the plan there before anything moves, and update it as rows are done.

## Part 2: move a folder to a new path
Close the agent's sessions first. Leave a link at the old path; it keeps most readers working. What a link does **not** cover:

| Breaks | Why | Fix |
|---|---|---|
| Memory and session history | stored under `~/.claude/projects/<key>/`, the key built from the real path | rename the folder to the new key and leave a link at the old key. Names start with `-`: write `./-Users-...` in `tar` and `ln -s`, or they are read as options |
| Trust, project MCP servers | `~/.claude.json` is keyed by path | accept the trust prompt once at the first start, or copy the entry with `jq` while no Claude Code process is running |
| Project `permissions.allow` | ignored until the new folder is trusted | as above |
| Git worktrees outside the folder | they record the old path | `git worktree repair` from the new folder, then check `git -C <worktree> status` |
| macOS sandbox `allowWrite` / `denyRead` | the sandbox matches the real path only | add a twin rule with the new path beside each old one; remove the old ones when the link goes |
| Permission allow rules that name a path | allow rules need the resolved path to match | twins, as above |
| Scripts that resolve paths and compare (`pwd -P`, `realpath` against an allow-list or prefix) | they see the new path | add the new path to their lists |
| Relative `../sibling/` paths in the agent's files | they now resolve from the new parent | links named after the old siblings in the new parent, then rewrite |
| Lookups keyed by folder name or path (mail identity, process checks by exact cwd) | the name or path changed | update them; match any cwd under the agent's home, not only the exact folder |

Then: a test session at the new path and one at the old link should both report the same memory folder (`load-check`), and `git -C <old path> rev-parse --show-toplevel` should print the new path.

Move one agent first, the one with the fewest readers, and fix the tool before the rest. Make every step safe to rerun: a run that stops halfway (an existing tag, a backup that failed) should resume, not refuse.
