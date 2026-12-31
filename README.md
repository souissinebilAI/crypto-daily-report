# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-31

- **Total crypto market cap:** €1.74 T (▼ -0.23% in 24h, measured in USD)
- **Bitcoin dominance:** 54.8%
- **Best of the tracked coins (24h):** Bitcoin ▲ +3.11%
- **Weakest of the tracked coins (24h):** XRP ▼ -0.65%
- **Week:** 4 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €47,754.00 | ▲ +3.11% | ▲ +5.05% | €45,217.20 – €48,580.17 | €961.0 B |
| Ethereum (ETH) | €1,538.96 | ▲ +2.89% | ▲ +4.54% | €1,445.17 – €1,562.93 | €188.3 B |
| BNB (BNB) | €443.72 | ▲ +2.14% | ▲ +2.04% | €429.02 – €451.93 | €58.4 B |
| XRP (XRP) | €0.7079 | ▼ -0.65% | ▼ -3.56% | €0.7002 – €0.7846 | €45.1 B |
| Solana (SOL) | €58.11 | ▲ +1.87% | ▲ +3.38% | €55.26 – €59.02 | €34.7 B |
| Dogecoin (DOGE) | €0.0447 | ▲ +0.91% | ▼ -4.21% | €0.0431 – €0.0482 | €7.0 B |
| Cardano (ADA) | €0.1213 | ▲ +2.13% | ▼ -0.20% | €0.1152 – €0.1260 | €4.6 B |

![7-day performance](charts/2026-12-31.svg)

**Recent reports:** [2026-12-31](reports/2026/12/2026-12-31.md) · [2026-12-30](reports/2026/12/2026-12-30.md) · [2026-12-29](reports/2026/12/2026-12-29.md) · [2026-12-28](reports/2026/12/2026-12-28.md) · [2026-12-27](reports/2026/12/2026-12-27.md) · [2026-12-26](reports/2026/12/2026-12-26.md) · [2026-12-25](reports/2026/12/2026-12-25.md)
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
