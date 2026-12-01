# Architecture — overview

*Example stub. Describe how the client is actually built; the owning agent reads this first.*

- **Shape:** a Phaser 3 app bundled by Vite. Scenes: `Boot` (load assets) → `Menu` (solo / create room / join room) → `Lobby` (online only) → `Play` → `Result`.
- **One transport interface.** `Play` never knows whether it is solo or online. It talks to a `GameTransport` with `sendAction(action)`, `onView(cb)` and `onStatus(cb)`:
  - `LocalTransport` runs the `game-core` definition in the browser and drives bots (solo, works offline).
  - `RoomTransport` wraps `colyseus.js` and talks to a `game-server` room (multiplayer).
- **Rendering reads `view(state, myId)`** from the engine, never raw server state. Input becomes an `action` and is sent through the transport. The client does not decide outcomes; in multiplayer it shows what the server confirms (optional local prediction must be reconcilable and is a separate ticket).
- **Assets:** `public/assets/` (sprites, audio, level data). File names are `kebab-case`; an asset's name is a contract once a level references it.
- **Config:** `VITE_SERVER_URL` (server WebSocket URL), documented in `.env.example`; never commit secrets.
- **Build & run:** `npm run dev` (Vite dev server), `npm run build` (tsc + vite build), `npm test` (Vitest), `npm run e2e` (Playwright, headless).

*Last updated: 2026-12-01 — keep this stamp current in the same edit that changes content.*
