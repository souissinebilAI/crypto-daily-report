# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-11-30

- **Total crypto market cap:** €1.87 T (▼ -4.40% in 24h, measured in USD)
- **Bitcoin dominance:** 57.4%
- **Best of the tracked coins (24h):** Dogecoin ▼ -0.50%
- **Weakest of the tracked coins (24h):** Bitcoin ▼ -3.43%
- **Week:** 1 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €53,301.00 | ▼ -3.43% | ▼ -5.38% | €53,286.78 – €56,674.91 | €1.07 T |
| Ethereum (ETH) | €1,489.55 | ▼ -2.21% | ▼ -6.45% | €1,482.74 – €1,597.83 | €182.2 B |
| BNB (BNB) | €501.24 | ▼ -1.70% | ▼ -2.44% | €489.88 – €520.18 | €65.9 B |
| XRP (XRP) | €0.8479 | ▼ -2.04% | ▼ -3.36% | €0.8208 – €0.9000 | €53.9 B |
| Solana (SOL) | €64.50 | ▼ -2.17% | ▼ -4.29% | €61.35 – €67.54 | €38.2 B |
| Dogecoin (DOGE) | €0.0527 | ▼ -0.50% | ▲ +0.88% | €0.0485 – €0.0542 | €8.3 B |
| Cardano (ADA) | €0.1309 | ▼ -1.48% | ▼ -4.67% | €0.1261 – €0.1406 | €4.9 B |

![7-day performance](charts/2026-11-30.svg)

**Recent reports:** [2026-11-30](reports/2026/11/2026-11-30.md) · [2026-11-29](reports/2026/11/2026-11-29.md) · [2026-11-28](reports/2026/11/2026-11-28.md) · [2026-11-27](reports/2026/11/2026-11-27.md) · [2026-11-26](reports/2026/11/2026-11-26.md) · [2026-11-25](reports/2026/11/2026-11-25.md) · [2026-11-24](reports/2026/11/2026-11-24.md)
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
