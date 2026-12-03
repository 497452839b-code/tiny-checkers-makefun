# Tiny Checkers Engine (make.fun tiny-checkers-01)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/497452839b-code/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/497452839b-code/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in a single Python file, packed with
`makefun compress` to fit the 4 KiB entry limit. Python 3 standard library
only; no model calls; fully deterministic (fixed node budget, no clock, no
randomness).

## Design

- 36-bit ghost-square bitboard (black / white / kings as 36-bit masks, the
  four ghost squares per rank making edge handling branch-free) with
  precomputed step/jump tables; multi-jump capture generation with
  compulsory capture.
- Negamax alpha-beta with a transposition table and history heuristic that
  persist across moves (history aged each move), killer moves, graded late
  move reductions, depth-1 futility pruning, and capture-only quiescence at
  the horizon.
- Iterative deepening to a fixed node budget per move (19,800 nodes early
  in a trial, tapered to 11,700 / 5,850 / 2,700 later so the 360 s trial
  clock cannot be exhausted; the first iteration always completes and an
  aborted iteration is discarded).
- Incremental evaluation with Texel-tuned weights: material (man 100,
  king 148), piece-square tables for advancement, center and back-rank
  guard, a trade term that grows as pieces come off the board, a
  bit-parallel penalty for pieces with no legal move (men 18, kings 24),
  an endgame king-chase term at eight or fewer pieces, and a small draw
  contempt.

## Interface

Reads `MAKEFUN_ENV_URL`, plays the trial over HTTP (`/game`, `/move`),
exactly as the kit specifies.

---

Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
