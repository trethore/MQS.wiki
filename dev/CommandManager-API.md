The `CommandManager` allows you to create your own client-side chat commands. These commands can have sub-commands, arguments, and custom tab-completion suggestions, making them feel just like native Minecraft commands.

All commands created with this API are **client-side only**. They are never sent to the server and cannot be seen by other players.

### The Builder Pattern

Creating a command in MQS uses a "builder" pattern. You start by creating a root builder and then chain methods together to define its structure and behavior.

The main functions you'll use are:
*   **`CommandManager.builder('name')`**: Creates the root builder for your command.
*   **`.then(subBuilder)`**: Attaches a sub-command or argument.
*   **`.executes(callback)`**: Defines the action to run when the command is executed.
*   **`.suggests(callback)`**: (For arguments only) Provides tab-completion suggestions.
*   **`CommandManager.register(builder)`**: Registers the final, constructed command.

### Command Structure Methods

#### `CommandManager.builder('commandName')`
This is the starting point for any new command.
*   **`commandName`**: A string for the root name of your command (e.g., 'mycommand').
*   **Returns:** A `CommandBuilder` instance.

#### `.then(otherBuilder)`
This method nests another command builder within the current one, creating a subcommand structure.
*   **`otherBuilder`**: Another `CommandBuilder` instance, typically created with `CommandManager.literal(...)` or `CommandManager.argument(...)`.
*   **Returns:** The original `CommandBuilder`, so you can continue chaining methods.

#### `.executes(callback(context))`
This defines what happens when a user presses Enter on the command.
*   **`callback`**: A function that receives a `context` object as its argument.
*   **`context`**: The `JSCommandContext` object, which gives you access to the command source and any arguments.

### Arguments

To accept arguments, you use `CommandManager.argument()` and chain it with `.then()`.

#### `CommandManager.argument(name, type)`
Creates an argument node.
*   **`name`**: A string for the name of the argument (e.g., 'player'). This is used to retrieve its value from the context.
*   **`type`**: The type of argument. This is specified using the `CommandManager.ArgType` object.

#### `CommandManager.ArgType`
This is a built-in object that holds all valid argument types.

| Type | Description |
|---|---|
| `WORD` | A single word without spaces. |
| `STRING` | A single word, or a quoted string. |
| `GREEDY_STRING` | Consumes the rest of the command input as a single string. |
| `INTEGER` | A 32-bit integer. |
| `LONG` | A 64-bit integer. |
| `FLOAT` | A single-precision floating-point number. |
| `DOUBLE` | A double-precision floating-point number. |
| `BOOLEAN` | `true` or `false`. |

#### The `JSCommandContext` Object
The `context` object passed to your `executes` and `suggests` callbacks is your tool for interacting with the command's state.

*   `context.getSource()`: Returns the `FabricClientCommandSource`, which contains references to the client, player, etc.
*   `context.getArgumentAsString('name')`: Gets a string argument by name.
*   `context.getArgumentAsInt('name')`: Gets an integer argument.
*   (...and so on for `Bool`, `Double`, `Float`, `Long`).

---

### Full Example

Let's create a command `/waypoint` with the following features:
*   `/waypoint set <name> [color]` - Sets a waypoint.
*   `/waypoint list` - Lists all waypoints.

```javascript
// @module(main='WaypointCmd', name='Waypoint Command', version='1.0.0')

// For tab-completion
const COLORS = ['red', 'green', 'blue', 'yellow'];
let waypoints = {};

class WaypointCmd {
    onEnable() {
        const rootBuilder = CommandManager.builder('waypoint');

        // /waypoint set <name>
        const setCommand = CommandManager.literal('set')
            .then(
                CommandManager.argument('name', CommandManager.ArgType.WORD)
                    // The main .executes for `/waypoint set <name>`
                    .executes(ctx => {
                        const name = ctx.getArgumentAsString('name');
                        const pos = ctx.getSource().getPlayer().getBlockPos();
                        waypoints[name] = { pos: pos, color: 'white' };
                        MQSUtils.Chat.addSuccessChatMessage(`Waypoint '${name}' set at ${pos.getX()}, ${pos.getY()}, ${pos.getZ()}`);
                    })
                    // Now, add an optional [color] argument
                    .then(
                        CommandManager.argument('color', CommandManager.ArgType.WORD)
                            .suggests(ctx => COLORS) // Provide tab-completion
                            .executes(ctx => {
                                const name = ctx.getArgumentAsString('name');
                                const color = ctx.getArgumentAsString('color');
                                const pos = ctx.getSource().getPlayer().getBlockPos();
                                waypoints[name] = { pos: pos, color: color };
                                MQSUtils.Chat.addSuccessChatMessage(`Waypoint '${name}' set with color '${color}'!`);
                            })
                    )
            );

        // /waypoint list
        const listCommand = CommandManager.literal('list')
            .executes(ctx => {
                const names = Object.keys(waypoints);
                if (names.length === 0) {
                    MQSUtils.Chat.addInfoChatMessage("No waypoints set.");
                    return;
                }
                MQSUtils.Chat.addInfoChatMessage("--- Waypoints ---");
                names.forEach(name => {
                    const wp = waypoints[name];
                    MQSUtils.Chat.addRawMessage(`- ${name} [${wp.color}] at ${wp.pos.getX()}, ${wp.pos.getY()}, ${wp.pos.getZ()}`);
                });
            });

        // Assemble the command
        rootBuilder.then(setCommand).then(listCommand);

        // Register it!
        CommandManager.register(rootBuilder);
    }

    onDisable() {
        // Unregister the command to clean up
        CommandManager.unregister('waypoint');
        waypoints = {}; // Clear data
    }
}

exportModule(WaypointCmd);
```

### Unregistering Commands

It is crucial to unregister your commands in `onDisable()` to prevent them from persisting after your script is disabled.

*   `CommandManager.unregister('commandName')`: Unregisters a root command and all its sub-commands.
*   `CommandManager.unregisterAll()`: Unregisters all commands owned by the current script.

---

Next, let's learn how to create and manage custom keybinds.

**➡️ Next Step: [[KeybindManager API|KeybindManager-API]]**
