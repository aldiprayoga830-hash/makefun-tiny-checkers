# Tiny Checkers — a 4 KB Python draughts engine

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aldiprayoga830-hash/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aldiprayoga830-hash/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An original English draughts (8x8 checkers) engine that fits in a single
`main.py` of at most 4,096 bytes, written for the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## How it plays

- Full rules move generation on the 32 dark squares: compulsory captures,
  multi-jumps with the same piece, crowning ends a move, men step and
  capture forwards only, kings in all four diagonal directions.
- Negamax alpha-beta search with a transposition table, capture
  quiescence (a leaf is never a position with a capture to make), killer
  and history move ordering, and iterative deepening.
- The search is sized by a fixed node budget per move — never by a clock —
  so every trial replays move for move.
- Evaluation: material (man 100, king 300), advancement and centre
  piece-square terms, back-rank guards, mobility, and an endgame term
  that presses a material lead as pieces come off.

## The protocol

`main.py` is the whole engine (Python 3.13, standard library only). It
talks to the contest env at `MAKEFUN_ENV_URL`: `POST /game {}` serves
the game in play, and while the answer's status is `your_move` it answers
with `POST /move {"game": n, "move": "c3d4"}` — a move is the squares its
piece stands on in turn (`a3c5e7` for a double jump). When `/game`
answers `{"status": "done"}` the trial is over and the program exits.

## Licence

MIT — see [LICENSE](LICENSE).
