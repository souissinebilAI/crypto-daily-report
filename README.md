# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-21

- **Total crypto market cap:** €1.60 T (▼ -3.51% in 24h, measured in USD)
- **Bitcoin dominance:** 53.1%
- **Best of the tracked coins (24h):** BNB ▼ -2.51%
- **Weakest of the tracked coins (24h):** Cardano ▼ -5.24%
- **Week:** 4 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €42,121.00 | ▼ -3.35% | ▼ -3.25% | €39,857.94 – €44,159.51 | €847.5 B |
| Ethereum (ETH) | €1,381.05 | ▼ -4.20% | ▲ +1.81% | €1,223.99 – €1,471.22 | €168.9 B |
| BNB (BNB) | €411.12 | ▼ -2.51% | ▼ -1.17% | €389.73 – €426.05 | €54.1 B |
| XRP (XRP) | €0.6999 | ▼ -4.60% | ▼ -3.31% | €0.6692 – €0.7462 | €44.6 B |
| Solana (SOL) | €53.86 | ▼ -4.14% | ▲ +0.23% | €49.58 – €57.25 | €32.1 B |
| Dogecoin (DOGE) | €0.0446 | ▼ -3.66% | ▲ +0.62% | €0.0399 – €0.0474 | €7.0 B |
| Cardano (ADA) | €0.1179 | ▼ -5.24% | ▲ +1.98% | €0.1093 – €0.1268 | €4.4 B |

![7-day performance](charts/2026-12-21.svg)

**Recent reports:** [2026-12-21](reports/2026/12/2026-12-21.md) · [2026-12-20](reports/2026/12/2026-12-20.md) · [2026-12-19](reports/2026/12/2026-12-19.md) · [2026-12-18](reports/2026/12/2026-12-18.md) · [2026-12-17](reports/2026/12/2026-12-17.md) · [2026-12-16](reports/2026/12/2026-12-16.md) · [2026-12-13](reports/2026/12/2026-12-13.md)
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
