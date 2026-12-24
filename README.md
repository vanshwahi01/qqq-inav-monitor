# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 23, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $674.15 | $677.26 | +46.1 bp | $669.17 (2026-12-22) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.57% | $342.43 | +0.26% | +2.0 bp |
| MSFT | 5.20% | $460.21 | +0.28% | +1.5 bp |
| NVDA | 4.97% | $140.81 | +4.36% | +21.7 bp |
| AMZN | 4.50% | $273.24 | +0.15% | +0.7 bp |
| AVGO | 4.24% | $399.65 | +2.75% | +11.7 bp |
| META | 3.69% | $732.04 | +0.00% | +0.0 bp |
| MU | 3.58% | $771.03 | -0.37% | -1.3 bp |
| TSLA | 3.53% | $394.02 | +0.47% | +1.7 bp |
| SPCX | 3.49% | $150.35 | +0.00% | +0.0 bp |
| AMD | 3.47% | $487.62 | +2.52% | +8.7 bp |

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
