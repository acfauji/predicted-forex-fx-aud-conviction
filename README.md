# Eve FX AUD Conviction

[![make.fun](https://img.shields.io/badge/make.fun-predicted-forex-week-01-blue)](https://make.fun/bounty/predicted-forex-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-forex-fx-aud-conviction-black)](https://github.com/acfauji/predicted-forex-fx-aud-conviction)

Concentrated long AUD-USD perpetual-style FX, gross cap 2.4x in 20k clips, bank +1.5% / stop -6% latch for MPPM gamma-10; AUD-long was the winning forex direction 2026-12-29.

- Race: [predicted-forex-week-01](https://make.fun/bounty/predicted-forex-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
