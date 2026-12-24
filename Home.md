# TwitchDropsMiner-CLI Wiki

Headless CLI that mines Twitch Drops on a server. No browser, no GPU, no video stream. Docker or npm.

Current: `0.6.3` · Node `>=22.14.0` (npm) / no Node for Docker · GQL synced `2026-07-30` · Docker `ghcr.io/vocino/twitchdropsminer-cli:latest` · [npm](https://www.npmjs.com/package/twitchdropsminer-cli) · [Main README](https://github.com/vocino/TwitchDropsMiner-CLI#readme)

---

### Quick start

Docker — no Node:

```bash
curl -fsSL https://raw.githubusercontent.com/vocino/TwitchDropsMiner-CLI/main/docker-compose.yml -o docker-compose.yml
docker compose run --rm -it tdm auth login
docker compose up -d
```

npm:

```bash
npm install -g twitchdropsminer-cli
tdm auth login               # prints a login URL, paste the redirect back
tdm auth validate
tdm games                    # list games with active Drops for your account
tdm games --add "Overwatch"  # exact name from the list
tdm run --verbose            # watch the logs tick
```

Leave it running: Docker `restart: unless-stopped` or npm `tdm service install --user --autostart && tdm service start`


### Where to go next

| You want to… | Read |
|---|---|
| Install on a headless box / Pi / NAS / VPS / Docker | [[Installation]] |
| Log in without a browser on the server | [[Authentication]] |
| Pick games, priority, proxy, hashes | [[Configuration]] |
| Understand what `tdm run` actually does | [[Running-the-Miner]] |
| Keep it alive after SSH closes | [[Service-Mode]] |
| Watch progress, history, Prometheus | [[Observability]] |
| Plan which Drops to farm first | [[Strategy-Engine]] |
| Ping Discord / ntfy / HA when a drop claims | [[Homelab-Integrations]] |
| How it works under the hood | [[Architecture]] |
| Fix “stale lock”, “no channels”, 401, GQL 400 | [[Troubleshooting]] |
| Ship a fix, bump version, publish | [[Development]] |
| Quick answers | [[FAQ]] |
| See every command, flags, examples | [[CLI-Reference]] |


### How it works

It fetches your inventory, filters to your `priority` games, finds live channels per game, picks the best one, then sends playlist HEAD watch ticks every 20 seconds (no video data downloaded). PubSub + `CurrentDrop` keep progress fresh. When a drop is eligible it claims it (24h window). Inventory refreshes every 15 min, with a 5-min claim sweep and campaign timers in between. [[Running-the-Miner]] and [[Architecture]] have the details.

---

### Credits

Original idea from [DevilXD/TwitchDropsMiner](https://github.com/DevilXD/TwitchDropsMiner). This project is an independent TypeScript rewrite for headless / server use - different codebase, same concept. Upstream parity details live in [[Architecture]] and [[Development]].

*Last synced: 0.6.3 — 2026-08-14 — adds Docker official*

If the miner earns its keep, [sponsor the project](https://github.com/sponsors/vocino).
