# Risk lot calculator

**Problem:** "Risk 1 % per trade" is easy to say and easy to get wrong. Tick value and tick size differ between gold, indices and forex, the volume step forces rounding, and on small accounts the minimum lot can already be more than the allowed risk. Many EAs round to the nearest step – and quietly risk more than configured.

## Design decisions
- **Always round down** to the volume step. The real risk can only be smaller than configured, never larger.
- **Return 0 instead of a too-large trade.** If even the minimum lot exceeds the risk, the EA gets 0 and does not trade.
- **Money per price unit** is derived from tick value and tick size, so the same call works for XAUUSD, indices and FX pairs.
- **Margin check:** the lot is reduced until the required margin fits into a share of the free margin.
- **Two entry points:** risk as a percentage of balance, or as a fixed amount of money.

## How it decides
```mermaid
flowchart TD
  A[entry, stop, risk %] --> B[money at risk = balance × risk %]
  B --> C[loss per lot = stop distance × money per price unit]
  C --> D[raw lot = money at risk / loss per lot]
  D --> E[round DOWN to volume step, clamp to max]
  E --> F{below minimum lot?}
  F -- yes --> Z[return 0 – no trade]
  F -- no --> G{margin fits?}
  G -- no --> H[reduce lot step by step] --> G
  G -- yes --> R[return lot]
```

## In the journal
![Risk lot calculator output](../images/blocks/risk_lot_calculator_journal.png)

## Interface
```cpp
// money one lot gains/loses when price moves by 1.0
double LS_MoneyPerPricePerLot(const string sym);
// round a volume DOWN to the symbol step, clamp to min/max (0 = not tradable)
double LS_NormalizeLot(const string sym, double lot);
// lot for a fixed amount of money at risk between entry and stop
double LS_LotByMoney(const string sym, const ENUM_ORDER_TYPE type,
                     const double entry, const double sl, const double money /*, ... */);
// lot for riskPercent of the account balance
double LS_LotByRisk(const string sym, const ENUM_ORDER_TYPE type,
                    const double entry, const double sl, const double riskPercent /*, ... */);
// real money at risk for a given lot – to log or verify the rounding
double LS_RiskOfLot(const string sym, const double lot, const double entry, const double sl);
```
Full source and demo script: **[MQL5 Code Base – code/79855](https://www.mql5.com/en/code/79855)**
