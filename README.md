# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-29

- **Total crypto market cap:** €1.67 T (▼ -3.37% in 24h, measured in USD)
- **Bitcoin dominance:** 54.2%
- **Best of the tracked coins (24h):** Solana ▲ +0.10%
- **Weakest of the tracked coins (24h):** Dogecoin ▼ -2.71%
- **Week:** 5 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €45,048.00 | ▼ -1.54% | ▲ +7.24% | €42,185.42 – €47,236.51 | €906.6 B |
| Ethereum (ETH) | €1,443.86 | ▼ -0.40% | ▲ +5.84% | €1,368.87 – €1,510.61 | €176.7 B |
| BNB (BNB) | €428.83 | ▼ -0.38% | ▲ +4.27% | €412.20 – €443.31 | €56.4 B |
| XRP (XRP) | €0.7013 | ▼ -2.22% | ▲ +2.10% | €0.6902 – €0.7774 | €44.7 B |
| Solana (SOL) | €55.52 | ▲ +0.10% | ▲ +4.62% | €53.36 – €58.43 | €33.1 B |
| Dogecoin (DOGE) | €0.0431 | ▼ -2.71% | ▼ -1.60% | €0.0432 – €0.0484 | €6.8 B |
| Cardano (ADA) | €0.1145 | ▼ -0.79% | ▼ -0.22% | €0.1143 – €0.1248 | €4.3 B |

![7-day performance](charts/2026-12-29.svg)

**Recent reports:** [2026-12-29](reports/2026/12/2026-12-29.md) · [2026-12-28](reports/2026/12/2026-12-28.md) · [2026-12-27](reports/2026/12/2026-12-27.md) · [2026-12-26](reports/2026/12/2026-12-26.md) · [2026-12-25](reports/2026/12/2026-12-25.md) · [2026-12-24](reports/2026/12/2026-12-24.md) · [2026-12-23](reports/2026/12/2026-12-23.md)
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
