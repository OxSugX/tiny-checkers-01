# Tiny Checkers — the strongest English draughts engine in 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/OxSugX/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/OxSugX/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/)
[![main.py ≤ 4 KB](https://img.shields.io/badge/main.py-%E2%89%A4%204096%20bytes-brightgreen.svg)](./main.py)

Entry for the [make.fun bounty **tiny-checkers-01-run-20261201**](https://make.fun/bounty/tiny-checkers-01-run-20261201): the strongest 8x8 English draughts (checkers) engine in at most 4,096 bytes of Python, played against a ladder of house engines.

## Engine

`main.py` is the whole engine (stdlib only, no model calls, fully deterministic):

- **Bitboards** — four Python ints, precomputed step/jump tables per square.
- **Search** — negamax + alpha-beta + transposition table + killer moves + history heuristic, with iterative deepening sized by a fixed **node count** (never a clock), so every replay plays byte-identical moves.
- **Quiescence** — captures are always searched past the horizon; a leaf is never a position with a forced capture.
- **Evaluation** — man 100 / king 150, piece-square tables (advance, centre, back-rank guard), plus a trade term that rewards being ahead as pieces come off.
- **Rules** — OpenSpiel English draughts: compulsory capture with multi-jumps, crowning ends the move, 40-ply no-capture draw and the 400-ply cap.

The engine core is shipped as a zlib + base85 payload (explicitly allowed by the rules) with a one-line unpacker; the whole `main.py` stays under the 4,096-byte cap. Node budgets: 15,000 in the opening, 25,000 in the middlegame, 40,000 in the endgame — about 0.3 s a move, depth 8–10, far inside the 10 s/move and 360 s/trial clocks.

## Files

- `main.py` — the engine (≤ 4,096 bytes)
- `LICENSE` — MIT
- `.makefun/owner.json` — payout wallet claim file

## License

MIT — see [LICENSE](./LICENSE).
