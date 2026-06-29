# Raptor — Fibonacci Retracement Continuation
**Market:** Nasdaq (US100) | **Timeframe:** 5-minute

## The idea
A trend-continuation system that enters long at a Fibonacci retracement level following a confirmed intraday bullish impulse. The core hypothesis is that measured corrections within an established impulse offer higher-probability continuation entries than entries taken directly off pattern signals without structural context.

## What this project demonstrated
A clear example of how structural context filters outperform generic indicator filters. Standard indicator-based filters (RSI, ATR, moving averages) applied to the baseline produced inconsistent results. Structural filters — specifically the quality of the preceding impulse and the bar count of the correction — produced stable improvements that held across the tested history.

Cross-instrument validation revealed the edge does not transfer to S&P 500 under the same parameters, which was treated as a signal that the edge is instrument-specific rather than a universal structural property. The short side was tested across the full history and confirmed as a recent-regime artifact rather than a persistent edge — it was removed.

## Acceptance criteria and outcome
Evaluated against the keep-alive gate: minimum 40R per year, Recovery Factor of 6 or higher, no full negative year. The system produced consistent positive results across seven years but did not clear the annual return floor. Shelved below threshold.

## Key findings
- Structural context filters (impulse quality, correction bar count) produced stable improvements where generic indicator filters did not — suggesting the edge is tied to market structure rather than indicator readings
- Cross-instrument failure is informative: an edge that works on one instrument but not a closely correlated one is more likely instrument-specific behavior than a universal principle
- Direction decomposition identified the short side as a narrow-window artifact confined to recent years — removed before any deployment consideration

## Validation methods used
Seven-year backtest, cross-instrument transfer test, direction decomposition across full history and sub-periods, structural vs. indicator filter comparison.
