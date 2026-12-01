# game-core — game rules engine (example stub)

All game rules as **pure, deterministic TypeScript**: no DOM, no network, no timers, no `Math.random`. The same rules run in the browser for solo play (against bots) and on the server for multiplayer, so a solo game and an online game can never drift apart. A new genre is a new `GameDefinition` here; the client and server stay generic.

- **Stack:** TypeScript · Vitest · no runtime dependencies
- **Owned by:** the `game-core` sub-agent (`../../management/agents/game-core.md`)
- **Its law:** [`documents/`](documents/)
- **Consumed by:** `../game` (client) and `../game-server` (server), as a local package. They never edit it.

The PM never edits this folder directly; it delegates to the `game-core` agent with a ticket as the spec.
