# Building blocks

Small include files from the safety, risk and position-management layers of my EAs (see [Architecture](../docs/04-architecture.md)).

Each page shows **what the block does, why it is built that way, how it decides and what it prints** – plus its public interface. The implementation itself is published for free, with a demo EA, in the MQL5 Code Base; that is the place to download it.

| Block | Problem it solves | Page |
|---|---|---|
| Risk lot calculator | "1 % risk" turns into 1.3 % after rounding, or the minimum lot silently exceeds the risk | [risk-lot.md](risk-lot.md) |
| Stop manager in R | Break-even and trailing that behave the same on every symbol and never spam "invalid stops" | [stop-manager.md](stop-manager.md) |
| Safe pyramiding | Adding to winners without ever having more than one add-on of open risk | [pyramiding.md](pyramiding.md) |
| Can I trade right now | Orders rejected with "market closed", or trades opened two minutes before the daily close | [session-check.md](session-check.md) |
| NY-close candles | The same EA sees different H4/D1 candles on brokers with another server clock | [ny-bars.md](ny-bars.md) |
| Daily loss and max loss guard | A prop account lost in one bad morning, floating loss counted from the start of the day | [equity-guard.md](equity-guard.md) |
| Spread filter with a median | A fixed max spread is wrong on every other broker and lets entries slip into rollover spikes | [spread-filter.md](spread-filter.md) |
