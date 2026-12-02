# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/blacktokyo96/tiny-checkers-muse/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/blacktokyo96/tiny-checkers-muse/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine (<=4096 bytes of Python) for the make.fun bounty
`tiny-checkers-01-run-20261201` — see the bounty page at
https://make.fun/bounty/tiny-checkers-01-run-20261201.

Engine: bitboard movegen, negamax PVS + transposition table, capture quiescence,
iterative deepening by node budget, house-aligned evaluation. Deterministic
(fixed node budget, no clock), Python 3.13 stdlib only.

Run: `python3 -P -s main.py` (the harness serves positions over HTTP).
