The `KeybindManager` API allows you to register custom keybinds that can trigger actions in your scripts. These keybinds are automatically saved per-script and can be configured by users in the "Keybinds" screen of the MQS menu.

### Core Methods

Like the `EventManager`, the `KeybindManager` API is straightforward and consists of two main functions:

*   **`KeybindManager.register(...)`**: Creates and registers a new keybind.
*   **`KeybindManager.unregister('name')`**: Removes a keybind.

#### `KeybindManager.register(name, defaultKey, callback, [isRepeatable], [debounceMs])`

This function registers a new keybind linked to your script.

*   **`name`** (string): The name of the keybind as it will appear in the GUI (e.g., "Toggle Sprint"). **This is required.**
*   **`defaultKey`** (integer): The default [GLFW Key Code](https://www.glfw.org/docs/latest/group__keys.html) for this keybind. Users can change this later. To leave a keybind unbound by default, use `-1`. **This is required.**
*   **`callback`** (function): The JavaScript function that will be executed when the key is pressed. **This is required.**
*   **`isRepeatable`** (boolean, optional, default: `false`): If `true`, the `callback` function will be fired continuously every tick while the key is held down. If `false`, it only fires once on the initial press.
*   **`debounceMs`** (integer, optional, default: `100`): The cooldown in milliseconds after a key is released before it can be pressed again. This prevents accidental double-presses.

#### `KeybindManager.unregister('name')`

This function removes a keybind that you previously registered. You **must** call this in your script's `onDisable()` method to ensure your keybinds are properly cleaned up.

*   **`name`** (string): The name of the keybind you want to unregister. This must match the name you used to register it.

You can also call `KeybindManager.unregister()` with no arguments to unregister all keybinds owned by the current script.

---

### Example: A Simple Toggle Keybind

This script registers a keybind that toggles a boolean flag and prints its status to the chat.

```javascript
// @module(main='ToggleKeybind', name='Toggle Keybind Script', version='1.0.0')

// We'll use the 'G' key as our default.
// You can find key codes here: https://www.glfw.org/docs/latest/group__keys.html
// Or by searching for "GLFW Key Codes".
const KEY_G = 71;

class ToggleKeybind {
    isToggled = false;

    toggleAction = () => {
        this.isToggled = !this.isToggled;
        const status = this.isToggled ? "§aON" : "§cOFF";
        MQSUtils.Chat.addInfoChatMessage(`My feature is now ${status}`);
    };

    onEnable() {
        // Register the keybind.
        // It's not repeatable, so the action only fires once per press.
        KeybindManager.register(
            'Toggle My Feature', // Name displayed in the GUI
            KEY_G,               // Default key
            this.toggleAction    // Function to call
        );
    }

    onDisable() {
        // IMPORTANT: Always unregister your keybinds!
        KeybindManager.unregister('Toggle My Feature');
    }
}

exportModule(ToggleKeybind);
```

### How to Find Key Codes

The `defaultKey` parameter requires a numerical **GLFW key code**. You can find a complete list on the [official GLFW documentation website](https://www.glfw.org/docs/latest/group__keys.html).

Here are some common key codes:

| Key | Code | | Key | Code |
|---|---|---|---|---|
| A - Z | 65 - 90 | | `SPACE` | 32 |
| 0 - 9 | 48 - 57 | | `ENTER` | 257 |
| F1 - F12 | 290 - 301 | | `SHIFT` | 340 |
| `ESCAPE` | 256 | | `CONTROL` | 341 |
| Mouse Button 1 (Left) | 0 | | Mouse Button 2 (Right) | 1 |
| Mouse Button 3 (Middle) | 2 | | Mouse Button 4 (Side) | 3 |

---

Next, we'll cover how to save data and settings for your script.

**➡️ Next Step: [[ConfigManager API|ConfigManager-API]]**