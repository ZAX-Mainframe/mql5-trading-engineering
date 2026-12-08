# Daily loss and max loss guard

**Problem:** Most prop firm accounts are not lost by a bad strategy but by one bad day. The daily loss rule counts the floating loss too, and it counts from the start of the day, not from the last trade. A stop-loss on every trade does not help if several trades go wrong in the same morning – and an EA that only checks its own closed trades does not see the limit coming.

## Design decisions
- **Count like the firm does:** daily limit in % of the initial balance (prop style) or of the day start; day start = balance or the higher of balance and equity at the reset hour; max limit static or trailing the highest equity. Floating profit and loss always count.
- **Warning level before the limit:** from e.g. 80 % of the daily limit no new trades. It latches until the next day reset – no flipping between allowed and blocked on every tick.
- **Breach = act, not just report:** close all positions, delete pending orders, block. Daily breach until the next reset, max breach until an explicit reset (new challenge).
- **Survives a restart:** initial balance, day start, equity peak and state are kept in global variables of the terminal, keyed by account and magic. A VPS restart at noon does not reset the day.
- **Restart-safe (1.01):** right after a terminal or VPS restart the terminal is not connected yet – balance and equity can read 0 and the server time is not the real one. The guard waits instead of acting on that: no checks, no new trades, and it loads its stored values on the first call after the connection. No false breach, no wrong day start.
- **Whole account or one EA:** magic -1 guards every position on the account, otherwise only the positions of one magic number.
- **Limits tighter than the rule:** the price can jump between two ticks and the close happens on the next tick, so the block is meant to run with its own limit slightly inside the firm's.

## How it works
```mermaid
flowchart TD
  A[OnTick / OnTimer: Update] --> R{connected and<br/>values loaded?}
  R -- no --> W[WAITING · CanOpen = false<br/>no checks, nothing closed]
  R -- yes --> B{new day since<br/>last check?}
  B -- yes --> C[store day start<br/>clear warning / daily stop]
  B -- no --> D
  C --> D[update equity peak]
  D --> E{state = daily or max stop?}
  E -- yes --> F[stay blocked<br/>retry close if still open]
  E -- no --> G{equity <= max floor?}
  G -- yes --> H[close all · MAX STOP<br/>until reset]
  G -- no --> I{equity <= daily floor?}
  I -- yes --> J[close all · DAILY STOP<br/>until next day]
  I -- no --> K{loss >= warning level?}
  K -- yes --> L[WARN · no new trades today]
  K -- no --> M[OK · CanOpen = true]
```

## Proof in the tester
XAUUSD real ticks, October 2026, 10,000 USD, limits 5 % daily and 10 % max. A deliberately bad test trade (0.3 lot, no stop-loss) opens every day. The guard blocks new trades at the warning level, closes three bad days at the daily floor, then stops the account at the max floor and skips every trade after that. Overshoot past the floor: 0.07 to 10.27 USD.

![Equity guard journal](../images/blocks/equity_guard_journal.png)

## Interface
```cpp
enum LS_GUARD_STATE { LS_GUARD_OK, LS_GUARD_WARN, LS_GUARD_DAY_STOP, LS_GUARD_MAX_STOP };
enum LS_DAY_BASE    { LS_BASE_BALANCE, LS_BASE_HIGHER };

class LS_EquityGuard
{
public:
   void           Init(const double dailyPct, const double maxPct,
                       const bool dailyOfInitial = true, const bool trailingMax = false,
                       const LS_DAY_BASE base = LS_BASE_HIGHER, const int resetHour = 0,
                       const double warnPct = 80.0, const long magic = -1,
                       const double initialBalance = 0.0, const string tag = "LSG");
   LS_GUARD_STATE Update();                          // OnTick / OnTimer
   void           Reset(const double newInitial = 0.0);
   bool           CanOpen() const;                   // false after warning level, breach or while waiting
   bool           Ready() const;                     // values loaded (false until the connection after a restart)
   double         RoomMoney() const;                 // money until the nearest floor
   bool           Fits(const double riskMoney) const;
   double         DayFloor() const;
   double         MaxFloor() const;
   double         DayStart() const;
   double         DayLossPct() const;
   LS_GUARD_STATE State() const;
   string         StatusText() const;
};
```
Full source and demo EA: **[MQL5 Code Base – code/80291](https://www.mql5.com/en/code/80291)**
