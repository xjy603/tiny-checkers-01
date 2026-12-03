# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xjy603/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xjy603/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A complete English draughts (checkers) engine in a single Python file of at most 4,096 bytes: negamax search with alpha-beta pruning, iterative deepening under a fixed node budget (never a clock, so replays match), a transposition table, capture-only quiescence, and a piece-square evaluation with back-rank guard and centre terms. It plays the make.fun env protocol: it asks the env for the game in play and answers with one of its legal moves until the trial is done.

## Run it

```sh
MAKEFUN_ENV_URL=<the env's URL> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=tn34ppmd&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
