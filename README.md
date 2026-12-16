# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 15, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $634.79 | $634.84 | +0.8 bp | $640.69 (2026-12-11) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.63% | $330.00 | -0.80% | -6.9 bp |
| MSFT | 5.65% | $428.77 | +0.13% | +0.8 bp |
| NVDA | 5.30% | $122.02 | -1.29% | -6.9 bp |
| AMZN | 4.85% | $254.99 | +0.68% | +3.3 bp |
| MU | 4.10% | $774.85 | +4.76% | +19.5 bp |
| META | 3.49% | $670.59 | +1.74% | +6.0 bp |
| TSLA | 3.38% | $369.62 | +1.95% | +6.6 bp |
| AMD | 3.27% | $413.27 | +1.17% | +3.8 bp |
| SPCX | 3.09% | $148.15 | +0.82% | +2.5 bp |
| AVGO | 2.94% | $354.14 | +1.73% | +5.1 bp |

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
