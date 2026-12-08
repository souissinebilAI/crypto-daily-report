# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-08

- **Total crypto market cap:** €1.61 T (▼ -2.76% in 24h, measured in USD)
- **Bitcoin dominance:** 54.4%
- **Best of the tracked coins (24h):** Solana ▲ +1.50%
- **Weakest of the tracked coins (24h):** Ethereum ▼ -1.23%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €43,833.00 | ▲ +0.03% | ▼ -21.33% | €38,047.12 – €55,894.24 | €882.1 B |
| Ethereum (ETH) | €1,326.72 | ▼ -1.23% | ▼ -14.45% | €1,178.78 – €1,554.46 | €162.2 B |
| BNB (BNB) | €412.03 | ▼ -0.74% | ▼ -20.27% | €380.12 – €526.06 | €54.2 B |
| XRP (XRP) | €0.7353 | ▲ +0.95% | ▼ -16.19% | €0.6519 – €0.8832 | €46.7 B |
| Solana (SOL) | €55.72 | ▲ +1.50% | ▼ -16.97% | €49.66 – €67.79 | €33.1 B |
| Dogecoin (DOGE) | €0.0451 | ▼ -0.09% | ▼ -17.06% | €0.0388 – €0.0548 | €7.1 B |
| Cardano (ADA) | €0.1190 | ▼ -0.33% | ▼ -14.01% | €0.1059 – €0.1391 | €4.5 B |

![7-day performance](charts/2026-12-08.svg)

**Recent reports:** [2026-12-08](reports/2026/12/2026-12-08.md) · [2026-12-07](reports/2026/12/2026-12-07.md) · [2026-12-06](reports/2026/12/2026-12-06.md) · [2026-12-05](reports/2026/12/2026-12-05.md) · [2026-12-04](reports/2026/12/2026-12-04.md) · [2026-12-03](reports/2026/12/2026-12-03.md) · [2026-11-30](reports/2026/11/2026-11-30.md)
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
