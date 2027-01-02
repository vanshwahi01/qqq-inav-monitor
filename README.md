# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 31, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $662.77 | $662.52 | -3.8 bp | $662.77 (2026-12-31) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.55% | $337.33 | +0.00% | +0.0 bp |
| MSFT | 5.23% | $457.31 | +0.00% | +0.0 bp |
| NVDA | 5.00% | $134.85 | +0.00% | +0.0 bp |
| AMZN | 4.50% | $270.02 | +0.00% | +0.0 bp |
| AVGO | 4.25% | $386.85 | +0.00% | +0.0 bp |
| META | 3.58% | $703.13 | +0.00% | +0.0 bp |
| SPCX | 3.57% | $152.34 | +0.00% | +0.0 bp |
| TSLA | 3.55% | $389.99 | +0.00% | +0.0 bp |
| AMD | 3.44% | $466.37 | +0.00% | +0.0 bp |
| MU | 3.18% | $680.03 | +0.00% | +0.0 bp |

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
