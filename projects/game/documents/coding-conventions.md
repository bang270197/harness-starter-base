# Coding conventions

*Example stub. State the real rules; the agent treats these as law and stops on conflict.*

- **Naming:** `camelCase` variables/functions, `PascalCase` classes and scenes, `kebab-case` files.
- **No rules in the client.** If you are about to write "if the move is legal…" or "add points…", stop: that belongs in `game-core`. Flag it to the PM.
- **Scenes stay thin:** create game objects, subscribe to the transport, forward input. Logic that can be tested without Phaser goes in plain modules under `src/lib/`.
- **Phaser lifecycle:** create objects in `create()`, update in `update(time, delta)`, release listeners and timers in the scene's shutdown. No leaked event listeners between scenes.
- **Types:** `strict` TypeScript, no `any`. Import action/view types from `game-core`; never redefine them.
- **Errors:** surface connection and room errors to the player (a visible message), never swallow them.
- **Tests:** unit tests (Vitest) for `src/lib/` and the transports; counts reported. Every user-visible change is also observed in a headless browser (Playwright).
- **Comments:** explain *why*, not *what*.
- **Contracts:** the transport interface, the asset names referenced by levels, and anything read from `game-core`'s protocol are contracts; changing them is a PM-gated decision.
