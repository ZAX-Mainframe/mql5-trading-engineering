# Test pipeline

Every system goes through the same six steps. The order matters: each step can only reject, never rescue.

| # | Step | Data | Purpose |
|---|---|---|---|
| 1 | **Screening** | M1 built from ticks, 2010 – today | Throw out ideas cheaply, many variants in a fast simulator |
| 2 | **Walk-forward** | optimize 3 years → test the next 1 year → roll on | ~13 genuine out-of-sample years across all regimes |
| 3 | **Regime matrix** | trend × volatility, 5 regimes | Profit factor, drawdown and trade count per regime |
| 4 | **Holdout** | last 12 months | Never used for optimizing – only for the final decision |
| 5 | **Long-run test** | MT5, real ticks 2010 – today | The finished EA with default settings, year by year |
| 6 | **Broker check** | real broker ticks (100 % history quality) | Spread, swap and execution of a real account; basis for published numbers |

## Market regimes
Regimes are derived from daily data: **trend** (slope and efficiency = net move / total path) × **volatility** (ATR in % against its own history) → bull, bear, quiet sideways, choppy sideways, hype.

They are an *after-the-fact label* (centered window) used to grade a test. They are never used as a live filter – that would look into the future. If a system only works in one regime, it needs a filter that uses past data only, or it is not released.

## Acceptance rule
A new system or update is released only if all of these hold:

1. Profit factor 2010 – today **≥ 1.3** with at least ~200 trades
2. Profit factor 2010 – 2017 alone **≥ 1.1** – the years without the big gold rally; a system that is flat here lives on the trend only
3. At most **two losing years in a row**
4. Holdout profit factor **≥ ~70 %** of the walk-forward result
5. Risk settings are derived from the **largest equity drawdown 2010 – today**, not from the last two years

## What this changed in practice
A broad screening of almost 1,000 signal variants over 2010–2026 showed that ranking systems on 2018–2026 alone is misleading: taken together, the variants lost money in every year from 2010 to 2023 and only turned positive in the 2024–2026 rally. Since then, every judgement is made on the full period.

## Parameter robustness
Parameters are only accepted on a **plateau** – neighbouring values must give similar results. A single sharp peak in an optimization is treated as noise. Monte Carlo resampling of trades sets the minimum account size.
