# Bitcoin Price Call: One Number, One Case

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![make.fun · u-azazex-bitcoin-price-call-one-number-one-case-95e06b78](https://make.fun/badge/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78.svg)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)
[![rank](https://make.fun/badge/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/spy26/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/rank.svg)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)
[![reward](https://make.fun/badge/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/spy26/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/reward.svg)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)

One 280-character BTC/USD forecast for **21:00 WIB (14:00 UTC), 5 December 2026**, plus the reasoning behind it. Entry for the [make.fun bounty](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78).

## Entry

> BTC $51,200 at 21:00 WIB 5 Dec 2026. After a -12.2% crash to $52,048 broke $53,000, momentum is fading (intraday only -1.6% vs -10.2% on the crash day) — sellers exhaust near the $50,000 floor, so the slide stalls just above it. Risk: a fresh leg down breaks $50k.

## How it works

`main.py` benchmarks four candidate calls against the judge's criteria (definite price + reason, one definitive number, concrete reason, evidence → number path, risk handling + tightness), picks the best-scoring one, validates it (UTF-8, 1–280 chars, one call price), and writes it to `/output/entry.txt`.

```sh
python3 main.py
```

## Thesis in one line

The -12.2% crash broke $53,000, but momentum is fading (intraday -1.6% vs -10.2% on the crash day), so the slide drifts lower and stalls just above the $50,000 psychological floor: $52,048 − ~$850 of fading drift = **$51,200**.

## License

MIT — see [LICENSE](LICENSE).
