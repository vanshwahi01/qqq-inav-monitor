# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 4, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $654.69 | $654.41 | -4.3 bp | $672.10 (2026-12-03) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.46% | $345.87 | -0.28% | -2.4 bp |
| NVDA | 6.07% | $138.81 | -7.81% | -47.4 bp |
| MSFT | 5.81% | $450.00 | -3.66% | -21.3 bp |
| AMZN | 4.66% | $254.52 | -1.65% | -7.7 bp |
| MU | 3.96% | $727.08 | -4.47% | -17.7 bp |
| TSLA | 3.73% | $410.65 | -3.32% | -12.4 bp |
| AMD | 3.69% | $451.14 | -8.01% | -29.6 bp |
| META | 3.12% | $625.70 | -0.29% | -0.9 bp |
| GOOGL | 2.86% | $285.39 | -2.17% | -6.2 bp |
| WMT | 2.83% | $126.76 | +0.57% | +1.6 bp |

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
