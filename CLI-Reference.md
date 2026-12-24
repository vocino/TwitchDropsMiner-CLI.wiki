# CLI Reference

Complete command surface for `tdm` — grouped by workflow. This page is auto-generated from `src/cli/commands/*` and `src/cli/index.ts` but hand-tweaked for readability. Source of truth is the repo; if this page drifts, run `scripts/generate-wiki-reference.js`.

> Tip: `tdm <command> --help` always wins for flags. Use this page for planning.

## Conventions

- All commands respect XDG: `~/.config/tdm/` (auth, config) + `~/.local/state/tdm/` (history.db, device.json, lock.file)
- Global: `tdm --version` → `0.6.1`, `tdm --help`
- Config keys in `~/.config/tdm/config.json` (`600`, `zod` validated via `src/config/schema.ts`) — see [[Configuration]]
- Auth stored via `src/state/authStore.ts` — see [[Authentication]]

---

## Core

### `tdm run` — the miner

Core loop: Inventory → filter wanted games → GameDirectory per game → pick channel → playlist watch ticks → PubSub + CurrentDrop → ClaimDrop. No video.

```bash
tdm run
tdm run --verbose
tdm run --dry-run --verbose     # no playlist HEAD, no claim, fetch only
tdm run --no-lock               # skip stale-lock guard (after kill -9)
tdm run --metrics-port 9098 --metrics-host 0.0.0.0
```

Options:

- `-v, --verbose` — debug payloads (GQL vars, watch ticks)
- `--dry-run` — log intended actions, still fetches inventory/campaigns/channels, still connects PubSub read-only
- `--no-lock` — skip `~/.local/state/tdm/lock.file` guard
- `--metrics-port <port>` — expose `/health`, `/status`, `/drops`, `/metrics` (see [[Observability]])
- `--metrics-host <host>` — default `127.0.0.1`, use `0.0.0.0` for homelab

