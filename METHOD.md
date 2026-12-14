# token-radar-01 — method (radar-2, kit build)

Entry for the make.fun token-radar-01 competition. The sealed snapshot
(`input/snapshot.json`, DefiLlama `https://api.llama.fi/protocols`, fetched
2026-11-14T01:18:33Z) is the only data source: 758 protocols at or above $5M
TVL, a 40-slug watchlist at the $50M floor. Nothing is fetched live.

## Board construction

- **Watchlist (40 rows):** every slug in the snapshot's `watchlist`, as the
  gate requires. The house's watchlist rule already excludes versioned names,
  wrapped/staked/bridged products (no `parentProtocol`, no Bridge / Canonical
  Bridge / Liquid Staking / Liquid Restaking / Restaked BTC / CEX category,
  no `wrapped`/`staked`/`staking` word, no exchange-name prefix) and any
  protocol recording a token.
- **Early rows (160):** pre-token protocols below the $50M floor, by TVL,
  filtered by the starter's rule (pre-token, not CEX, not a versioned name).
  Total board: **200 rows**.

## Valuation — implied circulating market cap

For each category, the multiple is the **median mcap/TVL of its tokenized
comparables** (market cap present, symbol or gecko_id present, TVL >= $1M).
The $1M denominator floor matters: in the probe build, 434 of 627
comparables were sub-$1M and badly distorted the medians (Dexs 1.271x ->
0.381x, Lending 1.443x -> 0.171x). Multiples are clamped to [0.05x, 5x].
A category with fewer than 5 comparables falls back to the **global median**
(this snapshot: 0.2138x). Implied value = `round(TVL x multiple)`.

The snapshot carries **no FDV field**, so the output is an implied
**circulating** market cap, not an implied FDV — low-float launches trade at
10-20% circulating supply, so an FDV label would overstate by 5-10x. The
snapshot also carries **no fee or revenue figures**, so the multiple is
TVL-only; that systematically undervalues high-velocity, low-TVL categories
(prediction markets above all), stated as a limitation on the dashboard.

## What the probe-build fixes became

The v2 probe pipeline (Gemini + Neon reviews) had a parent-protocol join, a
BitFi/BFI manual override and entity-level TVL aggregation. None of them
applies to the kit build, for structural reasons, not by choice:

- **Parent join:** the snapshot carries exactly ten fields per protocol and
  no `parentProtocol` field, so no parent join is possible from the sealed
  input. The house watchlist already excludes anything DefiLlama records a
  parent for.
- **Aggregation:** the gate requires every watchlist slug present as its own
  row, so child rows cannot be merged into entities.
- **BitFi override:** `bitfi-basis` is above the floor and not in the
  watchlist, so it cannot appear on the board at all; the override is moot.
- **Coverage note:** the board covers all 40 watchlist slugs as the gate
  requires, including rows the wider market would call tokenized (USDD,
  Bittensor dTAO) — the sealed snapshot records no token for them, and
  watchlist rows cannot be dropped.

## Verification

- `MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json` passes
  the gate (`boardIssue`): 200 rows, watchlist fully covered, ranks 1..200,
  sorted by implied value, farm steps 3-12 per row at 20-600 chars.
- Kit integrity: all 20 kit files match `kit.json` sha256. Note on digests:
  `kit.json`'s `bundle_sha256` (ea1c9dcc…) is **not** the sha256 of the
  downloaded `.tar.gz` (b3d5804d…); it is the house's bundle digest, and the
  per-file hashes are the check that matters — all 20 match.
- `dossier.json` is written by the kit's own `vendor/makefun-board.ts`
  (`buildDossier`, text cap 65,536 bytes, screenshots max 4 / 512 KiB each);
  the scorer rebuilds it byte for byte.
- Screenshots are the dashboard's own page rendered in a headless browser:
  `1-board.png` (leaderboard), `2-detail.png` (detail view),
  `3-filtered.png` (category filter), each 1440x800.

## Files

- `main.ts` — entry point (starter's, unchanged): reads the snapshot,
  writes `board.json`, `data.js`, copies `dashboard/` + `screenshots/`,
  writes `dossier.json`.
- `lib/model.ts` — radar-2 model (category-median multiples, farm plans,
  gate check).
- `vendor/makefun-board.ts` — the kit's dossier library, byte for byte.
- `dashboard/` — static page, no network (`index.html`, `app.css`, `app.js`).
- `screenshots/` — the three screenshots.
- `input/snapshot.json` — the sealed snapshot, copied for local runs.
