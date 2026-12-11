# Lessons learned (errors hit while building this)

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `pip install tradingview-screener` failed ("no matching distribution") | Package no longer on PyPI; GitHub clone from Colab also failed | Optional import + a small built-in client that calls the TradingView scanner endpoint directly |
| 2 | `ModuleNotFoundError: tvDatafeed` | Install from GitHub failed in Colab | Install `tvdatafeed-enhanced` from PyPI (import name stays `tvDatafeed`); it also needs `websocket-client` installed separately |
| 3 | Colab dependency warnings (pandas version conflicts) | Preinstalled packages pinned to other versions | Ignore the resolver notice, pin nothing in the notebook, test the cells instead |
| 4 | Newest watchlist file not picked | Sorting file names as text: `02_December` sorts before `30_November` | Parse the date from the file name with `strptime`; never use string order or modified time |
| 5 | Rerun on the same day showed no ADD / REMOVE | The loader read today's file that the first run had just saved | `SKIP_TODAYS_FILE` switch |
| 6 | Liquidity decisions disagreed with the chart | A price gate (volume rule only below Rs 1000) did not match the intended rule "20k volume and Rs 1 cr turnover at every price" | One rule for all prices; borderline defined explicitly (within 10%, at most one metric) |
| 7 | Event filter flagged stocks wrongly (e.g. Swiggy) | Regex matched the word "financial" inside "financial year" | Match only results / dividend / bonus / split phrases; analyst meets are not events |
| 8 | Event window wrong on weekends | Window was +/-2 *calendar* days | +/-2 NSE *trading* days using `nselib.trading_holiday_calendar()`, weekdays-only fallback with a warning |
| 9 | "Last 30 candles" looked like the wrong hours | `tvdatafeed` returns UTC timestamps on Colab: 07:30-09:55 is 13:00-15:25 IST | Print the candle window in the note so it can be compared with the chart |
| 10 | A stock never got data | Typo in the ticker (`KALYANJKIL` instead of `KALYANKJIL`) failed silently for weeks | Report unfetchable symbols with TradingView search suggestions; `SYMBOL_FIXES` map; data-unavailable never counts as pass or fail |
| 11 | Primary list went to 0 on one day | Rule: only stocks that passed every filter stayed; on a bad-data day nothing passed | A stock is only removed on a real `FAIL`; missing data keeps it where it was |
| 12 | Total stocks drifted 51 -> 48 -> 47 | Lists were edited outside the pipeline; nothing noticed | a count-audit check I ran over the saved files, a warning when the total changes between days, and a save that refuses to run if the count changed unexpectedly |
| 13 | Websocket drops ("connection to remote host was lost") | Anonymous TradingView connection is flaky | Retry rounds on a fresh connection, loud warning if >30% fail |
| 14 | Accuracy did not improve after "fixes" | Too few samples; also precision-only metric | Documented in [ACCURACY_METHOD.md](ACCURACY_METHOD.md): do not read small differences as improvement |

## Process lessons
- Change one rule at a time and write down which rules changed. Changing several at once makes it impossible to tell which change helped or hurt.
- Make every silent failure loud (missing data, changed counts, wrong symbols).
- Dry-run changes on copies of the Drive files before touching the real ones.
