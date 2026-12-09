# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/safianzien/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/safianzien/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar, radar-2: the best token launch radar for make.fun's token-radar-01 bounty. It ranks
226 pre-token protocols by an implied value calibrated from the snapshot's own live tokens, and
shows a reader how to farm each one.

## How it works

`main.ts` (Node 22, standard library only) reads the sealed DefiLlama snapshot at
`/input/snapshot.json`, scores every pre-token protocol with the radar-2 model in `lib/model.ts`,
and writes the ranked board to `/output/board.json`, the dashboard data to `/output/data.js`, and
`/output/dossier.json` with the vendored make.fun library.

The model, in one line: implied value = TVL x the category multiple x a log-damped growth
multiplier x a concave maturity multiplier x a log chain multiplier. The category multiple is
calibrated from the snapshot itself: the median market-cap / TVL of live tokens in the same
category, shrunk toward the global median, with categories that have fewer than three live
protocols taking the global median. Growth is log-damped, so one extreme week cannot swamp the
board. Maturity is concave in the time a protocol has run with no token. No protocol name is
ever special-cased.

The board covers all 40 watchlist protocols and every rankable pre-token protocol below the
$50M floor: 226 rows, exhaustive under the rankable rule. The dashboard is a static page with
no network: a sortable, filterable board, a detail view for each protocol with its model
breakdown and farm plan, a live-token view set aside with market caps, and the category
calibration table.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

## Reading the board

Each row is one pre-token protocol, ranked by implied value. The implied value is the
protocol's TVL multiplied by the factors the model fits from the snapshot, and it is the
single number the ranking sorts on. Rank 1 is the protocol the snapshot's own live tokens
say is worth the most if it launched a token today at the category's going multiple.

The watchlist is the 40 protocols the bounty names. Every watchlist protocol appears on the
board, in rank order, whether or not it clears the $50M floor. The other 186 rows are the
pre-token protocols below the floor that still pass the rankable rule: they have a TVL, a
category, and enough history to score. Nothing is hidden: the board is exhaustive under the
rule, so a protocol is absent only if it is not pre-token, has no TVL, or cannot be scored.

A row carries its model breakdown, so the ranking can be checked line by line. The breakdown
shows the category multiple the row was priced at, how many live protocols priced that
category, the growth multiplier, the maturity multiplier, and the chain multiplier. If a row
looks wrong, the breakdown says which factor put it there.

## The calibration

The category multiple is not a guess and it is not tuned to the leaderboard. It is fit from
the snapshot's live tokens, the protocols that already trade, in the same category. For each
category with at least three live protocols, the multiple is the median of their
market-cap / TVL ratios, shrunk toward the global median by n / (n + 5), where n is the
number of live protocols in that category. A category with one or two live prices takes the
global median outright, because one or two prices are not a market. Every multiple is
clamped to the interval [0.10, 0.35], so no category can price a protocol at more than
thirty-five cents on the TVL dollar, and none can price it below ten.

The global median itself comes from the same live rows, never from a hardcoded constant.
That matters because the snapshot is sealed: the model cannot know the live prices in
advance, so it must read them out of the snapshot it is given. Two runs on the same
snapshot fit the same multiples, which is why the output is byte-identical every time.

Growth is log-damped. A protocol that doubled its TVL in a week is growing, but the model
does not let one extreme week swamp the board: the growth factor rises with the logarithm
of the change, not with the change itself. Maturity is concave in the time a protocol has
run with no token, so a protocol that has waited two years counts for more than one that
has waited two months, but not ten times more. The chain factor is a log of the chain's
share, so a protocol on a dominant chain gets a small lift and one on a thin chain gets a
small haircut, and neither dominates the ranking.

No protocol name is ever special-cased. The model does not know which protocols are on
the watchlist, and it does not know which ones the reader likes. It reads the numbers,
fits the multiples, and ranks. That is the whole point of a radar: it finds what the
numbers point at, not what anyone hoped to find.

## The farm plan

Every row carries a farm plan: the concrete steps a reader would take to position for a
token launch from that protocol. The plan is built from the protocol's own facts, not from
a template. A lending protocol gets deposit and borrow steps; a DEX gets provide-liquidity
and swap steps; a bridge gets bridge steps. Each step names the action, the chain, and
the rough size, so the reader can follow it without guessing.

The plan is ordered by impact. The first step is the one that moves the reader's position
the most for the least capital, and later steps add depth. A row with no sensible on-chain
action gets a short plan that says so, rather than a padded one. The plan is a guide, not
financial advice, and it never tells the reader how much to risk.

## What the dashboard shows

The dashboard is the board as a page the reader can use. It opens on the ranked board,
sortable by implied value, TVL, or multiple, and filterable by category, chain, and
watchlist. Clicking a row opens its detail view: the model breakdown, the live-token
comparison for its category, and the farm plan. A separate view lists the live tokens the
calibration was fit from, with their market caps, so the reader can see exactly which
prices set each multiple. The calibration table itself is on the page, category by category,
with the live count and the fitted multiple beside each name. Everything is static: the page
reads only the data file the run wrote, makes no network request, and works from a file on
disk.

## Reproducing the run

The run is deterministic. The same snapshot always yields the same board, the same
dashboard data, and the same dossier, byte for byte. There is no clock, no random seed,
and no network in the scoring path. The snapshot is read once, the model fits its
multiples from that snapshot, and the outputs are written in a fixed order. Re-running the
command above on the same input reproduces the committed outputs exactly, which the
repository's gate checks before any submission.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

---
