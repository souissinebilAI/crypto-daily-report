# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-25

- **Total crypto market cap:** €1.71 T (▼ -0.93% in 24h, measured in USD)
- **Bitcoin dominance:** 54.5%
- **Best of the tracked coins (24h):** XRP ▲ +3.43%
- **Weakest of the tracked coins (24h):** Cardano ▲ +0.15%
- **Week:** 7 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €46,328.00 | ▲ +2.50% | ▲ +12.33% | €41,137.35 – €47,068.74 | €932.1 B |
| Ethereum (ETH) | €1,480.05 | ▲ +1.21% | ▲ +11.04% | €1,331.00 – €1,505.25 | €181.0 B |
| BNB (BNB) | €437.46 | ▲ +1.24% | ▲ +8.36% | €401.04 – €441.74 | €57.5 B |
| XRP (XRP) | €0.7665 | ▲ +3.43% | ▲ +8.12% | €0.6877 – €0.7746 | €48.8 B |
| Solana (SOL) | €57.44 | ▲ +1.72% | ▲ +11.73% | €51.17 – €58.22 | €34.3 B |
| Dogecoin (DOGE) | €0.0471 | ▲ +0.53% | ▲ +10.11% | €0.0424 – €0.0482 | €7.4 B |
| Cardano (ADA) | €0.1221 | ▲ +0.15% | ▲ +4.21% | €0.1141 – €0.1268 | €4.6 B |

![7-day performance](charts/2026-12-25.svg)

**Recent reports:** [2026-12-25](reports/2026/12/2026-12-25.md) · [2026-12-24](reports/2026/12/2026-12-24.md) · [2026-12-23](reports/2026/12/2026-12-23.md) · [2026-12-22](reports/2026/12/2026-12-22.md) · [2026-12-21](reports/2026/12/2026-12-21.md) · [2026-12-20](reports/2026/12/2026-12-20.md) · [2026-12-19](reports/2026/12/2026-12-19.md)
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
