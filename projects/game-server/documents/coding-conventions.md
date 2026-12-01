# Coding conventions

*Example stub. State the real rules; the agent treats these as law and stops on conflict.*

- **Naming:** `camelCase` variables/functions, `PascalCase` classes, `kebab-case` files.
- **No rules in the server.** Legality, scoring and win conditions are `game-core`. If a ticket needs a new rule, flag it to the PM so it is routed to the `game-core` agent.
- **Trust nothing from clients:** validate message shape and size, and call the engine's `validate` before `apply`. Rate-limit per client. Never broadcast the full state when `view` exists; send each player only their view.
- **Rooms stay thin:** a room handles lifecycle (join, leave, reconnect, dispose) and message routing; logic lives in plain modules that can be tested without a socket.
- **Types:** `strict` TypeScript, no `any`. Import protocol and game types from `game-core`.
- **Errors:** fail loudly at the boundary; never swallow. Send a typed error message to the client, log with room id and player id.
- **Tests:** every behavior change ships with a test; counts reported. Include a test that connects two real clients to a running room and asserts both receive consistent views.
- **Comments:** explain *why*, not *what*.
- **Contracts:** the message protocol, room option names, HTTP endpoints, and the database schema are contracts; changing them is a PM-gated decision.
