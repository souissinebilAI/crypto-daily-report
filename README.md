# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-27

- **Total crypto market cap:** €1.68 T (▼ -3.95% in 24h, measured in USD)
- **Bitcoin dominance:** 55.4%
- **Best of the tracked coins (24h):** Ethereum ▲ +0.39%
- **Weakest of the tracked coins (24h):** Dogecoin ▼ -1.93%
- **Week:** 5 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €46,309.00 | ▲ +0.21% | ▲ +6.61% | €41,661.23 – €47,016.00 | €931.9 B |
| Ethereum (ETH) | €1,480.40 | ▲ +0.39% | ▲ +1.98% | €1,353.84 – €1,503.56 | €181.1 B |
| BNB (BNB) | €436.42 | ▲ +0.14% | ▲ +3.80% | €407.38 – €441.24 | €57.4 B |
| XRP (XRP) | €0.7471 | ▼ -0.93% | ▲ +1.96% | €0.6870 – €0.7737 | €47.6 B |
| Solana (SOL) | €56.16 | ▼ -0.21% | ▲ +0.19% | €52.86 – €58.16 | €33.5 B |
| Dogecoin (DOGE) | €0.0452 | ▼ -1.93% | ▼ -3.20% | €0.0437 – €0.0482 | €7.1 B |
| Cardano (ADA) | €0.1174 | ▼ -1.40% | ▼ -5.04% | €0.1140 – €0.1254 | €4.4 B |

![7-day performance](charts/2026-12-27.svg)

**Recent reports:** [2026-12-27](reports/2026/12/2026-12-27.md) · [2026-12-26](reports/2026/12/2026-12-26.md) · [2026-12-25](reports/2026/12/2026-12-25.md) · [2026-12-24](reports/2026/12/2026-12-24.md) · [2026-12-23](reports/2026/12/2026-12-23.md) · [2026-12-22](reports/2026/12/2026-12-22.md) · [2026-12-21](reports/2026/12/2026-12-21.md)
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
