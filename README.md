# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-30

- **Total crypto market cap:** €1.70 T (▼ -1.64% in 24h, measured in USD)
- **Bitcoin dominance:** 54.2%
- **Best of the tracked coins (24h):** Cardano ▲ +2.86%
- **Weakest of the tracked coins (24h):** XRP ▲ +0.70%
- **Week:** 4 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €46,026.00 | ▲ +1.80% | ▲ +3.18% | €43,824.64 – €47,477.11 | €926.2 B |
| Ethereum (ETH) | €1,490.48 | ▲ +2.75% | ▲ +3.80% | €1,406.67 – €1,518.31 | €182.4 B |
| BNB (BNB) | €433.22 | ▲ +0.73% | ▲ +1.86% | €421.16 – €445.57 | €57.0 B |
| XRP (XRP) | €0.7109 | ▲ +0.70% | ▼ -1.54% | €0.7031 – €0.7813 | €45.3 B |
| Solana (SOL) | €56.94 | ▲ +1.86% | ▲ +2.16% | €55.02 – €58.73 | €34.0 B |
| Dogecoin (DOGE) | €0.0441 | ▲ +1.59% | ▼ -5.09% | €0.0431 – €0.0480 | €6.9 B |
| Cardano (ADA) | €0.1186 | ▲ +2.86% | ▼ -1.31% | €0.1147 – €0.1255 | €4.5 B |

![7-day performance](charts/2026-12-30.svg)

**Recent reports:** [2026-12-30](reports/2026/12/2026-12-30.md) · [2026-12-29](reports/2026/12/2026-12-29.md) · [2026-12-28](reports/2026/12/2026-12-28.md) · [2026-12-27](reports/2026/12/2026-12-27.md) · [2026-12-26](reports/2026/12/2026-12-26.md) · [2026-12-25](reports/2026/12/2026-12-25.md) · [2026-12-24](reports/2026/12/2026-12-24.md)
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
