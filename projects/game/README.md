# game — web game client (example stub)

The browser client: draws the game, reads input, and talks to either a **local** engine (solo, against bots) or a **server room** (multiplayer). It contains no game rules; those come from `../game-core`.

- **Stack:** TypeScript · Phaser 3 · Vite · `colyseus.js` · Vitest · Playwright
- **Owned by:** the `game` sub-agent (`../../management/agents/game.md`)
- **Its law:** [`documents/`](documents/)
- **Depends on:** `../game-core` (rules and message protocol), `../game-server` (online play)

The PM never edits this folder directly; it delegates to the `game` agent with a ticket as the spec.
