# Coding conventions

*Example stub. State the real rules; the agent treats these as law and stops on conflict.*

- **Naming:** `camelCase` variables/functions, `PascalCase` types, `kebab-case` files; one genre per folder under `src/games/`.
- **Purity is the law:** no I/O, no wall-clock time, no `Math.random`. Use the seeded RNG from `src/rng.ts`. A rule that needs randomness takes the RNG as input and returns the advanced state.
- **Immutability:** `apply` and `step` return new state objects. Never mutate the input.
- **Types:** `strict` TypeScript, no `any`. Action and state types are discriminated unions, so a `switch` over `action.type` is exhaustive.
- **Errors:** `validate` returns a typed reason, it does not throw. Throw only for programmer errors (impossible states).
- **Tests:** every rule ships with a test; report counts. Include at least one test that plays a **whole game** from a seed with bots and asserts the same final state on a second run (determinism), and one test per illegal action.
- **Comments:** explain *why*, not *what*.
- **Contracts:** the exported `GameDefinition` interface, every game's `Action`/`State`/`PlayerView` types, and `src/protocol.ts` are consumed by `game` and `game-server`. Changing them is a PM-gated decision, not a local edit.
