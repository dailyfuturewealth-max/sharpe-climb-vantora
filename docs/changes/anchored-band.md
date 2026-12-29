# Wider execution band, more deployed risk, and a heavier baseline anchor

A tuning change to five constants, each moved in the direction the public samples and both
16-path halves agree on. No new file and no new code path.

- `strategy/execution.js`: the trade band `BAND` rises from 1.4 to 3.0, so the execution layer
  stops paying the full cost for small target changes.
- `strategy/joint-book.js`: risk aversion `AVERSION` falls from 38 to 10, which deploys more of
  the gross where the forecast is strong (mean gross 0.55 to 0.63); `REFERENCE` rises from 55 to
  100, keeping the joint book closer to the reference book; `LASTING_LIFT` falls from 0.75 to
  0.5, giving the coming hours less extra variance from the present trend level.
- `strategy/index.js`: `ANCHOR_W` rises from 0.35 to 0.5 and `OUTER_HEAD_W` from 0.3 to 0.4, so
  the blended reference leans a little more on the baseline sleeve.

Public samples (tools/backtest.mjs, 32 paths): head Sharpe 6.700, candidate 6.964, delta 0.264,
SE 0.126, rho 0.987, margin 0.335; both 16-path halves positive (+0.34 / +0.19); mean gross
0.634, invested 99.4%; delta at double costs +0.378; peek signature -0.001; the two runs answer
the same. Not sent to the desk: delta is under the bar (margin + 4.25 x SE).
