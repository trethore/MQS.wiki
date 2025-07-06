The `HookManager` is the most advanced and powerful API in MQS. It allows you to **intercept and modify the game's own Java method calls** directly from JavaScript. This can be used to change game logic, cancel events before they happen, or react to actions that don't have a corresponding Fabric event.

> **⚠️ WARNING: USE WITH EXTREME CAUTION!**
> The `HookManager` is a low-level tool. Misusing it can **easily crash your game** or cause unexpected behavior.
> *   You are directly modifying the game's code at runtime.
> *   Always unhook everything you hook in your `onDisable()` method.
> *   Test your hooks thoroughly in a test world.
> *   This API is for advanced users who understand the risks.

### The Concept: Method Hooking

Hooking lets you insert your own JavaScript function into the call stack of a Java method. When the game tries to call that Java method, your JavaScript function runs *first*. From there, you have complete control: you can inspect the arguments, change them, prevent the original method from running entirely, or even modify its return value.

### Core Methods

The API is simple, but its usage is complex.

*   **`HookManager.hook(TargetClass, 'methodName', callback)`**: Injects your function into a Java method.
*   **`HookManager.unhook(TargetClass, 'methodName')`**: Removes your hook from a Java method.

#### `HookManager.hook(TargetClass, 'methodName', callback)`

*   **`TargetClass`**: The Java class containing the method you want to hook. You must get this via `importClass()` or a global package reference (e.g., `net.minecraft.client.network.ClientPlayerEntity`).
*   **`'methodName'`** (string): The **Yarn-mapped** name of the method to hook (e.g., `'sendChatMessage'`). MQS handles the remapping to intermediary names automatically.
*   **`callback`** (function): The JavaScript function that will be executed when the method is called. This function has a specific signature, which is explained in detail below.

#### The Hook Callback: `(method, args, chain)`

Your callback function is the heart of the hook. It receives three arguments that give you full control over the method call.

```javascript
function myHookCallback(method, args, chain) {
    // Your logic here...
}
```

*   **`method`**: A Java `Method` object representing the original method being hooked. You will rarely need to interact with this directly.
*   **`args`**: A JavaScript `Array` containing the arguments that were passed to the Java method.
*   **`chain`**: A special function that you call to proceed to the next hook or, if you are the last hook, the original Java method.

#### Controlling the Execution Flow

What you do inside your callback determines the outcome of the method call.

1.  **Observing and Continuing (No Changes):**
    To simply observe a method call without changing anything, inspect the `args` and then call `chain` with the original arguments.

    ```javascript
    function(method, args, chain) {
        println(`Method ${method.getName()} was called with args: ${args}`);
        return chain(...args); // The '...' is important!
    }
    ```

2.  **Modifying Arguments:**
    To change the arguments before the original method runs, modify the `args` array and then pass the modified array to `chain`.

    ```javascript

    function(method, args, chain) {
        // Let's change the first argument to 'modified!'
        args[0] = 'modified!';
        return chain(...args);
    }
    ```

3.  **Canceling the Original Method:**
    To completely prevent the original Java method from being called, **do not call `chain`**. You can simply `return` from your function.

    ```javascript
    function(method, args, chain) {
        println("The original method was cancelled!");
        return; // We don't call chain, so the original method never runs.
    }
    ```

4.  **Overriding the Return Value:**
    If you cancel the original method, you can also provide a new return value. Whatever your hook function returns will become the return value of the original call.

    ```javascript
    // Assume we're hooking a method that returns a boolean
    function(method, args, chain) {
        // Cancel the original call and force it to return 'true'
        return true;
    }
    ```

### Unhooking

It is **absolutely critical** to unhook your methods in `onDisable()` to clean up properly.

*   `HookManager.unhook(TargetClass, 'methodName')`: Removes your script's hook from the specified method.
*   `HookManager.unhookAll()`: A convenient function that removes all hooks owned by the current script. This is the recommended cleanup method.

### Full Example: Chat Message Filter

This script hooks the `sendChatMessage` method to prevent the user from sending messages containing the word "badword".

```javascript
// @module(main='ChatFilter', name='Chat Filter Hook', version='1.0.0')

// Get a reference to the class we want to hook
const ClientPlayerEntity = net.minecraft.client.network.ClientPlayerEntity;

class ChatFilter {
    chatMessageHook = (method, args, chain) => {
        // The first argument to sendChatMessage is the message content.
        let message = args[0];

        if (message.toLowerCase().includes('badword')) {
            MQSUtils.Chat.addErrorChatMessage("You can't say that!");
            // Cancel the original method call by not calling chain()
            return;
        }

        if (message.startsWith('!')) {
            MQSUtils.Chat.addSuccessChatMessage("You sent a special message!");
            message = "✨ " + message.substring(1) + " ✨";
            // Modify the argument before continuing
            args[0] = message;
        }

        // Continue to the original method with potentially modified arguments
        return chain(...args);
    };

    onEnable() {
        MQSUtils.Chat.addInfoChatMessage("Chat filter enabled!");
        HookManager.hook(
            ClientPlayerEntity,
            'sendChatMessage', // Yarn name of the method
            this.chatMessageHook
        );
    }

    onDisable() {
        MQSUtils.Chat.addInfoChatMessage("Chat filter disabled!");
        // Use unhookAll() for easy and safe cleanup.
        HookManager.unhookAll();
    }
}

exportModule(ChatFilter);
```

---

Next, we'll cover the `MQSUtils` library, which provides a set of helpful tools for common tasks.

**➡️ Next Step: [[MQSUtils API|MQSUtils-API]]**
