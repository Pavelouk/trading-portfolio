# Flip15 — CCI Extreme Fade with Flip Exit
**Market:** Nasdaq (US100) | **Timeframe:** 15-minute

## The idea
A mean-reversion system that enters at CCI extremes and holds the position until the opposite CCI extreme fires — a "flip" exit. Rather than using a fixed take-profit target, the exit is driven entirely by the signal itself appearing on the other side.

## What this project demonstrated
A structurally interesting exit mechanism with a mathematical property worth noting: a flip exit can only occur after a sufficiently large favorable move, which means every flip exit is a winner by construction. The distribution of outcomes is therefore asymmetric by design — a small number of large winning exits carry the system's profitability, while the majority of trades are smaller losses when the flip never fires within a reasonable holding period.

The initial two-year window showed strong per-trade profitability. Full-history validation has not yet been completed, which means the yearly consistency requirement of the keep-alive gate has not been evaluated.

## Acceptance criteria and outcome
Pre-deployment. The keep-alive gate requires minimum 40R per year, Recovery Factor of 6 or higher, and no full negative year. The current window is insufficient to apply this gate — full-history validation is the next step. The primary risk identified is an operationally challenging maximum consecutive loss count that must be evaluated across a complete market cycle before deployment is considered.

## Key findings
- Exit mechanism design can create structural asymmetry in trade outcomes — a flip exit guarantees that exits taken at the signal are profitable, shifting the question entirely to loss management
- The ratio of flip exits to total trades determines whether the system is viable — if flips are too infrequent, the accumulation of small losses between them overwhelms the large winners
- Strong short-window results with a structurally novel exit mechanism are treated with additional caution — the mechanism needs to be stress-tested across multiple market regimes before conclusions are drawn

## Validation methods used
Two-year baseline backtest, structural exit analysis, consecutive loss stress testing.
