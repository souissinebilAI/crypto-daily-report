# Crypto Daily Report

An automated daily review of the crypto market. Every morning at about 09:00 (Berlin time) a
GitHub Actions workflow fetches prices from the public [CoinGecko API](https://www.coingecko.com/en/api),
writes a Markdown report with a 7-day chart, appends the numbers to a CSV history and updates this page.

The commits labelled `chore(bot): daily market report` are made by that workflow, not by hand.

## Latest report

<!-- LATEST:START -->
### 2026-12-09

- **Total crypto market cap:** €1.67 T (▲ +0.78% in 24h, measured in USD)
- **Bitcoin dominance:** 55.2%
- **Best of the tracked coins (24h):** Bitcoin ▲ +5.09%
- **Weakest of the tracked coins (24h):** Dogecoin ▲ +0.42%
- **Week:** 0 of 7 tracked coins are up over 7 days.

| Coin | Price | 24h | 7d | 7d range | Market cap |
|---|---:|---:|---:|---:|---:|
| Bitcoin (BTC) | €45,882.00 | ▲ +5.09% | ▼ -16.17% | €37,943.75 – €54,703.24 | €923.3 B |
| Ethereum (ETH) | €1,380.14 | ▲ +4.63% | ▼ -10.36% | €1,175.58 – €1,534.81 | €168.8 B |
| BNB (BNB) | €417.41 | ▲ +1.12% | ▼ -19.44% | €379.09 – €518.71 | €54.9 B |
| XRP (XRP) | €0.7487 | ▲ +2.70% | ▼ -13.47% | €0.6501 – €0.8622 | €47.7 B |
| Solana (SOL) | €56.99 | ▲ +3.19% | ▼ -14.80% | €49.52 – €66.49 | €33.8 B |
| Dogecoin (DOGE) | €0.0451 | ▲ +0.42% | ▼ -16.85% | €0.0387 – €0.0540 | €7.1 B |
| Cardano (ADA) | €0.1198 | ▲ +1.00% | ▼ -11.38% | €0.1056 – €0.1351 | €4.5 B |

![7-day performance](charts/2026-12-09.svg)

**Recent reports:** [2026-12-09](reports/2026/12/2026-12-09.md) · [2026-12-08](reports/2026/12/2026-12-08.md) · [2026-12-07](reports/2026/12/2026-12-07.md) · [2026-12-06](reports/2026/12/2026-12-06.md) · [2026-12-05](reports/2026/12/2026-12-05.md) · [2026-12-04](reports/2026/12/2026-12-04.md) · [2026-12-03](reports/2026/12/2026-12-03.md)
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
