# SpiritMachine — Supply & Demand Zone Reaction System
**Market:** Nasdaq (US100) | **Timeframe:** Zone-based (3-minute detection)

## The idea
An automated system that identifies institutional supply and demand zones formed during specific session hours and places pending orders at zone boundaries. When price returns to a zone, the system executes and manages the trade automatically.

## What this project demonstrated
The most production-hardened Expert Advisor in the repository. Development focused heavily on infrastructure robustness — the kind of edge cases that only surface in live trading and are invisible in backtesting.

Key engineering challenges solved during development included DST-aware timezone handling across broker and strategy timezones, GTC pending order cancellation logic to prevent fills outside the intended session window, and panel display correctness across midnight boundaries. In each case, trading logic was preserved exactly from the last verified working version while infrastructure changes were applied — a discipline that prevents regressions when fixing unrelated bugs.

## Key findings
- Live deployment surfaces failure modes that no backtest can anticipate — timezone handling, order persistence across sessions, and EA restart behavior all required specific solutions
- Preserving trading logic byte-for-byte while modifying infrastructure is a reliable regression-prevention discipline
- The system currently lacks a Python backtest — its quantitative edge has not been independently verified outside the platform, which is flagged as the primary development gap

## Current gap
A Python backtest replicating the zone detection and trade execution logic is the next development priority. Until that exists, the system's statistical properties are unknown outside of live observation.

## Validation methods used
Live deployment monitoring, version-controlled EA development with documented logic preservation protocol.
