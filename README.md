# agent-env

Formerly `codingenv` in a self-hosted Gitea `docker-images` repo; moved here
with its history. Image: `ghcr.io/linuxrrze/agent-env` (built and published by
GitHub Actions).

A self-hosted **code-development sandbox**: an Ubuntu container with a basic
**Node.js/npm** and **Python** build environment, the **Claude Code**
(`claude`) and **opencode** CLIs plus **herdr** (the runtime your coding
agents live on) and **roamgate** (a web UI for herdr sessions — the
standalone `roamgate` binary, formerly `herdr-studio`/`herdr-gui`, pinned to
a GitHub release) and the **GitHub / GitLab / Gitea CLIs** (`gh`, `glab`,
`gt`) preinstalled, and **OpenSSH** on port 2222.
Your home (or just the tools' state dirs) is bind-mounted in and the sandbox
runs as **your host user id**, so anything it writes is owned by you on the
host (no root-owned litter, no `sudo` needed afterwards).

Besides the usual build basics (`build-essential`, `git`, `jq`, `ripgrep`,
`fd`, `tmux`/`screen`, `rsync`, `sqlite3`, ...) it ships:

- **Linters for this kind of repo:** `shellcheck`, `yamllint`, `hadolint`
  (Dockerfiles) and `yq` (mikefarah's, *not* Ubuntu's jq wrapper).
- **Python tooling without sudo:** `python` (→ `python3`), `uv`/`uvx` and
  `pipx`. Ubuntu's pip refuses a bare `pip install` (PEP 668) -- use a venv,
  `uv tool install` or `pipx install` instead.
- **Headless browser:** Playwright with Chromium's headless shell (in
  `/opt/ms-playwright`, see `PLAYWRIGHT_BROWSERS_PATH`) and the Playwright
  MCP server (`playwright-mcp`). The `playwright` CLI is pinned to the exact
  version `@playwright/mcp` depends on, so both use the one baked-in browser.
  Use it headless with Chromium, e.g. an MCP entry running
  `playwright-mcp --browser chromium --headless`. MCP's default browser
  (Google Chrome) and headed Chromium are *not* installed. A project with
  its own `@playwright/test` version can add its revision next to it with
  `npx playwright install chromium-headless-shell` (the dir is writable).
- **Network/process debugging:** `ip`, `ping`, `dig`, `nc`, `lsof`,
  `killall`/`pstree`, `strace` (needs `cap_add: [SYS_PTRACE]` to attach to
  processes).

## Deploy

```sh
git clone https://github.com/linuxrrze/agent-env.git
cd agent-env
cp docker-compose.yml.sample docker-compose.yml
cp .env.sample .env
```

Then edit `.env` (and/or `docker-compose.yml`):

- `PUID` / `PGID` → your host user's uid/gid (check with `id`). `1000:1000`
  is already the default for the first user on most systems.
- The home mount → point it at your real home (left side of the `volumes:`
  entry), e.g. `/home/YOURUSER:/home/sandbox`, or `export HOST_HOME=$HOME`.
- Make sure you have an SSH public key in your `~/.ssh/authorized_keys` (the
  mounted home), so you can SSH in — see below.

```sh
docker compose up -d                     # start the sandbox (idles + sshd)
ssh -p 2222 sandbox@<host-ip>            # drop in over SSH, as yourself
# or via docker (exec defaults to root, so pass your uid:gid):
docker compose exec -u $(id -u):$(id -g) agent-env bash
# or run a tool directly (claude, opencode, herdr and roamgate are all on PATH):
docker compose run --rm agent-env claude
docker compose run --rm agent-env opencode
# roamgate (formerly Herdr Studio) auto-starts at container start -- see
# "roamgate web UI (auto-started)" below. Reach it at http://<host-ip>:8787
# (password: sandbox-pw).
```

## How the user-id mapping works

The container intentionally starts as **root** (no `user:` in compose) so the
entrypoint can both remap the user id and set up sshd:

- It remaps the built-in `sandbox` user to `PUID`/`PGID`, then drops to that
  id with `setpriv` before running your command. Work never runs as root.
