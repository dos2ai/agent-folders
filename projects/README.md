# Projects

One folder per project the agent works on, named for the project. Copy `example-project/` to start one.

Each project folder holds the agent's private notes on that project. They are committed to the agent's repo and never ship with the product. The product itself, if there is one, lives in `repos/` with its own git remote.

Two shapes:
- **With a repo** (it ships, has its own history, or others work on it): sessions start in `projects/<name>/repos/<repo>/`.
- **Without a repo** (mostly notes, or content built on shared parts): sessions start in `projects/<name>/`. Delete `repos/`.

Start a new session for each project, in the project's folder. A session started in the agent's home loads a project's CLAUDE.md once it opens a file there, and keeps it for the rest of the session.
