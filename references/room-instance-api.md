# Client Room Instance API Reference

Complete reference for the client-side `Room` object returned by `joinOrCreate()`, `create()`, `join()`, etc.

## Room Properties

| Property | Type | Description |
|----------|------|-------------|
| `room.roomId` | `string` | Unique identifier of the room instance |
| `room.sessionId` | `string` | Your unique session ID in this room |
| `room.name` | `string` | Room name (as defined on server) |
| `room.state` | `Schema` | Current synchronized state object |
| `room.reconnectionToken` | `string` | Token for manual reconnection (cache for page refresh scenarios) |
| `room.reconnection` | `ReconnectionConfig` | Reconnection configuration object |

## Room Events

### `room.onStateChange(callback)`

Fires after every state patch from the server.

```ts
room.onStateChange((state) => {
  console.log("Full state:", state);
});
```

Prefer fine-grained `Callbacks` API (`listen`, `onAdd`, `onRemove`) for production use.

### `room.onMessage(type, callback)`

Receive messages broadcast by the server.

```ts
room.onMessage("powerup", (data) => {
  console.log("Got powerup:", data);
});

room.onMessage("chat", (message: { sender: string; text: string }) => {
  addChatBubble(message.sender, message.text);
});
```

**Parameters:**
- `type`: `string | number` — message type to listen for
- `callback`: `(payload) => void`

### `room.onDrop(callback)`

Fires when the connection is lost unexpectedly. The SDK begins automatic reconnection.

```ts
room.onDrop((code, reason) => {
  console.log("Connection lost:", code, reason);
  showReconnectingOverlay();
});
```

**Parameters:**
- `callback`: `(code: number, reason?: string) => void`

### `room.onReconnect(callback)`

Fires when automatic reconnection succeeds.

```ts
room.onReconnect(() => {
  console.log("Reconnected!");
  hideReconnectingOverlay();
});
```

### `room.onLeave(callback)`

Fires when the client permanently leaves the room (by choice or failed reconnection).

```ts
import { CloseCode } from "@colyseus/sdk";

room.onLeave((code, reason) => {
  if (code === CloseCode.FAILED_TO_RECONNECT) {
    showError("Connection lost permanently");
  } else if (code === CloseCode.CONSENTED) {
    console.log("Left by choice");
  }
  cleanupAndReturnToMenu();
});
```

### `room.onError(callback)`

Fires on room-level errors.

```ts
room.onError((code, message) => {
  console.error("Room error:", code, "-", message);
});
```

## Room Methods

### `room.send(type, payload?)`

Send a message to the server. Encoded with MsgPack.

```ts
room.send("move", { x: 10, y: 20 });
room.send("chat", "Hello!");
room.send(0, { action: "jump" }); // number type
```

**During disconnect:** Messages are buffered (up to `maxEnqueuedMessages`) and sent on reconnection.

### `room.sendBytes(type, bytes)`

Send raw bytes to the server.

```ts
room.sendBytes("binary", new Uint8Array([0x01, 0x02, 0x03]));
```

### `room.leave(consented?)`

Leave the room.

```ts
room.leave();        // Consented leave — CloseCode.CONSENTED (4000)
room.leave(false);   // Simulate unexpected disconnect — triggers onDrop + reconnection
```

### `room.ping(callback)`

Measure round-trip latency during an active connection.

```ts
room.ping((latency) => {
  document.getElementById("ping").textContent = `${latency}ms`;
});
```

### `room.removeAllListeners()`

Remove all event listeners (`onMessage`, `onStateChange`, `onDrop`, etc.).

```ts
room.removeAllListeners();
```

## Client Methods

### `client.getLatency(options?)`

Measure latency to the server before joining a room.

```ts
const latency = await client.getLatency();
const avgLatency = await client.getLatency({ pingCount: 5 });
```

### `client.getAvailableRooms(roomName)`

List available rooms for browsing.

```ts
const rooms = await client.getAvailableRooms("battle");
rooms.forEach((room) => {
  console.log(room.roomId, room.metadata, room.clients, room.maxClients);
});
```

### `Client.selectByLatency(urls)`

Static method. Create a client connected to the lowest-latency server.

```ts
const client = await Client.selectByLatency([
  "https://us-east.gameserver.com",
  "https://eu-west.gameserver.com",
  "https://asia.gameserver.com",
]);
```

### `client.reconnect(reconnectionToken)`

Manually reconnect to a room using a cached token.

```ts
try {
  const newRoom = await client.reconnect(cachedToken);
  // IMPORTANT: This is a NEW Room instance — reattach all callbacks
  setupCallbacks(newRoom);
} catch (e) {
  console.error("Manual reconnection failed");
}
```

### `client.http`

HTTP client for calling server API routes.

```ts
const data = await client.http.get("/profile/123");
const result = await client.http.post("/profile/123", { body: { name: "New" } });
await client.http.put("/profile/123", { body: { name: "Updated" } });
await client.http.delete("/profile/123");
await client.http.patch("/profile/123", { body: { name: "Patched" } });
```

Auth token is sent automatically with each request.
