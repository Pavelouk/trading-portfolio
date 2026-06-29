# 3M Breakout — Swing-Level Breakout Retest
**Market:** Nasdaq (US100) | **Timeframe:** 3-minute

## The idea
A breakout-retest system using limit orders at swing levels — entering on the pullback after a level break rather than chasing the initial impulse. The hypothesis is that limit re-entry at the broken level offers a more precise entry than market-order breakout entries.

## What this project demonstrated
The second major fill-timing discovery in the repository, caught during routine audit before any results were recorded as final.

The initial backtest produced a strong result in the in-sample window. A fill-timing review identified that orders were being filled inside the still-forming signal bar — the system was entering before the pattern it was supposed to be trading had actually completed. Correcting the fill logic erased most of the apparent edge.

The corrected baseline confirmed a genuine structural condition — a formation range filter that requires minimum zone size produced stable improvements and was retained as a validated finding. The overall system did not clear the keep-alive gate after the correction.

## Acceptance criteria and outcome
Evaluated against the keep-alive gate: minimum 40R per year, Recovery Factor of 6 or higher, no full negative year. The accurate rebuild produced a Recovery Factor below 1 with multiple negative years. Shelved.

## Key findings
- Limit-order systems are particularly vulnerable to fill-timing artifacts — an order filled inside a forming bar looks like a clean entry in simulation but is physically impossible in live trading
- The formation range filter (minimum zone size requirement) survived the correction and was documented as a reusable structural condition for future limit-order research
- An implausibly strong in-sample window result triggered the audit — anomalously good numbers in a narrow window are treated as a reason for additional scrutiny, not confidence

## Validation methods used
Fill-timing audit, accurate rebuild with corrected execution logic, in-sample / out-of-sample split, 1-minute resolution validation.
