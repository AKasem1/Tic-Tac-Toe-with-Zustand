# Tic-Tac-Toe with Zustand

A small Tic‑Tac‑Toe game built to study Zustand state management in React.  
This project follows the official tutorial and demonstrates:
- Building a minimal store with actions
- Using selectors to read/write state
- Deriving values (next player, status) from store data
- Time-travel via history + currentMove

## Tech Stack
- React + Vite
- Zustand (with `combine` middleware)
- Plain CSS for layout

## Tutorial Reference
Official guide: https://zustand.docs.pmnd.rs/guides/tutorial-tic-tac-toe

## Project Structure
src/
- components/
  - Square.jsx          // Presentational button
  - Board.jsx           // Controlled board: computes status, calls onPlay
  - Game.jsx            // Orchestrates history, currentMove, jumpTo
- store/
  - gameStore.js        // Zustand store: { history, currentMove } + setters
- utils/
  - gameLogic.js        // calculateWinner, calculateTurns, calculateStatus
- App.jsx               // Renders <Game />
- main.jsx              // React root bootstrap
index.html              // Root div and Vite entry

## Getting Started
1) Install dependencies:
   npm install

2) Run dev server:
   npm run dev

3) Open the app:
   Visit the printed localhost URL.

## How It Works
- The store keeps `history` (array of board states) and `currentMove`.
- `Game` derives `xIsNext` from `currentMove`, renders the `Board`,
  and exposes `handlePlay(nextSquares)` + `jumpTo(move)`.
- `Board` renders a 3×3 grid of `Square` and computes:
  - winner via `calculateWinner`
  - remaining turns via `calculateTurns`
  - status text via `calculateStatus`

## Notes
- Avoid redundant state: derive `xIsNext` from `currentMove`.
- Always create new arrays when updating squares to support time travel.