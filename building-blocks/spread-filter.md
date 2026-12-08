# Spread filter with a median

**Problem:** A fixed maximum spread is always wrong somewhere. Tight, and the EA misses trades on a broker or in a month with a wider normal spread. Wide, and it enters in the middle of the rollover or a news spike. On gold the normal spread changes with the session, the broker and the year – one number cannot follow that.

## Design decisions
- **Median, not average:** the normal spread is the median of the recent samples. Spikes are short and extreme – they pull an average up, a median hardly moves.
- **One sample per second:** a burst of 50 ticks in one second must not outweigh a quiet minute, so at most one sample per second goes into the ring buffer (default window 30 minutes).
- **Spikes stay out of the median:** while the spread is above the limit, no samples are stored. If the wide spread lasts longer than the whole window, it is accepted as the new normal – no permanent lock.
- **Limit with a floor:** limit = median × factor, but at least median + a few points, so a 1-point median does not block at 2 points. Optional hard cap as a second safety line.
- **Calm period after a spike:** trading is allowed again only after the spread stayed below the limit for x seconds. A rollover spike that pauses for one tick does not count as over.
- **Warm-up is explicit:** until enough samples exist, only the hard cap is used – or nothing is allowed when no cap is set.
- **Entries only:** the filter is meant for new entries, never for blocking a stop-loss or an exit.

## How it works
```mermaid
flowchart TD
  A[OnTick: Update] --> B[spread = ask - bid in points]
  B --> C{new second and<br/>not inside a spike?}
  C -- yes --> D[store sample in ring buffer<br/>recalculate median]
  C -- no --> E
  D --> E{enough samples?}
  E -- no --> W[WARMUP · only hard cap]
  E -- yes --> F{spread > limit<br/>or > hard cap?}
  F -- yes --> G[WIDE · remember peak<br/>CanTrade = false]
  F -- no --> H{spike ended less than<br/>calm seconds ago?}
  H -- yes --> I[CALMING · CanTrade = false]
  H -- no --> J[OK · CanTrade = true]
```

## Proof in the tester
XAUUSD real ticks, 2 to 20 November 2026, default settings (30 min window, 2.0 × median, 30 s calm). The normal spread was 35 to 47 points. A news release at 15:30 server time pushed it to 518 points: the filter blocked for 1 minute 50 seconds and released as soon as the spread had been normal for 30 seconds. Over three weeks it blocked between 1 and 26 minutes per day; the highest spike was 574 points. A first run with 1.5 × median flagged about 50 one-tick blips per day – 2.0 keeps the real spikes and ignores the noise.

![Spread filter journal](../images/blocks/spread_filter_journal.png)

## Interface
```cpp
enum LS_SPREAD_STATE { LS_SPREAD_OK, LS_SPREAD_WIDE, LS_SPREAD_CALMING, LS_SPREAD_WARMUP };

class LS_SpreadFilter
{
public:
   bool            Init(const string symbol, const int windowSec = 1800, const double factor = 1.5,
                        const double minAddPts = 2.0, const double hardCapPts = 0.0,
                        const int calmSec = 30, const int minSamples = 60);
   LS_SPREAD_STATE Update();                 // OnTick
   bool            CanTrade() const;
   LS_SPREAD_STATE State() const;
   double          Spread() const;           // points
   double          Median() const;           // points
   double          Limit() const;            // points
   int             Samples() const;
   string          TakeEvent();              // last state change as text, then cleared
   string          StateText() const;
   string          StatusText() const;
};
```
Full source and demo EA: **[MQL5 Code Base – code/80715](https://www.mql5.com/en/code/80715)**
