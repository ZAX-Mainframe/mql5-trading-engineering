# Trading Systems Engineering for MetaTrader 5

How I build and test automated trading systems for MetaTrader 5 – mainly gold (XAUUSD).
This repository documents the **engineering side**: data, test methodology, architecture and the lessons behind them.

> **What this repository is not:** it does not contain the source code, parameters or test data of my commercial systems. Those stay private. What you see here is the method – the part that decides whether a system survives outside a backtest.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gold_regimes_dark.png">
  <img alt="Gold 2010–2026 with market regimes" src="images/gold_regimes_light.png">
</picture>

## Why this approach
Most expert advisors look good in a backtest because they were tuned on one market regime. Gold has been in a strong uptrend since 2019 – a long-only system tested on 2019–2026 alone will look excellent and tell you nothing about 2013. So every system I release has to pass the same pipeline, on the same data, across sideways, bear and bull markets.

## Contents
| Topic | What it covers |
|---|---|
| [Test pipeline](docs/01-test-pipeline.md) | Screening, walk-forward, regime matrix, holdout, broker check – and the acceptance rule |
| [Tick data](docs/02-tick-data.md) | A gap-free gold tick history 2010–2026 (707 million ticks) and how missing minutes are reconstructed |
| [Broker clock independence](docs/03-broker-clock.md) | Why the same EA trades differently on brokers with different server time – and how to fix it |
| [Architecture](docs/04-architecture.md) | How an EA is put together: modules, profiles, safety layers |
| [Building blocks](building-blocks/README.md) | Four building blocks in detail: design, decision flow, journal output, interface |

## Toolset
MQL5 / C++ · Python (pandas, matplotlib) · SQLite · MetaTrader 5 Strategy Tester · Linux + Wine for compiling and automation · Obsidian for documentation.

## Background
Electronics technician (test & measurement, medical technology, PLC / TIA Portal). The habits from a test lab carry over directly: calibrate the instrument first, measure the same way every time, write down what you did.

## Work with me
Freelance work, turning a trading idea into an EA or indicator, or a second opinion on a backtest – send me a message on [MQL5](https://www.mql5.com/en/users/luxvs87).

- Products in the MQL5 Market: https://www.mql5.com/en/users/luxvs87/seller
- Free code in the MQL5 Code Base: https://www.mql5.com/en/users/luxvs87/publications

---
© 2026 Lukas Szyry. All rights reserved – see [LICENSE](LICENSE).