- Because the mapped uid **is** your host uid, and the mounted home is owned
  by that uid, files the sandbox writes are owned by you on the host with no
  runtime `chown`.
- `docker compose exec` defaults to **root** (the container's configured
  user), so pass `-u $(id -u):$(id -g)` to act as yourself — or just SSH in,
  which logs you in as `sandbox` (= your uid) automatically.

The entrypoint reads `PUID`, `PGID` (default `1000`), `HOME_DIR`
(default `/home/sandbox`), `SSH_PORT` (default `2222`),
`SSH_PASSWORD_AUTH` (default `no`), `HERDR_STUDIO_ENABLED` (default `yes`)
and `HERDR_STUDIO_PORT` (default `8787`).

## Running with Podman

The published image is a plain OCI image, so Podman runs it too (not tested
in CI).

- **Rootful Podman** (`sudo podman ...`) behaves like Docker: the commands and
  `docker-compose.yml.sample` work as-is with `podman-compose` (or with
  `docker compose` pointed at the Podman socket).
- **Rootless Podman** needs `--userns=keep-id`. Rootless Podman maps
  container uids to different host uids (container root becomes your user,
  container uid 1000 becomes a high subordinate uid like `100999`). Without
  `keep-id`, files the sandbox writes would be owned by that subordinate
  uid on the host, and the sandbox couldn't write your home at all.
  `keep-id` keeps your uid the same inside the container. Also pass
  `--user 0`: `keep-id` otherwise starts the container as your uid, and the
  entrypoint then can't remap the user or start sshd (it prints a "not
  running as root" warning).

```sh
mkdir -p fs/ssh-keys
podman run -d --name agent-env \
  --userns=keep-id --user 0 --init \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -p 2222:2222 -p 8787:8787 \
  --tmpfs /tmp:size=2g \
  -v "$HOME":/home/sandbox \
  -v ./fs/ssh-keys:/var/lib/ssh-keys \
  ghcr.io/linuxrrze/agent-env:latest

podman exec -u "$(id -u):$(id -g)" -it agent-env bash   # or: ssh -p 2222 sandbox@<host-ip>
```

