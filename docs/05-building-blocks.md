# Building blocks (MQL5 Code Base)

Small, self-contained include files from the layers described in [Architecture](04-architecture.md), published for free with source code and a demo in the MQL5 Code Base. Each comes in English and German.

**Detailed pages** (design decisions, decision flow, journal output, interface): [building-blocks/](../building-blocks/README.md)

| Building block | What it does | Link |
|---|---|---|
| Risk lot calculator | Lot size from risk % (or fixed money) and stop distance; rounds down, returns 0 if the minimum lot would exceed the risk, checks free margin | [code/79855](https://www.mql5.com/en/code/79855) |
| Break-even and trailing stop in R | Stop to break-even at +1R, trailing from +1.5R (fixed or ATR); stops/freeze-level checks, stop only moves forward | [code/79902](https://www.mql5.com/en/code/79902) |
| Safe pyramiding | Adds to a winner only when all open trades in that direction are at break-even – never more open risk than one add-on | [code/79994](https://www.mql5.com/en/code/79994) |
| Can I trade right now | Session open, minutes to session end, quote freshness, trading permissions – one call, with the reason when the answer is no | [code/80192](https://www.mql5.com/en/code/80192) |
| Same H4 and D1 candles on every broker | H2–D1 candles built from H1 on the New York close clock, server clock detected automatically | [code/80234](https://www.mql5.com/en/code/80234) |
| Daily loss and max loss guard | Prop-firm style daily and max loss limits (static or trailing), warning level, close all and block on a breach, state kept over a restart | [code/80291](https://www.mql5.com/en/code/80291) |
| Spread filter with a median | Normal spread from the median of the last 30 minutes, limit = median × factor, spikes kept out of the median, calm period after a spike, optional hard cap | [code/80715](https://www.mql5.com/en/code/80715) |

All of them: https://www.mql5.com/en/users/luxvs87/publications
