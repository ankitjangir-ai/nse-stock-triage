# Rules

All thresholds are variables in the first code cell of `01_watchlist_refine.ipynb`.

| Filter | Rule | Variables |
|---|---|---|
| ATR | ATR(14) of daily candles, as % of price, must be >= 2.5 | `ATR_MIN` |
| 52-week high | FAIL if the latest close is within 2% of the 52-week high, or closed above it on the latest bar (breakout day itself), or an intraday wick went above but the close did not. PASS if a volume-confirmed close above the old high happened on an earlier completed bar (last 10 bars) and price is still above it | `HIGH52_BUFFER`, `BREAKOUT_LOOKBACK`, `BREAKOUT_MIN_AGE_BARS` |
| Liquidity | Last session, last 30 five-minute candles: average turnover >= Rs 1 crore **and** average volume >= 20,000, at every price | `LIQ_TURNOVER`, `LIQ_VOL`, `AVG_BARS` |
| Liquidity borderline | A metric within 10% below its limit is borderline (still counts). At most one borderline; both borderline = FAIL | `BORDERLINE`, `MAX_BORDERLINE` |
| Events | FAIL if NSE lists results / dividend / bonus / split in the window, or TradingView's earnings date is in the window. Window = previous 2 and next 2 NSE **trading** days (weekends + NSE holidays skipped) | `EVENT_WINDOW_DAYS` |
| Indicator | TradingView overall rating must be Neutral, Buy or Strong Buy | `INDICATOR_TFS`, `ALLOWED_RECS`, `NEUTRAL_FLOOR` |
| Sector | Informational: sector from NSE's industry classification, mapped to the NSE sectoral index; index day change flagged if below -1% | `SECTOR_FALL_PCT` |

## Decisions

| Situation | Primary stock | Secondary stock |
|---|---|---|
| Any filter `FAIL` | removed (to Secondary) | stays Secondary |
| All filters `PASS` | kept | added to Primary |
| No `FAIL`, some `UNKNOWN` (data unavailable) | stays Primary | stays Secondary |

Final Secondary = all stocks minus final Primary, so the stock universe only changes when you change it on purpose (`ADD_TO_SECONDARY`, `REMOVE_FROM_WATCHLIST`).
