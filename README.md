# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2027-01-01

- **Total crypto market cap:** €1.72 T (▼ -4.77% in 24h, measured in USD)
- **Bitcoin dominance:** 54.1%
- **Best of the tracked coins (24h):** Cardano ▲ +1.49%
- **Weakest of the tracked coins (24h):** Bitcoin ▼ -2.64%
- **Week:** 1 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €46,437.00 | ▼ -2.64% | ▼ -1.71% | €45,338.02 – €48,709.99 | €934.5 B |
| Ethereum (ETH) | €1,530.60 | ▼ -0.65% | ▲ +1.07% | €1,449.03 – €1,567.11 | €187.3 B |
| BNB (BNB) | €438.33 | ▼ -1.23% | ▼ -1.53% | €430.17 – €453.14 | €57.6 B |
| XRP (XRP) | €0.7077 | ▼ -0.30% | ▼ -9.20% | €0.6964 – €0.7762 | €45.1 B |
| Solana (SOL) | €57.45 | ▼ -0.05% | ▼ -2.06% | €55.41 – €59.39 | €34.3 B |
| Dogecoin (DOGE) | €0.0439 | ▼ -1.73% | ▼ -8.43% | €0.0432 – €0.0476 | €6.9 B |
| Cardano (ADA) | €0.1228 | ▲ +1.49% | ▼ -1.63% | €0.1155 – €0.1240 | €4.6 B |

![7-day performance](charts/2027-01-01.svg)

**Recent reports:** [2027-01-01](reports/2027/01/2027-01-01.md) · [2026-12-31](reports/2026/12/2026-12-31.md) · [2026-12-30](reports/2026/12/2026-12-30.md) · [2026-12-29](reports/2026/12/2026-12-29.md) · [2026-12-28](reports/2026/12/2026-12-28.md) · [2026-12-27](reports/2026/12/2026-12-27.md) · [2026-12-26](reports/2026/12/2026-12-26.md)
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
