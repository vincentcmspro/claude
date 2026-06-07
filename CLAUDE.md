# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A self-contained, single-file Sudoku game (`index.html`). No build tools, no package manager, no external dependencies. The entire application — HTML, CSS, and JavaScript — lives in one 478-line file.

## Running the App

```bash
# Serve locally (required for correct browser behaviour)
python3 -m http.server 8000
# Then open http://localhost:8000
```

Opening `index.html` directly via `file://` also works, but a local server is preferred.

There are no tests, linters, or build steps.

## Architecture

All code is in `index.html`, divided by ASCII-banner section comments:

| Section | Lines | Role |
|---|---|---|
| CSS | 7–191 | Layout (CSS Grid), responsive sizing, cell state styles |
| HTML | 193–207 | Minimal shell — `#board`, `#numpad`, `#status`, control buttons |
| Sudoku Generator | 212–269 | Pure functions: grid creation, validation, backtracking solver, puzzle generator |
| Game State | 273–279 | Single `state` object — source of truth |
| DOM Rendering | 283–385 | `buildBoard`, `buildNumpad`, `renderBoard`, `applyCheckResults` |
| User Interaction | 387–420 | Cell selection, number entry, keyboard handling |
| Game Logic | 424–444 | `checkPuzzle`, `clearErrors`, `newGame` |
| Helpers | 448–469 | `isPuzzleSolved`, `countFilled`, `setStatus` |
| Init | 473–476 | Calls `buildBoard()`, `buildNumpad()`, `newGame()` |

### Key Data Structures

```js
state = {
  puzzle:   number[][],  // 0 = empty, 1-9 = given clues (never mutated after generation)
  solution: number[][],  // complete solution for validation
  user:     number[][],  // player entries (0 = blank)
  selected: {r, c} | null,
  checked:  boolean      // whether "Check" has been pressed
}
```

### Puzzle Generation Flow

`newGame()` → `generatePuzzle(clues)` → `solve(grid)` (backtracking with Fisher-Yates shuffle for randomness) → removes cells to reach target clue count (30–40, chosen randomly for difficulty variance).

### Rendering Model

State changes do not auto-render. Every mutation to `state` must be followed by an explicit `renderBoard()` call. `applyCheckResults()` is called separately after `checkPuzzle()` to overlay correct/error highlights.

### Coordinate Convention

Grid positions use `r` (row) and `c` (column), both **0-indexed** (0–8). CSS classes on cells encode position as `data-r` / `data-c` attributes for event handling.

## CSS State Classes

Cells receive classes reflecting their state; these are mutually exclusive in priority:

- `.given` — pre-filled clue (not editable)
- `.user` — player-entered number
- `.selected` — currently focused cell
- `.highlight` — same row, column, or 3×3 box as selected
- `.error` — wrong answer (only visible after Check)
- `.correct` — right answer (only visible after Check)
