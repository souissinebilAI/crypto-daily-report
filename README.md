# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2027-01-02

- **Total crypto market cap:** €1.66 T (▼ -7.00% in 24h, measured in USD)
- **Bitcoin dominance:** 53.8%
- **Best of the tracked coins (24h):** BNB ▼ -4.15%
- **Weakest of the tracked coins (24h):** Cardano ▼ -9.64%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €44,196.00 | ▼ -5.51% | ▼ -4.79% | €44,322.12 – €48,691.69 | €889.4 B |
| Ethereum (ETH) | €1,423.94 | ▼ -6.97% | ▼ -3.13% | €1,440.86 – €1,566.52 | €174.2 B |
| BNB (BNB) | €421.18 | ▼ -4.15% | ▼ -4.06% | €421.49 – €452.97 | €55.4 B |
| XRP (XRP) | €0.6772 | ▼ -4.61% | ▼ -10.31% | €0.6781 – €0.7664 | €43.2 B |
| Solana (SOL) | €54.05 | ▼ -6.46% | ▼ -4.14% | €54.25 – €59.36 | €32.3 B |
| Dogecoin (DOGE) | €0.0411 | ▼ -6.93% | ▼ -10.81% | €0.0412 – €0.0467 | €6.5 B |
| Cardano (ADA) | €0.1116 | ▼ -9.64% | ▼ -6.36% | €0.1115 – €0.1237 | €4.2 B |

![7-day performance](charts/2027-01-02.svg)

**Recent reports:** [2027-01-02](reports/2027/01/2027-01-02.md) · [2027-01-01](reports/2027/01/2027-01-01.md) · [2026-12-31](reports/2026/12/2026-12-31.md) · [2026-12-30](reports/2026/12/2026-12-30.md) · [2026-12-29](reports/2026/12/2026-12-29.md) · [2026-12-28](reports/2026/12/2026-12-28.md) · [2026-12-27](reports/2026/12/2026-12-27.md)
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
