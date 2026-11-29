# Broker clock independence

The same EA can trade very differently on two brokers – not because of spreads, but because of the **server clock**.

## The problem
Most gold brokers run their servers on UTC+2/+3 ("New York close" time). Others use UTC+0, UTC+3 all year or an Asian time zone. That changes two things:

1. **Time windows.** "Trade between 08:00 and 17:00" means a different market hour on each broker.
2. **Candles.** A D1 or H4 candle on a UTC+0 server starts at a different moment than on a UTC+2 server. Indicators on those candles – moving averages, ATR, RSI – give different values, so entries and exits change.

A system optimized on one broker can therefore look broken on another, and the buyer has no way to see why.

## The approach
- **One reference clock:** all logic runs on New York close time (UTC+2, UTC+3 during US daylight saving). Not London: European and US daylight saving switch on different dates, which shifts times by one hour for a few weeks a year.
- **Detect the server clock:** live from the difference between trade-server time and GMT; in the Strategy Tester (where GMT is not available) from a date rule plus a manual override.
- **Build the big candles yourself:** H4, H12 and D1 are assembled from H1 bars on the reference clock, so every broker sees the same candles.
- **Times as inputs** can be entered in broker time, German time, New York, London or UTC – converted internally.

## The stress test
Every release is run twice on identical tick data – once in broker time, once shifted to another time zone. A large difference means the EA depends on the broker's clock and is not released until it doesn't. On one of my systems, the fix raised the share of identical trades between the two runs from 76 % to 81 %; most of the remaining difference is due to the raw versus calibrated spreads of the two test symbols, not to the clock.
