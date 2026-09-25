# Battleship

Single-player Battleship in the browser against a hunt-and-target AI. No backend, no frameworks — TypeScript + Vite.

**Play online:** https://terra7018.github.io/battleship-game/

**Source:** https://github.com/terra7018/battleship-game

## Pages

- [Getting Started](Getting-Started) — run the game locally and how to play
- [AI Opponent](AI-Opponent) — how the `HuntTargetAi` hunts and targets
- [Architecture](Architecture) — source layout and core concepts
- [Development](Development) — npm scripts, tests, and CI/deployment

## Fleet

| Ship       | Length |
| ---------- | ------ |
| Carrier    | 5      |
| Battleship | 4      |
| Cruiser    | 3      |
| Submarine  | 3      |
| Destroyer  | 2      |

Played on a 10x10 grid. First to sink all five ships wins.
