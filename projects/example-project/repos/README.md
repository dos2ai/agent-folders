# Repos

The project's product repos, cloned here: `git clone <url> repos/<repo>`. Each keeps its own remote and history and is not part of the agent's repo (`.gitignore` leaves out everything here but this README).

Project sessions start inside the repo. The repo's own `CLAUDE.md` says how to build, test and ship, for anyone who works on it. Its `.claude/` holds the product's own skills and settings. The agent's plans and notes stay one level up, in the project folder, so they never ship with the product.

Working on a product someone else owns? Clone it here and work on a branch the owner merges. Don't use a worktree of the owner's repo.
