# Same H4 and D1 candles on every broker

**Problem:** A D1 or H4 candle starts at a different moment on a UTC+0 server than on a UTC+2 server. Indicators on those candles – moving averages, ATR, RSI – give different values, so the same EA trades differently from broker to broker. The background is explained in [Broker clock independence](../docs/03-broker-clock.md).

## Design decisions
- **One reference clock:** New York close (UTC+2, UTC+3 during US summer time) – the clock most gold and forex brokers already use, so on those brokers nothing changes.
- **Build the big candles from H1** (H2 up to D1) on that clock instead of using the broker's own H4/D1.
- **Detect the server clock** live from trade-server time minus GMT; in the Strategy Tester, where GMT is not available, the clock is chosen as an input. Knows NY close, EU summer-time brokers, Central Europe and any fixed offset.
- **Only real H1 bars** go into a candle – weekends and holidays are not filled in.
- A candle counts as closed when the first H1 bar of the next candle opens.

## How it works
```mermaid
flowchart TD
  A[OnInit] --> B{server clock}
  B -- live --> C[trade-server time − GMT<br/>rounded to hours]
  B -- tester --> D[clock from input<br/>default NY close]
  C --> E[shift to NY-close clock<br/>per date, incl. summer time]
  D --> E
  E --> F[load H1 history]
  F --> G[group H1 bars into blocks<br/>of 4 / 12 / 24 hours on the NY clock]
  G --> H[OnTick: new H1 bar opened?]
  H -- starts a new block --> I[candle closed → Update returns true]
  H -- same block --> J[extend forming candle]
```

## Proof in the tester
The same XAUUSD tick data, once on a NY-close server and once on a server with Central European time. On the CET server the normal MT5 H4 candles are different candles. The ones built by this block match the NY-close server; the small rest is the different spread of the two test symbols.

![NY bars output](../images/blocks/ny_bars_journal.png)

## Interface
```cpp
enum LS_CLOCK { LS_CLOCK_AUTO, LS_CLOCK_NYCLOSE, LS_CLOCK_EU, LS_CLOCK_CET, LS_CLOCK_FIXED };

void   LS_ClockInit(const LS_CLOCK setting = LS_CLOCK_AUTO, const int fixedUtc = 2);
string LS_ClockName();
int    LS_ShiftToNY(const datetime serverTime);     // seconds server clock -> NY-close clock

class LS_NYBars
{
public:
   bool     Init(const string sym, const ENUM_TIMEFRAMES tf, const int maxH1 = 20000);
   bool     Update();                               // true when a candle has just closed
   int      Bars() const;                           // closed candles
   double   Open(const int shift);                  // shift 1 = last closed, 0 = forming
   double   High(const int shift);
   double   Low(const int shift);
   double   Close(const int shift);
   datetime TimeNY(const int shift);                // open time on the NY clock
   int      Closes(double &out[], const int count); // oldest first, for own indicator code
};
```
Full source and demo EA: **[MQL5 Code Base – code/80234](https://www.mql5.com/en/code/80234)**
