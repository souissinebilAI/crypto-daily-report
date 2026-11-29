# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-11-29

- **Total crypto market cap:** €1.88 T (▼ -3.18% in 24h, measured in USD)
- **Bitcoin dominance:** 58.6%
- **Best of the tracked coins (24h):** Dogecoin ▲ +2.65%
- **Weakest of the tracked coins (24h):** Cardano ▼ -0.09%
- **Week:** 4 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €54,774.00 | ▲ +0.92% | ▼ -1.20% | €52,979.15 – €58,170.49 | €1.10 T |
| Ethereum (ETH) | €1,516.25 | ▲ +0.70% | ▼ -2.54% | €1,474.18 – €1,648.42 | €185.4 B |
| BNB (BNB) | €504.21 | ▲ +0.02% | ▼ -0.27% | €487.05 – €526.69 | €66.3 B |
| XRP (XRP) | €0.8630 | ▲ +0.40% | ▲ +2.69% | €0.8160 – €0.9053 | €54.8 B |
| Solana (SOL) | €65.80 | ▲ +2.06% | ▲ +2.74% | €60.99 – €69.77 | €39.0 B |
| Dogecoin (DOGE) | €0.0529 | ▲ +2.65% | ▲ +5.38% | €0.0483 – €0.0539 | €8.3 B |
| Cardano (ADA) | €0.1326 | ▼ -0.09% | ▲ +0.45% | €0.1254 – €0.1406 | €5.0 B |

![7-day performance](charts/2026-11-29.svg)

**Recent reports:** [2026-11-29](reports/2026/11/2026-11-29.md) · [2026-11-28](reports/2026/11/2026-11-28.md) · [2026-11-27](reports/2026/11/2026-11-27.md) · [2026-11-26](reports/2026/11/2026-11-26.md) · [2026-11-25](reports/2026/11/2026-11-25.md) · [2026-11-24](reports/2026/11/2026-11-24.md) · [2026-11-23](reports/2026/11/2026-11-23.md)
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
