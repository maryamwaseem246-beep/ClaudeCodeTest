# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A web-based two-player Tic Tac Toe game. The entire application is a single self-contained HTML file (`tictactoe.html`) with inline CSS and JavaScript — no build tools, dependencies, or server required.

## Running

Open `tictactoe.html` directly in a browser:
```
start tictactoe.html
```

## Architecture

- **Single-file app**: All markup, styles, and logic live in `tictactoe.html`
- **Game state**: A flat `cells` array (length 9) tracks board state; `WINS` constant defines the 8 winning combinations
- **Key functions**: `init()` resets the board, `handleClick()` processes moves and checks win/draw, `checkWin()` tests against win combinations
- **Scores** persist across games in-memory (reset on page reload)
- **Color scheme**: Dark theme — X is red (`#e94560`), O is blue (`#0ea5e9`)

## Workflow

Commit and push to GitHub regularly as you work. Every meaningful change should be committed with a clean, descriptive commit message and pushed immediately so progress is never lost. Do not batch up large amounts of work before committing — commit early and often. Use `export PATH="$PATH:/c/Program Files/GitHub CLI"` before any `gh` commands.
