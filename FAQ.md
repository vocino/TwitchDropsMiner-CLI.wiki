# FAQ

**Do I need to stream or watch video?**
No — TDM sends minute-watched beacons to `spade.twitch.tv` (or GQL). No video pipeline, no GPU.

**Will I get banned?**
This reimplements the same GQL + spade + PubSub the upstream Python miner uses, which has been used widely. Use your own risk tolerance — Twitch ToS can change. TDM never shares credentials.

**Python miner vs this CLI?**
Upstream is Python + GUI (desktop). This is a headless TypeScript port for servers: same inventory chains, same spade payload (`game, game_id, client_time, is_live, minutes_logged`), same 199-channel pool, plus `calendar/optimize/simulate/rules`, webhooks, history DB, `/metrics`. Parity: [[Architecture]] and repo `docs/parity.md`.

**I set `priority` but nothing watches.**
Empty or misspelled `priority` → idle. Names must exactly match `tdm games` (casing, punctuation). Link accounts at [twitch.tv/drops/campaigns](https://www.twitch.tv/drops/campaigns) so more games appear. Check [[Troubleshooting#no-channel-candidates]].

**How many games at once?**
One channel at a time. `priority` is a fallthrough list — try game 1, then 2, etc. Special IRL games (IDs 509663, 509672) can earn watching any game.

**How long until minutes show on Twitch?**
1–3 minutes. Verify at [twitch.tv/drops/inventory](https://www.twitch.tv/drops/inventory) while running `tdm run --verbose` (look for `Watch tick sent`).

**What about claims?**
Auto-claimed via `ClaimDrop` GQL when eligible, within the 24h post-campaign window. `tdm drops --claimable` + webhooks `onClaim` + [[Homelab-Integrations]].

**How do I run it on boot?**
`tdm service install --user --autostart && tdm service start`. See [[Service-Mode]].

**Metrics & dashboards?**
`tdm run --metrics-port 9098 --metrics-host 0.0.0.0` → `/health`, `/status`, `/drops`, `/metrics`. Prometheus + Glance widget documented at [[Observability]].

**Proxy?**
`tdm config set proxy 'http://user:pass@host:port'` — Undici `ProxyAgent` for HTTP/GQL; WS proxy via `https-proxy-agent` if installed. See [[Configuration]].

**Docker?**
Official image `ghcr.io/vocino/twitchdropsminer-cli:latest`, multi-arch amd64/arm64, `linux/arm64` works on Pi. `docker-compose.yml` in repo root:

```bash
curl -fsSL https://raw.githubusercontent.com/vocino/TwitchDropsMiner-CLI/main/docker-compose.yml -o docker-compose.yml
docker compose run --rm tdm auth login --no-open
docker compose up -d
docker compose logs -f
# update: docker compose pull && docker compose up -d
```

Mounts `tdm-config` → `/home/node/.config/tdm` and `tdm-state` → `/home/node/.local/state/tdm`. Expose `9098` via `tdm run --metrics-port 9098 --metrics-host 0.0.0.0` if you want `/health`.

**Node version?**
`>=22.14.0` (engines). 24 recommended for provenance.

**Can I farm multiple Twitch accounts?**
Run separate OS users or containers, each with its own `~/.config/tdm/` (XDG per user / volume per container).

**Where is the code / how accurate is this wiki?**
Main repo: [vocino/TwitchDropsMiner-CLI](https://github.com/vocino/TwitchDropsMiner-CLI). This wiki is rebuilt from that repo on each release — footer shows the last sync. If wiki and repo disagree, the repo is the source of truth — open an issue.

*Last synced: 0.6.3 — 2026-08-14 — adds Docker official*
