# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-04

- **Total crypto market cap:** €1.72 T (▼ -5.15% in 24h, measured in USD)
- **Bitcoin dominance:** 55.2%
- **Best of the tracked coins (24h):** Dogecoin ▼ -2.36%
- **Weakest of the tracked coins (24h):** XRP ▼ -9.37%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €47,008.00 | ▼ -5.38% | ▼ -16.03% | €46,572.98 – €56,542.34 | €946.0 B |
| Ethereum (ETH) | €1,435.88 | ▼ -2.64% | ▼ -8.91% | €1,390.87 – €1,583.77 | €175.6 B |
| BNB (BNB) | €460.15 | ▼ -4.40% | ▼ -10.26% | €457.10 – €527.64 | €60.5 B |
| XRP (XRP) | €0.7426 | ▼ -9.37% | ▼ -15.67% | €0.7510 – €0.8867 | €47.2 B |
| Solana (SOL) | €59.35 | ▼ -4.17% | ▼ -11.39% | €58.35 – €68.20 | €35.2 B |
| Dogecoin (DOGE) | €0.0506 | ▼ -2.36% | ▼ -5.39% | €0.0493 – €0.0557 | €7.9 B |
| Cardano (ADA) | €0.1260 | ▼ -3.88% | ▼ -9.17% | €0.1246 – €0.1399 | €4.7 B |

![7-day performance](charts/2026-12-04.svg)

**Recent reports:** [2026-12-04](reports/2026/12/2026-12-04.md) · [2026-12-03](reports/2026/12/2026-12-03.md) · [2026-11-30](reports/2026/11/2026-11-30.md) · [2026-11-29](reports/2026/11/2026-11-29.md) · [2026-11-28](reports/2026/11/2026-11-28.md) · [2026-11-27](reports/2026/11/2026-11-27.md) · [2026-11-26](reports/2026/11/2026-11-26.md)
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
