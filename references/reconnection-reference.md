# Reconnection Reference

Complete reference for Colyseus client reconnection configuration, close codes, and message buffering.

## Reconnection Flow

```
1. Connection lost → room.onDrop(code, reason)
2. SDK auto-retries with exponential backoff
3a. Success → room.onReconnect()  (buffered messages auto-sent)
3b. All retries exhausted → room.onLeave(CloseCode.FAILED_TO_RECONNECT)
```

## Configuration Options

Access via `room.reconnection` after joining a room:

```ts
const room = await client.joinOrCreate("my_room");
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | `boolean` | `true` | Enable/disable auto-reconnection. When `false`, a drop goes directly to `onLeave` |
| `maxRetries` | `number` | `15` | Maximum reconnection attempts before giving up |
| `delay` | `number` | `100` | Initial delay between attempts (ms) |
| `minDelay` | `number` | `100` | Minimum delay between attempts (ms) |
| `maxDelay` | `number` | `5000` | Maximum delay between attempts (ms) |
| `minUptime` | `number` | `5000` | Room must be connected this long (ms) before auto-reconnect kicks in. Prevents reconnect loops on immediate failures |
| `maxEnqueuedMessages` | `number` | `10` | Max messages buffered during disconnect |
| `backoff` | `function` | exponential | Custom backoff function: `(attempt, delay) => nextDelay` |
| `retryCount` | `number` | `0` | Current attempt count (read-only) |
| `isReconnecting` | `boolean` | `false` | Whether currently reconnecting (read-only) |

### Configuration Examples

**Fast-paced game (aggressive reconnection):**
```ts
room.reconnection.maxRetries = 20;
room.reconnection.delay = 50;
room.reconnection.maxDelay = 2000;
room.reconnection.maxEnqueuedMessages = 20;
```

**Turn-based game (patient reconnection):**
```ts
room.reconnection.maxRetries = 30;
room.reconnection.delay = 500;
room.reconnection.maxDelay = 10000;
room.reconnection.maxEnqueuedMessages = 50;
```

**Disable auto-reconnection:**
```ts
room.reconnection.enabled = false;
// Drops go straight to onLeave with the original close code
```

### Custom Backoff Function

```ts
// Linear backoff
room.reconnection.backoff = (attempt, delay) => {
  return delay + (attempt * 500);
};

// Exponential with jitter
room.reconnection.backoff = (attempt, delay) => {
  const exponential = Math.floor(Math.pow(2, attempt) * delay);
  const jitter = Math.random() * 1000;
  return Math.min(exponential + jitter, room.reconnection.maxDelay);
};
```

## Message Buffering

When disconnected, `room.send()` messages are automatically queued:

```ts
room.onDrop(() => {
  // These are buffered, not lost
  room.send("action", { type: "move", x: 100, y: 200 });
  room.send("action", { type: "attack" });
});

room.onReconnect(() => {
  // Buffered messages have been auto-sent in order
});
```

**Limits:**
- Buffer holds up to `maxEnqueuedMessages` (default 10)
- Oldest messages are dropped if buffer overflows
- `room.sendBytes()` messages ARE buffered
- **`room.sendUnreliable()` messages are NOT buffered** — they are silently dropped if disconnected

## Manual Reconnection

For scenarios like page refresh where the automatic reconnection cannot work:

```ts
// Before disconnect — cache the token
const token = room.reconnectionToken;
sessionStorage.setItem("reconnToken", token);

// After page load — try to reconnect
const cachedToken = sessionStorage.getItem("reconnToken");
if (cachedToken) {
  try {
    const newRoom = await client.reconnect(cachedToken);
    // SUCCESS — but this is a completely NEW Room instance
    // All callbacks, onMessage, onDrop, etc. must be re-registered
    setupAllListeners(newRoom);
    sessionStorage.removeItem("reconnToken");
  } catch (e) {
    // Token expired or room disposed
    sessionStorage.removeItem("reconnToken");
    showRejoinUI();
  }
}
```

**Key rules for manual reconnection:**
1. `client.reconnect()` returns a **new** `Room` instance
2. The old room instance is dead — do not use it
3. You must reattach ALL event listeners and callbacks to the new instance
4. The `reconnectionToken` changes with each connection
5. The server must have called `allowReconnection()` for the token to work

## Close Codes Reference

| Code | Constant | Direction | Triggers `onDrop`? | Description |
|------|----------|-----------|-------------------|-------------|
| 1000 | `NORMAL_CLOSURE` | Both | No | Normal WebSocket closure |
| 1001 | `GOING_AWAY` | Client→Server | Yes | Browser/tab closing without consent |
| 1005 | `NO_STATUS_RECEIVED` | Both | Yes | No status in close frame |
| 1006 | `ABNORMAL_CLOSURE` | Both | Yes | Connection lost unexpectedly (most common drop) |
| 4000 | `CONSENTED` | Client→Server | No → `onLeave` | Client called `room.leave()` |
| 4001 | `SERVER_SHUTDOWN` | Server→Client | No → `onLeave` | Server graceful shutdown (production) |
| 4002 | `WITH_ERROR` | Both | No → `onLeave` | Closed due to an error |
| 4003 | `FAILED_TO_RECONNECT` | Client-only | N/A → `onLeave` | All reconnection attempts exhausted |
| 4010 | `MAY_TRY_RECONNECT` | Server→Client | Yes | Dev mode server restart |
| 4011-4999 | Custom | Application | No → `onLeave` | Custom application codes |

### Using Close Codes

```ts
import { CloseCode } from "@colyseus/sdk";

room.onLeave((code, reason) => {
  switch (code) {
    case CloseCode.CONSENTED:
      // Normal leave
      break;
    case CloseCode.FAILED_TO_RECONNECT:
      showError("Connection lost. Please rejoin.");
      break;
    case CloseCode.SERVER_SHUTDOWN:
      showMessage("Server is restarting. Please rejoin shortly.");
      break;
    default:
      console.log("Left with code:", code);
  }
});
```

## Server-Side Requirements

For reconnection to work, the server must call `allowReconnection()`:

```ts
// Server room
async onDrop(client, code) {
  this.state.players.get(client.sessionId).connected = false;
  await this.allowReconnection(client, 30); // 30 second window
}

onReconnect(client) {
  this.state.players.get(client.sessionId).connected = true;
}

onLeave(client) {
  this.state.players.delete(client.sessionId); // truly gone
}
```

If the server doesn't call `allowReconnection()`, the client's reconnection attempts will fail and `onLeave` will fire with `FAILED_TO_RECONNECT`.
