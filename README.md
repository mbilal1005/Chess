# Chess

A two-player chess game built with Python and Pygame. It handles check, checkmate, stalemate, castling, en passant and pawn promotion.

## Features

- **Player vs player:** two players on the same computer take turns
- **Legal moves only:** moves that would leave your own king in check are not allowed
- **Check, checkmate and stalemate:** the king in check is marked red, and the game ends with a message on checkmate or stalemate
- **Castling:** both sides, but not out of, through or into check
- **En passant**
- **Pawn promotion:** a pawn that reaches the last rank becomes a queen
- **Drag and drop:** valid squares light up while you hold a piece, and the last move is shown in blue
- **New game:** press R at any time

## Tech Stack

- **Python 3.10+**
- **Pygame**: rendering, event handling, and the game loop

## Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

### Running the game

```bash
python Sjakk_v2/main.py
```

## Project Structure

```
Sjakk_v2/
├── main.py        # Entry point: game loop and event handling
├── game.py        # Rendering logic (board, pieces, highlights)
├── board.py       # Board state, move execution, and move generation
├── Piece.py       # Piece classes (Pawn, Knight, Bishop, Rook, Queen, King)
├── square.py      # Square class representing each cell on the board
├── move.py        # Move class representing a move from one square to another
├── dragger.py     # Drag-and-drop state and rendering
├── const.py       # Board dimensions and display constants
└── images/
    ├── imgs-80px/   # Piece sprites (used on board)
    └── imgs-128px/  # Piece sprites (used while dragging)
```

## How to Play

1. White always moves first.
2. Click and hold a piece to pick it up: valid moves are highlighted in red.
3. Release the piece on a highlighted square to make the move.
4. Turns alternate between white and black.
5. Pawns reaching the opposite back rank are automatically promoted to queens.
6. Press R to start a new game.
