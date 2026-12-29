# Heavier baseline sleeve, wider band, and a cap on the top weight

A tuning change to the existing sleeves: no new file and no new code path. The baseline sleeve
already in the head is the part the samples reward, so its weight in the mix goes up, together
with the trade band and a hard cap on any one symbol's weight.

- `strategy/index.js`: `ANCHOR_W` rises from 0.35 to 0.85 (the baseline mix leans much more on
  the anchor sleeve), `OUTER_HEAD_W` from 0.3 to 0.4, `PRIM_MOM` from 0.06 to 0.07,
  `MOM_DAMP` from 0.55 to 0.4, `ANCHOR_GAMMA` from 12.2 to 14.2. The final book is also capped:
  each weight is clipped to [-0.35, 0.35] before the gross limit is applied.
- `strategy/execution.js`: the trade band `BAND` rises from 1.4 to 3.0 and `HEAD_ANCHOR` falls
  from 0.2 to 0.1.
- `strategy/joint-book.js`: `AVERSION` falls from 38 to 10, `REFERENCE` rises from 55 to 100,
  `LASTING_LIFT` falls from 0.75 to 0.5.

Public samples (tools/backtest.mjs, 32 paths): head Sharpe 6.700, candidate 7.093, delta 0.393,
SE 0.174, rho 0.972. Both 16-path halves positive (+0.339 / +0.493). Mean gross 0.620, invested
99.4%. Delta at double costs +0.493 (turnover 1.057x the head's). Peek signature ic_hour +0.004.
The two runs answer the same. The quality gate passes (ESLint 0 errors, depcruise 0 violations,
duplication 0).
