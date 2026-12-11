# NSE Stock Triage

Automated Colab pipeline that triages a ~50-stock NSE watchlist every trading day into **Primary** (worth watching tomorrow) and **Secondary** (not today).

## Highlights

- **Saves time:** replaces 30+ minutes of manual filtering a day (my own estimate) across ~50 stocks.
- **Automated pipeline:** one click fetches data from TradingView and NSE, applies five filters to every stock and produces the new lists. It runs on a plain Colab CPU runtime, so I can do other things while it works. It needs only a Colab runtime and Google Drive access.
- **Drive fetching and storing:** loads the latest saved lists from Google Drive, and saves the new ones back as one JSON file per day (atomic write, verified read-back), so each day starts where the last one ended.
- **Accuracy checked by hand:** 222 decisions on 22 trading days over about two months, 90.5% agreement with my own rules (details under [Results](#results)).

> Hobby / learning project. **Not financial advice**, no claim about profitability. See [Limitations](#limitations).

## How it works

```
 Drive (yesterday's Primary + Secondary)
              |
              v
   load + validate + symbol fixes
              |
              v
 TradingView candles        NSE events / holidays        TradingView screener
 (daily + 5-min)                  (nselib)                 (rating, sector)
              \                      |                      /
               +------> 5 filters per stock <---------------+
                (ATR, 52-week high, liquidity, events, indicator)
              |
              v
   KEEP / ADD / REMOVE / REJECT / HOLD  ->  new Primary + Secondary
              |
              v
   count check -> atomic save to Drive (verified read-back)
```

## Rules (full detail in [docs/RULES.md](docs/RULES.md))

Every filter returns `PASS`, `FAIL` or `UNKNOWN` (data could not be fetched).

- **ATR:** daily ATR(14) as % of price >= 2.5
- **52-week high:** not within 2% of the high, unless it already broke out on an earlier bar with volume
- **Liquidity:** 30-candle (5-min) average turnover >= Rs 1 crore **and** average volume >= 20,000; a metric within 10% below its limit is "borderline", at most one may be
- **Events:** no results / dividend / bonus / split in the previous 2 and next 2 NSE trading days
- **Indicator:** TradingView rating Neutral / Buy / Strong Buy

Any `FAIL` removes a primary stock; all `PASS` keeps (or adds) it; **missing data never removes a stock**.

## Data sources (free, no login)

| Data | Source |
|---|---|
| Daily + 5-min candles | `tvdatafeed` (anonymous TradingView websocket) |
| Indicator rating, earnings dates | TradingView scanner endpoint (`tradingview_ta` fallback) |
| Sector (NSE industry -> NSE sectoral index) | NSE index constituent lists |
| Results / dividends / corporate actions, trading holidays | NSE via `nselib` |
| State between days | JSON files on Google Drive |

## Run it

1. Open `watchlist_refine.ipynb` in Google Colab and *Run all*.
2. First run: type your NSE symbols into the fallback lists at the bottom of the "Watchlists" cell. After that it loads the latest saved date from Drive by itself.
3. Best run before 9:00 IST or after market close, so the last session is complete. The saved file is named after the run date in IST, so a run after midnight is saved under the next day's date.

```
MyDrive/Trading_Watchlist/
  Primary_Watchlist/DD_Month_YYYY.json
  Secondary_Watchlist/DD_Month_YYYY.json
  Overall_Watchlist/DD_Month_YYYY.json
```

## Reliability features

Added after things broke (see [docs/LESSONS_LEARNED.md](docs/LESSONS_LEARNED.md)): retries on a fresh connection, a `SYMBOL_FIXES` map for wrong tickers, dates parsed from file names, atomic writes with read-back verification, a warning when the total number of stocks changes between days (and a refusal to save if it changed unexpectedly), trading-day windows with a weekday fallback, and a built-in client when `tradingview-screener` cannot be installed.

## Results

Over about two months (19 Oct - 11 Dec 2026) I checked the notebook's decisions by hand against the charts: **222 decisions on 22 trading days, across all five filters** (ATR, 52-week high, liquidity, events, indicator). I agreed with 201 of them (90.5%). The sheets are in [`audits/`](audits/). All checks were run on my own personal ~50-stock NSE watchlist, so the numbers describe that stock universe and may differ for other stocks.

| Version | Decisions checked | Agreed |
|---|---|---|
| Original | 134 | 121 (90.3%) |
| After first fixes | 46 | 41 (89.1%) |
| Final | 42 | 39 (92.9%) |

Of the 21 decisions I marked wrong, 10 were liquidity, 4 were the 52-week high, 1 indicator, 1 events, and 5 had no filter noted. Liquidity errors went from 3 (second audit) to 0 (final audit) after the liquidity rule was simplified. In the final audit, 2 of the 3 errors were the 52-week-high rule and the third had no filter noted. These are small samples and measure agreement with my own rules, **not** profit - see [docs/ACCURACY_METHOD.md](docs/ACCURACY_METHOD.md).

## Limitations

- Personal tool, single user, Google Colab + Drive only.
- Uses **unofficial, anonymous TradingView access** via `tvdatafeed`. It can break or be rate-limited at any time and may not be permitted by TradingView's terms; personal learning use only.
- No backtest, no claim that filtered stocks perform better.
- Accuracy comes from a small manual audit by the author of the rules.

## License
MIT
