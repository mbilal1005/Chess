# Chess

Chess for two players on the same computer, made with Python and Pygame.

You drag the pieces with the mouse, and the squares you can move to light up while you hold a piece. Moves that leave your own king in check are not allowed. The game knows check, checkmate and stalemate, and it handles castling, en passant and promotion (a pawn on the last rank becomes a queen). Press R to start a new game.

You can also play it in the browser at [bilalhussain.no/projects/chess](https://bilalhussain.no/projects/chess/).

## Run it

```bash
pip install -r requirements.txt
python Sjakk_v2/main.py
```

## Files

- `main.py` has the game loop and turns mouse clicks into moves
- `board.py` holds the squares and works out the legal moves for each piece
- `Piece.py` has a class for each type of piece
- `game.py` draws the board, the pieces and the highlighted squares
- `dragger.py` keeps track of the piece you are holding
- `square.py`, `move.py` and `const.py` are small helper classes and the board size
