# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-17

- **Total crypto market cap:** €1.60 T (▼ -0.31% in 24h, measured in USD)
- **Bitcoin dominance:** 53.4%
- **Best of the tracked coins (24h):** Cardano ▲ +6.98%
- **Weakest of the tracked coins (24h):** BNB ▲ +2.30%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €42,437.00 | ▲ +3.87% | ▼ -5.52% | €39,839.14 – €45,404.02 | €854.0 B |
| Ethereum (ETH) | €1,343.96 | ▲ +5.27% | ▼ -2.23% | €1,223.41 – €1,393.51 | €164.4 B |
| BNB (BNB) | €406.84 | ▲ +2.30% | ▼ -2.42% | €389.55 – €426.24 | €53.5 B |
| XRP (XRP) | €0.7102 | ▲ +4.01% | ▼ -4.77% | €0.6688 – €0.7530 | €45.3 B |
| Solana (SOL) | €53.11 | ▲ +3.40% | ▼ -5.17% | €49.56 – €56.21 | €31.6 B |
| Dogecoin (DOGE) | €0.0427 | ▲ +4.83% | ▼ -4.81% | €0.0399 – €0.0458 | €6.7 B |
| Cardano (ADA) | €0.1196 | ▲ +6.98% | ▼ -0.14% | €0.1092 – €0.1207 | €4.5 B |

![7-day performance](charts/2026-12-17.svg)

**Recent reports:** [2026-12-17](reports/2026/12/2026-12-17.md) · [2026-12-16](reports/2026/12/2026-12-16.md) · [2026-12-13](reports/2026/12/2026-12-13.md) · [2026-12-12](reports/2026/12/2026-12-12.md) · [2026-12-09](reports/2026/12/2026-12-09.md) · [2026-12-08](reports/2026/12/2026-12-08.md) · [2026-12-07](reports/2026/12/2026-12-07.md)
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
