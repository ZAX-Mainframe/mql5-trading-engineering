# Architecture of an expert advisor

My EAs share one structure. Strategy logic is a small part of it – most of the code exists so that the strategy is executed the same way on every account.

```mermaid
flowchart LR
  T[Tick] --> G{Safety layer}
  G -- blocked --> X[skip + reason in journal]
  G -- ok --> C[Reference-clock candles<br/>H1 → H4 / H12 / D1]
  C --> S[Signal modules]
  S --> F[Filters<br/>trend / regime / time window]
  F --> R[Risk module<br/>lot from risk %, margin check]
  R --> O[Order execution<br/>stops & freeze level check]
  O --> M[Position management<br/>break-even, trailing in R]
  M --> L[Signal logger<br/>test builds: every decision as CSV]
```

## Layers
| Layer | Job |
|---|---|
| **Safety layer** | Trading allowed? Session open and not about to close? Quotes fresh? Spread within limits? |
| **Clock** | Server clock detection, conversion to the reference clock, own higher-timeframe candles ([details](03-broker-clock.md)) |
| **Signal modules** | Independent entry logics that can be switched on and off – the part that stays private |
| **Filters** | Only past data, never the after-the-fact regime label |
| **Risk** | Lot from a risk percentage and the stop distance, always rounded down, minimum-lot check, free-margin check |
| **Execution** | Normalized prices, stops/freeze-level check before every send or modify, netting and hedging accounts |
| **Position management** | Everything measured in R (initial risk): break-even, trailing, optional add-ons only when all open trades are risk-free |
| **Logger** | In test builds, every signal, filter decision and exit is written to a file – the basis for the analysis database |

## Plug & play profiles
Buyers should not need a .set file. Each EA ships with a profile drop-down (e.g. conservative / standard / aggressive) whose values come from the long-run test; individual inputs only override the profile when changed.

## Overnight costs
For systems that hold positions overnight, swap is measured per lot and night and as a share of gross profit. An optional "swap guard" closes before rollover and re-opens afterwards with the same stop and target – it is only enabled where it measurably helps on real broker ticks, which is less often than one would expect.

## From log to database
Signal logs and MT5 reports are imported into a SQLite database: one table per run, per trade, per regime and per year. Decisions about a release are made from queries on that database, not from screenshots of a single backtest.
