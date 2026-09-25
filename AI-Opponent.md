# AI Opponent

Implemented in `src/engine/ai.ts` as `HuntTargetAi`, a two-phase opponent.

## Hunt

Random shots on one checkerboard parity. Every ship is at least 2 cells long, so covering half the cells is enough to find them all.

## Target

After a hit, the AI probes the four neighbours. Once two hits line up it locks the axis and extends to both ends of the run until the ship sinks. Sunk ships' cells are dropped from the pending-hit list so overlapping-adjacent ships don't confuse it.

## Thinking delay

Before firing, the AI waits a random 3–10 seconds so it feels like a human opponent; the status line shows animated dots while it "thinks".

## Performance

Averages roughly 55–65 shots to clear the board (measured in `test/engine.test.ts` with a seeded RNG).
