# State Sync Callbacks API Reference

Complete reference for the `Callbacks` API used to listen for state changes on the client.

## Getting the Callbacks Handler

```ts
import { Callbacks } from "@colyseus/sdk";

const room = await client.joinOrCreate("my_room");
const $ = Callbacks.get(room);
```

You can use any variable name — `$`, `callbacks`, `cb`, etc.

## Schema Instance Callbacks

### `$.listen(property, callback)`

Listen for changes to a top-level state property.

```ts
const unbind = $.listen("currentTurn", (currentValue, previousValue) => {
  console.log("Turn changed:", previousValue, "->", currentValue);
});

// Stop listening
unbind();
```

**Parameters:**
- `property`: `string` — name of the `@type()`-decorated field on the root state
- `callback`: `(currentValue, previousValue) => void`

**Returns:** `() => void` — call to remove the listener

### `$.listen(instance, property, callback)`

Listen for changes to a property on a specific Schema instance (typically used inside `onAdd`).

```ts
$.onAdd("players", (player, sessionId) => {
  $.listen(player, "hp", (currentHp, previousHp) => {
    updateHealthBar(sessionId, currentHp);
  });

  $.listen(player, "x", (x) => {
    moveSprite(sessionId, x, player.y);
  });
});
```

**Parameters:**
- `instance`: Schema instance (e.g., a Player object from `onAdd`)
- `property`: `string` — field name on that instance
- `callback`: `(currentValue, previousValue) => void`

**Returns:** `() => void`

### `$.onChange(instance, callback)`

Fires when any direct `@type()` property of the instance changes. Does NOT cascade to nested Schema children.

```ts
$.onAdd("entities", (entity, id) => {
  $.onChange(entity, () => {
    // Some property on `entity` changed — entity already has the new values
    refreshVisuals(entity);
  });
});
```

**Parameters:**
- `instance`: Schema instance
- `callback`: `() => void` — called after changes are applied

**Returns:** `() => void`

**Important:** Only fires for direct property changes on the instance. If `entity.position.x` changes, `onChange(entity, ...)` does NOT fire. Use `listen(entity.position, "x", ...)` for nested changes.

### `$.bindTo(instance, targetObject, properties?)`

Automatically sync `@type()` property values from a Schema instance to a target object (e.g., a game engine sprite).

```ts
$.onAdd("players", (player, sessionId) => {
  const sprite = PIXI.Sprite.from("player");
  $.bindTo(player, sprite); // sprite.x, sprite.y auto-update

  // Optional: limit which properties to bind
  $.bindTo(player, sprite, ["x", "y"]); // only sync x and y
});
```

**Parameters:**
- `instance`: Schema instance
- `targetObject`: any object — properties are assigned directly
- `properties`: `string[]` (optional) — limit which fields to sync. Default: all `@type()` fields

**Returns:** `() => void`

**Availability:** TypeScript/JavaScript and C# SDKs only (not yet in Lua, Haxe, Godot).

## Collection Callbacks (MapSchema / ArraySchema)

### `$.onAdd(property, callback)`

Called when a new item is added to a collection. Also fires **immediately for existing items** when first registered (useful for late-joining clients).

```ts
$.onAdd("players", (player, sessionId) => {
  // Create visual representation
  const sprite = createSprite(sessionId);

  // Register nested listeners inside onAdd
  $.listen(player, "x", (x) => { sprite.x = x; });
  $.listen(player, "y", (y) => { sprite.y = y; });
  $.listen(player, "hp", (hp) => updateHealthBar(sprite, hp));
});
```

**Parameters:**
- `property`: `string` — name of the collection field on state (e.g., `"players"`)
- `callback`: `(item, key) => void`
  - For `MapSchema`: `key` is the string key
  - For `ArraySchema`: `key` is the numeric index

**Returns:** `() => void`

**Key behavior:** `onAdd` fires immediately for all items already in the collection when the callback is registered. This means late-joining clients automatically get callbacks for existing entities.

### `$.onRemove(property, callback)`

Called when an item is removed from a collection.

```ts
$.onRemove("players", (player, sessionId) => {
  // Destroy visual representation — critical for avoiding memory leaks
  destroySprite(sessionId);
});
```

**Parameters:**
- `property`: `string` — name of the collection field
- `callback`: `(item, key) => void`

**Returns:** `() => void`

**Important:** Always clean up game objects (sprites, DOM nodes, event listeners) in `onRemove` to prevent memory leaks.

## Room-Level State Event

### `room.onStateChange(callback)`

Fires after every state patch is applied. Gives you the full state object.

```ts
room.onStateChange((state) => {
  console.log("State updated:", state);
});
```

**When to use:** Only for debugging or simple cases. For production games, use fine-grained callbacks (`listen`, `onAdd`, `onRemove`) because they're more efficient and targeted.

## Patterns and Best Practices

### Standard pattern: nested listeners inside onAdd

```ts
const $ = Callbacks.get(room);

// Top-level property
$.listen("phase", (phase) => updatePhaseUI(phase));

// Collection with nested listeners
$.onAdd("players", (player, sessionId) => {
  const sprite = createPlayerSprite(sessionId);

  // Nested property changes
  $.listen(player, "x", (x) => { sprite.x = x; });
  $.listen(player, "y", (y) => { sprite.y = y; });
  $.listen(player, "health", (hp) => updateHealthBar(sprite, hp));
  $.listen(player, "connected", (connected) => {
    sprite.alpha = connected ? 1 : 0.5;
  });
});

$.onRemove("players", (player, sessionId) => {
  destroyPlayerSprite(sessionId);
});
```

### Unbinding all callbacks for an entity

```ts
const unbinders: (() => void)[] = [];

$.onAdd("entities", (entity, id) => {
  unbinders.push(
    $.listen(entity, "x", (x) => { /* ... */ }),
    $.listen(entity, "y", (y) => { /* ... */ }),
  );
});

// Later: clean up all
unbinders.forEach((unbind) => unbind());
```

### Avoiding common issues

1. **Don't register `listen` outside `onAdd`** for collection items — you won't catch new items
2. **Don't rely on `onChange` for nested changes** — it only fires for direct properties
3. **Always implement `onRemove`** to destroy game objects
4. **`onAdd` fires for existing items** — no need to separately iterate the collection after registering