Related: [[Running-the-Miner]], [[Architecture]], [[Troubleshooting#stale-lock]]

---

### `tdm status` — current session

```bash
tdm status
tdm status --json | jq
tdm status --verbose      # + session file path, device id
```

Shows watching channel, game, session age, lock state, device ids, parity `199`. Merges with `/health` JSON when metrics port is on.

Related: [[Observability]], [[Getting-Started]]

---

### `tdm doctor` — environment sanity

```bash
tdm doctor
tdm doctor --json | jq
```

Checks: Node `>=22.14.0`, auth present, token remote validate (unless `--local-only` downstream via `auth validate`), GQL hash override shape, proxy URL, 12 GQL ops present, parity `MAX_CHANNELS=199`, lock.file, config zod parse.

Exits `1` on issues. Use in CI / install scripts / `tdm-auto-update` probes.

Related: [[Installation]], [[Troubleshooting]], [[Development#auto-update-homelab]]

---

## Auth — `tdm auth`

All auth subcommands: `tdm auth <sub> --help`. See [[Authentication]].

```bash
tdm auth login                    # recommended: prints a login URL, paste the redirect back
tdm auth login --device           # legacy device-code flow, bring your own app
tdm auth validate
tdm auth validate --local-only
tdm auth import --token "auth-token=XXX"
tdm auth import --token-file /secure/token.txt
tdm auth import-cookie --cookie "auth-token=..."
tdm auth import-cookie --cookie-file /path/cookies.txt
tdm auth export                   # env format redacted
tdm auth export --format json --show-secrets
tdm auth logout                   # clear ~/.config/tdm/auth.json
```

### `login` — browser flow (headless-friendly)

Prints a `twitch.tv/login` URL. Open it in any browser, log in, copy the full address you land on (it contains `#access_token=`), and paste it back into the terminal. The token is validated before it is stored. This matches upstream DevilXD since 2026-10-26, after Twitch killed device-code authorization for the first-party clients.

`login --device` keeps the legacy device-code flow: prints `verification_uri`, `user_code`, `interval`, `expires_in`, and polls `https://id.twitch.tv/oauth2/device`. It needs your own Twitch app and its tokens resolve as anonymous on drops endpoints.

### `import` — raw token

Accepts an auth-token pair, a raw token, or a full browser redirect URL with an access_token fragment.

### `import-cookie` — cookies

Accepts raw `Cookie:` header or Netscape `cookies.txt`.

### `export` — dump

`--format env|json`, `--show-secrets` to reveal (careful).

### `validate` — remote check

Calls `https://id.twitch.tv/oauth2/validate`. Prints user id on success, `401` hint on failure.

### `logout` — wipe

Removes saved auth material.

Related: [[Authentication]], [[Getting-Started#2-log-in-headless]]

---

## Config & Games

### `tdm config` — one file controls everything

```bash
tdm config get
tdm config get priority
tdm config set priority '["Overwatch","Marvel Rivals"]'
tdm config set priorityMode priority_only
tdm config set priorityMode ending_soonest
tdm config set priorityMode low_avbl_first
tdm config set channelFetchConcurrency 4
tdm config set proxy 'http://user:pass@host:port'
tdm config set availableDropsCheck false
tdm config set webhooks.onClaim 'https://ntfy.sh/my-topic'
tdm config path                   # ~/.config/tdm/config.json
tdm config validate               # zod parse
```

Keys: `priority` `[]`, `priorityMode` `priority_only|ending_soonest|low_avbl_first`, `exclude` `[]`, `language` `English`, `channelFetchConcurrency` `1..10`, `proxy`, `gqlHashOverrides` `{}`, `webhooks.onClaim/onProgress/onChannelSwitch/onError`, `sleepMode`, plus GUI parity flags. See [[Configuration]] for table.

Related: [[Configuration]], [[Homelab-Integrations]]

---

### `tdm games` — what you can farm right now

```bash
tdm games                     # human table — campaign, game, time left
tdm games --json | jq
tdm games --add "Overwatch"   # appends exact name to priority, saves config
```

Output pulled from `ViewerDropsDashboard` + `Inventory`. Names must match exactly (casing/punct). Link accounts at `https://www.twitch.tv/drops/campaigns` to unlock more.

Related: [[Configuration#tdm-games-the-companion-to-priority]], [[Getting-Started#3-choose-which-games-to-mine]]

---

## Service & Logs

### `tdm service` — systemd user service

```bash
tdm service install --user --autostart   # writes ~/.config/systemd/user/tdm.service
tdm service install --name tdm.service --autostart
tdm service start
tdm service status
tdm service restart
tdm service stop
tdm service uninstall
```

`--user` (default) vs `--system`. Template from `resources/systemd/tdm.service.tpl` via `src/ops/systemd.ts:generateUnitContents()`. For metrics, edit unit `ExecStart` to add `--metrics-port 9098 --metrics-host 0.0.0.0` or use `systemctl --user edit tdm.service`. See [[Service-Mode]].

Related: [[Service-Mode]], [[Development#auto-update-homelab]]

---

### `tdm logs` — journal tail

```bash
tdm logs                 # follow --user tdm.service
tdm logs --follow
tdm logs --name tdm.service --user
# manual: journalctl --user -u tdm.service -f -n 100
```

Related: [[Service-Mode#logs]], [[Troubleshooting#quick-triage]]

---

## Observability

### `tdm history` — local minutes logged

SQLite WAL via `node:sqlite` (`~/.local/state/tdm/history.db`) with JSONL fallback (`src/ops/history.ts`).

```bash
tdm history --summary       # ticks per game/channel, time range
tdm history --limit 50
tdm history --paths         # db path + backend (sqlite/jsonl)
tdm history --prune-days 30
tdm history --export csv    # CSV for analysis
tdm history --json | jq
```

Related: [[Observability#1-cli-status-drops-history-watch]]

---

### `tdm metrics` — Prometheus registry

```bash
tdm metrics                 # Prometheus exposition
tdm metrics --json | jq
tdm metrics --serve --port 9098 --host 127.0.0.1
tdm metrics --serve --port 9098 --host 0.0.0.0 --path /metrics
```

When serving via `tdm run --metrics-port 9098` (preferred) or `metrics --serve` standalone, `MetricsRegistry` (`src/ops/metrics.ts`) exposes `twitch_drops_watching{channel,channel_id,game}` + counters `watchTicksTotal`, `watchErrorsTotal`, `channelSwitchesTotal`, `inventoryFetchTotal`, `pubsubConnected`, `uptime`, etc.

Endpoints when serving: `/health`, `/status`, `/drops`, `/metrics` — see [[Observability#2-metrics-server-prometheus--glance]].

Related: [[Observability]], [[Homelab-Integrations#prometheus--grafana]]

---

### `tdm watch` — live TUI

Polls session + history + metrics every N seconds.

```bash
tdm watch
tdm watch --interval 2
tdm watch --interval 5
```

Related: [[Observability]]

---

### `tdm drops` — progress, claimable, preconditions

```bash
tdm drops
tdm drops --json | jq
tdm drops --claimable
tdm drops --game "Overwatch"
```

Shows `progress%`, `remaining`, `required`, `canClaim`, `precondMet` (`preconditionsMet` per `src/domain/inventory.ts`), `endsAt`, `startsAt`, campaign chain. Uses `Inventory` + `CurrentDrop`. Used by `/drops` endpoint and Glance widget.

Related: [[Observability]], [[Running-the-Miner#inventory-chains]], [[Homelab-Integrations]]

---

### `tdm hooks` — list webhooks

```bash
tdm hooks
tdm hooks --json | jq
```

Config keys: `webhooks.onClaim`, `onProgress`, `onChannelSwitch`, `onError`. Values: URL or `exec:/path {{game}} {{dropName}} {{channelLogin}} {{channelId}} {{dropId}} {{campaignId}}`. Secrets redacted unless you inspect config directly. See [[Homelab-Integrations#webhooks-push-on-claim--progress--switch--error]].

Related: [[Homelab-Integrations]], [[Configuration]]

---

### `tdm export` — inventory/history/metrics in various formats

```bash
tdm export                          # history json 1000
tdm export --what history --format json --limit 1000
tdm export --what metrics --format prometheus
tdm export --what drops --format json
tdm export --what all --format json
```

`--format json|csv|prometheus`, `--what history|metrics|drops|all`. Used for scripting, homelab glue, Glance.

Related: [[Homelab-Integrations]], [[Observability]]

---

## Strategy — planning your farm

All three read live inventory + history; need valid login (`tdm auth validate`) but not running miner. See [[Strategy-Engine]].

### `tdm calendar` — what's ending soon

```bash
tdm calendar                 # next 14 days human
tdm calendar --days 30
tdm calendar --active        # only currently earnable
tdm calendar --upcoming      # not yet started
tdm calendar --json | jq
```

Shows campaign, game, drop names, required minutes, start/end, time remaining.

### `tdm optimize` — what order to farm

```bash
tdm optimize                 # history mode (default) — scores by efficiency + scarcity
tdm optimize --mode ending_soonest
tdm optimize --mode low_avbl_first
tdm optimize --json | jq
```

- `history` — reads `history.db` to score games you actually get channels for
- `ending_soonest` — expiring first
- `low_avbl_first` — few live drops-enabled channels first

Apply: `tdm optimize --json | jq -r '.priority'` → `tdm config set priority '[...]'`

### `tdm simulate` — will I finish in time?

```bash
tdm simulate
tdm simulate --hours 72
tdm simulate --json | jq
```

Predicts completions given current `priority` + estimated channel counts. Answers "if I farm N hours on this order, which drops complete?".

### `tdm rules` — local prioritization (CLI superpower)

```bash
tdm rules                    # list
tdm rules --add 'viewers < 100 => skip'
tdm rules --add 'game == "Overwatch" => boost'
tdm rules --remove 0
tdm rules --clear
tdm rules --json | jq
```

Stored at `~/.config/tdm/rules.json`. Evaluated locally against channel candidates before picking — `src/cli/commands/rules.ts` + `src/core/channelService.ts`. Simple DSL: `<condition> => <action>` (`skip`, `boost`, etc.).

Related: [[Strategy-Engine]]

---

## Other

### `tdm healthcheck` — machine ping

```bash
tdm healthcheck
tdm healthcheck --json
```

Minimal JSON for load-balancer / container `HEALTHCHECK` / systemd `ExecStartPost=`. Unlike `doctor`, no deep checks.

Related: [[Observability]], [[Installation#verify-the-install]]

---

## Exit codes, env, and tips

- `0` ok, `1` triage (see `src/cli/contracts/exitCodes.ts` — `EXIT_OK`, `EXIT_SERVICE_ERROR`)
- Env: `TDM_LOG_LEVEL=debug|info`, `TDM_PROFILE` (future)
- Stale lock: `rm -f ~/.local/state/tdm/lock.file` only after `kill -9` / crash — see [[Troubleshooting#stale-lock]]
- Multiple accounts: separate OS users or containers → separate XDG paths
- Quick chain: `tdm doctor` → `tdm auth validate` → `tdm games --add` → `tdm run --verbose`

---

*Last synced: 0.6.2 — 2026-08-10*
