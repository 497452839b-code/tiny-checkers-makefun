# Tiny Checkers Engine (make.fun tiny-checkers-01)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/497452839b-code/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/497452839b-code/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in a single Python file, packed with
`makefun compress` to fit the 4 KiB entry limit. Python 3 standard library
only; no model calls; fully deterministic (fixed node budget, no clock, no
randomness).

## Design

- Bitboard board (black / white / kings as 32-bit masks) with precomputed
  step/jump tables; multi-jump capture generation with compulsory capture.
- Negamax alpha-beta with transposition table, killer moves, history
  heuristic, late move reductions, and capture-only quiescence at the
  horizon.
- Iterative deepening to a fixed budget of 12,000 nodes per move (the
  first iteration always completes; an aborted iteration is discarded),
  tapered to 6,000 / 3,000 nodes late in a trial so the 360 s trial clock
  cannot be exhausted.
- Incremental evaluation: material (man 100, king 275), piece-square
  tables for advancement, center and back-rank guard, and a trade term
  that grows as pieces come off the board.

## Interface

Reads `MAKEFUN_ENV_URL`, plays the trial over HTTP (`/game`, `/move`),
exactly as the kit specifies.

---

Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
