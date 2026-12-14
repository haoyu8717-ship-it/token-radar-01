# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/haoyu8717-ship-it/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/haoyu8717-ship-it/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Built for the [token-radar-01 bounty on make.fun](https://make.fun/bounty/token-radar-01).
sealed DefiLlama snapshot, ranks pre-token protocols by implied circulating
market cap, and ships a dashboard with a farm plan per protocol.

## Run it

Requires Node.js 22.18 or later (type stripping runs `main.ts` as-is, no
build step).

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

That writes `out/board.json` (200 rows), `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`. Open `out/dashboard/index.html`
in a browser to use the board (search, category filter, per-protocol detail
with farm plan, live-token view).

## Method

Implied circulating market cap = TVL x the category's median mcap/TVL
multiple (tokenized comparables with TVL >= $1M, clamped 0.05x-5x; categories
with fewer than 5 comparables fall back to the global median). Full write-up
in [METHOD.md](METHOD.md).

## Layout

- `main.ts` — entry point (the kit starter's, unchanged)
- `lib/model.ts` — the radar-2 model and the gate check
- `vendor/makefun-board.ts` — the kit's dossier library, byte for byte
- `dashboard/` — the static page (no network)
- `screenshots/` — leaderboard, detail and filtered views
- `input/snapshot.json` — the sealed snapshot (DefiLlama, 2026-11-14)

## Submission

The entry is submitted on make.fun, signed with the entrant's own wallet.
That step is not part of this repository.
