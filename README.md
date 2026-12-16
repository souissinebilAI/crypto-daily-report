# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-16

- **Total crypto market cap:** €1.53 T (▼ -6.13% in 24h, measured in USD)
- **Bitcoin dominance:** 52.9%
- **Best of the tracked coins (24h):** Cardano ▼ -1.83%
- **Weakest of the tracked coins (24h):** Ethereum ▼ -4.49%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €40,136.00 | ▼ -3.68% | ▼ -15.35% | €40,111.03 – €47,690.89 | €807.7 B |
| Ethereum (ETH) | €1,231.13 | ▼ -4.49% | ▼ -14.18% | €1,230.71 – €1,417.74 | €150.6 B |
| BNB (BNB) | €391.97 | ▼ -2.27% | ▼ -10.13% | €392.10 – €433.05 | €51.5 B |
| XRP (XRP) | €0.6718 | ▼ -2.83% | ▼ -12.56% | €0.6751 – €0.7656 | €42.8 B |
| Solana (SOL) | €49.96 | ▼ -2.96% | ▼ -14.47% | €50.24 – €58.51 | €29.8 B |
| Dogecoin (DOGE) | €0.0400 | ▼ -3.49% | ▼ -14.76% | €0.0400 – €0.0465 | €6.3 B |
| Cardano (ADA) | €0.1097 | ▼ -1.83% | ▼ -10.93% | €0.1096 – €0.1230 | €4.1 B |

![7-day performance](charts/2026-12-16.svg)

**Recent reports:** [2026-12-16](reports/2026/12/2026-12-16.md) · [2026-12-13](reports/2026/12/2026-12-13.md) · [2026-12-12](reports/2026/12/2026-12-12.md) · [2026-12-09](reports/2026/12/2026-12-09.md) · [2026-12-08](reports/2026/12/2026-12-08.md) · [2026-12-07](reports/2026/12/2026-12-07.md) · [2026-12-06](reports/2026/12/2026-12-06.md)
<!-- LATEST:END -->

## How it works

**Trigger:** a scheduled workflow ([`.github/workflows/daily-report.yml`](.github/workflows/daily-report.yml))
starts at 07:00 and 08:00 UTC. A gate step only lets the run continue from 09:00 Berlin time, which
keeps the time right in both summer and winter. It can also be started by hand under *Actions → Run workflow*.

**Inputs:** current prices, 24h and 7-day changes and 7-day price curves for Bitcoin, Ethereum,
Solana, BNB, XRP, Cardano and Dogecoin in EUR, plus total market data.

**What happens:** the unit tests run first. Then [`report.py`](report.py) (Python standard library
only) fetches the data, builds the summary and table and draws the chart as an SVG. A second run
on the same day does nothing.

**Outputs:**

| Path | Content |
|---|---|
| `reports/YYYY/MM/YYYY-MM-DD.md` | the day's report |
| `charts/YYYY-MM-DD.svg` | 7-day performance, each coin indexed to 100 |
| `data/history.csv` | one row per coin per day, for later analysis |
| `README.md` | the latest report section above |

## Run it locally

```bash
python -m unittest discover tests
python report.py          # FORCE=1 python report.py to rebuild today's report
```

An optional free CoinGecko demo key can be added as the repository secret `COINGECKO_API_KEY`
if the public API starts rate-limiting the runner.

## Disclaimer

This is an automated data summary for learning purposes. It is not financial advice.

## License

[MIT](LICENSE)
