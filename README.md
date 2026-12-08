[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201/li3833821-cmyk/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201/li3833821-cmyk/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# tiny-checkers — a 4KB English draughts engine

`main.py` (3,968 bytes) is a complete engine for the make.fun
`tiny-checkers-01-run-20261201` bounty: 8x8 English draughts, Python 3.13
standard library only, deterministic. It is the lzma-compressed form of
the readable source `engine.py` (kept in the workspace, not in this repo).

## Rules (as implemented)

- Men step one square diagonally forward; kings step one square in all
  four diagonal directions. A jump captures the enemy piece on the
  adjacent square and lands on the empty square beyond.
- A capture is compulsory whenever one exists (no most-captures rule).
  A jump that can continue must continue with the same piece.
- A man reaching the far rank is crowned and the move ends there, even
  if the new king could jump on. A side with no legal move loses.
- 40 plies without a capture is a draw; 400 plies is a draw.

## Engine

- Bitboards (four ints: black men/kings, white men/kings).
- Negamax alpha-beta with iterative deepening to a **fixed node budget
  of 25,000 nodes per move** — never a clock, so live and replay runs
  agree. Transposition table, killer moves, capture-first ordering,
  capture-only quiescence.
- Evaluation: man 100, king 150 (English-draughts kings move one
  square), plus advancement / back-rank / centre piece-square terms,
  plus a trade bonus that rewards simplifying when ahead in material.

## Build

`engine.py` -> `main.py` by lzma compression (FORMAT_ALONE, preset 9)
into a one-line `import lzma;exec(lzma.decompress(...))` wrapper.
Rebuild with `compress.py` in the workspace; it verifies the payload
decompresses byte-identically to `engine.py` without executing it.

## Tests (local, kit env server)

- Move generation vs the env: 112 positions, 0 mismatches
  (legal-move sets and post-move positions all agree).
- Self-play: beats a random mover 6-0 and a 1-ply greedy mover 6-0.
- New eval (king 150 + trade bonus) beats the old eval (king 300)
  5-0 with 15 draws in a 20-game A/B match.
- Full local practice trial-0 (24 games vs the house ladder):
  3W 16D 5L, ~1,165 Elo — beat depth-8 (1,235) once, drew the
  1,385 nodes-125k level once, undefeated vs depth-6 (2W 10D).
  Clock: 250 of 360 s used, 110 s left; no timeouts.
- Speed: ~40,000-55,000 nodes/s; ~0.2 s per move at this budget.

## Submit

1. Create a public GitHub repo in your own account, created after
   2026-12-01 04:00 UTC, with an OSI licence (this LICENSE) and only
   these files: `main.py`, `LICENSE`, `README.md` (total under 8,192 B).
2. Bundle with `makefun bundle` (attaches the AI session record) and
   submit before 2026-12-08 12:00 CST. At most 1 submission/day,
   5 total; the last one before the deadline is final.
