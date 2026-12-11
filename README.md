# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 10, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $632.48 | $632.60 | +1.9 bp | $632.52 (2026-12-10) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.83% | $341.43 | -3.08% | -27.2 bp |
| MSFT | 5.85% | $441.60 | -3.56% | -20.8 bp |
| NVDA | 5.51% | $125.57 | -5.46% | -30.1 bp |
| AMZN | 4.77% | $249.89 | -2.97% | -14.2 bp |
| MU | 3.96% | $709.77 | -3.97% | -15.7 bp |
| AMD | 3.39% | $407.45 | -6.94% | -23.5 bp |
| META | 3.33% | $649.34 | -0.28% | -0.9 bp |
| TSLA | 3.15% | $347.87 | -0.33% | -1.0 bp |
| WMT | 2.91% | $124.62 | -1.27% | -3.7 bp |
| GOOGL | 2.85% | $271.98 | -3.74% | -10.7 bp |

</details>
<!-- latest:end -->

Dashboard with a zoomable chart: download [`output/index.html`](output/index.html) and open it in a browser.

## How it works

1. Download QQQ's holdings from Invesco: the number of shares it owns of each stock, plus cash.
2. Get each stock's closing price from Yahoo Finance.
3. **iNAV** = (Σ shares × close + cash) ÷ QQQ shares outstanding.
4. **Premium / discount** = QQQ close vs iNAV, in basis points.
5. Run a few data checks (missing prices, possible stock splits, a valuation that doesn't reconcile with Invesco's weights), save everything to SQLite, and rebuild the dashboard and this page.

## Run it

```bash
pip install -r requirements.txt
python inav.py backfill --days 60   # build some history
python inav.py daily                # today's run
open output/index.html
```

## Notes

- End of day only. Real iNAVs are published every 15 seconds from live prices.
- There's no free source for shares outstanding (Yahoo's was 40% off), so it's backed out from the official NAV on the holdings date.
- The shaded history is valued with today's holdings, so it drifts the further back it goes.
