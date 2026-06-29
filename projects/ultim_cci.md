# UltimCCI — Combined CCI Divergence System
**Market:** Nasdaq, S&P 500, Dow Jones (pooled) | **Timeframe:** 15-minute

## The idea
A combination of two previously researched CCI divergence approaches — a momentum gate feeding a swing-divergence break — tested across three instruments simultaneously.

## What this project demonstrated
The most thoroughly validated system in the repository, and the clearest example of what rigorous testing looks like in practice.

Combining two individually underperforming systems produced additive edge — but only at one specific timeframe and only on the short side. Direction decomposition revealed the long side was dead weight across all three instruments and all periods, and was removed. The remaining short-side edge showed an unusual property: it strengthened out-of-sample versus in-sample, which is the opposite of what overfitting looks like.

Despite passing every statistical test applied, the system did not clear the keep-alive gate and was closed as unprofitable.

## Acceptance criteria and outcome
The keep-alive gate requires minimum 40R per year, Recovery Factor of 6 or higher, and no full negative year. The best validated configuration produced 24.3R per year at a Recovery Factor of 7.7 — real edge, but below the annual return floor. Closed on those grounds.

The Recovery Factor is the lead metric in this research because it governs capital deployment: a shallower drawdown leaves more headroom under the prop firm's drawdown limit, which means more dollars deployable per unit of risk. A system with lower absolute return but higher RF can outperform a higher-return system in practice.

## Key findings
- Combining individually weak systems can produce genuine additive edge — but the combination must be validated as rigorously as any new system
- Direction decomposition is non-negotiable: apparent edge in a combined long/short system can mask a dead or negative side
- Out-of-sample improvement (in-sample +10.7R/yr → out-of-sample +32.3R/yr) is a strong signal of genuine rather than fitted edge
- A system can be statistically robust and still fail the deployment gate — robustness and sufficiency are separate questions

## Validation methods used
Out-of-sample holdout, anchored walk-forward with parameters re-selected from training data only, plateau vs. knife-edge sensitivity checks on entry hours and exit length, 10,000-iteration Monte Carlo bootstrap, cross-instrument validation with price-scaled thresholds, long/short decomposition across all periods.

## Impact on the research process
UltimCCI established the direction decomposition step as mandatory across all subsequent systems. Analyzing combined long/short performance without separating the sides had previously masked a negative long contribution — a recurring pattern that now triggers an automatic split in every new project.
