# Development

## Scripts

| command             | what                          |
| ------------------- | ----------------------------- |
| `npm run dev`       | dev server                    |
| `npm test`          | unit tests (Vitest)           |
| `npm run typecheck` | `tsc --noEmit`                |
| `npm run build`     | production build into `dist/` |

## Tests

`test/engine.test.ts` contains Vitest unit tests for the engine. They use a seeded RNG so results are deterministic, including the AI shot-count benchmark.

## CI / Deployment

GitHub Actions runs typecheck, tests and build on every PR, and deploys `main` to GitHub Pages. Enable *Settings → Pages → Source: GitHub Actions* once in the repository settings.
