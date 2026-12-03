# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No package.json, build, lint, or tests. README.md is in Spanish; UI strings are Spanish too.

Run: open `index.html` directly, or serve statically (`python -m http.server 8000`, `npx serve .`).

## Architecture

Three files, no modules: `index.html` (DOM + two canvases) loads `style.css` and `game.js` (plain script, `'use strict'`, all state in module-level globals).

- `game.js` looks up DOM elements by id at load time (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`). Renaming ids in `index.html` breaks it.
- Board canvas size is hardcoded in `index.html` (300x600). Must equal `COLS*BLOCK` x `ROWS*BLOCK` from `game.js` if those constants change. Next-piece canvas is 120x120 (4 cells at 30px).
- Board cells: `0` empty, `1-7` piece type; the same index selects `COLORS[]` and `PIECES[]`. Piece matrices embed their own type index as cell value.
- State flow: `init()` resets all globals, then `requestAnimationFrame(loop)`. `loop` accumulates `dropAccum` against `dropInterval` (derived from level in `clearLines`). Piece placement goes `lockPiece` -> `merge` -> `clearLines` -> `spawn`; `spawn` calls `endGame()` if the new piece collides immediately.
- Pause/game over cancel the rAF (`animId`) and show the shared overlay; resume restarts `loop` manually. Restart button calls `init()`.
- Input: single `keydown` listener (uses `e.code`); ignored while paused/game over except `KeyP`.
- Rotation: `rotateCW` + `tryRotate` with horizontal kicks `[0,-1,1,-2,2]` only (no SRS, no floor kicks).
