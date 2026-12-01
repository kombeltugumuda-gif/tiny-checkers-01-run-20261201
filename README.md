# Tiny Checkers — a 4 KB checkers engine in Python

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kombeltugumuda-gif/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kombeltugumuda-gif/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Entry for [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
on make.fun: the strongest checkers engine in 4 KB of Python.

## The engine

`main.py` (3,300 bytes) is the whole engine: bitboard move generation with
compulsory multi-jumps, alpha-beta search with a transposition table, killer
moves and a history table, iterative deepening to a fixed node budget, and a
material + piece-square evaluation. Deterministic: search is sized by nodes,
never by a clock, and no unseeded randomness, so a replay plays the same
moves. It plays through the env at `MAKEFUN_ENV_URL`, up to 24 games a trial
against the house ladder.

## Local gauntlet (packed `main.py`, kit practice instances)

- Instance 2: 7 won, 9 drawn, 8 lost — Elo 1205, 24/24 games, no timeouts
- Instance 3: 6 won, 7 drawn, 11 lost — Elo 1141, 24/24 games, no timeouts

## Layout

- `main.py` — the engine (packed with `makefun compress` from the source
  written in-session; the packed bytes decompress to that source)
- `LICENSE` — MIT
- `README.md` — this file
