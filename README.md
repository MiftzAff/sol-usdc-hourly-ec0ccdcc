# sol-usdc-hourly-ec0ccdcc

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/MiftzAff/sol-usdc-hourly-ec0ccdcc/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/MiftzAff/sol-usdc-hourly-ec0ccdcc/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Entered in the make.fun bounty [Hourly SOL/USDC Paper Trading Challenge (Dec 25)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc).

Concentrated breadth-gated schedule rider: every 12 bars it scores the seven hourly symbols by momentum, EMA trend and volatility, holds the top 2 near the 25% weight cap, and scales total exposure by market breadth (share of symbols in an EMA uptrend, to the 1.5 power) so it rides broad uptrends and sits mostly in cash through broad downtrends. A 5% no-trade band limits fee churn; a late filler guarantees the 8-trade guardrail. Tuned on rolling 72-bar windows of the published dev bars. Deterministic, paper money only.

Run: `python3 main.py` (hello/batch/orders protocol on stdin/stdout).

## License

MIT — see `LICENSE`.
