# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-05

- **Total crypto market cap:** €1.47 T (▼ -16.78% in 24h, measured in USD)
- **Bitcoin dominance:** 52.9%
- **Best of the tracked coins (24h):** XRP ▼ -11.33%
- **Weakest of the tracked coins (24h):** Dogecoin ▼ -22.97%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €39,054.00 | ▼ -17.28% | ▼ -27.47% | €38,174.22 – €56,560.72 | €785.8 B |
| Ethereum (ETH) | €1,191.62 | ▼ -17.13% | ▼ -20.27% | €1,182.72 – €1,584.28 | €145.7 B |
| BNB (BNB) | €382.50 | ▼ -16.87% | ▼ -23.70% | €381.39 – €527.81 | €50.3 B |
| XRP (XRP) | €0.6561 | ▼ -11.33% | ▼ -22.67% | €0.6541 – €0.8870 | €41.7 B |
| Solana (SOL) | €50.09 | ▼ -15.56% | ▼ -21.36% | €49.82 – €68.22 | €29.7 B |
| Dogecoin (DOGE) | €0.0390 | ▼ -22.97% | ▼ -23.15% | €0.0392 – €0.0558 | €6.1 B |
| Cardano (ADA) | €0.1078 | ▼ -14.63% | ▼ -18.35% | €0.1062 – €0.1400 | €4.1 B |

![7-day performance](charts/2026-12-05.svg)

**Recent reports:** [2026-12-05](reports/2026/12/2026-12-05.md) · [2026-12-04](reports/2026/12/2026-12-04.md) · [2026-12-03](reports/2026/12/2026-12-03.md) · [2026-11-30](reports/2026/11/2026-11-30.md) · [2026-11-29](reports/2026/11/2026-11-29.md) · [2026-11-28](reports/2026/11/2026-11-28.md) · [2026-11-27](reports/2026/11/2026-11-27.md)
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
