# 9bar — Opening Range Breakout with Limit Re-entry
**Market:** Nasdaq (US100) | **Timeframe:** 5-minute

## The idea
An opening range breakout system with a limit-order re-entry at the broken level — capturing the classic "test and go" structure after an initial range break.

## What this project demonstrated
The most instructive project in the repository — not for its results, but for what the audit process uncovered.

Eight iterations of filter, exit, and sizing work produced an apparently excellent system. A pre-deployment fill-timing audit then revealed that approximately 90% of fills were occurring before the signal bar had closed — physically impossible for a live trading system. The inflated headline return was an artifact of the timing assumption, not a market edge.

Rebuilding the backtest with accurate fill timing cut the headline return by roughly 80% and revealed a drawdown profile several times larger than originally reported. The corrected system did not clear the deployment threshold.

## Acceptance criteria and outcome
All systems are evaluated against a keep-alive gate: minimum 40R per year, Recovery Factor (total PnL ÷ maximum drawdown) of 6 or higher, and no full negative year across the tested history. The corrected 9bar rebuild did not meet this gate. It was closed on those grounds.

## Key findings
- Fill timing assumptions are the single biggest source of backtest inflation in intraday systems
- In R-multiple space, drawdown is governed by win rate and trade sequencing — not stop distance. Widening stops does not reduce drawdown the way intuition suggests
- The underlying signal showed consistent direction across all tested years even in the corrected rebuild — suggesting a real but insufficient edge

## Validation methods used
Trade-level fill timing proof, full rebuild from scratch with accurate execution logic, Monte Carlo simulation with day-level resampling, split-half validation, stop-width sweep analysis.

## Impact on the research process
This project established a mandatory rule across all subsequent work: audit fill timing before recording any result. Every backtest engine built after this project includes an explicit fill-timing verification step. No downstream metrics — Recovery Factor, yearly consistency, filter testing — are meaningful if the baseline fills are not physically achievable.
