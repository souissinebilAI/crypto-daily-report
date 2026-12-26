# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-26

- **Total crypto market cap:** €1.67 T (▼ -5.85% in 24h, measured in USD)
- **Bitcoin dominance:** 55.3%
- **Best of the tracked coins (24h):** BNB ▼ -0.38%
- **Weakest of the tracked coins (24h):** Cardano ▼ -2.86%
- **Week:** 4 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €46,104.00 | ▼ -0.72% | ▲ +4.31% | €41,732.79 – €47,096.76 | €927.8 B |
| Ethereum (ETH) | €1,471.95 | ▼ -0.75% | ▲ +0.64% | €1,356.17 – €1,506.14 | €180.1 B |
| BNB (BNB) | €435.44 | ▼ -0.38% | ▲ +2.36% | €408.08 – €442.00 | €57.3 B |
| XRP (XRP) | €0.7534 | ▼ -1.22% | ▲ +0.55% | €0.6881 – €0.7751 | €48.0 B |
| Solana (SOL) | €56.23 | ▼ -2.26% | ▼ -0.81% | €52.96 – €58.26 | €33.5 B |
| Dogecoin (DOGE) | €0.0460 | ▼ -2.34% | ▼ -2.11% | €0.0438 – €0.0482 | €7.2 B |
| Cardano (ADA) | €0.1188 | ▼ -2.86% | ▼ -6.33% | €0.1142 – €0.1260 | €4.5 B |

![7-day performance](charts/2026-12-26.svg)

**Recent reports:** [2026-12-26](reports/2026/12/2026-12-26.md) · [2026-12-25](reports/2026/12/2026-12-25.md) · [2026-12-24](reports/2026/12/2026-12-24.md) · [2026-12-23](reports/2026/12/2026-12-23.md) · [2026-12-22](reports/2026/12/2026-12-22.md) · [2026-12-21](reports/2026/12/2026-12-21.md) · [2026-12-20](reports/2026/12/2026-12-20.md)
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
