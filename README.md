# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-03

- **Total crypto market cap:** €1.84 T (▼ -7.79% in 24h, measured in USD)
- **Bitcoin dominance:** 57.0%
- **Best of the tracked coins (24h):** XRP ▼ -4.59%
- **Weakest of the tracked coins (24h):** Solana ▼ -8.06%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €51,954.00 | ▼ -6.29% | ▼ -7.34% | €52,536.93 – €57,056.70 | €1.05 T |
| Ethereum (ETH) | €1,459.17 | ▼ -5.95% | ▼ -6.63% | €1,464.16 – €1,608.59 | €178.5 B |
| BNB (BNB) | €496.45 | ▼ -5.32% | ▼ -3.58% | €500.69 – €528.49 | €65.3 B |
| XRP (XRP) | €0.8355 | ▼ -4.59% | ▼ -5.45% | €0.8333 – €0.9061 | €53.1 B |
| Solana (SOL) | €61.91 | ▼ -8.06% | ▼ -5.21% | €62.59 – €68.31 | €36.7 B |
| Dogecoin (DOGE) | €0.0518 | ▼ -5.97% | ▼ -1.25% | €0.0514 – €0.0558 | €8.1 B |
| Cardano (ADA) | €0.1305 | ▼ -5.34% | ▼ -5.21% | €0.1297 – €0.1416 | €4.9 B |

![7-day performance](charts/2026-12-03.svg)

**Recent reports:** [2026-12-03](reports/2026/12/2026-12-03.md) · [2026-11-30](reports/2026/11/2026-11-30.md) · [2026-11-29](reports/2026/11/2026-11-29.md) · [2026-11-28](reports/2026/11/2026-11-28.md) · [2026-11-27](reports/2026/11/2026-11-27.md) · [2026-11-26](reports/2026/11/2026-11-26.md) · [2026-11-25](reports/2026/11/2026-11-25.md)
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
