# Wider trade band in the execution sleeve: trade less and pay less cost

One constant changes: `BAND` in `strategy/execution.js` goes from 1.4 to 3.0. The execution sleeve
already compares each target move with a band sized by the symbol's cost (`BAND * costs[i]`). A
trade whose target move is smaller than that band is not made. Raising the band to about three times
the cost skips the small trades whose expected edge does not pay the fee and the price impact.

No new code path and no new file. The change lowers turnover and cost drag, and it keeps the same
book, so it stays close to the head.

Public samples (tools/backtest.mjs, 32 paths): head Sharpe 6.700, candidate 6.815, delta 0.115,
SE 0.039, rho 0.9989. Both 16-path halves positive (+0.088 / +0.148). Mean gross 0.542 (head 0.547),
invested 99.4%. Turnover 0.0029/h against the head's 0.0030/h; cost 0.0062/path against 0.0064.
Delta at double costs +0.131 (turnover 0.98x the head's). Peek signature ic_hour +0.012. The two
runs answer the same. The quality gate passes.

Check `01a2cbd5-139b-7215-a13a-9e8bf91b5ffb` (submitted 2026-12-31 11:21:08 UTC): see README for
the verdict.
