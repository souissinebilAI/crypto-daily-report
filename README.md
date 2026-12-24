# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-24

- **Total crypto market cap:** €1.68 T (▼ -0.16% in 24h, measured in USD)
- **Bitcoin dominance:** 54.1%
- **Best of the tracked coins (24h):** XRP ▲ +4.47%
- **Weakest of the tracked coins (24h):** Dogecoin ▲ +2.66%
- **Week:** 7 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €45,159.00 | ▲ +3.39% | ▲ +6.62% | €41,146.56 – €45,501.80 | €908.8 B |
| Ethereum (ETH) | €1,461.45 | ▲ +4.10% | ▲ +8.84% | €1,326.68 – €1,470.80 | €178.8 B |
| BNB (BNB) | €432.21 | ▲ +3.07% | ▲ +6.37% | €401.13 – €435.65 | €56.8 B |
| XRP (XRP) | €0.7409 | ▲ +4.47% | ▲ +3.69% | €0.6879 – €0.7459 | €47.2 B |
| Solana (SOL) | €56.45 | ▲ +2.98% | ▲ +6.30% | €51.19 – €57.64 | €33.7 B |
| Dogecoin (DOGE) | €0.0469 | ▲ +2.66% | ▲ +9.17% | €0.0424 – €0.0482 | €7.4 B |
| Cardano (ADA) | €0.1219 | ▲ +3.99% | ▲ +0.64% | €0.1141 – €0.1268 | €4.6 B |

![7-day performance](charts/2026-12-24.svg)

**Recent reports:** [2026-12-24](reports/2026/12/2026-12-24.md) · [2026-12-23](reports/2026/12/2026-12-23.md) · [2026-12-22](reports/2026/12/2026-12-22.md) · [2026-12-21](reports/2026/12/2026-12-21.md) · [2026-12-20](reports/2026/12/2026-12-20.md) · [2026-12-19](reports/2026/12/2026-12-19.md) · [2026-12-18](reports/2026/12/2026-12-18.md)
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
