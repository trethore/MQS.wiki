The `EventManager` is your gateway to interacting with the game's flow. It allows you to "listen" for specific events—such as a game tick, a player action, or a rendering pass—and execute your own code when they happen.

MQS provides a unified `EventManager` that can handle both its own custom events and a wide range of built-in **Fabric API events**.

### Core Methods

The `EventManager` API is simple and consists of two main functions:

*   **`EventManager.register(EventType, callback)`**: Subscribes to an event.
*   **`EventManager.unregister(EventType, callback)`**: Unsubscribes from an event.

#### `EventManager.register(EventType, callback)`

This function registers a listener for a specific event.

*   **`EventType`**: The event you want to listen to. This can be one of two things:
    1.  A **MQS Event Class**: A class imported via `importClass()` that extends `net.me.event.Event`.
    2.  A **Fabric Event Object**: A direct reference to a Fabric event, like `net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents.END_CLIENT_TICK`.
*   **`callback(event)`**: A JavaScript function that will be executed when the event occurs. It receives the event object as its first argument.

#### `EventManager.unregister(event, callback)`

This function removes a listener that you previously registered. It's **crucial** to call this in your script's `onDisable()` method for every event you registered in `onEnable()` to prevent memory leaks and errors.

The `unregister` function has three variations:

1.  **`EventManager.unregister(EventType, callback)`**: Unregisters a *specific* callback for an event. The `callback` function must be the exact same function reference you used to register.
2.  **`EventManager.unregister(EventType)`**: Unregisters *all* callbacks for an event that belong to your script.
3.  **`EventManager.unregister()`**: Unregisters *all* callbacks for *all* events that belong to your script. This is a useful catch-all for your `onDisable()` method.

---

### Example 1: Using a Custom MQS Event

This example uses the built-in `StartClientTickEvent` to print a message to the console at the beginning of every client tick.

```javascript
// @module(main='TickListener', name='Tick Listener Script', version='1.0.0')

// Import the specific event class we want to use.
const StartClientTickEvent = importClass('net.me.event.events.tick.StartClientTickEvent');

class TickListener {
    // We store the callback in a property so we can unregister the exact same function instance.
    onTickCallback = (event) => {
        // The 'event' object contains data related to the event.
        // For tick events, we can get the MinecraftClient instance.
        const client = event.getClient();
        if (client.player) {
            println("Client tick started!");
        }
    };

    onEnable() {
        println("Registering tick listener...");
        EventManager.register(StartClientTickEvent, this.onTickCallback);
    }

    onDisable() {
        println("Unregistering tick listener...");
        // It's very important to unregister your listeners!
        EventManager.unregister(StartClientTickEvent, this.onTickCallback);
    }
}

exportModule(TickListener);
```

### Example 2: Using a Fabric API Event

This example uses a Fabric event directly to listen for when the client joins a world. This demonstrates how to work with events that have multi-argument callbacks.

```javascript
// @module(main='JoinListener', name='Join Listener Script', version='1.0.0')

// We don't need to import a class, we access the event object directly.
const ClientPlayConnectionEvents = net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientPlayConnectionEvents;

class JoinListener {
    // Fabric event callbacks often have multiple arguments.
    // MQS will pass them to your JS function in the correct order.
    onJoinCallback = (handler, sender, client) => {
        MQSUtils.Chat.addSuccessChatMessage("Successfully joined a world!");
    };

    onEnable() {
        // The first argument is the event object itself, not a class.
        EventManager.register(ClientPlayConnectionEvents.JOIN, this.onJoinCallback);
    }

    onDisable() {
        EventManager.unregister(ClientPlayConnectionEvents.JOIN, this.onJoinCallback);
    }
}

exportModule(JoinListener);
```

### Available MQS Events

MQS provides a few of its own simple events for common scenarios:

*   `net.me.event.events.tick.StartClientTickEvent`: Fired at the beginning of a client tick.
    *   `event.getClient()`: Returns the `MinecraftClient` instance.
*   `net.me.event.events.tick.EndClientTickEvent`: Fired at the end of a client tick.
    *   `event.getClient()`: Returns the `MinecraftClient` instance.
*   `net.me.event.events.MinecraftClientStopEvent`: Fired just before the game shuts down. Useful for final cleanup.

For most other scenarios, you should use the events provided by the **[Fabric API](https://fabricmc.net/wiki/tutorial:events)**.

---

With events covered, let's look at how to create your own commands.

**➡️ Next Step: [[CommandManager API|CommandManager-API]]**
