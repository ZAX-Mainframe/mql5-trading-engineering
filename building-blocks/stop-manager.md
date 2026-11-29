# Stop manager in R

**Problem:** Break-even and trailing rules written in points or pips behave differently on every symbol – 300 points mean something else on gold than on EURUSD. And a stop modify that ignores the broker's stops level or freeze level produces endless "invalid stops" errors.

## Design decisions
- **Everything in R.** R is the distance between open price and the *first* stop loss. "+1R" means the same on every symbol and every timeframe.
- **The first stop is remembered** per ticket, so R stays correct after the stop has already been moved.
- **Stops level and freeze level are checked before every modify** – no request is sent that the server would reject.
- **The stop only moves in the direction of profit**, never back.
- Optional **ATR trailing** instead of a fixed R distance. Works on hedging and netting accounts, filtered by magic number.

## How it decides (per position, every tick or new bar)
```mermaid
flowchart TD
  P[open position] --> R[R = open price − first stop]
  R --> G[current gain in R]
  G --> BE{gain ≥ break-even trigger?}
  BE -- yes --> S1[candidate stop = open + lock R]
  G --> TR{gain ≥ trailing start?}
  TR -- yes --> S2[candidate stop = price − trail distance R or ATR]
  S1 --> B[take the better candidate]
  S2 --> B
  B --> F{better than current stop<br/>and outside stops/freeze level?}
  F -- yes --> M[modify]
  F -- no --> X[leave unchanged]
```

## In the journal
![Stop manager output](../images/blocks/stop_manager_journal.png)

## Interface
```cpp
class LS_StopManager
{
public:
   void Magic(long magic);                          // only positions with this magic number
   void Symbol(string sym);
   void BreakEven(double triggerR, double lockR = 0.0);   // e.g. at +1R lock +0.1R
   void Trailing(double startR, double distR);            // e.g. from +1.5R trail 1R behind
   bool TrailingATR(double startR, double mult,
                    ENUM_TIMEFRAMES tf = PERIOD_H1, int period = 14);
   int  Run();                                      // returns number of modified positions
};
```
Full source and demo EA: **[MQL5 Code Base – code/79902](https://www.mql5.com/en/code/79902)**
