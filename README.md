# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 16, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $639.28 | $638.94 | -5.3 bp | $640.69 (2026-12-11) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.57% | $326.57 | -0.34% | -2.9 bp |
| MSFT | 5.62% | $422.29 | +0.00% | +0.0 bp |
| NVDA | 5.16% | $123.28 | +3.41% | +17.6 bp |
| AMZN | 4.85% | $250.29 | -0.23% | -1.1 bp |
| MU | 4.15% | $801.79 | +7.87% | +32.7 bp |
| META | 3.51% | $677.91 | +3.07% | +10.8 bp |
| TSLA | 3.45% | $363.56 | -0.72% | -2.5 bp |
| AMD | 3.36% | $454.45 | +9.30% | +31.2 bp |
| SPCX | 3.17% | $147.21 | -1.37% | -4.3 bp |
| AVGO | 2.98% | $360.68 | +3.07% | +9.2 bp |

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
