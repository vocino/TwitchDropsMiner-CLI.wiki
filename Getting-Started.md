# Getting Started

From install to farming in a few minutes — Docker or npm.

## 1. Install

Docker — no Node on host (homelab / NAS recommended):

```bash
curl -fsSL https://raw.githubusercontent.com/vocino/TwitchDropsMiner-CLI/main/docker-compose.yml -o docker-compose.yml
docker compose run --rm -it tdm auth login
docker compose up -d
docker compose logs -f
```

npm:

```bash
npm install -g twitchdropsminer-cli
tdm --version          # 0.7.0
tdm doctor             # env + auth + GQL sanity — run this first
```

Requires Node `>=22.14.0` for npm path, none for Docker. No Python, no GUI. See [[Installation]] for Pi / from-source / updating.

## 2. Log in (headless)

Your server needs no browser. Twitch killed device-code login in
October 2026, so TDM prints a login URL and you paste the result back:

npm:

```bash
tdm auth login
# prints a twitch.tv/login URL
# open it in any browser, log in, copy the full address you land on
# (it contains #access_token=) and paste it into the terminal
```

Docker (note `-it`, the paste needs stdin):

```bash
docker compose run --rm -it tdm auth login
```

Then validate:

```bash
tdm auth validate        # remote validation, prints user id on success
# Docker:
docker compose exec tdm auth validate
```

Alternatives: `tdm auth import --token-file`, `tdm auth import-cookie --cookie-file`, legacy `tdm auth login --device`. Details: [[Authentication]].

Already farming with the Python GUI? You can export its `auth-token` and import it. Same Twitch account, same drops. See [[Authentication#import-from-the-python-miner]].

## 3. Choose which games to mine

The miner only watches games you explicitly list. List what Twitch offers **your** account right now:

```bash
tdm games
# Docker:
docker compose exec tdm games
```

Copy an **exact name** and add it:

```bash
tdm games --add "Overwatch"
tdm games --add "Marvel Rivals"
tdm config get          # see priority array
```

Or set it directly:

```bash
tdm config set priority '["Overwatch", "Marvel Rivals"]'
```

> If `priority` is empty, the miner has no wanted games and will idle — `tdm games` will remind you. Link game accounts at [twitch.tv/drops/campaigns](https://www.twitch.tv/drops/campaigns) so more games appear.

Tuning: `priorityMode` (`priority_only` | `ending_soonest` | `low_avbl_first`), `exclude`, `availableDropsCheck`. See [[Configuration]].

## 4. Dry run, then live

```bash
tdm run --dry-run --verbose   # logs “Would send watch / Would claim”, no POST
# Docker: docker compose exec tdm run --dry-run --verbose
# stop with Ctrl+C
tdm run --verbose             # live: playlist watch ticks + claims
```

What you should see in verbose: inventory fetch, wanted games, channel fetch, selected channel, `Watch tick sent`, PubSub connected. See [[Running-the-Miner]].

**Stopping:** `Ctrl+C` (SIGINT) or `tdm service stop` / `systemctl --user stop tdm` (SIGTERM) — graceful, removes lock. Docker: `docker compose down`. Only `rm ~/.local/state/tdm/lock.file` if the process was `kill -9` / crashed / power-loss (stale lock). See [[Troubleshooting#stale-lock]].

## 5. Stay alive after SSH closes

npm service:

```bash
tdm service install --user --autostart   # writes ~/.config/systemd/user/tdm.service
tdm service start
tdm service status
tdm logs --follow
```

Docker:

```bash
docker compose up -d   # restart: unless-stopped
docker compose logs -f
# Metrics while running:
curl -s http://127.0.0.1:9098/health | jq   # if run with --metrics-port 9098
```

Want Prometheus / Glance / Discord ping on claim? See [[Service-Mode]] and [[Homelab-Integrations]].

## 6. Check you are progressing

- Browser → [Twitch Drops Inventory](https://www.twitch.tv/drops/inventory) (same account) → minutes should tick up within 2–3 minutes.
- `tdm drops` / `docker compose exec tdm drops` — claimable, remaining, preconditions.
- `tdm status --json | jq` — watching channel, session age.
- `tdm history --summary` — per game/channel tick totals.

Validation playbook: [[Development]] / repo `docs/ops/drops-validation.md`.

## Next

- Pick precise wanted games — [[Configuration]]
- Keep it running — [[Service-Mode]]
- Watch dashboards — [[Observability]]
- Optimize order — [[Strategy-Engine]]

*Last synced: 0.6.3 — 2026-08-14 — adds Docker quickstart*
