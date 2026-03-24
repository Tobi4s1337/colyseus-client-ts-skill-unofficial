# Colyseus Client TypeScript Skill (Unofficial)

An AI agent skill for building TypeScript/JavaScript clients that connect to [Colyseus](https://colyseus.io/) multiplayer servers.

## Install

```sh
npx skills add Tobi4s1337/colyseus-client-ts-skill-unofficial
```

## What it covers

- Client setup and room joining (joinOrCreate, create, join, joinById)
- Type safety (4 tiers from full-stack to shared schemas)
- State sync callbacks (Callbacks.get, listen, onAdd, onRemove, onChange, bindTo)
- Message sending and receiving with type safety
- Reconnection (onDrop, onReconnect, onLeave, manual reconnect, token caching)
- Connection lifecycle and error handling
- Latency measurement and multi-region server selection
- HTTP requests to server API routes
- Debug panel for development

## Reference files

Detailed API references are bundled in `references/`:

- `callbacks-api.md` — Full Callbacks API with all overloads and patterns
- `room-instance-api.md` — Client Room properties, events, and methods
- `reconnection-reference.md` — Config table, close codes, backoff, message buffering

## Disclaimer

This is an unofficial community skill based on the [Colyseus documentation](https://docs.colyseus.io/).
