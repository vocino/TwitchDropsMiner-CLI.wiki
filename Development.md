# Development

## Environment

```bash
git clone https://github.com/vocino/TwitchDropsMiner-CLI.git
cd TwitchDropsMiner-CLI
npm ci
npm run build
npx tdm doctor
npm test                  # tsc + node --test dist/tests/index.js (58+)
npx tdm run --dry-run --verbose
```

- Node `>=22.14.0` (engines). Provenance needs this floor.
- Upstream: `https://github.com/DevilXD/TwitchDropsMiner` (remote `upstream`), hashes + `SPECIAL_GAME_IDS` + spade parity tracked via `docs/parity.md` and daily fetch to `/tmp/upstream-pyminer`.

## Branch & commits

- **Main is the release branch** — push to `main` publishes (see below). Feature branches → PR → squash/merge.
- **Conventional Commits + release-please:** `fix:` → PATCH, `feat:` → MINOR, `feat!:` / `BREAKING CHANGE:` → MAJOR (MINOR while `0.y.z`). Tag `vX.Y.Z` also publishes.
- **Identity:** `Travis Vocino <travis@vocino.com>` — `.mailmap` enforces it; no AI attribution trailers in public commits.
- **Guard before every push:** `~/.hermes/scripts/oss-master-guard.sh <repo>` — blocks `192.168.4/5/6.x`, `op://`, `ghp_`, `~/.hermes`, etc. CI `security.yml` re-scans PRs.

## Testing

```bash
npm test
npm run build
node --test dist/tests/index.js           # run directly
node --test dist/tests/parity/*.js        # parity only
```

Units at `src/tests/unit`, parity at `src/tests/parity`, integration at `src/tests/integration`. Parity tests pin spade payload shape, inventory chains, `MAX_CHANNELS=199`, and GQL hash expectations.

## Version & publish

Releases via `.github/workflows/publish.yml`:

- **Triggers:** `push` to `tags v*` (`v0.6.1` → `0.6.1`) or `workflow_dispatch`. Push to `main` does not auto-publish unless the version was bumped and not yet published — `skip-if-same-version` guard (`npm view` check).
- **Provenance + OIDC:** `publishConfig.provenance: true`, `permissions: id-token: write`, trusted publisher configured on npmjs.com (`vocino`, `TwitchDropsMiner-CLI`, workflow filename `publish.yml`).
- **Fallback:** `NPM_TOKEN` (Granular Publish on `twitchdropsminer-cli`) if OIDC fails — dual `npm publish` attempt with clear `EOTP` remediation logs.
- **Engines guard:** `engines.node >=22.14` — `setup-node@6` uses `node-version: 24`.

Bumping:

```bash
npm version patch   # or minor / major — updates package.json + tag vX.Y.Z
git push --follow-tags
# or: gh workflow run "Publish to npm"
```

Current: `0.6.1`.

## Auto-update (homelab)

Example homelab two-loop setup:

- **`tdm-auto-update` daily 06:00** (`no_agent`, `tdm-auto-update.sh` v3) — `fetch origin`, fast-forward `main`, `npx tsc --outDir dist`, `rsync dist/` → npm-global, detached `systemd-run` restart, probes `/health` + `/metrics` + `tdm doctor --json`. Silent unless drift.
- **`tdm-active-dev` daily 10:00** (LLM, `tdm-dev-loop.sh` gatherer → `/tmp/tdm-dev-loop-health-*.json`) — audits logs/metrics/doctor, checks parity (hashes, `SPECIAL_GAME_IDS`, `MAX_CHANNELS`, ACL, PubSub), codes fix, tests 58+, guard → push `main` → restart → verify. The active-dev loop for this repo — other repos offloaded separately.

## Wiki

The wiki lives in **its own git** — not in the main repo. That’s the whole point.

- **Wiki repo:** `https://github.com/vocino/TwitchDropsMiner-CLI.wiki.git` (branch `master`, markdown only)
- **Pages are `*.md` at the repo root** — `Home.md` is the landing; `_Sidebar.md` and `_Footer.md` are special (sidebar + footer). Link with `[[Page-Name]]` or `[[Label|Page-Name]]` — filename is `Page-Name.md` (hyphens, not spaces).
- **Clone and edit:**

  ```bash
  git clone https://github.com/vocino/TwitchDropsMiner-CLI.wiki.git /tmp/tdm-wiki
  # edit Home.md, Architecture.md, etc.
  git -C /tmp/tdm-wiki add -A && git -C /tmp/tdm-wiki commit -m "docs(wiki): sync ..."
  git -C /tmp/tdm-wiki push origin master  # SSH as vocino (git@github.com:vocino/TwitchDropsMiner-CLI.wiki.git)
  ```

- **When you update code or `docs/`**, update the matching wiki page in the same sitting — don’t let the wiki lag main. Repo `docs/` (`parity.md`, `ops/*.md`) is the deep reference; the wiki is the user-facing front door.
- **Identity:** commits as `Travis Vocino <travis@vocino.com>`.

### Keeping the wiki easy to keep correct

1. One docs change → one wiki edit — update the wiki page that covers it (same branch/PR on the *main* repo is fine to mention it, but the wiki edit itself is a commit to `*.wiki.git`).
2. Keep wiki pages short and command-first — onboarding; `docs/ops/*.md` is deep ops. Cross-link, don’t duplicate.
3. Every page ends with `Last synced: X.Y.Z — YYYY-MM-DD` — bump it when you edit.

*Last synced: 0.6.1 — 2026-08-06*
