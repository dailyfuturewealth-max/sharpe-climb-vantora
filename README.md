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

## Submitted change (check id `01a2c16f-e22d-704c-aad7-03dfc6121093`)

Sent to the open unit `01a24e8f-ec5c-73f7-bf36-a6b0ad8ec8ae` on 2026-12-29
10:54 UTC. Status at send: queued (being checked).

- `strategy/index.js`: `ANCHOR_W` 0.35 to 0.85, `OUTER_HEAD_W` 0.3 to 0.4,
  `PRIM_MOM` 0.06 to 0.07, `MOM_DAMP` 0.55 to 0.4, `ANCHOR_GAMMA` 12.2 to 14.2;
  final weight of each symbol capped at 0.35.
- `strategy/execution.js`: `BAND` 1.4 to 3.0, `HEAD_ANCHOR` 0.2 to 0.1.
- `strategy/joint-book.js`: `AVERSION` 38 to 10, `REFERENCE` 55 to 100,
  `LASTING_LIFT` 0.75 to 0.5.
- `docs/changes/sleeve-weight-cap.md`: the change note.

## Local test result (public samples, 32 paths)

| | head | change |
|---|---|---|
| Sharpe | 6.700 | 7.093 |
| mean gross | 0.547 | 0.620 |
| turnover / hour | 0.0030 | 0.0031 |
| cost / path | 0.0064 | 0.0067 |

Paired test on the 32 public paths: delta 0.393, SE 0.174, rho 0.9716, margin 0.335,
shrunk gain 0.265. Both 16-path halves are positive (+0.339 / +0.493). Delta at double
costs +0.493 (turnover 1.057x). Look-ahead signature ic_hour +0.004. The quality gate
passes (ESLint 0 errors, depcruise 0, duplication 0). The two runs answer the same.

This does not clear the local strict bar (margin + 4.25 x SE, about 1.07 here). It was
sent by decision of the CEO because it improves Sharpe on all 32 paths, on both halves,
and still gains at double costs.

## How to read the check

    node cli/makefun.mjs desk status 01a2c16f-e22d-704c-aad7-03dfc6121093 --api-key "<key>"

## Earlier candidate kept for the record

`docs/changes/anchored-band.md` holds the change note of the earlier tuned candidate
(delta +0.264), which was not sent.

## Licence

MIT. The strategy files come from the campaign repository (MIT); see `LICENSE`.
