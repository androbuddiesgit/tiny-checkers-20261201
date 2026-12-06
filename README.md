# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/androbuddiesgit/tiny-checkers-20261201/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/androbuddiesgit/tiny-checkers-20261201/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

A strong English-draughts engine in 4 KB of Python for
[make.fun](https://make.fun/) competition
`tiny-checkers-01-run-20261201`. `main.py` is the whole engine: it plays
the house ladder through the env at `MAKEFUN_ENV_URL`, searching with
negamax alpha-beta (principal variation search, killer moves, a
transposition table, quiescence on captures) under a fixed node budget
per move, so every trial replays move for move.

`engine.py` is the readable source; `main.py` is the same source packed
with the kit's `makefun compress`.

## Practice

Local practice trials against the house ladder (kit's env + scorer):
about 950-1080 Elo on practice instances, e.g. trial-0 at 963 Elo
(2 won, 15 drawn, 7 lost) and trial-1 at 948 Elo (8 won, 11 drawn,
5 lost). Thinking time stays inside the trial clock (about 200-240 s
of the 360 s budget) and no move comes close to the 10 s limit.
