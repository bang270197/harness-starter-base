# Architecture — overview

*Example stub. Describe how the server is actually built; the owning agent reads this first.*

- **Shape:** a Colyseus server. One generic `GameRoom` wraps any `game-core` `GameDefinition`; the room options choose which game (`gameId`) and its config. Adding a genre means registering a definition, not writing a new room.
- **Authoritative:** the server owns the state. On a client `action` message: `validate` → `apply` → send each player their own `view(state, playerId)`. Clients never send state, only intent. Reject and log invalid actions; never trust the client.
- **Real-time games:** a fixed-rate tick (default 20 Hz) calls `step(state, dtMs)`. Turn-based games have no tick loop.
- **Solo and bots:** a room can be created in `solo` mode (one human, bots fill the rest, server-hosted) or `multi`. Empty seats can be filled by `bot(...)` when the room is configured to.
- **Rooms:** matchmaking by `gameId` and player count; private rooms by room code; reconnect window of 30 s (`allowReconnection`); idle rooms are disposed.
- **Messages:** names and shapes come from `game-core/src/protocol.ts`; the server imports them, never redefines them.
- **Data:** none required for a first version (rooms are in memory). When accounts, saved progress or leaderboards arrive, add PostgreSQL with **forward-only versioned migrations**; schema is a contract.
- **Config:** `PORT`, `DATABASE_URL` (when used), `TICK_RATE`; documented in `.env.example`; never commit secrets. `GET /health` returns 200 for smoke checks.
- **Hosting note:** the server holds long-lived WebSocket connections, so it needs a host that runs a persistent process (Fly.io, Railway, a VPS), not a serverless function.
- **Build & run:** `npm run build` (tsc), `npm test` (Vitest), `npm start` (server on `:2567`).

*Last updated: 2026-12-01 — keep this stamp current in the same edit that changes content.*
