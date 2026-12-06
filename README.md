# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-06

- **Total crypto market cap:** €1.58 T (▲ +2.22% in 24h, measured in USD)
- **Bitcoin dominance:** 54.7%
- **Best of the tracked coins (24h):** Dogecoin ▲ +16.05%
- **Weakest of the tracked coins (24h):** XRP ▲ +9.62%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €42,838.00 | ▲ +9.75% | ▼ -22.58% | €38,169.57 – €56,553.82 | €861.9 B |
| Ethereum (ETH) | €1,325.19 | ▲ +11.43% | ▼ -13.46% | €1,182.57 – €1,584.09 | €162.0 B |
| BNB (BNB) | €421.31 | ▲ +10.36% | ▼ -17.51% | €381.35 – €527.75 | €55.4 B |
| XRP (XRP) | €0.7182 | ▲ +9.62% | ▼ -17.67% | €0.6540 – €0.8869 | €45.6 B |
| Solana (SOL) | €56.98 | ▲ +13.98% | ▼ -14.24% | €49.82 – €68.22 | €33.8 B |
| Dogecoin (DOGE) | €0.0453 | ▲ +16.05% | ▼ -15.21% | €0.0390 – €0.0558 | €7.1 B |
| Cardano (ADA) | €0.1192 | ▲ +10.66% | ▼ -10.98% | €0.1062 – €0.1400 | €4.5 B |

![7-day performance](charts/2026-12-06.svg)

**Recent reports:** [2026-12-06](reports/2026/12/2026-12-06.md) · [2026-12-05](reports/2026/12/2026-12-05.md) · [2026-12-04](reports/2026/12/2026-12-04.md) · [2026-12-03](reports/2026/12/2026-12-03.md) · [2026-11-30](reports/2026/11/2026-11-30.md) · [2026-11-29](reports/2026/11/2026-11-29.md) · [2026-11-28](reports/2026/11/2026-11-28.md)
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
