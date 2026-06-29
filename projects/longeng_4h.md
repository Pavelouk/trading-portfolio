# LongEng 4H — Bullish Engulfing Continuation, Multi-Instrument
**Market:** Nasdaq (US100), S&P 500 (US500), Dow Jones (US30) | **Timeframe:** 4-hour

## The idea
A trend-continuation system based on bullish engulfing bars on the 4-hour timeframe, traded simultaneously across three instruments. The multi-instrument design was intentional from the start — rather than optimizing for one market, the system was required to demonstrate edge across all three jointly.

## What this project demonstrated
One of the few genuinely diversified systems in the repository. Most multi-instrument systems in this research proved to be single-instrument edges with a second correlated leg attached — which doubles both return and drawdown without meaningfully improving the Recovery Factor. This system was evaluated with that distinction in mind.

The 1-minute fill resolution validation revealed the original 4-hour backtest was approximately 1.5× optimistic. The corrected baseline became the anchor for all subsequent filter development — a Recovery Factor of 13.5 across 2,838 trades, with win rate of 38.1%.

Filter development is ongoing. Three filters have been accepted to date, each passing the dual-improvement requirement. Further filter testing is in progress.

## Acceptance criteria and outcome
Evaluated against the keep-alive gate: minimum 40R per year, Recovery Factor of 6 or higher, no full negative year. The validated baseline clears all three conditions. Filter development continues with the goal of improving the Recovery Factor further without compromising yearly consistency.

## Key findings
- Higher-timeframe backtests carry systematic optimism — the 1.5× haircut on this system is consistent with the pattern observed across the repository
- Multi-instrument systems require joint evaluation across all instruments, not per-instrument acceptance — a filter that helps one market at the expense of another is rejected
- The 4-hour timeframe produces a materially different trade cadence and drawdown profile than the 15-minute version of the same signal, making them genuinely complementary rather than redundant

## Validation methods used
Full-history backtest across three instruments, 1-minute fill resolution validation, systematic filter testing with dual-improvement acceptance rule.
