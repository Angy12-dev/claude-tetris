# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript with HTML5 Canvas. No dependencies, `package.json`, bundler or transpiler, and it should stay runnable by opening `index.html` directly. The README, UI strings (`PAUSA`, `Reiniciar`, `Puntuación`) and control hints are in Spanish (the HUD labels are in English).

## Commands

There is no build, linter or test suite. Changes are verified by playing in a browser.

```powershell
start index.html               # open directly
python -m http.server 8000     # or serve at http://localhost:8000 (npx serve . also works)
node --check game.js           # syntax check only
```

## Architecture

All logic is in `game.js`, a single classic script using global state (`board`, `current`, `next`, `score`, `paused`, `gameOver`, ...). `init()` resets that state and is also the restart handler.

- **One index for type and color:** a piece type (1–8; 8 is the hollow 3×3 "tuerca") indexes `PIECES`, `COLORS` and `COLORS_LIGHT`, and the same number fills the shape matrix and, once merged, the `board` cells (`0` = empty). Adding a piece means updating all three arrays; `randomPiece()` picks from `PIECES.length`.
- **All movement goes through `collide(shape, x, y)`:** lateral moves, rotation with wall kicks (`tryRotate`), gravity, ghost piece and game-over detection.
- **Lock chain:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()` → `endGame()` if the new piece collides. It is reached from gravity in `loop()` and from `softDrop()` / `hardDrop()`, so it can run inside an animation frame or a key handler.
- **Loop control:** `loop()` schedules the next frame at its end, unconditionally. Pause and game over stop it with `cancelAnimationFrame(animId)`, which has no effect on a frame that is currently executing.
- **HUD and overlay:** the DOM is only refreshed by explicit `updateHUD()` calls. Pause and game over share the single `#overlay` element.

## Coupled values

- `COLS`, `ROWS`, `BLOCK` must match the `#board` canvas `width`/`height` in `index.html` (`COLS × BLOCK` by `ROWS × BLOCK`).
- `#next-canvas` (120×120) assumes a 4×4 grid of 30px cells, set by `NB` in `drawNext()`.
- Initial drop speed (`1000`) appears in both `init()` and the level formula in `clearLines()`.
- Controls are listed in the `keydown` handler, the side panel in `index.html` and the README table. `KeyX` also rotates in the handler but is not shown in the side panel.
- Scoring constants (`LINE_SCORES`, soft drop `+1`, hard drop `+2` per row) are spread across `clearLines()`, `softDrop()` and `hardDrop()`; there is no single scoring table.
