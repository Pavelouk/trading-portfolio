# LongEng 15M — Bullish Engulfing Continuation
**Market:** Nasdaq (US100) | **Timeframe:** 15-minute

## The idea
A trend-continuation system based on bullish engulfing bars at specific time-of-day slots during the New York session. Rather than scanning the full session, entries are restricted to a small number of defined bar opens where the pattern has historically concentrated its edge.

## What this project demonstrated
The best risk-adjusted system in the repository. A low win rate system whose edge depends on a handful of large winners — which produces an unusually shallow drawdown profile relative to total return over a 12-year sample.

Five filters were accepted through systematic development, each required to improve both profitability and maximum drawdown simultaneously before acceptance. The filter development process included RSI divergence classification, volatility-relative position sizing, time-slot risk adjustment, and calendar-based skip rules.

## Acceptance criteria and outcome
Evaluated against the keep-alive gate: minimum 40R per year, Recovery Factor of 6 or higher, no full negative year. This system clears all three conditions with significant headroom — Recovery Factor of approximately 22.8, profitable in every tested year across a 12-year sample, with maximum drawdown remaining shallow throughout.

## Key findings
- Time-of-day restriction is a genuine edge concentrator — not all session hours carry equal signal quality
- A low win rate system can produce superior risk-adjusted performance if the win/loss asymmetry is sufficient
- Rolling drawdown monitoring in live trading identified a losing stretch that sat at the edge of historical norms — diagnosed as a regime symptom rather than a broken system, with no intervention made

## Validation methods used
12-year backtest on broker simulation data, 1-minute fill resolution validation, systematic filter testing with dual-improvement acceptance rule, live performance monitoring with rolling drawdown analysis.
