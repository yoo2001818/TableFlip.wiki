# ECS
Basically **TableFlip** is an ECS framework.
This means that a single entity can have many roles - for example, a player can be a deck at the same time.

# Components

## Card
Represents single card in the game.
Normally it shouldn't be used directly by Entity, It's helper class for Deck.

- type
- direction

## Deck
An array of cards.
Players should be able to load their own deck to the game.

- shuffle()
- reverse()
- push()
- pop()
- shift()
- unshift()
- get()
- set()

## Tile
Represents a single tile.

- children

## TileGraph
A linked graph of tiles. Used to make dice-game etc.

## TileMap
A typical 2D tile map. Used to make chess-game etc.

## HexTileMap
A hexagonal 2D tile map.

## Pawn
Represents a 'pawn', that can be placed on a tile.

## Dice
Represents a single dice.

## Player
Represents a player.