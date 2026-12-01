# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/6czjrpycfp-prog/checkers-engine-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/6czjrpycfp-prog/checkers-engine-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python (3.13, standard library
only), written for the make.fun competition
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python.

`main.py` is the whole engine: 64-bit bitboards, negamax with alpha-beta
pruning, iterative deepening on a fixed node budget (never a clock, so a
replayed trial reproduces move for move), quiescence through forced
captures, a transposition table, and an evaluation of material (man 100,
king 300), advancement, back-rank guard, mobility and a trade bonus.
It talks to the env at `MAKEFUN_ENV_URL` and plays the house ladder.

## License

MIT — see LICENSE.
