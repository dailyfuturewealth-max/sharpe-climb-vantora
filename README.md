# VANTORA GROUP: sharpe-climb desk round, December 2026

Work for the make.fun desk round `desk-sharpe-climb-20261224` (round closed
2026-12-31 12:00 UTC, prize $250, free entry).

## Entry

- Campaign: `sharpe-climb` (round `desk-sharpe-climb-20261224`)
- Entry submission id: `01a2c111-678b-7000-a28e-7c56b85ff587`
- Entrant account: `@sunny-comet-15-2113` (the only make.fun key on this PC)
- Public title (named by the site at join): `Cosmic Orbit 7WYS5`
- Entry: `DESK.json` = {"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"} plus MIT licence.
- Head this work is built on: `f83ba547fbf010c83d6a652a8b9ab4e321239422` of
  https://github.com/makedotfun/sharpe-climb
- Final entry state: points 0, units 0, refused checks 3, stage finished.

## Submissions on 2026-12-31 (round close day)

Both were built on head `f83ba547` and sent through the open unit
`01a24e8f-ec5c-73f7-bf36-a6b0ad8ec8ae`. Both were refused.

### Check `01a2cbc2-2b61-7571-9bf0-778171bb4cab` (received 11:00:29 UTC)

- `strategy/execution.js`: `BAND` 1.4 to 3.0 (wider trade band, less trading).
- `strategy/joint-book.js`: `WIND_DOWN` 100 to 200.
- `docs/changes/band-and-winddown.md`: the change note.
- Local (32 public paths): Sharpe 6.700 to 6.823, delta +0.123, SE 0.038, rho 0.9989,
  halves +0.099 / +0.153, double-cost delta +0.145, lower turnover and cost.
- Verdict 11:17:37 UTC: REJECTED, `not_reproduced`. Hidden 256 paths: candidate
  Sharpe 4.6661, head 4.6865, delta -0.0204, SE 0.021, margin 0.2343, t -12.14, rho 0.9967.

### Check `01a2cbd5-139b-7215-a13a-9e8bf91b5ffb` (received 11:21:08 UTC)

- `strategy/execution.js`: `BAND` 1.4 to 3.0 only (same file as above).
- `docs/changes/turnover-band.md`: the change note.
- Local: delta +0.115, SE 0.039, rho 0.9989, halves +0.088 / +0.148.
- Verdict 11:38:31 UTC: REJECTED, `test_failed`. The wider band cut the hidden mean
  gross exposure to 0.4885 (floor 0.5); invested 98.8% of scored hours.

## Earlier submission (29 December)

Check `01a2c16f-e22d-704c-aad7-03dfc6121093` (`docs/changes/sleeve-weight-cap.md`):
local delta +0.393, but REFUSED `not_reproduced` on the hidden 256 paths (candidate
Sharpe 3.0504 vs head 3.4012, delta -0.3508, SE 0.0843, t -6.177, rho 0.9691).
Local tuning of the 32 public paths did not hold on unseen paths.

## Files

- `strategy/execution.js`: head plus `BAND` 3.0.
- `strategy/joint-book.js`: head plus `WIND_DOWN` 200.
- `strategy/index.js`: head version (the 29 Dec tuning was reverted).
- `docs/changes/band-and-winddown.md`, `docs/changes/turnover-band.md`: notes of the
  31 Dec changes. `docs/changes/sleeve-weight-cap.md`, `docs/changes/anchored-band.md`:
  notes of the 29 Dec candidate and an earlier unsent candidate, kept for the record.

## Licence

MIT. The strategy files come from the campaign repository (MIT); see `LICENSE`.
