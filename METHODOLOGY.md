# Research Methodology
### Pavel Michalek

This document describes the full research process used to develop and validate automated trading strategies in this repository. Every system goes through the same pipeline — the steps are not optional and are not shortened based on how promising a system looks early.

---

## Why methodology matters

Most backtests are wrong. Not because of bad intentions, but because simulation makes assumptions that live trading violates. Fill timing, bar resolution, lookahead bias, regime concentration — each of these can inflate a result by 50–200% without any obvious sign in the output. A system that looks excellent in backtest and fails immediately in live trading is almost always a methodology failure, not a market failure.

The pipeline described here was built incrementally, with each step added after a specific failure mode was encountered in real research. The mandatory fill-timing audit exists because of 9bar. The 1-minute resolution requirement exists because of Pavel SD. The direction decomposition step exists because of CCI Divergence. The methodology is not theoretical — it reflects things that actually went wrong.

---

## Stage 1 — Hypothesis

Every project starts with a written hypothesis before any code is written. The hypothesis must specify:

- The signal: what pattern or condition triggers a trade
- The direction: long, short, or both — and why
- The instrument and timeframe
- The market rationale: why this pattern might have forward edge

Vague hypotheses produce unfalsifiable results. A hypothesis that cannot be clearly stated cannot be clearly tested.

---

## Stage 2 — Backtest construction

Python backtesting engines are built from scratch for each strategy family. All results are measured in R-multiples — risk-adjusted units where 1R equals the risk taken on one trade. This makes results comparable across instruments, timeframes, position sizes, and account sizes.

The standard risk model is flat risk per trade, with stop loss at 1R and take profit at 2R unless the strategy specifies otherwise.

### Fill timing standards
Before any result is recorded, fill timing is audited:

- Entry fills must occur on the bar after signal confirmation — not on the signal bar itself
- Stop and take profit fills use 1-minute resolution where available, to avoid bar-level fill assumption errors
- Limit orders are verified to fill only after price has reached the limit level on a completed bar

This audit has caught critical errors in two projects — in one case revealing that approximately 90% of fills were physically impossible for a live system.

---

## Stage 3 — Robustness battery

A backtest result is a hypothesis, not a finding. The robustness battery determines whether the result reflects genuine market edge or a simulation artifact.

### 1-minute fill resolution validation
Higher-timeframe backtests are re-simulated at 1-minute precision to verify that bar-level fill assumptions are not inflating results. In practice, this has revealed 1.5–2× optimism in results across multiple systems. No higher-timeframe result is trusted until 1-minute validation confirms it.

### In-sample / out-of-sample holdout
Parameters are selected on a training period and applied untouched to a held-out test period. The split point is fixed before testing begins. This catches edges that are concentrated in recent market regimes and would not have been detectable — or tradeable — in earlier periods.

### Anchored walk-forward testing
Parameters are re-selected each year using only prior years as training data, then applied forward one year at a time. This is the primary overfitting test. A genuine edge produces stable forward performance as the training window expands. A curve-fitted edge collapses when parameters selected on different data are applied forward.

### Plateau vs. knife-edge sensitivity
Key parameters are perturbed — incrementing and decrementing values around the selected point. A genuine edge is robust to small changes in its inputs. An edge that depends on one specific parameter value and collapses with minor perturbation is discarded regardless of backtest performance.

### Monte Carlo bootstrap
10,000 resamples of the trade list generate a distribution of total PnL and maximum drawdown. This separates skill from lucky trade sequencing — a system with genuine edge produces positive outcomes across the majority of resampled sequences. The 95th percentile drawdown tail is documented as a live trading risk estimate.

### Cross-instrument validation
The same logic is tested across correlated instruments with price-scaled thresholds. Nasdaq and S&P 500 are approximately 90% correlated intraday — a system that works on both is not genuinely diversified, but cross-instrument consistency is still a positive robustness signal. An edge that works on one instrument but fails on a closely related one is treated as instrument-specific behavior rather than a universal principle.

### Direction decomposition
Long and short performance is analyzed independently across in-sample and out-of-sample periods. Combined long/short analysis has repeatedly masked a negative or dead contribution from one side. Direction decomposition is applied to every system regardless of whether the combined result looks clean.

