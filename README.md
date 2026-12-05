# Hive vs AI

A browser version of the board game **Hive** where you play against a simple computer opponent, made for learning the game.
It's one self-contained HTML file: nothing to install, no server needed.

**Live:** https://droogia.github.io/hive/

**Version:** v1.2

## Features

a) Full base-game rules: Queen Bee, Beetle, Grasshopper, Spider, Soldier Ant
   - a.1) One Hive rule, Freedom to Move (gates), Beetle stacking
   - a.2) Queen must be placed by the 4th placement; no moves until the Queen is down
   - a.3) Passing when no legal move; draw by triple repetition or double surround
   - a.4) Optional tournament rule (no Queen on the first placement)

b) Learning aids
   - b.1) Legal destinations highlighted for the selected piece
   - b.2) Explanations when a piece can't move (pinned, gated, Queen not placed)
   - b.3) **Hint** button: shows what the AI would play in your place
   - b.4) Built-in quick start, full rules, insect guide and strategy section
   - b.5) Technical section explaining how the AI works

c) AI opponent: Easy / Medium / Hard (negamax with alpha-beta, iterative deepening on Hard)

d) Undo (also Ctrl+Z), move log in plain English, Queen-surround counters

e) Faint infinite hex grid under the board; theme switch Auto / Light / Dark (remembered)

## Usage

Open `hive.html` in a browser (or use the Live link). `index.html` only redirects to `hive.html` for GitHub Pages.

Click a piece in your hand to place it, or one of your pieces on the board to move it, then click a green space. Esc cancels a selection.

## Files

| File | Purpose |
|---|---|
| `hive.html` | The game (single file) |
| `index.html` | Redirect helper for GitHub Pages |

## Changelog

- **v1.2** (2026-12-05): full rules, strategy and "How the AI works" sections in the side panel.
- **v1.1** (2026-12-05): faint hex grid filling the visible board area; Light/Dark/Auto theme button.
- **v1.0** (2026-12-05): first release.
