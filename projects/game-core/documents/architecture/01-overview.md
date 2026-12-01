# Architecture — overview

*Example stub. Describe how the engine is actually built; the owning agent reads this first.*

- **Purpose:** every rule of every game lives here and nowhere else. The client only draws and sends input; the server only hosts rooms and calls this engine.
- **Purity:** no `window`, `document`, `fetch`, sockets, `setTimeout`, `Date.now()` or `Math.random()`. Time comes in as `dtMs`; randomness comes from a **seeded RNG** carried inside the state. The same seed and the same actions always produce the same result (this is what makes tests, replays and server/client agreement possible).
- **Core interface** (`src/engine.ts`) — a game is a `GameDefinition<State, Action, Config>`:
  - `init(config, playerIds, seed) -> State`
  - `validate(state, playerId, action) -> { ok: true } | { ok: false, reason }`
  - `apply(state, playerId, action) -> State` (returns a new state; never mutates)
  - `step(state, dtMs) -> State` — optional, for real-time games; turn-based games omit it
  - `view(state, playerId) -> PlayerView` — what one player may see (hides other hands, fog of war)
  - `status(state) -> { phase, winners }`
  - `bot(state, playerId, rng) -> Action` — optional, used for solo play and for filling empty seats
- **State** is plain JSON-serializable data (no classes, no functions) so it can be sent, stored and replayed.
- **Layout:** `src/engine.ts` (interface + helpers), `src/rng.ts` (seeded RNG), `src/protocol.ts` (the client/server message names and shapes), `src/games/<genre>/` (one folder per game: `definition.ts`, `types.ts`, tests).
- **Modes:** `solo` = one human plus bots, run locally; `multi` = several humans on the server. The definition is identical in both.
- **Build & test:** `npm run build` (tsc, strict), `npm test` (Vitest). There is nothing to "run"; behavior is observed through tests that play whole games.

*Last updated: 2026-12-01 — keep this stamp current in the same edit that changes content.*
