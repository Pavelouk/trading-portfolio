# CCI Divergence — Momentum Divergence System Family
**Market:** Nasdaq (US100) | **Timeframe:** 3-minute, 5-minute

## The idea
A family of systems based on CCI divergence signals — situations where price makes a new extreme but the CCI indicator does not confirm it. Three distinct variants were researched: a swing-level hidden divergence approach, a momentum-extreme green-light gate feeding a pattern entry, and a combined system that merged the two.

## What this project demonstrated
A systematic study of how the same underlying signal behaves across different implementation frameworks — and how implementation decisions can fundamentally change which direction appears profitable.

The most significant methodological finding came from the swing variant: a per-trade daily limit, applied to manage overtrading, inverted the apparent direction edge. Long trades looked better with the limit in place; short trades looked better without it. Analyzing direction without the trade management constraints active produced conclusions that did not survive implementation — a structural flaw that is now checked explicitly in all subsequent directional research.

The momentum variant demonstrated a textbook regime artifact: a promising single-year result failed completely across two prior out-of-sample years, with an operationally disqualifying loss streak confirming the original window was coincidental.

The combined system — UltimCCI, documented separately — produced the strongest edge of the family and received the most thorough validation battery in the repository.

## Acceptance criteria and outcome
All three variants were evaluated against the keep-alive gate: minimum 40R per year, Recovery Factor of 6 or higher, no full negative year. The swing variant produced 29.6R per year at a Recovery Factor of approximately 8.3 — real edge with a solid recovery factor, but below the annual return floor. The momentum variant was disqualified on regime grounds before reaching the gate. Both closed as unprofitable.

## Key findings
- Trade management constraints must be active during directional analysis — evaluating long vs. short performance without the intended position limits in place produces conclusions that do not survive implementation
- A strong single-year result is a hypothesis, not a finding — out-of-sample validation across multiple prior years is required before any result is trusted
- Recovery Factor near 8 with consistent direction confirms a real underlying signal in the swing variant — the edge exists but does not meet the return threshold for deployment

## Validation methods used
In-sample / out-of-sample holdout, 3-minute vs. 5-minute timeframe comparison, direction decomposition with and without trade management constraints, regime stress testing across multiple market periods.
