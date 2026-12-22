# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 21, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $680.44 | $677.99 | -36.1 bp | $667.34 (2026-12-17) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.17% | $342.01 | +1.26% | +10.3 bp |
| NVDA | 5.65% | $141.44 | +0.16% | +0.9 bp |
| MSFT | 5.56% | $458.76 | +1.46% | +8.1 bp |
| AMZN | 4.73% | $269.62 | +1.98% | +9.4 bp |
| MU | 4.17% | $800.00 | -0.79% | -3.3 bp |
| AMD | 3.83% | $504.94 | -1.54% | -5.9 bp |
| META | 3.51% | $722.49 | +1.41% | +5.0 bp |
| TSLA | 3.42% | $391.54 | -0.46% | -1.6 bp |
| AVGO | 3.08% | $399.79 | +2.24% | +6.9 bp |
| SPCX | 3.02% | $151.77 | -1.45% | -4.4 bp |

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