---

## Stage 4 — Filter development

Systems that pass the robustness battery go through systematic filter development. The process is strictly sequential:

1. Establish a clean baseline with all previously accepted filters active
2. Propose one filter at a time
3. Apply the filter and measure the impact on both profitability and maximum drawdown
4. Accept or reject based on the dual-improvement rule

### Dual-improvement rule
A filter must improve both total PnL and maximum drawdown simultaneously to be accepted. Improving one metric at the expense of the other is not acceptable. The only exception is a drawdown-only improvement exceeding 20% where the Recovery Factor also improves — this is treated as a conditional acceptance, not a standard one.

This rule exists because filters that improve return at the cost of drawdown increase real capital risk, and filters that reduce drawdown at the cost of return reduce the system's value. Both tradeoffs are unacceptable.

---

## Stage 5 — Deployment gate

Before any system is considered for deployment, it must clear a keep-alive gate:

- **Minimum 40R per year** across the full tested history
- **Recovery Factor ≥ 6** (total PnL ÷ maximum drawdown)
- **No full negative year** across the tested history

All three conditions must be met. Below any one of them, the system is shelved.

### Why Recovery Factor is the lead metric
Recovery Factor governs capital deployment. A shallower drawdown leaves more headroom under a prop firm's drawdown limit, which directly translates to more dollars deployable per unit of risk. A system with lower absolute return but higher Recovery Factor can outperform a higher-return system in practice because it sizes larger safely.

A 500R system with a 30R maximum drawdown (RF 16.7) is more valuable than a 500R system with a 60R maximum drawdown (RF 8.3) — even at identical return — because the former supports twice the position size under the same risk constraints.

### Portfolio diversification standard
An 80R+ per year portfolio target is a portfolio number, not a single-system number. Stacking two highly correlated instruments approximately doubles both return and drawdown without meaningfully improving Recovery Factor — this is not real diversification. Genuine diversification requires less-correlated legs: different sessions, different mechanisms, or structurally different instruments.

---

## Stage 6 — Deployment

Validated strategies are translated into MQL5 Expert Advisors for MetaTrader 5. The translation process includes:

- Independent verification that the MQL5 logic matches the Python backtest exactly
- Fill mode and order type confirmation with the broker
- Chart panel displaying all active parameters in broker local time
- Version-controlled deployment via GitHub

All EA development follows strict conventions: timezone handling via a single broker offset input, dynamic OHLC arrays to avoid a known MQL5 static array bug, and trading logic preserved exactly when infrastructure changes are made.

---

## Documentation standards

Every project maintains a journal tracking what was tested, what results were produced, what was accepted or rejected, and why. When a system is closed, the journal records the best variant tested, the Recovery Factor, the worst year, and which gate condition failed.

This documentation serves two purposes: it prevents re-testing ideas that have already been disqualified, and it creates a searchable record of structural findings that inform future research.

---

## AI-assisted research workflow

The research pipeline described above is executed with Claude Code — Anthropic's agentic coding environment — as the primary implementation tool. The division of work follows a deliberate structure.

The strategic layer — hypothesis formulation, acceptance decisions, filter judgments, and the choice of what to investigate next — is done entirely by me. These require market intuition, experience with what has and hasn't worked before, and judgment calls that cannot be delegated. Claude Code does not generate hypotheses or decide what gets deployed.

The implementation layer — writing backtest engines, running iterations, applying the robustness battery, generating reports, and managing version control — is handled by Claude Code operating within a structured project environment. Each session begins by reading the project journal and current baseline. Each session ends by updating the journal, committing results, and pushing to GitHub automatically.

The practical effect is that research throughput is significantly higher than working alone, while analytical quality is maintained by keeping all decision points under human control. The pipeline ensures Claude Code operates within defined standards — fill timing rules, filter acceptance criteria, reporting format — rather than making judgment calls about what constitutes a good result.

This is not AI generating trading strategies. It is AI handling the implementation chain so that research time can be spent on the parts of the problem that actually require human judgment.

---

*This methodology is a living document. Each project that uncovers a new failure mode updates the pipeline.*
