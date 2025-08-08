# Pokémon Chess

A fun, interactive chess game built with HTML, CSS, and vanilla JavaScript. This project replaces traditional chess pieces with Pokémon sprites to provide a unique and engaging experience.
<p align="center">
    <img src="https://github.com/hemangsharma/Pok-mon-Chess/blob/ade649df6ec5f1a802f8fa2220dc833c9f5be6b2/2.png" style="width: 65%;">
</p>

## Features

- **Standard Chess Rules:** The game follows all the rules of chess, including pawn promotion, capturing, and checks.
- **Pokémon Pieces:** Each piece is represented by a Pokémon sprite from the [PokeAPI](https://pokeapi.co/).
- **Move Highlighting:** When a piece is selected, valid moves are highlighted on the board.
- **Move History:** A record of all moves made is displayed in standard algebraic notation.
- **Game Controls:** Buttons for starting a new game and undoing the last move.
- **Checkmate/Stalemate Detection:** The game will alert you when a checkmate or stalemate occurs.
- **Responsive Design:** The board and game interface are optimized for various screen sizes.

## How to Play

1. **Open the `index.html` file** in a web browser.
2. **Click on a piece** you want to move. The valid moves will be highlighted.
3. **Click on a highlighted square** to move the piece.
4. **Capture opponent pieces** by moving your piece to their square.
5. **Check the move history** to review the game.
6. Use the **"New Game"** button to reset the board or **"Undo"** to reverse the last move.

## Customization

The Pokémon pieces and their images can be easily changed within the `<script>` tag. Look for the `pieceDefinitions` object to modify the sprites or descriptions.

```javascript
const pieceDefinitions = {
    'wK': { pokemon: 'Pikachu', img: '[https://raw.githubusercontent.com/PokeAPI/sprites/.../25.png](https://raw.githubusercontent.com/PokeAPI/sprites/.../25.png)', description: '...' },
    // ... other pieces
};

## Credits
Pokémon Sprites: Provided by the PokeAPI. All Pokémon names and characters are trademarks of Nintendo, Creatures Inc., and GAME FREAK Inc.

Chess Logic: Implemented in JavaScript without using any external libraries.

Design: Modern, clean design using CSS gradients and animations.
