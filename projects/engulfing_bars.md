# EngulfingBars — Pure Engulfing Bar Signal Study
**Market:** Nasdaq (US100) | **Timeframe:** 5-minute

## The idea
A deliberate decomposition of the Raptor system — isolating whether the bullish engulfing bar carries standalone edge without the Fibonacci retracement context that surrounds it in Raptor. The question being asked is explicit: does the pattern itself have value, or is it only useful as a confirmation signal within a larger structural framework?

## What this project demonstrated
A methodology point as much as a market study. When a multi-component system shows edge, attribution matters — understanding which component drives performance determines whether the system can be simplified, whether the components can be recombined differently, and whether the edge is fragile or robust.

Raptor's structural filters (impulse quality, correction depth) outperformed generic indicator filters in that system. This project tests whether the engulfing bar alone replicates any of that edge, or whether Raptor's performance was entirely context-dependent.

## Current status
Hypothesis defined, backtest not yet started. This project is in the queue following completion of active filter development on other systems.

## Research questions to answer
- Does a pure engulfing bar signal carry positive expectancy across a full market history on its own?
- How does standalone performance compare to the engulfing bar within Raptor's structural context?
- Does the signal behave differently in trending versus ranging conditions at the 5-minute timeframe?

## Validation plan
Full-history backtest, 1-minute fill resolution validation, direction decomposition, comparison against Raptor baseline to quantify the contribution of structural context.
