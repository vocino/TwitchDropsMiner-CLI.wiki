# Architecture

How the CLI works under the hood — module map, GQL ops, PubSub pool, inventory chains, spade beacons.

## Stack

- **Runtime:** Node `>=22.14.0`, TypeScript `5.7`, ESM (`type: module`), `tsc` → `dist/`, `node --test` (no extra test runner)
- **HTTP:** `undici` (fetch) + `ProxyAgent` for `config.proxy`; `ws` for PubSub; `zod` for `ConfigSchema` (`src/config/schema.ts`); `pino` logger; `commander` (`@commander-js/extra-typings`) for CLI
- **State:** XDG (`~/.config/tdm/` + `~/.local/state/tdm/`), SQLite `node:sqlite` builtin (WAL) with JSONL fallback (`src/ops/history.ts`), device cache `X-Device-Id` (`src/state/deviceStore.ts`)

## Module map

```
src/auth/          deviceAuth, sessionManager, cookieImport, tokenImport, validate
src/config/        schema (zod), store (XDG load/save, 600)
src/integrations/  gqlClient, gqlOperations (12 ops + hashes), httpClient, twitchPubSub (pool), twitchSpade (beacon)
src/domain/        inventory (preconditionsMet, baseEarnConditions, canEarnWithin), channel
src/core/          miner (orchestrator), watchLoop (59s tick), channelService (slug+directory), stateMachine, maintenance (15m + 5m sweep + timers), runtime (pino + lock), constants
src/ops/           metrics (MetricsRegistry + HTTP), history (SQLite), systemd (unit gen), webhooks
src/state/         authStore, cookieStore, deviceStore, sessionState
src/cli/           index + 14 commands (run, auth, status, config, games, doctor, healthcheck, service, logs, history, metrics, watch, drops, hooks/export, calendar/optimize/simulate, rules)
```

## GQL operations (12, synced 2026-09-07)

| Op | Hash prefix | File | Purpose |
|---|---|---|---|
| Inventory | `8337eb…` | `gqlOperations.ts` | In-progress drops for your account |
| ViewerDropsDashboard (Campaigns) | `c16bb8…` | `campaigns` | All campaigns for the account |
| DirectoryPage_Game | `86bcce…` | `directory` | Live channels for a game (`limit 30, imageWidth 50, includeCostreaming false, SUB_ONLY_LIVE, RELEVANCE, JIRA-VXP-2397`) |
| DirectoryGameRedirect (SlugRedirect) | `1f0300…` | `slug` | Canonical game slug (not naive lowercasing) |
| VideoPlayerStreamInfoOverlayChannel (GetStreamInfo) | `198492…` | `streamInfo` | Real `broadcast_id` for spade |
| PlaybackAccessToken | `ed230a…` | `playback` | HLS token (available, not required for beacons) |
| DropsHighlightService_AvailableDrops | `782dad…` | `availableDrops` | Strict per-channel drop match (optional, `availableDropsCheck`) |
| DropCurrentSessionContext (CurrentDrop) | `4d06b7…` | `currentDrop` | PubSub fallback freshness |
| DropsPage_ClaimDropRewards (ClaimDrop) | `a455de…` | `claim` | Auto-claim eligible drops |
| DropCampaignDetails | `039277…` | `campaignDetails` | Campaign detail enrichment |
| ChannelPointsContext | `374314…` | `channelPoints` | Aux (parity, not used for points) |
| ClaimCommunityPoints | `46aaee…` | `claimCommunityPoints` | Aux (upstream parity) |

Hashes pinned in `src/integrations/gqlOperations.ts`; overrides via `config.gqlHashOverrides` when Twitch rotates them. Upstream reference for hash origins: DevilXD `TwitchDropsMiner/constants.py` — daily `tdm-dev-loop` fetches upstream to `/tmp/upstream-pyminer` for comparison.

## PubSub pool & channel scale

Upstream shape: `MAX_WEBSOCKETS=8`, `WS_TOPICS_LIMIT=50` → `MAX_TOPICS=398` → `MAX_CHANNELS=199`.

CLI `src/integrations/twitchPubSub.ts` shards into `SingleSocket` instances — new socket at 50 topics, shrinks when under-utilized. Per channel 2 topics: `video-playback-by-id` + `broadcast-settings-update`. Base topics: `user-drop-events` + `onsite-notifications`. `getSocketCount()`, `getMaxChannels()==199`. PubSub also drives `channelSwitchesTotal` and `pubsubConnected`.

## Inventory & chains

`src/domain/inventory.ts` — precondition chain logic:

- `preconditionsMet` — all `preconditionDropIds` claimed.
- `baseEarnConditions` — `preconditionsMet` plus campaign benefits / chain participation.
- `canEarnWithin(stamp)` — `baseEarnConditions && endsAt > now && startsAt < stamp`.
- 24h post-campaign window for `ClaimDrop`; chain tests ensure drop 2 blocked until drop 1 claimed.

Special games `SPECIAL_GAME_IDS = {509663, 509672}` (IRL — `src/core/constants.ts:isSpecialGameId`) can earn watching **any** game.

## Spade beacon

Spade payload: `game`, `game_id`, `client_time`, `is_live`, `minutes_logged`, `device_id` (20 char hex), `browser_id` (HMAC), `hours_watched` cycle. 59s tick, no video. Endpoint `https://spade.twitch.tv/track` with `X-Device-Id`.

---

*Technical parity notes reference the original Python implementation where helpful, but this codebase stands alone. See [[Development]] for how we track upstream hash rotations.*

*Last synced: 0.6.2 — 2026-08-10*
