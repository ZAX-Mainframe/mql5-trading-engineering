# Tick data 2010–2026

Backtests are only as good as their data. Broker histories are short, and free tick downloads have gaps – a missing hour on a volatile day changes stop-loss hits and therefore results.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/tick_coverage_dark.png">
  <img alt="Gold ticks per year" src="../images/tick_coverage_light.png">
</picture>

## The data set
- Gold (XAUUSD) ticks from **1 January 2010** to the last full day, updated monthly
- **707 million real ticks**; 4,340 gaps with 9,321 missing trading minutes filled with **338,343 reconstructed ticks (0.05 %)**
- Result: **zero empty trading minutes** over 16+ years
- Every reconstructed period is logged, so trades opened in a reconstructed minute can be flagged

## What counts as a missing minute
A minute is "expected" if, at the same weekday and time of day (separately for US daylight-saving periods), quotes exist on at least half of all days. Weekends, the daily break and market holidays (US holidays, Good Friday, Christmas, New Year) stay empty on purpose.

## How a gap is filled
- Anchored on the last real tick before and the first real tick after the gap – the reconstructed path ends exactly where the market really continued (Brownian bridge)
- Step sizes from a fat-tailed distribution; volatility, ticks per minute and spread taken from the same hour of real data ±10 days
- At least one tick per missing minute

## Two test symbols in MT5
The tick set is imported into MetaTrader 5 twice: once in broker time with spreads calibrated against a real broker (per hour of day), once in a different time zone with raw spreads. Comparing the two is the broker-clock stress test described in [the next document](03-broker-clock.md).
