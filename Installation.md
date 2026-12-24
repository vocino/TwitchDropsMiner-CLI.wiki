# Installation

## Requirements

- **Node** `>=22.14.0` for npm / from-source installs (engines field, provenance needs >=22.14, 24 recommended). Docker image already includes Node 22.
- Outbound **HTTPS** (`https://gql.twitch.tv`, `https://id.twitch.tv`, `https://usher.ttvnw.net`, Twitch CDN chunk hosts) and **WSS** (`wss://pubsub-edge.twitch.tv`)
- ~30 MB disk + ~60 MB RAM while running; SQLite at `~/.local/state/tdm/history.db` (WAL). Docker uses two named volumes for the same paths.

## Docker — no Node on host (recommended for homelab / NAS / VPS)

Official image `ghcr.io/vocino/twitchdropsminer-cli:latest`, multi-arch `linux/amd64` + `linux/arm64`, non-root `node` user, rebuilt on every push to `main`.

```bash
curl -fsSL https://raw.githubusercontent.com/vocino/TwitchDropsMiner-CLI/main/docker-compose.yml -o docker-compose.yml
docker compose run --rm -it tdm auth login   # prints a login URL, paste the redirect back
docker compose up -d
docker compose logs -f
```

Volumes: `tdm-config` → `/home/node/.config/tdm` + `tdm-state` → `/home/node/.local/state/tdm` (`restart: unless-stopped`).

Docker without compose:

```bash
docker run -d --name tdm --restart unless-stopped \
  -v tdm-config:/home/node/.config/tdm \
  -v tdm-state:/home/node/.local/state/tdm \
  ghcr.io/vocino/twitchdropsminer-cli:latest

# first auth (one-off, same volumes):
docker run -it --rm -v tdm-config:/home/node/.config/tdm -v tdm-state:/home/node/.local/state/tdm ghcr.io/vocino/twitchdropsminer-cli:latest auth login
```

## From npm (recommended if you have Node)

```bash
npm install -g twitchdropsminer-cli
tdm doctor
```

Pin a version:

```bash
npm install -g twitchdropsminer-cli@0.6.2
```

## From GitHub (same CLI, no npm)

```bash
npm install -g github:vocino/TwitchDropsMiner-CLI
tdm doctor
```

## From source (dev / contribute)

```bash
git clone https://github.com/vocino/TwitchDropsMiner-CLI.git
cd TwitchDropsMiner-CLI
npm ci
npm run build
npx tdm doctor
npx tdm run --dry-run --verbose
npm test                  # node --test dist/tests/index.js (58+ tests)
```

## Platforms

| Platform | Notes |
|---|---|
| **Linux headless / server / NAS / VPS** | Primary target. Docker preferred, or `tdm service install --user`. See [[Service-Mode]]. |
| **Raspberry Pi (arm64)** | Docker arm64 image works, or Node 24 arm64 bare-metal. `--metrics-port` optional. |
| **macOS** | Works — same commands; service = `launchd` manual or just `tdm run`. |
| **Windows** | Works under WSL2 (recommended) or native; service = Scheduled Task / NSSM. Stale lock at `%USERPROFILE%\\.local\\state\\tdm\\lock.file`. |
| **Docker** | Official `ghcr.io/vocino/twitchdropsminer-cli:latest` + `:v0.6.2`. `docker-compose.yml` in repo root. Volumes for config + state. See [[FAQ#docker]]. |

## Verify the install

```bash
tdm --version
tdm doctor           # JSON: tdm doctor --json | jq
tdm doctor --json    # { checks: [...], parity, issues: [] }
# Docker:
docker compose exec tdm status
docker compose exec tdm doctor
```

`tdm doctor` checks: Node version, auth present, token validity (remote unless `--local-only`), GQL hash overrides shape, proxy URL if set, expected GQL ops count, parity report. Hook it into CI / install scripts — exit code 1 on issues.

## Updating

npm:

```bash
npm update -g twitchdropsminer-cli
# or pinned:
npm install -g twitchdropsminer-cli@latest
tdm --version
systemctl --user restart tdm   # if running as a service
```

Docker (easily updatable — I ship a lot):

```bash
docker compose pull && docker compose up -d
# :latest rebuilds on every push to main via .github/workflows/docker.yml
# pin a release: image: ghcr.io/vocino/twitchdropsminer-cli:v0.6.2
```

Push-to-main also triggers the repo updater if you run from source (`git pull && npm run build`). Homelab auto-updates daily 06:00 via `tdm-auto-update` (fetch → build → restart).

## Uninstall

```bash
# service install
tdm service uninstall --user   # if installed
# npm
npm uninstall -g twitchdropsminer-cli
# docker
docker compose down -v   # removes container + volumes (deletes auth/state)
# optional: rm -rf ~/.config/tdm ~/.local/state/tdm
```

*Last synced: 0.6.3 — 2026-08-14 — adds Docker official*
