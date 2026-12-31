# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 30, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $669.83 | $669.63 | -3.0 bp | $674.70 (2026-12-29) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.55% | $339.98 | -1.00% | -7.5 bp |
| MSFT | 5.19% | $462.17 | +0.07% | +0.4 bp |
| NVDA | 5.11% | $136.67 | -2.46% | -12.5 bp |
| AMZN | 4.48% | $271.84 | -0.78% | -3.5 bp |
| AVGO | 4.30% | $393.69 | -1.08% | -4.6 bp |
| META | 3.61% | $705.19 | -2.34% | -8.4 bp |
| SPCX | 3.55% | $151.00 | -2.27% | -8.1 bp |
| AMD | 3.45% | $473.05 | -0.82% | -2.8 bp |
| TSLA | 3.43% | $387.54 | +0.86% | +3.0 bp |
| MU | 3.27% | $698.22 | -1.98% | -6.5 bp |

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
