# VANTORA GROUP: sharpe-climb desk round, December 2026

Work for the make.fun desk round `desk-sharpe-climb-20261224` (round closes
2026-12-31 12:00 UTC, prize $250, free entry).

## Entry

- Campaign: `sharpe-climb` (round `desk-sharpe-climb-20261224`)
- Entry submission id: `01a2c111-678b-7000-a28e-7c56b85ff587`
- Entrant account: `@sunny-comet-15-2113` (the only make.fun key on this PC)
- Public title (named by the site at join): `Cosmic Orbit 7WYS5`
- Entry: `DESK.json` = {"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"} plus MIT licence.
- Head this work is built on: `f83ba547fbf010c83d6a652a8b9ab4e321239422` of
  https://github.com/makedotfun/sharpe-climb

## What this repo holds

- `strategy/execution.js`, `strategy/joint-book.js`, `strategy/index.js`: the tested
  change (three files, on top of the head above).
- `docs/changes/anchored-band.md`: what the change does and the numbers it got.
- `DESK.json`, `LICENSE`: the entry files.

## Local test result (public samples, 32 paths)

| | head | change |
|---|---|---|
| Sharpe | 6.700 | 6.964 |
| mean gross | 0.547 | 0.634 |
| turnover / hour | 0.0030 | 0.0032 |
| cost / path | 0.0064 | 0.0069 |

Paired test on the 32 public paths: delta 0.264, SE 0.126, rho 0.9873, margin 0.335,
shrunk gain 0.210. Both 16-path halves are positive (+0.34 / +0.19). Delta at double
costs +0.378. Peek signature -0.001. The quality gate passes (ESLint 0 errors,
depcruise 0, duplication 0). The two runs answer the same.

The local bar is delta at least margin + 4.25 x SE (about 0.9 on these samples, and
about 0.4 to 0.5 on a hidden 256-path check). This change gets +0.264. **It does not
clear the bar, so it was NOT sent to the desk.**

## How to send it anyway (not done)

From a checkout of the candidate tree with the three strategy files and the doc:

    node cli/makefun.mjs desk submit strategy/execution.js strategy/joint-book.js \
      strategy/index.js docs/changes/anchored-band.md \
      --unit 01a24e8f-ec5c-73f7-bf36-a6b0ad8ec8ae \
      --made-from f83ba547fbf010c83d6a652a8b9ab4e321239422 \
      --api-key "$(cat key.txt)"

The head must still be `f83ba547...`; if the head changed, rebuild on the new head.

## Licence

MIT. The strategy files come from the campaign repository (MIT); see `LICENSE`.
