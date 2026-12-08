# Can I trade right now?

**Problem:** "Market closed" rejections, orders sent two minutes before the daily break, or trades on a holiday when the broker closed earlier than its own session table says. This came out of a real case: an order at 23:58 was rejected by the MQL5 Market validator.

## Design decisions
- **One call before every order** that answers yes/no – and returns the **reason** as text when the answer is no.
- Uses the broker's **session table** in server time; sessions over midnight and 24-hour sessions are handled.
- **Minimum time to the session end:** no new trade if the session closes within N minutes.
- **Quote freshness:** if the last quote is older than N seconds, the market is treated as closed – this catches early holiday closes.
- **Restart-safe (1.01):** before the terminal is connected, trade-server time is not the real server time – then the answer is "not connected" instead of a guess.
- Uses trade-server time, so it is also correct on weekends without ticks. If a symbol has no session table at all, it does not block.

## How it decides
```mermaid
flowchart TD
  A[before sending an order] --> Z{terminal connected?}
  Z -- no --> N
  Z -- yes --> B{algo trading allowed?}
  B -- no --> N[false + reason]
  B -- yes --> C{symbol tradable<br/>not close-only?}
  C -- no --> N
  C -- yes --> D{trade session running now?}
  D -- no --> N
  D -- yes --> E{minutes to session end ≥ limit?}
  E -- no --> N
  E -- yes --> F{last quote fresh?}
  F -- no --> N
  F -- yes --> Y[true – send the order]
```

## In the journal
A week in the Strategy Tester: the daily close, the weekend and the reopen, each with its reason.

![Session check output](../images/blocks/session_check_journal.png)

## Interface
```cpp
bool   LS_Connected();                                          // terminal connected (tester: always true)
bool   LS_SessionOpen(const string sym, datetime t = 0);        // a session is running
int    LS_MinutesToSessionEnd(const string sym, datetime t = 0); // -1 = closed
long   LS_TickAgeSeconds(const string sym);                      // seconds since last quote
bool   LS_CanTradeNow(const string sym, const int minMinutesLeft,
                      const int maxTickAgeSec, string &why);     // all checks, reason in "why"
string LS_SessionsText(const string sym, const ENUM_DAY_OF_WEEK day); // e.g. "01:05-23:55"
```
Full source and demo EA: **[MQL5 Code Base – code/80192](https://www.mql5.com/en/code/80192)**
