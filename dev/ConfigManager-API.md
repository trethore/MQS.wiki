The `ConfigManager` provides a simple and persistent key-value storage for your script. Any data you save with it will be automatically written to a dedicated JSON file for your script in the `my-qol-scripts/configs/` folder.

This is the perfect way to store user settings, positions, lists, or any other data that needs to persist between game sessions.

### How It Works

*   **JSON-Based:** All data is stored in a standard JSON format. This means you can store numbers, strings, booleans, arrays, and nested objects.
*   **Automatic Loading:** Your script's configuration is loaded into memory the first time it is enabled or accessed.
*   **Automatic Saving:** The configuration is automatically saved when the game closes. You can also trigger a save manually.

### Core Methods

The `ConfigManager` provides a familiar interface for a key-value store.

*   **`ConfigManager.get(key, [defaultValue])`**: Retrieves a value from the config.
*   **`ConfigManager.set(key, value)`**: Sets or updates a value in the config.
*   **`ConfigManager.has(key)`**: Checks if a key exists in the config.
*   **`ConfigManager.save()`**: Manually saves the config to its file.
*   **`ConfigManager.getAll()`**: Returns the entire configuration as a JavaScript object.

#### `ConfigManager.get(key, [defaultValue])`
Retrieves a value associated with a given key.
*   **`key`** (string): The key of the value to retrieve.
*   **`defaultValue`** (any, optional): If the key does not exist in the config, this value will be returned instead. If not provided, `null` is returned.
*   **Returns**: The stored value, the default value, or `null`.

#### `ConfigManager.set(key, value)`
Creates a new entry or updates an existing one.
*   **`key`** (string): The key for the data you want to save.
*   **`value`** (any): The value to store. This can be any JSON-compatible type (string, number, boolean, array, or object).

#### `ConfigManager.has(key)`
Checks for the existence of a key.
*   **`key`** (string): The key to check.
*   **Returns**: `true` if the key exists, `false` otherwise.

#### `ConfigManager.save()`
Forces the current in-memory configuration to be written to its JSON file on the disk. This is useful if you want to ensure data is saved immediately without waiting for the game to close.

#### `ConfigManager.getAll()`
*   **Returns**: A JavaScript object representing the entire configuration for your script. You can manipulate this object directly, but changes will only be saved when `ConfigManager.save()` is called or the game closes.

---

### Example: A Home Command

This script creates a `/home` command that saves the player's position and a `/sethome` command to update it. This data will persist even after restarting the game.

```javascript
// @module(main='HomeCommand', name='Home Command Script', version='1.0.0')

class HomeCommand {
    onEnable() {
        // Command: /sethome
        const setHomeBuilder = CommandManager.builder('sethome')
            .executes(ctx => {
                const player = ctx.getSource().getPlayer();
                const pos = player.getPos(); // A Vec3d object

                // We can't save the Vec3d object directly, so we store its components.
                const homePosition = {
                    x: pos.getX(),
                    y: pos.getY(),
                    z: pos.getZ(),
                    world: player.getWorld().getRegistryKey().getValue().toString()
                };

                // Use ConfigManager to save the position object
                ConfigManager.set('homePos', homePosition);
                MQSUtils.Chat.addSuccessChatMessage("Home position set!");
            });

        // Command: /home
        const homeBuilder = CommandManager.builder('home')
            .executes(ctx => {
                // Use get() with a default value of null
                const savedPos = ConfigManager.get('homePos', null);

                if (savedPos === null) {
                    MQSUtils.Chat.addErrorChatMessage("Home not set! Use /sethome first.");
                    return;
                }

                // Make sure we're in the right dimension
                const player = ctx.getSource().getPlayer();
                const currentWorld = player.getWorld().getRegistryKey().getValue().toString();
                if (currentWorld !== savedPos.world) {
                    MQSUtils.Chat.addErrorChatMessage(`You can only teleport to your home from the ${savedPos.world} dimension.`);
                    return;
                }

                MQSUtils.Chat.addInfoChatMessage(`Teleporting to home...`);
                // Use the built-in /tp command to teleport
                ctx.getSource().getMinecraftClient().getNetworkHandler().sendChatCommand(`tp @s ${savedPos.x} ${savedPos.y} ${savedPos.z}`);
            });

        CommandManager.register(setHomeBuilder);
        CommandManager.register(homeBuilder);
    }

    onDisable() {
        CommandManager.unregister('sethome');
        CommandManager.unregister('home');
    }
}

exportModule(HomeCommand);
```

---

Next, we'll dive into the most advanced and powerful feature of MQS: the `HookManager`.

**➡️ Next Step: [[HookManager API|HookManager-API]]**
