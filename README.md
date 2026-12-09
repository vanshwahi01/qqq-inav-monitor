# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 8, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $649.83 | $649.73 | -1.5 bp | $644.06 (2026-12-07) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.89% | $354.05 | +1.31% | +11.7 bp |
| MSFT | 5.95% | $476.88 | +3.99% | +23.8 bp |
| NVDA | 5.51% | $129.86 | -0.77% | -4.2 bp |
| AMZN | 4.80% | $259.43 | +1.63% | +7.8 bp |
| MU | 3.69% | $665.15 | -1.91% | -7.0 bp |
| META | 3.37% | $660.62 | +1.54% | +5.2 bp |
| TSLA | 3.37% | $364.70 | -0.93% | -3.1 bp |
| AMD | 3.37% | $418.96 | -2.27% | -7.6 bp |
| GOOGL | 2.95% | $284.55 | -1.11% | -3.3 bp |
| WMT | 2.94% | $126.31 | +0.47% | +1.4 bp |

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
