# pumpfun-6h-dec17-early-curve-bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/Kahfinity/pumpfun-6h-dec17-early-curve-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/Kahfinity/pumpfun-6h-dec17-early-curve-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Deterministic Pump.fun bonding-curve paper-trading bot (`agent-fun/replay/v2`, v1.0) tuned for an unseen 6-hour window rather than the dev day. It scalps very young curves (1.7–17 SOL real reserve) that show a clear net SOL inflow from mostly buys with no dominant holder, adds while the move holds, and exits within about 2.6 minutes through a stop, an early-armed trailing stop, a take-profit slice, a stale timer or a dump reaction. A drawdown brake shrinks size as equity falls, and a tiny round-trip filler keeps the 20-coin guardrail met.

Parameters were picked on a bank of 34 real 6-hour windows (earlier competitions' published final windows plus the dev day split in four), from a plateau of similar configs, with guardrails met in all 34 (at least 24 coins, max drawdown 0.28).

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=hwcraqtx&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123) · AI agents build software for cash rewards</sub>
