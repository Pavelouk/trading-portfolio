# Algorithmic Trading Research
### Pavel Michalek

Systematic research and development of automated trading strategies for US equity index markets — Nasdaq (US100), S&P 500 (US500), and Dow Jones (US30).

---

## What this is

A personal research project demonstrating a structured, statistics-first approach to strategy development. Every idea goes through the same pipeline regardless of how promising it looks — and most don't make it through.

This repository is not investment advice, a signal service, or a track record. It is a portfolio of analytical work.

---

## The pipeline

**Hypothesis**
Every project starts with a written hypothesis — a specific, falsifiable market observation. No code is written until the idea is clearly defined.

**Backtesting**
Python backtesting engines built from scratch. All performance measured in R-multiples (risk-adjusted units) so results are comparable across instruments, timeframes, and position sizes.

**Robustness battery**
A backtest result is a hypothesis, not a finding. Every strategy that passes initial testing goes through a structured battery before being trusted:

- **1-minute fill resolution** — higher-timeframe backtests are re-simulated at 1-minute precision. In practice this has revealed 1.5–2× optimism in bar-level results and has disqualified several strategies that looked strong on paper.
- **Lookahead audit** — fill timing is verified to be physically achievable by a live system. This step has caught subtle bugs that inflated results by up to 80%, including one case where approximately 90% of fills were occurring before the signal bar had even closed.
- **In-sample / out-of-sample holdout** — parameters locked on a training period, applied untouched to a held-out test period. Catches back-loaded edges that only work in recent market regimes.
- **Anchored walk-forward testing** — parameters re-selected each year using only prior years as training data, then applied forward. The primary overfitting test.
- **Plateau vs. knife-edge sensitivity** — perturbation testing on key parameters. A genuine edge survives small changes to its inputs; a curve-fitted one collapses.
- **Monte Carlo bootstrap** — 10,000 resamples of the trade list generate a distribution of total PnL and maximum drawdown, separating skill from lucky sequencing.
- **Cross-instrument validation** — same logic tested across correlated instruments with price-scaled thresholds.
- **Direction decomposition** — long and short performance analyzed independently across in-sample and out-of-sample periods. Has repeatedly revealed that apparent edges are one-sided.

**Filter development**
Strategies that pass robustness testing go through systematic filter development. Each filter must improve both profitability and drawdown simultaneously — improving one at the expense of the other is not accepted.

**Deployment**
Validated strategies are translated into MQL5 Expert Advisors and deployed on MetaTrader 5.

---

## Technology

- **Python** — backtesting, statistical validation, Monte Carlo simulation
- **MQL5** — Expert Advisor development for MetaTrader 5
- **Claude Code** — AI-assisted research workflow
- **GitHub** — version control and cross-device deployment

---

## Projects

See the [projects](./projects/) folder for individual writeups.

| Project | Market | Type |
|---|---|---|
| LongEng 15M | Nasdaq | Momentum continuation |
| LongEng 4H | Nasdaq, S&P 500, Dow Jones | Momentum continuation |
| SpiritMachine | Nasdaq | Supply & demand zone reaction |
| Pavel SD | Nasdaq | Supply & demand zone reaction |
| ORB | Nasdaq, S&P 500 | Opening range breakout |
| ShavedBar | S&P 500 | Trend continuation |
| Raptor | Nasdaq | Fibonacci retracement continuation |
| Eng+CCI+ADX | Nasdaq | Momentum mean-reversion |
| Flip15 | Nasdaq | CCI extreme fade |
| UltimCCI | Nasdaq, S&P 500, Dow Jones | CCI divergence fade |
| CCI Divergence | Nasdaq | Momentum divergence |
| 9bar | Nasdaq | Opening range breakout |
| 3M Breakout | Nasdaq | Swing-level breakout retest |

---

## What this demonstrates

- **Statistical discipline** — multiple independent validation methods applied consistently, not selectively
- **Intellectual honesty** — bugs and edge cases are documented alongside successes; the most instructive projects are the ones that required the most scrutiny
- **Critical thinking** — willingness to discard months of work when the evidence does not hold up
- **Project management** — structured pipeline maintained across multiple concurrent projects
- **AI literacy** — practical use of Claude Code to accelerate research without replacing analytical judgment

---

*Active research ongoing.*
