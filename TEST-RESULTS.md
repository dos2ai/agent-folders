# Test results 2026.12.18.1

Why the layout in `SKILL.md` looks the way it does. Each rule there comes from a result below.

**Where:** a working team of more than a dozen Claude Code agents on one Mac, reorganized on 2026-12-17 and 2026-12-18. Three agents were split into this layout and one folder was moved to a new path. **Version:** Claude Code 2.1.351 and 2.1.352, macOS. **Who ran them:** the session doing the work, plus four independent reviewer sessions that re-ran every check without seeing the first results. The agents in this file are renamed: **rex** is a builder with a product sold to customers, **vera** a video producer who absorbed a cloned agent, **biscuit** a designer working on six products.

## How
Load tests used real agent folders, read-only. An `InstructionsLoaded` hook logged every instruction file loaded and the reason (`session_start`, `nested_traversal`, `include`). Each session was `claude -p "Reply ok" --model haiku --no-session-persistence --tools ""` from the folder under test, and the init event gave its memory folder and skills. `load-check` in this repo is that test as a script.

## 1. Folders don't isolate; the start folder does
| Test | Result |
|---|---|
| Session in rex's home, then one file in a product repo read | that repo's CLAUDE.md loaded then (`nested_traversal`) and stayed for the session |
| Session in rex's home, nothing opened | no project file loaded |
| Session started inside the product repo | rex's CLAUDE.md and every parent loaded at `session_start` |
| `rg` from the home folder | skipped the gitignored `projects/*/repos/` |

**So:** one session per project, started in the project. `.gitignore` keeps products out of commits and searches, not out of context.

## 2. Each session gets the agent plus one project
| Start folder | Loaded at start | Memory | Result |
|---|---|---|---|
| rex, product repo, `--add-dir` rex | rex's, the project's and the repo's CLAUDE.md | rex's | pass |
| rex, home and two projects without repos | rex's, plus that project's only | rex's | pass |
| vera, the absorbed agent's repo, `--add-dir` vera | vera's, the project's and the repo's CLAUDE.md | vera's | pass |
| vera, home | vera's only | vera's | pass |
| biscuit, home | biscuit's only. A one-product architecture file that used to load in every session no longer did | biscuit's | pass |
| biscuit, each of six projects | biscuit's and that project's only | biscuit's | pass |

## 3. Skills stop at the repo's top folder
| Start folder | Skills |
|---|---|
| rex's product repo, no `--add-dir` | the product's 5 only |
| same, `--add-dir` rex's home | the product's 5 plus rex's 3 |
| vera's absorbed repo, `--add-dir` vera | the repo's 3 and vera's 3; where both had a skill of the same name, only the repo's copy was listed |

**So:** project sessions always pass the agent's home with `--add-dir`. A product that needs its own variant of a skill keeps it in the product repo, and it wins there.

## 4. Settings stay put; memory can be shared on purpose
| Test | Result |
|---|---|
| An `env` value in the agent's `.claude/settings.json` (a throwaway copy of the layout) | set in a home session, unset in a nested repo session |
| `--settings '{"autoMemoryDirectory": "<agent memory>"}'` in a project session | the session reported the agent's memory folder |
| A moved folder: session at the new path, and one at a link left at the old path | both reported the same new memory folder (8 entries found) |

**So:** product permissions and hooks go in the product repo. Each agent has one memory, which is why project facts go to `DECISIONS.md` and limits go to CLAUDE.md.

## 5. Imports and trust
| Test | Result |
|---|---|
| `@../../architecture.md` in a project CLAUDE.md | skipped until outside imports are approved for that folder |
| a link to the file placed inside the project folder | also skipped |
| a real copy inside the project folder | loaded as `include` |
| first session in a moved folder | "workspace has not been trusted": its project `permissions.allow` was ignored |

## 6. What a link at the old path covers after a move
| Test | Result |
|---|---|
| git through the old path | works; `rev-parse --show-toplevel` prints the new path |
| a worktree outside the folder | broken until `git worktree repair`, fine after |
| macOS sandbox write and read rules through the link | no effect; the sandbox matches the real path, so new-path twin rules were added (81 of them) |
| two scripts that compare the real path to an allow-list | refused until the new path was added |
| mail identity by folder | resolved the link and picked the longest registered folder: a repo inside another agent's folder kept answering to the absorbed agent's name |
| "is this agent running" by exact working folder | missed sessions started in a project |
| `tar` and `ln -s` on memory folder names (`-Users-...`) | read as options; the first run stopped at the backup |

## 7. Nothing lost
| Agent | Word for word | Memory |
|---|---|---|
| rex | every line of the old CLAUDE.md, HANDOFF, TODO and log found in the new files, apart from titles and path-only lines | untouched |
| vera | every line found, apart from titles, path-only lines and one line that dropped a private folder name | 58 = 16 moved, bodies verbatim, + 42 kept |
| biscuit | every line found, apart from titles, the moved import line and one heading | 78 = 21 moved, bodies verbatim, + 57 kept byte-identical |

An independent review found one design gap, fixed the same day: eleven limits had moved into status files and a project CLAUDE.md that home sessions and other projects never load. The rule is now that limits stay in the agent's CLAUDE.md (`SKILL.md`, rule 5).

## 8. Launcher
Ten cases of a project launcher run against a stand-in `claude`: home and project sessions for three agents, a project with no repo, the absorbed agent, and a missing project. Every case got the right start folder, the agent's memory folder, `--add-dir` after the prompt, and the agent's mail name. A missing project exited with an error. Home sessions produced the same command line as before the change. `project-session --test` in this repo covers the same cases.

## Not tested
- Whether `.mcp.json` in the agent's home reaches project sessions.
- Whether trusting a parent folder covers agent folders moved under it (each moved agent asked again).
- Interactive first starts of project sessions; the launcher was tested with a stand-in `claude`.
