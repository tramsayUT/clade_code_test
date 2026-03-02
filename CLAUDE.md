# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

Open any `.html` file directly in a browser — no build step, no server, no dependencies.

```bash
# Windows
start shooter.html
start tictactoe.html
```

## Repository Purpose

A collection of self-contained browser games, each a **single `.html` file** with embedded CSS and JS. No frameworks, no bundlers, no external dependencies.

## Game File Pattern

Every game follows this structure inside one `.html` file:
1. `<style>` block — all CSS, dark/neon aesthetic (`#111118` background, neon accent colors)
2. HTML markup — minimal; canvas-based games use a single `<canvas>` element
3. `<script>` block — all game logic inline

## Canvas Game Architecture (shooter.html pattern)

- **800×600 canvas**, `image-rendering: pixelated`, `cursor: none`
- `requestAnimationFrame` loop with delta-time capped at 50ms
- `gameState`: `'MENU' | 'PLAYING' | 'LEVEL_TRANSITION' | 'GAME_OVER'`
- Input via `input = { keys, mouse: { x, y, down }, mouseJustClicked }` — keys use `e.code`, mouse coords scaled to canvas
- Update order per frame: player → spawner → enemies → bullets → enemy bullets → particles → collisions → wave check → screen shake → clear mouseJustClicked
- Render order: background (no shake) → save/applyShake → particles/bullets/enemies/player → restore → HUD → cursor

## Visual Style

- Background: `#111118`, grid lines `#1a1a28`
- Player: neon blue `#4a9eff`
- Enemies: red `#cc2222` (Grunt), purple `#882299` (Charger), teal `#229988` (Shooter)
- Player bullets: yellow `#ffff88`; enemy projectiles: orange `#ff4400`
- HUD: score yellow, level cyan, HP red hearts, enemies pink

## Git Workflow

**Commit and push frequently throughout all work** — after every meaningful unit of progress (feature added, bug fixed, section completed). Never batch large amounts of work into a single commit. This ensures we can always revert to a known-good state.

```bash
git add <file>
git commit -m "short imperative description"
git push
```

Commit message rules:
- Imperative mood: "Add player shooting" not "Added player shooting"
- Specific: describe *what* changed, not just "update file"
- One logical change per commit

Remote: `https://github.com/tramsayUT/clade_code_test`
