# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-23

- **Total crypto market cap:** €1.63 T (▼ -0.35% in 24h, measured in USD)
- **Bitcoin dominance:** 53.8%
- **Best of the tracked coins (24h):** Bitcoin ▲ +3.22%
- **Weakest of the tracked coins (24h):** Cardano ▲ +1.14%
- **Week:** 7 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €43,776.00 | ▲ +3.22% | ▲ +6.31% | €39,988.66 – €45,663.98 | €881.0 B |
| Ethereum (ETH) | €1,406.92 | ▲ +2.03% | ▲ +9.56% | €1,228.00 – €1,476.04 | €172.1 B |
| BNB (BNB) | €420.10 | ▲ +1.35% | ▲ +4.97% | €391.01 – €437.20 | €55.2 B |
| XRP (XRP) | €0.7109 | ▲ +2.40% | ▲ +3.24% | €0.6713 – €0.7486 | €45.3 B |
| Solana (SOL) | €54.94 | ▲ +2.30% | ▲ +5.98% | €49.75 – €57.85 | €32.8 B |
| Dogecoin (DOGE) | €0.0458 | ▲ +3.01% | ▲ +12.33% | €0.0400 – €0.0484 | €7.2 B |
| Cardano (ADA) | €0.1174 | ▲ +1.14% | ▲ +4.16% | €0.1099 – €0.1272 | €4.4 B |

![7-day performance](charts/2026-12-23.svg)

**Recent reports:** [2026-12-23](reports/2026/12/2026-12-23.md) · [2026-12-22](reports/2026/12/2026-12-22.md) · [2026-12-21](reports/2026/12/2026-12-21.md) · [2026-12-20](reports/2026/12/2026-12-20.md) · [2026-12-19](reports/2026/12/2026-12-19.md) · [2026-12-18](reports/2026/12/2026-12-18.md) · [2026-12-17](reports/2026/12/2026-12-17.md)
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
