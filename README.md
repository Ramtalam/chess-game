# ♞ Chess

A chess game that runs in your web browser, with a realistic wooden board and shaded pieces.
Play against the computer or with a friend on the same device.

No installation needed: everything is in one file, `index.html`.

## How to play

1. Download or clone this project.
2. Double-click `index.html` to open it in your browser (Chrome, Edge, Firefox or Safari).
3. Move pieces by **dragging** them, or by **clicking** a piece and then the square you want.

## Features

- Play against the computer (Easy, Medium, Hard) as White or Black
- Two-player mode on the same device
- All chess rules: castling, en passant, pawn promotion, check, checkmate, stalemate,
  the 50-move rule and draws when neither side can checkmate
- Legal moves shown as dots when you pick up a piece
- Smooth piece movement and wooden move sounds (can be turned off)
- Move list, captured pieces with a point score, undo and board flip

## How it works

- **Rules engine:** generates every legal move. Tested against standard "perft"
  positions, which count every possible move sequence to check the rules are exact.
- **Computer player:** searches ahead using minimax with alpha-beta pruning, and scores
  positions by material and piece placement. Hard looks 4 moves ahead.
- **Graphics:** the pieces are drawn in SVG, and the wood grain is made with an SVG noise filter.
  There are no image files.

## Play it online with GitHub Pages

1. Push this project to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## License

MIT
