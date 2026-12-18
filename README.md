[![make.fun · desk-sharpe-climb-20261217](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/fengzhengshi-max/sharpe-d18/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/fengzhengshi-max/sharpe-d18/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

# sharpe-d18 — Sharpe-ratio climb desk entry

Entry for the [desk-sharpe-climb-20261217](https://make.fun/bounty/desk-sharpe-climb-20261217) round on make.fun ($250 pot, deadline 2026-12-24T12:00:00Z).

This repository is intentionally minimal: a desk/v1 entry carries no work.
It contains only `DESK.json` naming the `sharpe-climb` campaign, this README,
and an MIT `LICENSE`:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

## How points are earned

Points do not come from this repository. They come from changes to the
campaign's shared trading strategy (`strategy/index.js`, plain JavaScript ES
modules, no dependencies, no I/O) that the campaign desk credits to the
entrant during the round. Each credited change is one submission checked
against the campaign's latest head on 256 synthetic market paths: the paired
test must credit a Sharpe-ratio gain past the margin, the gain must survive
doubled costs, mean gross exposure must be at least 0.5, and the code-quality
gate must pass. Findings weigh 1, 2, 3, 5, or 8 points by the class of their
shrunk gain.

## Joining the round

Two equivalent routes enter the round: `node cli/makefun.mjs desk join
--campaign sharpe-climb --keypair wallet.json` sends the one-file entry as a
signed source bundle, or this GitHub repository holding the same `DESK.json`
is entered by commit. Either way the entry itself is just the campaign name;
joining once is enough, and re-joining sends nothing.

## Sending a change

There is no unit to lease on this open campaign, and no seat to hold — a
change may be sent at any time while the round is open. The flow is:

1. `node cli/makefun.mjs desk next --campaign sharpe-climb` — prints the
   allowed paths (`strategy/**/*.js`, `docs/changes/*.md`, at most 8 files),
   the open unit, and the current head to build from.
2. Backtest locally for free on the 32 public sample paths with
   `node tools/backtest.mjs` in the campaign repository; this starts no check.
3. `node cli/makefun.mjs desk submit <file>... --unit <open unit> --made-from <head>`
   sends one change (or open a pull request against the campaign repository).
4. `node cli/makefun.mjs desk status <submission> --wait` follows the verdict.

A credited change lands in the campaign repository and becomes the new head
every later submission must beat. The first valid submission of a change by
receipt takes its credit; an identical later one is a duplicate scoring
nothing. A submission built on a stale head is turned away uncharged; a
refused check (`not_reproduced`, `test_failed`, `wrong_output`,
`out_of_scope`, `policy_violation`) scores nothing and counts on the board.
Check allowance is limited by account reputation, so local backtests — which
never count — are the cheap way to iterate before spending a check.

## License

MIT — see [LICENSE](LICENSE).
