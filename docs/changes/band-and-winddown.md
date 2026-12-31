# Wider trade band and a longer wind-down: trade less and pay less cost

Two constants change, with one purpose: cut the cost of trading that does not pay for itself.

- `strategy/execution.js`: `BAND` goes from 1.4 to 3.0. A target move smaller than about three
  times the symbol's cost is not traded.
- `strategy/joint-book.js`: `WIND_DOWN` goes from 100 to 200. The joint book scales its trade
  horizon down near the end of the scored window; a longer wind-down keeps the book steadier there.

No new code path and no new file. Turnover and cost drag fall and the book stays close to the head.

Public samples (tools/backtest.mjs, 32 paths): head Sharpe 6.700, candidate 6.823, delta 0.123,
SE 0.038, rho 0.9989. Both 16-path halves positive (+0.099 / +0.153). Mean gross 0.541 (head 0.547),
invested 99.4%. Turnover 0.0029/h against the head's 0.0030/h; cost 0.0062/path against 0.0064.
Delta at double costs +0.145 (turnover 0.98x the head's). Peek signature ic_hour +0.012. The two
runs answer the same. The quality gate passes.

Check `01a2cbc2-2b61-7571-9bf0-778171bb4cab` (submitted 2026-12-31 11:00:29 UTC) was refused:
not_reproduced. On the 256 hidden paths the candidate Sharpe was 4.6661 against the head's 4.6865
(delta -0.0204, SE 0.021, margin 0.2343, t -12.14, rho 0.9967).
