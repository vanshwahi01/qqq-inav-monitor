# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 31, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $662.76 | $662.52 | -3.7 bp | $669.82 (2026-12-30) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.53% | $337.33 | -0.78% | -5.9 bp |
| MSFT | 5.23% | $457.31 | -1.05% | -5.5 bp |
| NVDA | 5.02% | $134.85 | -1.33% | -6.7 bp |
| AMZN | 4.48% | $270.02 | -0.67% | -3.0 bp |
| AVGO | 4.29% | $386.85 | -1.74% | -7.5 bp |
| META | 3.56% | $703.13 | -0.29% | -1.0 bp |
| SPCX | 3.50% | $152.34 | +0.89% | +3.1 bp |
| TSLA | 3.49% | $389.99 | +0.63% | +2.2 bp |
| AMD | 3.45% | $466.37 | -1.41% | -4.9 bp |
| MU | 3.23% | $680.03 | -2.61% | -8.4 bp |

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
