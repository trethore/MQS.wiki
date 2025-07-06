Welcome to the MQS Scripting Guide! This page will walk you through the process of creating a simple "Hello, World!" script. By the end, you'll understand the fundamental structure of an MQS script and how to make it interact with the game.

### Prerequisites

Before you start, make sure you have:
1.  A good text editor. [Visual Studio Code](https://code.visualstudio.com/) is highly recommended as it has excellent JavaScript support.
2.  Completed the [[Installation Guide|Installation]] and know where your `scripts` folder is.

---

### The Core Concepts

Every MQS script is built on two core concepts: the **`@module` annotation** and the **exported main class**.

#### 1. The `@module` Annotation

This is a special comment at the top of your script file that tells MQS how to load your script. It's not code, but MQS reads it to get metadata.

```javascript
// @module(main='MyScript', name='My Awesome Script', version='1.0.0')
```

*   `main`: The name of the JavaScript class that MQS should use as the entry point for this module. This is **required**.
*   `name`: The human-readable name that will be displayed in the MQS GUI. This is **required**.
*   `version`: The version of your script. This is optional but highly recommended.

A single `.js` file can contain multiple `@module` annotations, each defining a separate, independent script.

#### 2. The Exported Main Class

The class you specified in the `main` parameter must be defined and then "exported" so MQS can find and instantiate it.

This class will contain special lifecycle methods that MQS calls automatically:
*   `onEnable()`: This method is called once when the script is enabled. It's the perfect place to set up event listeners, register commands, or run initial setup code.
*   `onDisable()`: This method is called once when the script is disabled. You should use this to clean up everything you set up in `onEnable()` to prevent memory leaks and unwanted behavior.

---

### Your First Script: Hello, World!

Let's create a script that prints "Hello, World!" to the chat when it's enabled and "Goodbye!" when it's disabled.

#### Step 1: Create the File

1.  Navigate to your `my-qol-scripts/scripts/` folder.
2.  Create a new file named `hello-world.js`.

#### Step 2: Write the Code

Open `hello-world.js` in your text editor and paste the following code:

```javascript
// @module(main='HelloWorld', name='Hello World Script', version='1.0.0')

class HelloWorld {
    /**
     * This method is called when the script is enabled in the MQS menu.
     */
    onEnable() {
        // MQSUtils is a built-in utility library.
        // We use its Chat module to send a message.
        MQSUtils.Chat.addInfoChatMessage("Hello, World!");
    }

    /**
     * This method is called when the script is disabled.
     */
    onDisable() {
        MQSUtils.Chat.addInfoChatMessage("Goodbye!");
    }
}

// This line makes the HelloWorld class available for MQS to load.
exportModule(HelloWorld);
```

#### Step 3: See It in Action

1.  Save the `hello-world.js` file.
2.  Launch Minecraft or, if it's already running, use the **Refresh** button in the `/mqs` GUI.
3.  Open the `/mqs` GUI. You should now see "Hello World Script" in the list.
4.  Enable the script by clicking its toggle.

You should immediately see `[MQS] Hello, World!` appear in your chat. If you disable it, you'll see `[MQS] Goodbye!`.

Congratulations, you've created and run your first MQS script!

---

### A Note on Java Interoperability

MQS gives you direct access to many of Minecraft's and Fabric's classes. You don't always need `importClass()`. For standard game classes, you can often use their full "Yarn" mapped name directly.

For example, to get the `MinecraftClient` instance, you can do this:

```javascript
const mc = net.minecraft.client.MinecraftClient.getInstance();

if (mc && mc.player) {
    MQSUtils.Chat.addSuccessChatMessage("We have a player!");
}
```

We will cover this topic in much more detail in the [[Java Interoperability|Java-Interoperability]] section.

---

Now that you understand the basics, let's explore the scripting environment in more detail.

**➡️ Next Step: [[The Scripting Environment|The-Scripting-Environment]]**
