# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 21, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $677.99 | $677.99 | +0.0 bp | $667.34 (2026-12-17) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.49% | $342.01 | +0.00% | +0.0 bp |
| NVDA | 5.15% | $141.44 | +0.00% | +0.0 bp |
| MSFT | 5.13% | $458.76 | +0.00% | +0.0 bp |
| AMZN | 4.39% | $269.62 | +0.00% | +0.0 bp |
| AVGO | 4.31% | $399.79 | +0.00% | +0.0 bp |
| MU | 3.66% | $800.00 | +0.00% | +0.0 bp |
| AMD | 3.64% | $504.94 | +0.00% | +0.0 bp |
| META | 3.61% | $722.49 | +0.00% | +0.0 bp |
| TSLA | 3.48% | $391.54 | +0.00% | +0.0 bp |
| SPCX | 3.48% | $151.77 | +0.00% | +0.0 bp |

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
