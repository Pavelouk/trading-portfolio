# ShavedBar — Trend Continuation off Shaved Bars
**Market:** S&P 500 (US500) | **Timeframe:** 5-minute

## The idea
A trend-continuation system that enters following a bar that closes flush at its extreme after a failed intrabar reversal — a "shaved" close suggesting strong directional commitment from the market. The signal targets continuation of the prevailing move rather than reversal.

## What this project demonstrated
One of the few systems in the repository where 1-minute fill resolution validation produced no haircut versus the coarser baseline — slightly improving rather than degrading the result. This is a notable exception to the consistent pattern of higher-timeframe optimism observed elsewhere, and suggests the signal's fill behavior is genuinely clean rather than dependent on favorable bar-level assumptions.

The system shows a clear isolated regime failure during the COVID volatility period, which produced conditions structurally different from the system's target environment. Outside that period, performance has been consistent in recent years.

## Acceptance criteria and outcome
Evaluated against the keep-alive gate: minimum 40R per year, Recovery Factor of 6 or higher, no full negative year. The current validated baseline does not clear all three conditions — the COVID period produces a negative year that fails the all-years-positive requirement. Filter development is ongoing with the goal of addressing the regime sensitivity without overfitting to that specific period.

## Key findings
- 1-minute fill validation showing no haircut is a positive signal about signal quality — it means the backtest result is not dependent on fill assumptions that a live system cannot replicate
- Isolated regime failures during structurally anomalous periods (extreme volatility, liquidity dislocations) are treated differently from signal failures — the question is whether the regime can be identified prospectively, not whether the system should be abandoned
- A system that is consistently profitable in recent years but fails a historical all-years gate requires a decision about whether the historical failure reflects a different market structure rather than a broken signal

## Validation methods used
Multi-year backtest, 1-minute fill resolution validation, regime period isolation and analysis.
