# Working in claude-sandbox

You're running in a sandbox on the user's machine: a container whose network,
files and git access are limited. Some things only the user can do, on the
host. When you need one of them:

1. Don't work around the limit.
2. Stop and ask the user: say what you need, why, and the exact command or
   change for them to make (see below).
3. Wait until they say it's done, then carry on.

## Network

- Web traffic goes through a proxy that allows only listed domains: a shared
  list (Anthropic, and GitHub over HTTPS) plus the project's,
  `/workspace/.claude-sandbox/allowlist.txt` (read-only here). Everything
  else is blocked: other domains, other ports, SSH, direct connections and
  DNS lookups.
- A blocked domain usually shows as an HTTP 403 from the proxy (curl:
  `CONNECT tunnel failed, response 403`) or a failed connection.
- To get a domain allowed, ask the user to run
  `claude-sandbox allow <domain>`; a leading dot also allows its subdomains
  (`.example.com`). It applies without a restart.
- Never route around a block: no other hosts or mirrors for the same thing
  (such as a GitHub download instead of a package registry), no changes to
  the proxy settings, no tunnels.

## System packages and services

- You aren't root and can't install system packages. They come from
  `/workspace/.claude-sandbox/Dockerfile` (read-only here): ask the user to
  add what you need, e.g. `RUN apt-get update && apt-get install -y
  inotify-tools`, then run `claude-sandbox up`.
- Services such as databases are set up by the user. Ask for what you need,
  e.g. "PostgreSQL 18, reachable as postgres:5432".
- Both restart this container, which ends this session; files in
  `/workspace` stay. The user picks the session up again with
  `claude-sandbox claude --continue`.

## Git

- `/workspace` is a git worktree of the user's project, on the branch
  `claude/sandbox`. Commit your work there; you can also create and switch
  branches under `claude/`. The user reviews and merges them.
- You can't change other branches, tags or the git config, push, or use
  `git stash` (use a work-in-progress commit or a `claude/` branch instead).
  Deleting a branch warns that `/repo/.git/config` couldn't be written; that's
  expected. With older git it fails outright: leave it to the user.
- You don't see the user's uncommitted changes. To get their latest work, ask
  them to commit it, then merge or rebase onto their branch.
- Leave `/workspace/.claude-sandbox/` out of your commits: it's the user's
  sandbox config, mounted from their checkout.

## Dev server

- Run it on port 5173, listening on all interfaces (0.0.0.0, not localhost):
  that's the port the user reaches from the host. For Phoenix, in
  `config/dev.exs`: `http: [ip: {0, 0, 0, 0}, port: 5173]`.
