# Safe pyramiding

**Problem:** Adding to a winning trade can multiply a good move – or turn one stop-out into several. The usual mistake is adding while the earlier trades still carry their full risk.

## Design decisions
- **An add is only allowed when every open trade in that direction is at break-even or better.** The old trades are risk-free at that point.
- The newest position must be at least **StepR** in profit, and the number of adds is limited.
- The add gets the **same stop distance** as the first trade and a **smaller lot** (e.g. half). The total open risk is therefore never more than one add-on.
- **The block only decides – it does not trade.** The EA still opens the order, so its own filters (spread, session, news, signal confirmation) stay in control.
- The first stop distance survives terminal restarts. Hedging accounts only.

## How it decides
```mermaid
flowchart TD
  A[signal confirms direction] --> B{all open trades of this<br/>direction at break-even?}
  B -- no --> X[no add]
  B -- yes --> C{newest trade ≥ StepR in profit?}
  C -- no --> X
  C -- yes --> D{adds &lt; MaxAdds?}
  D -- no --> X
  D -- yes --> E[lot = first lot × factor<br/>stop = same distance as first trade]
  E --> F[EA opens the add with its own checks]
```

## In the journal
![Safe pyramiding output](../images/blocks/safe_pyramiding_journal.png)

## Interface
```cpp
class LS_Pyramid
{
public:
   void        Setup(long magic, int maxAdds, double stepR, double lotFactor);
   void        Symbol(string sym);
   static void Remember(ulong ticket, double openPrice, double sl);   // once, after the first entry
   bool        CanAdd(ENUM_POSITION_TYPE dir, double &lot, double &sl); // lot and stop for the add
   static void CleanUp();                                             // forget closed first trades
};
```
Full source and demo EA: **[MQL5 Code Base – code/79994](https://www.mql5.com/en/code/79994)**
