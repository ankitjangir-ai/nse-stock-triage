# How accuracy was measured

For each stock the pipeline made a decision on a given day (kept, added, removed, or stayed in Secondary). I then checked the decision by hand on the chart against the same rules and ticked it **correct** or **incorrect**, with a note on which filter was wrong.

**accuracy = decisions I agreed with / decisions checked.**

All checks were run on my own personal ~50-stock NSE watchlist, so the numbers describe that stock universe and may differ for other stocks.

This measures **how often the pipeline applied my rules the way I would by hand**. It does **not** measure whether the stocks went up, and it is not a profitability metric.

**Overall: 222 decisions on 22 trading days (19 Oct - 11 Dec 2026), 201 agreed (90.5%).** The audit days are the days I did the manual check, not every trading day in the period.

| Audit | Period | Decisions checked | Agreed | Accuracy |
|---|---|---|---|---|
| First audit (original notebook) - `audits/audit_1_original.csv` | ~1.5 months | 134 | 121 | 90.3% |
| Second audit, 7-9 Dec (after first round of fixes) - in `audits/audit_2_after_fixes.csv` | 3 days | 46 | 41 | 89.1% |
| Final version, 10-11 Dec - in `audits/audit_2_after_fixes.csv` | 2 days | 42 | 39 | 92.9% |

## Where the errors were
| Audit | Liquidity | 52-week high | Other |
|---|---|---|---|
| Second audit (46) | 3 | 1 (CUPID) | 1 (CUPID, repeated) |
| Latest audit (42) | 0 | 2 (CUPID, ETERNAL) | 1 (ETERNAL added, no reason noted) |

Liquidity errors went from 3 to 0 after the single-rule / borderline change. In the final audit, 2 of the 3 errors were the 52-week-high rule and the third had no filter noted.

## Caveats
- Small samples: with ~46 decisions, one decision moves the figure by ~2 points, so 90.3% vs 89.1% is not a meaningful difference.
- Precision only: a stricter filter can raise the figure just by approving fewer stocks. Stocks wrongly held back (recall) were not counted.
- The checker (me) is also the author of the rules.
- The audit found *where* errors came from (mostly the liquidity filter and some data issues), which led to the fixes in [LESSONS_LEARNED.md](LESSONS_LEARNED.md).
