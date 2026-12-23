# 2048 Game

A web-based implementation of the classic **2048** puzzle game. The game board is built using an HTML `<table>` element in `src/index.html`, with the core game logic encapsulated in a standalone `Game` class (`src/modules/Game.class.js`) imported via ES modules and driven by `main.js`.

## Live Preview

- [Demo Link (GitHub Pages)](https://Y-Kotvitskiy.github.io/js-2048-game/)

## Features & Game Rules

- **4×4 Grid**: Cells are empty or hold powers of two (`2`, `4`, `8`, …, `2^n`).
- **Controls**: Move tiles with keyboard arrow keys (`ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`).
- **Movement & Merging**: Tiles slide as far as possible in the chosen direction; equal tiles merge once per move, and a move is valid only if at least one cell changes.
- **Spawning**: After each valid move, a `2` (90% chance) or `4` (10% chance) spawns in a random empty cell.
- **Scoring**: Increments by the sum of all merged tile values on each move.
- **Win / Game Over States**: Displays a win message when `2048` is reached and a game-over message when no moves remain.
- **UI Controls**: Hides the start message on game start, switches the main button between `start` and `restart` states after the first move, and resets state on restart.
- **Dynamic Tile Styling**: Applies `field-cell--<value>` modifier classes alongside the base cell class and toggles visibility via `.hidden`.

## Project Structure

- `src/index.html` — Game markup and `<table>` board.
- `src/modules/Game.class.js` — Exported `Game` class containing state, scoring, status, and movement logic.
- `src/scripts/` (`main.js`) — DOM bindings, keyboard handlers, and UI synchronization.
- `src/styles/` — SCSS styles for the grid, states, and tile modifiers.
- `gulpfile.js` — Gulp build pipeline configuration.

## Technologies Used

- **HTML5**: Structuring the page and the `<table>` game board.
- **SCSS**: Styling the layout, grid.
- **JavaScript (ES13)**: Implementing game logic in the `Game` class, including initialization and static methods.
- **npm**: Package management, build orchestration, and running local scripts.
- **Gulp**: Task runner / build tool for compiling styles, bundling assets, and automating development/production builds.
- **Git**: Version control.
- **GitHub**: Repository hosting and live demo deployment.

## Public API (`Game` Class)

Required methods used by the UI and test suite:

- `constructor(initialState = null, gameUI = {})` — Initializes the board (defaults to an empty 4×4 grid when `initialState` is `null`) and binds optional UI references/callbacks via `gameUI`.
- `getState()` — Returns the current board state.
- `getScore()` — Returns the current score.
- `getStatus()` — Returns the current game status (`idle`, `playing`, `win`, `lose`, etc.).
- `moveLeft()`, `moveRight()`, `moveUp()`, `moveDown()` — Executes directional shifts, merges, scoring, and spawning.
- `start()` — Starts the game session.
- `restart()` — Resets the board, score, and status to their initial state.

## Challenges

- **Public API Design**: Implementing a clean public API (Tests & Controls) inside `Game` for deterministic state inspection, controls, and automated testing.
- **Separation of Concerns**: Decoupling core rules (sliding, single-merge-per-turn enforcement, 10% `4`-tile spawning, win/loss checks) from DOM rendering and `keydown` event handling.
- **Build Automation**: Configuring Gulp tasks orchestrated via npm scripts to keep SCSS compilation, asset processing, and local workflows consistent.
- **Optional Animations**: Keeping table-based rendering reliable while leaving room for a separate tile-entity board layer if positional CSS animations are added later.

## Getting Started

Building and running the project is managed via **npm** (with Gulp under the hood):

1. Clone the repository:

   ```bash
   git clone [https://github.com/Y-Kotvitskiy/js-2048-game.git](https://github.com/Y-Kotvitskiy/js-2048-game.git)
   ```

2. Install dependencies:

   ```bash
   npm install
   # or
   yarn install
   ```

3. Run the project locally:

   ```bash
   npm start
   # or
   yarn start
   ```
