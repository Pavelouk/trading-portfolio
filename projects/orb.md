# ORB — Opening Range Breakout Study
**Market:** Nasdaq (US100), S&P 500 (US500) | **Timeframe:** 5-minute, 15-minute

## The idea
A systematic head-to-head comparison of four distinct opening range breakout methodologies — the first-bar direction approach, the volatility-stretch variant, the retail level-break, and a proprietary variant developed for this study — tested across instruments and timeframes under identical conditions.

## What this project demonstrated
The cleanest comparative study in the repository. Rather than testing one approach in isolation, this project was designed from the start as a competition between methodologies, which produced cleaner signal separation than any single-system study.

The master finding was that entry timing dominates everything else — waiting for bar confirmation means entering after the impulse has already occurred. Stop-and-sign entries consistently outperformed close-confirmation entries across all variants tested.

Two variants cleared the composite deployment gate. The volatility-stretch variant produced the best Recovery Factor of any system in the entire repository — approximately twice the risk headroom of the next best variant despite similar annual returns. Under the capital deployment framework used here, higher RF directly translates to more dollars deployable per unit of risk, which makes it the more valuable system in practice even at identical return.

## Acceptance criteria and outcome
The keep-alive gate requires minimum 40R per year, Recovery Factor of 6 or higher, and no full negative year. Two variants cleared all three conditions. A third variant — the proprietary approach — produced a Recovery Factor of 14.4 and passed every year, falling just short of the 40R annual floor. It is retained as a sub-threshold candidate.

## Key findings
- Entry timing is the primary driver of edge in breakout systems — confirmation-based entries systematically underperform by entering after the impulse has already occurred
- The volatility-stretch variant offers approximately twice the risk headroom of the next best variant, making Recovery Factor the decisive differentiator between otherwise comparable systems
- A classic narrow-range-day pre-filter improved per-trade quality but destroyed total return — a recurring pattern where signal quality and portfolio-level performance point in opposite directions
- A sign error in short-trade scoring was identified and corrected before any result was recorded; it had produced an implausibly strong number that triggered the audit, demonstrating why anomalously good results warrant more scrutiny, not less

## Validation methods used
No-lookahead fill timing built into the engine from day one, 1-minute fill resolution, cross-instrument testing, all-years-positive gate as a regime-robustness screen.

## Impact on the research process
The narrow-range-day filter finding reinforced a repo-wide principle: per-trade quality metrics and portfolio-level performance must both be checked. Filters that improve the former at the expense of the latter are rejected regardless of how intuitive they appear.
