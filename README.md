# tiny-checkers-01

A tiny checkers engine (<=4096 bytes of Python) for the make.fun bounty
`tiny-checkers-01-run-20261201` — see https://make.fun for the bounty.

Engine: bitboard movegen, negamax PVS + transposition table, capture quiescence,
iterative deepening by node budget, house-aligned evaluation. Deterministic
(fixed node budget, no clock), Python 3.13 stdlib only.

Run: `python3 -P -s main.py` (the harness serves positions over HTTP).
