# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-13

- **Total crypto market cap:** €1.61 T (▼ -4.72% in 24h, measured in USD)
- **Bitcoin dominance:** 55.2%
- **Best of the tracked coins (24h):** XRP ▼ -0.02%
- **Weakest of the tracked coins (24h):** Cardano ▼ -1.14%
- **Week:** 3 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €44,118.00 | ▼ -1.01% | ▲ +2.39% | €42,319.91 – €47,140.22 | €887.8 B |
| Ethereum (ETH) | €1,358.35 | ▼ -0.25% | ▲ +1.69% | €1,305.19 – €1,414.04 | €166.1 B |
| BNB (BNB) | €415.25 | ▼ -0.96% | ▼ -2.61% | €401.93 – €432.72 | €54.6 B |
| XRP (XRP) | €0.7257 | ▼ -0.02% | ▲ +1.31% | €0.7054 – €0.7682 | €46.3 B |
| Solana (SOL) | €53.08 | ▼ -0.59% | ▼ -7.22% | €51.90 – €58.24 | €31.5 B |
| Dogecoin (DOGE) | €0.0441 | ▼ -0.47% | ▼ -3.13% | €0.0427 – €0.0470 | €6.9 B |
| Cardano (ADA) | €0.1140 | ▼ -1.14% | ▼ -4.18% | €0.1135 – €0.1230 | €4.3 B |

![7-day performance](charts/2026-12-13.svg)

**Recent reports:** [2026-12-13](reports/2026/12/2026-12-13.md) · [2026-12-12](reports/2026/12/2026-12-12.md) · [2026-12-09](reports/2026/12/2026-12-09.md) · [2026-12-08](reports/2026/12/2026-12-08.md) · [2026-12-07](reports/2026/12/2026-12-07.md) · [2026-12-06](reports/2026/12/2026-12-06.md) · [2026-12-05](reports/2026/12/2026-12-05.md)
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
