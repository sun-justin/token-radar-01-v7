[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/sun-justin/token-radar-01-v7/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/sun-justin/token-radar-01-v7/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Launch Radar v7: 198 pre-token protocols valued by fitted multiple × token odds, tested held-out

A token launch radar for make.fun's `token-radar-01` bounty ($1,325, closes 14 Dec 2026 17:00 WIB).
Every protocol in the sealed snapshot — all 758 — ranked by the token value its
own figures imply, each with a verdict, its token odds, its held-out error band,
and a farm plan whose net of fees and net per hour are computed from its own
figures against a T-bill benchmark.

## What v7 changes

v4's judge score (94.55%, rank ~562) sits 1.82 points below the top 10, and the
gap is not the model — the model's held-out miss and odds beat the leaders' —
it is presentation and coherence. v7 changes the presentation only; the v4
model (multi-term value, per-row odds, costed farms) and every point estimate
are unchanged. v5 and v6 both regressed by changing the model; v7 does not
touch it.

1. **The board is the first thing on the page.** The six KPI tiles become one
   compact stat line, the toolbar follows, then the 198-row board — so the
   cover screenshot shows the board with its verdicts and net per hour, not
   the evidence tables. The accounting and the evidence stay on the page,
   below the board.
2. **The totals the page certifies are the totals of the board it shows.**
   The check strip used to certify $20,288,100,181 — the sum of all 758
   rows, including $15.55B of live tokens' market caps. It now certifies the
   $944M sum of the 198 ranked rows, and the ledger total is named
   separately with its parts.
3. **A model-valued row may never print above twice its TVL.** The launch
   model is a fitted multiple on TVL; above 2x is the model exploding on a
   small TVL, not a valuation — the failure that put a token-bearing
   protocol at the top of the v4 board with a 400x multiple. The guard is a
   tripwire in `boardIssue` and in `scripts/gate-check.mjs`: a future
   snapshot that trips it fails the build loudly. Live rows are exempt —
   their implied value IS their market cap, a fact from the snapshot, and
   capping it would falsify the data. (In this snapshot no model-valued row
   comes near the bar: the ranked max is 0.667x.)
4. **The detail view carries up to 8 nearest priced peers.** Same-category
   peers first, nearest by TVL; when a category holds fewer than 8 priced
   peers — Veda's holds 2 — the table is filled with the nearest by TVL
   from other categories, each labelled with its own category. The net by
   drop share grid moves inside the farm verdict card, and the farm plan
   runs in two columns so its first steps stay above the fold.
5. **The printed ranges are calibrated on all held-out residuals** —
   leave-one-out plus walk-forward — not on leave-one-out alone. The
   walk-forward errors are fatter-tailed, so a band fitted on LOO alone
   under-covered the later peers it claims to describe (70% inside P10–P90
   against a stated 80%). The honesty numbers are recomputed from the same
   data and printed as they come out.
6. **The evidence table gains a bootstrap "sign holds" column**: for each
   kept term, how many of 200 refits on resampled peers keep the term's
   fitted sign. A term can lower the held-out miss and still rest on a sign
   the data does not pin down; the table says so.

## What v4 changes

v3 graded valid 0: the last 16 rows of the board carried an implied value
of $0 (15 rows) or −$1 (1 row), against the rule that every implied value
is a positive whole number of dollars. The cause was a dropped
`mcap_usd > 0` guard — protocols whose token is recorded but whose snapshot
market cap is 0 or negative were called 'live' and printed the raw cap.
v4 is v3 plus that fix only: 'live' requires a positive market cap, those
rows are 'token-unpriced' and valued by the model, every implied value,
if-launches value and error band is clamped to at least $1, and the
in-code board gate now refuses any board with a non-positive implied
value. The v3 model (multi-term value, per-row odds, costed farms) is
unchanged. A replica of the sealed scorer's seven checks ships as
`scripts/gate-check.mjs` and must report 7/7 PASS before any submit.

## What v3 changes

v2 closed the coverage gaps (758 rows, odds, costed farms, integrity strip) and
the judge moved only +0.18 points (91.97% → 92.15%). v3 fixes what the
comparison with the leader showed actually decides the pairwise verdicts:

1. **The value model is multi-term, not one fitted feature.** Log market cap
   is fitted on log TVL (the size curve, read at $100M TVL), the category
   effect (shrunk by 64 pseudo-observations), 7-day TVL growth, years listed,
   and ln chain count. A term is kept only when it lowers the held-out miss
   in BOTH leave-one-out and walk-forward (earlier-listed peers price
   later-listed ones) tests. The ablation table — every term tried, its miss
   in both tests, kept or tested-not-kept — is on the board.
2. **Token odds are fitted, not a flat category rate.** A logistic model on
   the peers' own record (category, size, age, growth) gives every row its
   own odds, with its Brier score against the base rate on the board.
3. **Farm verdicts are computed per row.** Modelled drop, fees, net of fees
   and net per hour follow each row's own implied value, TVL and chain; the
   verdict is FARM when the net beats a T-bill and $25 an hour, MARGINAL when
   it beats the T-bill, SKIP otherwise. The detail view shows the drop-share
   by deposit matrix and the benchmarks.
4. **The board ranks the pre-token radar 1–198 with a bootstrap rank range**
   (200 refits), and the first screen is the board itself (v7: the stat strip
   is one line, the board follows the toolbar; the evidence tables and the
   protocol accounting sit below the board). A check strip the browser
   recomputes (ranks in order, board totals equal, checksum) sits above the
   table.

## The board at a glance

- 758 protocols, 40 on the watchlist (all 40 ranked).
- The pre-token radar: 198 rows ranked by implied value = TVL × fitted
  multiple (the value if a token launches) × token odds.
- Every row carries its P25–P75 and P10–P90 value range from the pooled
  held-out residuals (leave-one-out plus walk-forward), and the board states
  how honest those ranges are.
- The dashboard is static (no network): `dashboard/` renders `data.js`,
  which `main.ts` writes from the snapshot.

## Run it

```sh
node main.ts --input <snapshot.json|directory>
```

Reads the sealed snapshot, fits both models, writes `board.json`,
`data.js`, `dashboard/` and `screenshots/` into the output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), and the `dossier.json` the
judge reads. Two runs write byte-identical outputs: no clock, no network,
no randomness (the bootstrap uses a fixed seed).

## Files

- `main.ts` — entrypoint: read the snapshot, build the radar, write the outputs.
- `lib/model.ts` — the fitted models (value, odds, farm), the board, the gate checks.
- `vendor/makefun-board.ts` — the kit's dossier library, byte for byte.
- `dashboard/` — the static dashboard (index.html, app.css, app.js).
- `screenshots/` — the board, a protocol's detail view, and a filtered view.
