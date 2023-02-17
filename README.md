# Checkers Game

A Python implementation of Checkers (draughts) on an 8×8 board. Logic and rules only—no GUI. Black and white move and capture diagonally; pieces promote to kings on the opponent's back row.

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Running the tests](#running-the-tests)
- [Project structure](#project-structure)
- [Board layout](#board-layout)
- [Rules summary](#rules-summary)

## Features

- **Board**: 8×8 grid, standard starting layout (black rows 0–2, white rows 5–7, on dark squares).
- **Pieces**: Regular (`b`/`w`) move and capture forward diagonally; kings (`bK`/`wK`) move and capture in both diagonal directions.
- **Rules**: Black moves first. Forced captures; double (or more) jumps in one turn via repeated `move()` calls; promotion to king on the back row.
- **API**: [src/board.py](src/board.py) — `Board` with `get_piece_at`, `is_valid_move`, `move`, `display_board`; attributes `current_player` and `winner`. Invalid or out-of-turn moves raise `ValueError` (`'Invalid move'`).

## Requirements

- Python 3.11
- See [requirements.txt](requirements.txt) (pytest for tests).

## Installation

```bash
python3.11 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```python
from src.board import Board

board = Board()
board.display_board()  # Print the initial 8×8 board

# Positions (row, col); top-left is (0, 0). Black moves first.
board.move((2, 2), (3, 3))   # Black
board.move((5, 1), (4, 0))   # White

board.get_piece_at((3, 3))       # 'b'
board.is_valid_move((3, 3), (4, 2))  # True or False
board.current_player              # 'white'
```

## Running the tests

From the project root:

```bash
pytest
```

[test/test_checkers.py](test/test_checkers.py) covers setup, moves, captures, and king promotion. Add more tests in other files under `test/`.

## Project structure

```
├── src/
│   └── board.py      # Board class and game logic
├── test/
│   └── test_checkers.py
├── requirements.txt
└── README.md
```

## Board layout

Positions are `(row, col)`; top-left is `(0, 0)`.

| Side  | Rows | Cells |
|-------|------|--------|
| Black | 0–2  | Row 0: (0,0), (0,2), (0,4), (0,6); Row 1: (1,1), (1,3), (1,5), (1,7); Row 2: (2,0), (2,2), (2,4), (2,6) |
| White | 5–7  | Row 5: (5,1), (5,3), (5,5), (5,7); Row 6: (6,0), (6,2), (6,4), (6,6); Row 7: (7,1), (7,3), (7,5), (7,7) |

## Rules summary

- Regular pieces: one diagonal step forward; must jump if an opponent is diagonally in front with an empty square behind.
- Kings: same, but can move and capture in both diagonal directions.
- Promotion: piece reaching the opponent's last row becomes a king.
- Forced jumps: if any jump is available, a jump must be played; double (or more) jumps are one turn with one `move()` per jump.
- Black starts. Wrong turn or invalid move → `ValueError` (`'Invalid move'`).

Rules [video](https://www.youtube.com/watch?v=GnHQJ-PSBB0&ab_channel=TripleSGames).
