# claude-sandbox

[![shellcheck](https://github.com/g-andrade/claude-sandbox/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/g-andrade/claude-sandbox/actions/workflows/shellcheck.yml)

Per-project sandboxes for Claude Code: Docker containers whose only way out is
a domain-allowlisting proxy, with nftables egress firewalls, and a toolchain
image of each project's choosing.

The firewalls run in small trusted containers, not in the one Claude runs in.
Claude's container uses the project's image, treated as untrusted, and has no
capabilities, so nothing in it can weaken the isolation. A project's allowlist
and toolchain only change after you approve them on the host.

An unofficial project, not affiliated with Anthropic.

```
           internal network (no route out)                egress network
claude ───────────────────────────────────> proxy ──────────────────────> internet :80/:443
(in claude-net's network namespace)         (Squid allowlist)
  ▲
  └───────────── devport (socat) <───────── host 127.0.0.1:<dev port>
```

- **One sandbox per project** (git repository), created on first use, each with
  its own containers, networks, home directory and dev port.
- **claude** runs the project's own image: any base with a shell and apt, apk or
  dnf (Debian, Ubuntu, Alpine, Fedora, ...), with Claude Code added on top. The
  image is untrusted. Claude runs as your UID with no capabilities, set by
  `compose.yaml`, not the image. It works in its own git worktree of the
  project, at `/workspace`, and can commit only to `claude/*` branches; see
  [Git](#git). Your checkout isn't mounted, and `.claude-sandbox/` is
  read-only inside.
- **claude-net** is a small trusted container that owns claude's network
  namespace: only on an internal Docker network (no route out, no external
  DNS), with a firewall that lets it reach the proxy and nothing else.
- **proxy** allows HTTP/HTTPS (ports 80/443) only to allowlisted domains,
  never to private IPs, and never resolves names that aren't allowlisted.
- **The trusted containers** (claude-net, proxy, devport) each load their
  firewall at startup, then drop to a non-root user with no capabilities, so
  nothing running in them can change the rules. They report healthy only once
  their rules are loaded.

Nothing is installed on the host.

## Requirements

Linux with Docker Engine 28 or later and the Compose plugin (`docker compose`),
plus bash and git. Tested with Docker 29 and Compose 5; macOS and Docker
Desktop are untested.

## Setup (once)

1. Clone: `git clone https://github.com/g-andrade/claude-sandbox ~/claude-sandbox`.
   Any location works; the steps below assume this one.
2. Auth: run `claude setup-token` on the host and set `CLAUDE_CODE_OAUTH_TOKEN`
   in `~/claude-sandbox/.env` (or set `ANTHROPIC_API_KEY`). The file is created
   from `.env.example` on first run; copy it yourself to set the token first.
3. Optional, to run `claude-sandbox` from anywhere: `ln -s ~/claude-sandbox/claude-sandbox ~/.local/bin/claude-sandbox`

## Usage

From inside a project:

| Command | |
|---|---|
| `claude-sandbox claude` | Start the project's sandbox and run Claude Code with `--dangerously-skip-permissions` |
| `claude-sandbox shell` | Bash in the sandbox |
| `claude-sandbox up` | Start it, rebuilding its image if the toolchain changed |
| `claude-sandbox verify` | Check that allowed traffic works and everything else is blocked |
| `claude-sandbox denied` | List the hosts the proxy refused since it started |
| `claude-sandbox allow <domain>...` | Add domains to the project's allowlist and apply them, no restart |
| `claude-sandbox logs` | Follow the proxy log (every allowed and denied request) |
| `claude-sandbox reload` | Apply allowlist changes made by editing the file |
| `claude-sandbox info` | Settings file, worktree, dev server URL, toolchain, allowlist and services paths |
| `claude-sandbox down` / `rm` | Stop / delete the sandbox (`rm` also deletes its home directory, worktree and services' volumes; `claude/` branches stay) |

From anywhere: `claude-sandbox list`, `claude-sandbox rm <id>`, `claude-sandbox rebuild` (updates
Claude Code and base images; each sandbox rebuilds on its next start).

## Project files

`claude-sandbox` creates `.claude-sandbox/` in the project on first use. Both files are
read-only inside the sandbox, and the sandbox only uses copies you've
approved. When a file differs from its approved copy, for example after an
edit, a `git pull` or cloning someone else's repo, the next start shows the
diff and asks before applying it.

**`.claude-sandbox/Dockerfile`** picks the toolchain. Often it's one line:

```dockerfile
FROM hexpm/elixir:1.20.4-erlang-28.5.0.8-debian-trixie-20261027-slim
# or: FROM python:3.13-slim / FROM node:24-trixie-slim / FROM erlang:28-alpine
```

It builds without a context, so it can't COPY from the project; use `RUN` or
`COPY --from=<image>`. `claude-sandbox` adds Claude Code (glibc or musl build, to
match), bash, git, curl and ripgrep, plus an account for you. Changes apply on
the next `claude-sandbox up`. The default is plain `debian:trixie-slim`.

**`.claude-sandbox/allowlist.txt`** adds domains for this project on top of the shared
`proxy/allowlist.txt` (just Anthropic and GitHub). Package registries go here:

| | |
|---|---|
| JavaScript | `registry.npmjs.org` |
| Python | `pypi.org` `files.pythonhosted.org` |
| Elixir/Erlang | `hex.pm` `repo.hex.pm` `builds.hex.pm` |

A request was blocked? `claude-sandbox denied` lists what the proxy refused,
and `claude-sandbox allow <domain>` adds a domain you trust and applies it
(`.example.com` also allows subdomains). Editing the file and running
`claude-sandbox reload` works too.

The home directory (`/home/sandbox`) persists per sandbox, so Claude's config
and dependency caches (`~/.mix`, `~/.hex`, `~/.cache`, `~/.npm`) survive
restarts.

## When Claude needs something

Claude knows it's in a sandbox: `claude/sandbox-policy.md` is installed as
Claude Code's managed CLAUDE.md (`/etc/claude-code/CLAUDE.md`), which every
project loads and none can exclude. It tells Claude to stop and ask you,
rather than work around a limit, for:

- a blocked domain: `claude-sandbox allow <domain>`, no restart;
- a system package: a line in `.claude-sandbox/Dockerfile`, then
  `claude-sandbox up`;
- a service such as a database: see [Services](#services);
- your latest work: commit it, and Claude merges or rebases onto it.

It also covers how git and the dev server work here. Changing the toolchain
or services recreates the container, which ends Claude's session; files in
the worktree stay, and `claude-sandbox claude --continue` picks the
conversation up again.

## Git

Claude works in a [linked worktree](https://git-scm.com/docs/git-worktree)
of the project, created on first start in the sandbox's instance directory
(`claude-sandbox info` shows where), on the branch `claude/sandbox`. It can
commit, and create, switch and delete branches under `claude/`. Its commits
land in your repository straight away; review and merge them from your
checkout:

```sh
git log -p main..claude/sandbox
git merge claude/sandbox
```

Claude sees your branches but not your checkout's uncommitted changes. To
give it your latest work, commit it, then ask Claude to merge or rebase.
Commits use the `user.name` and `user.email` from your global git config,
copied in on each start. Nothing else from your git config is: it can hold
credential helpers, included files and commands.

**Why not just mount `.git` writable?** Git on the host runs commands that a
git directory configures: `core.fsmonitor` on every `git status`, hooks, and
more. Shell prompts that show git status run it on every prompt, and editors
when they open a project. Almost any write to `.git` reaches that: `config`
and `hooks`, but also `modules/` (submodules' own config) or a new top-level
`commondir`, which points git at another config and hooks. So the sandbox
sees your `.git` with its top level replaced by a throwaway one (lock files
and anything else written there are gone when it stops), and only these
writable:

- `objects` (except `objects/info`), for new commits
- `refs/heads/claude` and `logs/refs/heads/claude`, for its branches
- `.git/worktrees/<id>`, the worktree's own git directory (index, HEAD)

`claude-sandbox verify` checks these. What Claude can still do is data, not
code: write git objects and `claude/*` branches, which your git reads like
anything fetched from a remote.

> [!WARNING]
> **Don't run git in the worktree on the host**, nor open it in an editor
> with git integration, nor `cd` into it with a git-aware prompt. Everything
> in it, and its git directory `.git/worktrees/<id>`, is the sandbox's. Its
> `.git` file points at a path that exists only inside the sandbox, so git
> run at its top level stops with "not a git repository". A repository
> Claude creates further down (`some/dir/.git`) would work, though, with
> config Claude wrote. Look at its files with ordinary tools (`less`,
> `diff -r`), or through git from your checkout once committed.

Limits:

- `git stash` and tags don't work: their refs are outside `claude/`. Use a
  work-in-progress commit or a branch.
- Git's config is read-only, so `git branch -D` warns that it couldn't remove
  the branch's config section (the branch is still deleted).
- With git older than about 2.47 inside the sandbox (Debian bookworm has
  2.39), deleting a branch fails: that git rewrites `packed-refs`, which is
  read-only. Elixir images come in `-debian-trixie-` variants too.
- Shallow clones and the reftable ref format aren't supported.
- `claude-sandbox rm` deletes the worktree, uncommitted changes included. The
  `claude/` branches stay.

The project must be a git repository with at least one commit.
`claude-sandbox` offers to run `git init` on the host if it isn't one.

## Dev server

Inside the sandbox, run the dev server on port 5173, listening on all
interfaces (e.g. `npm run dev -- --host`). `claude-sandbox info` shows the host URL;
each project gets its own port. To reach it from a phone, set
`DEV_BIND=0.0.0.0` in the project's settings file (see `claude-sandbox info`) and run
`claude-sandbox up`. iOS needs HTTPS for service workers; run mkcert or a tunnel on
the host, not in the sandbox.

The claude container gets 8 GB of memory and 4 CPUs. To change that, set
`MEM_LIMIT` (e.g. `12g`) and `CPUS` in the settings file and run `claude-sandbox up`.

## Services

A project that needs servers next to Claude, such as a database, defines them
in a compose override on the host: `compose.override.yaml` next to the
project's settings file (`claude-sandbox info` shows the path). It's outside
the project, so nothing in the sandbox can change it. For example:

```yaml
services:
  postgres:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: dev
    volumes: [pg-data:/var/lib/postgresql]
    networks: [internal]
volumes:
  pg-data:
```

Then, in the settings file, list the ports Claude may reach and the names that
bypass the proxy, and run `claude-sandbox up`:

```sh
SERVICE_PORTS=5432
SERVICE_HOSTS=postgres
```

- **`networks: [internal]`, and no other.** That network has no route out
  and the host has no address on it. Without a `networks` key a service gets
  a default network with internet access.
- **Treat a service as part of the sandbox.** Claude can drive it (a Postgres
  superuser can run shell commands and read files), so give it nothing you
  wouldn't give Claude: named volumes only, no bind mounts of host paths
  (nor volumes backed by one), no `privileged`, `cap_add`, `devices` or host
  namespaces (`pid: host`, ...).
- Like Claude, services can reach the allowlisted domains through the proxy,
  and nothing else.
- `claude-sandbox verify` checks the first two points (except volumes backed by
  host paths). `claude-sandbox rm` deletes the services' volumes, except
  `external: true` ones, and the override file itself.

## Known limits

- Filtering is by hostname, without TLS inspection. Allowlisted CDNs (GitHub,
  Cloudflare-fronted registries) could in principle be used for domain
  fronting.
- With GitHub allowlisted, the sandbox can fetch from any repo. Remove it if
  you don't need it.
- The auth token is in the sandbox's environment, readable by anything that
  runs there, including dependencies' install scripts. It can only leave
  through allowlisted domains.
- Toolchain builds (`RUN` steps in `.claude-sandbox/Dockerfile`) run with normal
  network access, outside the sandbox; that's why they need approval.
- Running the project's code on the host (npm scripts, tests, the dev server)
  runs code Claude may have written outside the sandbox. Run it inside with
  `claude-sandbox shell` instead.
- Git on the host, run in Claude's worktree or in a repository Claude
  created, runs config Claude may have written (see [Git](#git)). Git in your
  own checkout doesn't.
- `/login` doesn't work inside, since its OAuth domains aren't allowlisted. Use
  `setup-token` or an API key.
- Approvals need a terminal. That stops anything inside the sandbox, not a
  process on the host that has a terminal of its own.
- The firewalls live in the containers' network namespaces. Getting around
  them from inside would take a kernel exploit, which would defeat host-level
  rules as well.
