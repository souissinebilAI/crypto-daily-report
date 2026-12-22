# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-22

- **Total crypto market cap:** €1.60 T (▼ -1.27% in 24h, measured in USD)
- **Bitcoin dominance:** 53.3%
- **Best of the tracked coins (24h):** BNB ▲ +1.44%
- **Weakest of the tracked coins (24h):** Cardano ▼ -1.24%
- **Week:** 5 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €42,336.00 | ▲ +1.29% | ▼ -1.68% | €39,852.47 – €44,153.45 | €852.0 B |
| Ethereum (ETH) | €1,375.59 | ▲ +0.01% | ▲ +4.51% | €1,223.82 – €1,471.02 | €168.3 B |
| BNB (BNB) | €413.84 | ▲ +1.44% | ▲ +1.70% | €389.68 – €425.99 | €54.4 B |
| XRP (XRP) | €0.6930 | ▼ -0.65% | ▼ -2.32% | €0.6691 – €0.7461 | €44.2 B |
| Solana (SOL) | €53.65 | ▲ +0.16% | ▲ +1.34% | €49.58 – €57.24 | €32.0 B |
| Dogecoin (DOGE) | €0.0443 | ▼ -0.10% | ▲ +3.04% | €0.0399 – €0.0474 | €7.0 B |
| Cardano (ADA) | €0.1158 | ▼ -1.24% | ▲ +0.91% | €0.1095 – €0.1268 | €4.4 B |

![7-day performance](charts/2026-12-22.svg)

**Recent reports:** [2026-12-22](reports/2026/12/2026-12-22.md) · [2026-12-21](reports/2026/12/2026-12-21.md) · [2026-12-20](reports/2026/12/2026-12-20.md) · [2026-12-19](reports/2026/12/2026-12-19.md) · [2026-12-18](reports/2026/12/2026-12-18.md) · [2026-12-17](reports/2026/12/2026-12-17.md) · [2026-12-16](reports/2026/12/2026-12-16.md)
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
