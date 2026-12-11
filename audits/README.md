# Audit sheets

Each row is one decision the notebook made for one stock on one day, which I then checked by hand on the chart. All checks were run on my own personal ~50-stock NSE watchlist, so the numbers describe that stock universe and may differ for other stocks.

| Column | Meaning |
|---|---|
| Date | Day of the run |
| Company Name | NSE symbol (a few spelling variants were typed by hand, e.g. PBFINTECH = POLICYBZR, IDFCFIRSTBANK = IDFCFIRSTB, GORWW = GROWW, WOCKHARDT = WOCKPHARMA) |
| Addition | Moved Secondary -> Primary |
| Removal | Moved Primary -> Secondary |
| Kept in Primary | Stayed in Primary |
| Reason for Removal / Reason | Filter I judged responsible when the decision was wrong or a removal happened (LIQ, 52 Week High, ATR, Indicator) |
| Correct | Yes = I agree with the decision |
| Property | Free-text note |

| File | Version | Rows | Correct |
|---|---|---|---|
| `audit_1_original.csv` | Original notebook, Oct - early Dec 2026 | 134 | 121 (90.3%) |
| `audit_2_after_fixes.csv` | 7-9 Dec: after the first round of fixes | 46 | 41 (89.1%) |
| `audit_2_after_fixes.csv` | 10-11 Dec: final version | 42 | 39 (92.9%) |

Together the two files hold 222 decisions on 22 trading days (19 Oct - 11 Dec 2026), 201 correct (90.5%).

Accuracy here means "agreed with my own rules", not profitability. See `docs/ACCURACY_METHOD.md`.
