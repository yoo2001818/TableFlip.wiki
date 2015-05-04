# Examples
In here we'll show how the game can be rendered on this library.

## Snake and Ladders

### Real world components
- Game board
- Player pawns
- Dice
- Player

### End condition
If player's pawn reaches end point of the game board, that player wins.

### Game board
Game board has a grid of tiles - typically 8x8, 10x10 or 12x12.
We can use TileGraph to implement game board.
Each tile has three attributes:

- Where to go when a pawn lands here
- Next tile
- Its id number

### Player pawns
Each player pawn has two attributes:

- The owner of the pawn
- The position of the pawn on the board

### Dice

### Player