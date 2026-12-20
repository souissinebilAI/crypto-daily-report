# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-20

- **Total crypto market cap:** €1.62 T (▼ -5.58% in 24h, measured in USD)
- **Bitcoin dominance:** 54.1%
- **Best of the tracked coins (24h):** Dogecoin ▲ +0.17%
- **Weakest of the tracked coins (24h):** Cardano ▼ -1.75%
- **Week:** 6 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €43,583.00 | ▼ -1.36% | ▼ -2.48% | €39,993.54 – €44,966.67 | €877.1 B |
| Ethereum (ETH) | €1,458.22 | ▼ -0.36% | ▲ +5.36% | €1,228.15 – €1,476.22 | €178.4 B |
| BNB (BNB) | €422.21 | ▼ -0.91% | ▲ +0.08% | €391.06 – €427.50 | €55.5 B |
| XRP (XRP) | €0.7349 | ▼ -1.48% | ▲ +0.36% | €0.6714 – €0.7487 | €46.8 B |
| Solana (SOL) | €56.17 | ▼ -0.45% | ▲ +4.16% | €49.75 – €56.66 | €33.5 B |
| Dogecoin (DOGE) | €0.0468 | ▲ +0.17% | ▲ +3.84% | €0.0400 – €0.0472 | €7.4 B |
| Cardano (ADA) | €0.1240 | ▼ -1.75% | ▲ +6.65% | €0.1096 – €0.1273 | €4.7 B |

![7-day performance](charts/2026-12-20.svg)

**Recent reports:** [2026-12-20](reports/2026/12/2026-12-20.md) · [2026-12-19](reports/2026/12/2026-12-19.md) · [2026-12-18](reports/2026/12/2026-12-18.md) · [2026-12-17](reports/2026/12/2026-12-17.md) · [2026-12-16](reports/2026/12/2026-12-16.md) · [2026-12-13](reports/2026/12/2026-12-13.md) · [2026-12-12](reports/2026/12/2026-12-12.md)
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
