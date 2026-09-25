# Architecture

Zero-backend, framework-free TypeScript app bundled with Vite. All game logic lives in `src/engine/`; `src/main.ts` renders the DOM and handles input.

## Layout

```
src/engine/types.ts   grid constants, fleet, Board/Ship types
src/engine/board.ts   placement, random fleet, firing
src/engine/ai.ts      HuntTargetAi
src/engine/game.ts    Game state machine (placement → turns → game-over)
src/main.ts           DOM rendering + input
src/style.css
test/engine.test.ts   Vitest unit tests (seeded RNG, deterministic)
```

## Core concepts

- **Board** — flat `Int8Array` state container for grid occupancy and shots.
- **HuntTargetAi** — the two-phase opponent (see [AI Opponent](AI-Opponent)).
- **Phase** — game state machine: `placement` → `player-turn` → `ai-turn` → `game-over`.
- **Orientation** — ship placement alignment, `'h'` (horizontal) or `'v'` (vertical).
- **ShotResult** — outcome of a shot: `'miss'`, `'hit'`, or `'sunk'`.
- **FLEET** — standard ship configuration (Carrier, Battleship, Cruiser, Submarine, Destroyer).
