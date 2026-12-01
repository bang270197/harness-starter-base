# game-server — multiplayer game server (example stub)

Hosts live game rooms. It is **authoritative**: clients send intended actions, the server validates and applies them with the `game-core` engine, then broadcasts what each player is allowed to see. It contains no game rules of its own.

- **Stack:** Node 20 · TypeScript · Colyseus · Vitest · (PostgreSQL, added when accounts/leaderboards are needed)
- **Owned by:** the `game-server` sub-agent (`../../management/agents/game-server.md`)
- **Its law:** [`documents/`](documents/)
- **Depends on:** `../game-core` (rules and message protocol)

The PM never edits this folder directly; it delegates to the `game-server` agent with a ticket as the spec.
