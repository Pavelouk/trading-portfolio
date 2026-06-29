# Pavel SD — Supply & Demand Zone Backtest System
**Market:** Nasdaq (US100) | **Timeframe:** 3-minute

## The idea
A systematic Python backtest of supply and demand zone logic — the quantitative validation counterpart to SpiritMachine. Zone formations during specific session hours are detected algorithmically, and trades are executed when price returns to zone boundaries.

## What this project demonstrated
The case study that established 1-minute resolution validation as a mandatory step across the entire repository.

The 3-minute backtest produced a result approximately twice as large as the 1-minute ground truth. The gap was not caused by a coding error — it reflects a fundamental property of bar-level simulation at coarser resolution. This finding was documented as a repo-wide principle: higher-timeframe backtest results are treated as optimistic estimates until 1-minute validation confirms them.

The 1-minute validated baseline remains positive with a Recovery Factor near 5 and no filters applied — a reasonable starting point for filter development.

## Acceptance criteria and outcome
Pre-deployment. The 1-minute validated baseline has not yet been evaluated against the keep-alive gate because signal quality filtering has not started. The current priority is identifying which zone formations carry the strongest forward edge before applying the gate.

## Key findings
- Bar-level resolution is a systematic source of backtest optimism in zone-based systems — the 2× gap between 3-minute and 1-minute results is the largest resolution haircut observed in this repository
- Circuit breaker testing was conducted and rejected — pausing trading after losing periods limits damage in adverse regimes but cannot restore edge when the regime itself is the problem, a finding that became a repo-wide principle
- A positive Recovery Factor with no filters applied suggests genuine underlying edge — filter development starts from a real baseline rather than attempting to manufacture one

## Validation methods used
3-minute backtest, 1-minute fill resolution validation, circuit breaker stress testing.
