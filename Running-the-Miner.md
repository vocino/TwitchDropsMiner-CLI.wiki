# Running the Miner

## Commands

```bash
tdm run                          # foreground, logs to stdout/stderr
tdm run --verbose                # debug logs (GQL vars, watch ticks)
tdm run --dry-run --verbose      # no playlist HEAD, no ClaimDrop GQL, log only
tdm run --no-lock                # skip stale-lock guard (recovery)
tdm run --metrics-port 9098 --metrics-host 0.0.0.0   # expose observability
```

`Ctrl+C` (SIGINT) → graceful shutdown, clears `~/.local/state/tdm/lock.file`. Service `stop` sends SIGTERM — same path. Only `rm lock.file` on `kill -9` / crash / power-loss.

## What happens each cycle

```
1  Inventory (GQL `Inventory` 8337eb..) → in-progress campaigns + drop chains
2  ViewerDropsDashboard (c16bb8..) → full campaign list for your account
3  Filter wanted games = priority ∩ active ∩ not excluded, ordered by priorityMode
4  Per wanted game: DirectoryPage_Game (86bcce..) — live channels, dropsEnabled, ACL-bonus sorted
     └─ concurrency = channelFetchConcurrency (default 4), limit 30 per game
5  Pick top channel (priority + viewers), refresh slug via SlugRedirect (1f0300..) when needed
6  Playlist watch tick every 20s: PlaybackAccessToken, usher master playlist, HEAD every chunk
7  Progress via PubSub user-drop-events + CurrentDrop GQL (4d06b7..); claim via ClaimDrop GQL (a455de..)
8  15-min inventory refresh + 5-min claimable sweep + campaign start/end timers → re-fetch + claim
   Special games (IDs 509663, 509672 — IRL) can earn watching ANY game.
```

No video data is ever downloaded, only playlist and chunk HEAD requests.

Claims don't wait an hour anymore. Since 0.6.2 it refreshes inventory every 15 min and sweeps for claimables every 5 min. If PubSub says you hit 100% but the drop still has no instance ID, it pulls inventory immediately instead of sitting idle.

## Dry-run

```bash
tdm run --dry-run --verbose
```

- Still fetches inventory/campaigns/channels.
- Logs `Would send watch tick` and `Would claim drop X` instead of POSTing.
- PubSub still connects read-only so you can observe events.

## Playlist watch & PubSub details

- **Playlist watch** mirrors upstream `channel.py` `send_watch` (DevilXD `f693b0c`, 2026-10-09), which replaced Spade beacons after Twitch stopped counting them. Per tick: fetch the chunk playlist for the lowest-quality stream, then HEAD every chunk URL. The playback token comes from `PlaybackAccessToken` (ed230a..) and the master playlist from `usher.ttvnw.net`. A failed tick clears the cached stream URL.
- **PubSub** pool: `MAX_WEBSOCKETS=8`, `WS_TOPICS_LIMIT=50` → `MAX_CHANNELS=199` (`(8*50-2)/2`, base topics = `user-drop-events` + `onsite-notifications`, +2 per channel = `video-playback-by-id` + `broadcast-settings-update`). Auto-shards and shrinks. See [[Architecture]].

## Inventory / chains

- Drop chains use `preconditionsMet` (all precondition drop IDs claimed) and `baseEarnConditions` — second drop cannot earn until first is claimed. Claim window is 24h after campaign ends. See [[Architecture#inventory--chains]] and `docs/parity.md`.

## Tuning

| Knob | Effect |
|---|---|
| `priority` / `priorityMode` / `exclude` | Which campaigns get a channel at all. |
| `channelFetchConcurrency` | Throughput vs burst. Lower if rate-limited. |
| `availableDropsCheck` | Adds per-channel `AvailableDrops` (782dad..) call — strict but expensive. Off by default. |
| `gqlHashOverrides` | Hot-fix when Twitch rotates hashes — see [[Configuration#gql-hash-overrides]] and [[Troubleshooting#gql-hash-rotation]]. |

## Logging

Pino logger (`src/core/runtime.ts`). `TDM_LOG_LEVEL=debug` when `--verbose`. Without it, `info` + `warn` + errors only.

*Last synced: 0.6.2 — 2026-08-10*
