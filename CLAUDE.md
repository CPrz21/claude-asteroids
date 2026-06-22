# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open `index.html` directly in the browser, or serve it locally:

```bash
npx serve .
```

No build step, no install, no bundler. There are no tests.

## Architecture

All game logic lives in a single file: **`game.js`** (~424 lines). `index.html` is just the canvas host.

The game runs a classic `requestAnimationFrame` loop: `loop(ts)` → `update(dt)` → `draw()`. Delta time (`dt`) is capped at 50 ms to prevent tunneling on tab-switch.

**Entities** are plain ES6 classes, each with `update(dt)` and `draw()` methods:

| Class | Responsibility |
|-------|---------------|
| `Ship` | Player ship — rotation, thrust, drag, invincibility timer, shooting cooldown |
| `Asteroid` | Irregular polygon, random velocity/rotation; `split()` returns two smaller asteroids |
| `Bullet` | Fixed-speed projectile with TTL |
| `Particle` | Explosion spark with fade-out alpha |

**Game state** is held in module-level variables: `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state` (`'playing' | 'dead' | 'gameover'`), `deadTimer`.

**Input** uses two global objects: `keys` (held state) and `justPressed` (consumed on read via `pressed(code)`).

**Collision detection** is circle–circle. Bullets vs asteroids run O(n²) each frame; destroyed entities are marked `dead = true` and filtered out at end of update. Ship collision uses a 0.82 multiplier on asteroid radius as a forgiveness factor.

**Toroidal wrapping** is handled by `wrap(v, max)` applied to every entity position.

**Constants** (`RADII`, `SPEEDS`, `POINTS` arrays indexed by asteroid size 1–3) are defined at the top of the asteroid section and are the main tuning knobs for game feel.
