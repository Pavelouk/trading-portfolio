# Eng+CCI+ADX — Momentum Mean-Reversion System
**Market:** Nasdaq (US100) | **Timeframe:** 5-minute

## The idea
A mean-reversion system combining a CCI extreme reading with a bullish engulfing bar signal, gated by an ADX trend-strength filter. The hypothesis is that engulfing bars at CCI extremes in ranging market conditions offer higher-probability mean-reversion entries than the same signals taken in trending environments.

## What this project demonstrated
A clean structural insight about timeframe-dependent filter behavior. The ADX filter — which identifies ranging versus trending conditions — works in the opposite direction on 5-minute bars versus 3-minute bars. On the lower timeframe, trending conditions supported the signal. On the 5-minute timeframe, ranging conditions (low ADX) are where the edge concentrates.

This finding illustrates a broader principle: filters derived from one timeframe cannot be assumed to transfer to another, even for the same underlying signal. The mechanism that produces the edge changes with the bar duration.

## Acceptance criteria and outcome
Pre-deployment. The baseline was accepted on a recent two-year window with strong per-trade expectancy. Full-history validation across a longer sample is the explicit next step before the keep-alive gate is applied — the current window is too short to evaluate yearly consistency.

## Key findings
- Trend-strength filters can work in opposite directions across timeframes for the same signal — the ranging vs. trending distinction that helps on one timeframe can hurt on another
- Strong per-trade expectancy on a short window is a hypothesis, not a finding — full-history validation is required before drawing conclusions
- The ADX gate produced a clean edge concentration in low-trend conditions on the 5-minute timeframe, suggesting the signal is capturing mean-reversion exhaustion rather than trend participation

## Validation methods used
Two-year baseline backtest, dual-improvement filter acceptance rule, timeframe comparison against 3-minute variant.
