# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-19

- **Total crypto market cap:** €1.66 T (▲ +3.43% in 24h, measured in USD)
- **Bitcoin dominance:** 53.5%
- **Best of the tracked coins (24h):** Solana ▲ +9.35%
- **Weakest of the tracked coins (24h):** XRP ▲ +5.37%
- **Week:** 6 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €44,214.00 | ▲ +6.76% | ▼ -1.02% | €39,975.51 – €45,559.44 | €889.9 B |
| Ethereum (ETH) | €1,463.27 | ▲ +9.35% | ▲ +6.83% | €1,227.60 – €1,475.56 | €179.0 B |
| BNB (BNB) | €426.58 | ▲ +5.50% | ▲ +1.12% | €390.88 – €427.70 | €56.1 B |
| XRP (XRP) | €0.7461 | ▲ +5.37% | ▲ +2.25% | €0.6711 – €0.7480 | €47.6 B |
| Solana (SOL) | €56.42 | ▲ +9.35% | ▲ +4.21% | €49.73 – €56.52 | €33.6 B |
| Dogecoin (DOGE) | €0.0468 | ▲ +9.26% | ▲ +5.11% | €0.0400 – €0.0472 | €7.4 B |
| Cardano (ADA) | €0.1262 | ▲ +7.12% | ▲ +8.03% | €0.1096 – €0.1272 | €4.7 B |

![7-day performance](charts/2026-12-19.svg)

**Recent reports:** [2026-12-19](reports/2026/12/2026-12-19.md) · [2026-12-18](reports/2026/12/2026-12-18.md) · [2026-12-17](reports/2026/12/2026-12-17.md) · [2026-12-16](reports/2026/12/2026-12-16.md) · [2026-12-13](reports/2026/12/2026-12-13.md) · [2026-12-12](reports/2026/12/2026-12-12.md) · [2026-12-09](reports/2026/12/2026-12-09.md)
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
