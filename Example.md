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

### Game rule
When a turn starts, Player rolls a dice and see its number.
Pawn goes forward for that amount, and follows 'snake' or 'ladder' if exists.
If the pawn reaches the end, that player wins.

This should be done asynchronously, so we should use list of actions etc.

1. Frontend suggests the player to roll the dice.
2. The player clicks 'Roll the dice' button.
3. Frontend creates 'RollDiceAction' and sends it to the backend.
4. Backend processes the action.
5. Backend sends the result of action to the frontend.
6. Frontend displays the result of rolling dice.
7. 'MovePawnService' runs after the action.
8. Backend moves the pawn.
9. Backend sends the result of moving the pawn to the frontend.
10. Frontend displays the result of moving the pawn.
11. The turn ends.