In a compose file, the equivalent is `userns_mode: "keep-id"` plus
`user: "0"` on the service and `x-podman: in_pod: false` at the top level
(supported by `podman-compose`) — see
[Compose examples](#compose-examples) below.

Notes:

- **SELinux (Fedora/RHEL):** bind mounts need relabelling. Do **not** put
  `:Z` on your whole home (that relabels your real home directory); use
  `--security-opt label=disable` instead.
- **SSH host keys:** with rootless Podman, `./fs/ssh-keys` ends up owned by
  a subordinate uid rather than root. That is fine; use
  `podman unshare ls -l fs/ssh-keys` (or `podman unshare rm ...`) to inspect
  or remove it.
- **Building locally** (`podman build docker/`) needs a Podman/buildah
  recent enough to support `RUN` heredocs; the `# syntax=` line is ignored.

## Compose examples

`docker-compose.yml.sample` is the full, commented template (build args,
`.env`, Option A/B mounts). If you just want to run the published image, a
minimal standalone `docker-compose.yml` (no `.env`, no build section) is
enough. Create `fs/ssh-keys` next to it first (`mkdir -p fs/ssh-keys`).

**Docker / rootful Podman** (`docker compose`, `sudo podman compose`):

```yaml
services:
  agent-env:
    image: ghcr.io/linuxrrze/agent-env:latest
    container_name: agent-env
    init: true
    # no `user:` -- the entrypoint starts as root, remaps the user, drops privileges
    environment:
      PUID: "1000"          # your `id -u`
      PGID: "1000"          # your `id -g`
      TZ: Europe/Berlin
      # HERDR_STUDIO_PASSWORD: change-me
    ports:
      - "2222:2222"         # SSH
      - "8787:8787"         # roamgate web UI
    volumes:
      - ${HOME}:/home/sandbox
      - ./fs/ssh-keys:/var/lib/ssh-keys
    tmpfs:
      - /tmp:size=2g
```

```sh
docker compose up -d
docker compose exec -u "$(id -u):$(id -g)" agent-env bash
docker compose logs -f
docker compose pull && docker compose up -d   # upgrade to the latest image
docker compose down
```

**Rootless Podman** (`podman-compose`): the same service plus
`userns_mode: keep-id` and `user: "0"` (see
[Running with Podman](#running-with-podman) for why), and
`x-podman: in_pod: false`. `podman-compose` puts every project into a pod by
default, and a pod can't take a per-container user namespace: without it
`up` fails with `Error: --userns and --pod cannot be set together`. Uncomment
`security_opt` on SELinux hosts instead of adding `:Z` to the home mount.

```yaml
x-podman:
  in_pod: false             # required for userns_mode below (podman-compose)

services:
  agent-env:
    image: ghcr.io/linuxrrze/agent-env:latest
    container_name: agent-env
    init: true
    userns_mode: keep-id    # your host uid stays your uid inside the container
    user: "0"               # ...but start as root so the entrypoint can remap + run sshd
    # security_opt:
    #   - label=disable     # SELinux (Fedora/RHEL): don't relabel your home
    environment:
      PUID: "1000"          # your `id -u`
      PGID: "1000"          # your `id -g`
      TZ: Europe/Berlin
      # HERDR_STUDIO_PASSWORD: change-me
    ports:
      - "2222:2222"
      - "8787:8787"
    volumes:
      - ${HOME}:/home/sandbox
      - ./fs/ssh-keys:/var/lib/ssh-keys
    tmpfs:
      - /tmp:size=2g
```

```sh
podman compose up -d        # or: podman-compose up -d
podman compose exec -u "$(id -u):$(id -g)" agent-env bash
podman compose logs -f
podman compose pull && podman compose up -d
podman compose down
```

Notes:

- **Which compose runs:** `podman compose` is only a wrapper around an
  external provider, and it prefers Docker's `docker-compose` plugin over
  `podman-compose` when both are installed, even after you install
  `podman-compose`. `docker-compose` then needs Podman's API socket and,
  if `podman.socket` isn't running, fails with
  `failed to connect to the docker API at unix:///run/user/1000/podman/podman.sock`.
  The example above is written for `podman-compose`, so select it:

  ```toml
  # ~/.config/containers/containers.conf
  [engine]
  compose_providers = ["podman-compose"]
  compose_warning_logs = false   # optional: hide the "Executing external compose provider" banner
  ```

  or per shell with `export PODMAN_COMPOSE_PROVIDER=podman-compose`, or run
  `podman-compose` directly. (To use `docker-compose` instead, start the
  socket with `systemctl --user enable --now podman.socket`.)
- `HERDR_STUDIO_PASSWORD` must be 8–1024 characters, or roamgate refuses to
  start (shown as an `::error::` line in the container log).
- Rootless Podman can't bind host ports below 1024 by default; 2222/8787
  are fine.
- To keep the sandbox running across reboots, use `restart: unless-stopped`
  with Docker. Rootless Podman containers only restart if the Podman
  restart service runs for your user
  (`systemctl --user enable --now podman-restart.service`, plus
  `loginctl enable-linger $USER` so it starts without a login).

## roamgate web UI (auto-started)

At container start, the entrypoint brings up the `herdr` background server
and, once its render socket (`~/.config/herdr/herdr-client.sock`) is ready,
starts `roamgate` (the web UI for herdr sessions — formerly Herdr Studio /
`herdr-gui`) on
`0.0.0.0:${HERDR_STUDIO_PORT:-8787}` with the login password from
`HERDR_STUDIO_PASSWORD` (default **`sandbox-pw`**; roamgate requires at least 8 characters). Both run as your mapped user
(PUID), so the socket lives in
your mounted home and a later `herdr` attach works. This is on by default;
set `HERDR_STUDIO_ENABLED=no` (in `.env`) to skip it. Server/UI logs go to
`/var/log/herdr-server.log` and `/var/log/roamgate.log`. If either service
exits (e.g. roamgate rejecting a password shorter than 8 characters), the
container log (`docker compose logs` / `podman logs`) shows an `::error::`
line with its exit status and the last lines of its log. The "roamgate ... on
http://..." line is printed only once the UI actually accepts connections.

Reach the studio from another device at `http://<host-ip>:8787` (login
password: `sandbox-pw` by default, or your `HERDR_STUDIO_PASSWORD`) — the port is
published in `docker-compose.yml.sample`. Every
`docker run` / `docker compose` invocation picks it up automatically, since
the entrypoint starts herdr + the studio before running your command.

## SSH access

`sshd` runs on `SSH_PORT` (default **2222**), public-key authentication only,
login user **`sandbox`** (your mapped id). It reads `~/.ssh/authorized_keys`
from the mounted home, so any key you already trust there works:

```sh
ssh -p 2222 sandbox@<host-ip>
```

- Host keys live in `/var/lib/ssh-keys/` inside the container, which is
  bind-mounted from `./fs/ssh-keys/` on the host (always-on volume in
  `docker-compose.yml.sample`, independent of Option A/B). The entrypoint
  fills in any missing key on start and never regenerates existing ones, so
  the fingerprint is stable across restarts *and* image upgrades.
- Do not remove the `./fs/ssh-keys:/var/lib/ssh-keys` volume: without it the
  keys come from the image itself, i.e. fresh keys on every image upgrade,
  and clients get "WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED" after
  each one. The host dir is root-owned on purpose (private keys; only
  root/sshd touch it) — leave its ownership alone.
- Upgrading from an image built before this scheme changes the host key
  **once** (the old keys lived in `/etc/ssh` inside the image and are not
  carried into `./fs/ssh-keys/`): run `ssh-keygen -R <host>` on the client
  (or clean the known_hosts entry), after which the fingerprint is stable.
- sshd logs to the container log (`docker compose logs`), each line
  prefixed with `sshd: `.
- `~/.ssh` must be `700` and `authorized_keys` `600` (ssh `StrictModes`); a
  normal user home already satisfies this.
- To (not recommended) allow password logins, set `SSH_PASSWORD_AUTH=yes` in
  `.env` and run `docker compose exec agent-env passwd sandbox`.

## Persisting config, tokens & caches

The container is ephemeral (recreated on every image update), so anything you
care about must live on a bind mount. Two options are in
`docker-compose.yml.sample`:

- **Option A (recommended)** — mount your whole home. Every tool keeps its
  state under your home, so one mount persists it all.
- **Option B (minimal)** — mount only the specific state dirs (under
  `./fs/`, gitignored), if you don't want the whole home exposed to the
  sandbox.

Where each tool keeps state:

| Tool        | What                     | Path                          | Relocatable via        |
|-------------|--------------------------|-------------------------------|------------------------|
| Claude Code | config, auth, projects   | `~/.claude.json`              | `CLAUDE_CONFIG_DIR`    |
| Claude Code | projects, todos, cache   | `~/.claude/`                  | `CLAUDE_CONFIG_DIR`    |
| opencode    | global config            | `~/.config/opencode/`         | `XDG_CONFIG_HOME`      |
| opencode    | auth tokens, data        | `~/.local/share/opencode/`    | `XDG_DATA_HOME`        |
| opencode    | cache                    | `~/.cache/opencode/`          | `XDG_CACHE_HOME`       |
| (shared)    | npm build cache          | `~/.npm/`                     | `npm config cache`     |
| (shared)    | pip build cache          | `~/.cache/pip/`               | `PIP_CACHE_DIR`        |

Notes:

- Claude Code also honours `ANTHROPIC_API_KEY` (an env var, not stored on
  disk) for API-key auth; subscription/OAuth credentials live in
  `~/.claude.json` / `~/.claude/`.
- If you use Option B, create the `./fs/...` host dirs first and make sure
  they're owned by your host user (they will be, if you `mkdir` them
  yourself).
- The npm/pip caches are optional; mounting them just makes repeat
  `npm install` / `pip install` faster.

## /tmp (RAM-backed, wiped on start)

Coding agents write a lot of scratch into `/tmp`. Without special handling
that scratch would land in the container's writable overlay layer and
survive `docker compose restart` (growing container size in
`docker system df`). Two layers of handling:

- `docker-compose.yml.sample` mounts `/tmp` as a **tmpfs** (2G, RAM-backed,
  wiped on every start -- exactly /tmp semantics). Raise `size` under
  `tmpfs:` if a single session needs more.
- If you remove that mount (or bind-mount something else to `/tmp`), the
  entrypoint still deletes stale `/tmp` contents on each start -- but only
  when `/tmp` is not a separate mountpoint, so a bind mount you manage is
  never touched.

## Craft MCP servers (storytold-mcp / solidcraft-mcp)

The MCP servers of the ArtCraft apps and SolidCraft run in their own
containers next to this one, joined to its compose network, and are
reachable from here over HTTP, e.g.
`http://storytold-mcp:8080/servers/pdfcraft/mcp`. They share
`/home/sandbox/work` with this container. Setup and client config:
[linuxrrze/storytold-mcp](https://github.com/linuxrrze/storytold-mcp)
(images `ghcr.io/linuxrrze/storytold-mcp` and `ghcr.io/linuxrrze/solidcraft-mcp`).

## Build & version tracking

`CLAUDE_VERSION`, `OPENCODE_VERSION`, `HERDR_VERSION`, `HERDR_STUDIO_VERSION`,
`GLAB_VERSION`, `GT_VERSION`, `HADOLINT_VERSION`, `YQ_VERSION`, `UV_VERSION`,
`PLAYWRIGHT_MCP_VERSION` (and the manual `NODE_VERSION` / `NPM_VERSION` pins) live in `.env.sample` (the committed template, copied
to `.env` locally) and are passed to the build. The CI workflow
[`.github/workflows/build.yml`](.github/workflows/build.yml) (GitHub Actions, image on `ghcr.io/linuxrrze/agent-env`):

- checks nightly for new releases of all ten tools --
  `@anthropic-ai/claude-code` and `opencode-ai` on npm, `herdr` (GitHub
  release), roamgate (`powerfooI/roamgate`, formerly `herdr-studio`), `glab`
  (gitlab.com release), `gt` (gitea.com release; replaced the archived `tea`), and `hadolint`, `yq`, `uv`
  (GitHub releases) and `@playwright/mcp` (npm) --
  and when any moves it
  rebuilds, **scans the image with Trivy** (fails on fixable critical/high
  CVEs), pushes, and bumps the tracked versions in
  `.env.sample` + `.agent-env-version` on its own.
- always rebuilds on a push to `docker/` (even without a version
  change).

`gh` (GitHub CLI) is not version-tracked: it comes from GitHub's official apt
repo (cli.github.com) and is refreshed to the latest release together with
the Ubuntu packages on every rebuild.

The image is **multi-arch (amd64 + arm64)**: `docker pull` picks the right
one. CI builds each architecture natively (`ubuntu-latest` and GitHub's
`ubuntu-24.04-arm` runner, no QEMU), Trivy-scans each, pushes them as the
staging tags `latest-amd64` / `latest-arm64`, and only once both are clean
combines them into the version tag, the dated tag and `latest`. The
Dockerfile picks the Node tarball and the `herdr` / `roamgate` / `glab` /
`gt` / `hadolint` / `yq` / `uv` release assets for the build's own
architecture, so a local `docker compose build` works on either.

Only claude, opencode, herdr and roamgate make up the image tag; a
bump of only the other tools re-publishes the same version tag (the dated tag
keeps the previous build).

Trivy scans the Playwright npm packages and Chromium's apt libraries, but it
can't see vulnerabilities inside Playwright's downloaded Chromium: the browser
is patched only by CI's `@playwright/mcp` bumps.

`actionlint` is deliberately not included: its latest release (1.7.12) is
built with Go 1.26.1 and carries ~24 fixable HIGH stdlib CVEs, which would
fail the Trivy gate.

To rebuild locally:

```sh
docker compose build
```
