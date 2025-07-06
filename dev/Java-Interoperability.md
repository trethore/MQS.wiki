One of the most powerful features of MQS is its deep integration with Java. This allows your JavaScript code to directly create, interact with, and even extend Minecraft's own Java classes. This page covers the three core functions that make this possible: `importClass`, `wrap`, and `extendMapped`.

### Understanding the Environment

*   **Yarn Mappings:** Minecraft's code is obfuscated. The developer community maintains **Yarn mappings** to give classes, methods, and fields meaningful names (e.g., `net.minecraft.client.MinecraftClient`). MQS is built on these mappings. **You should always use Yarn names** when interacting with Java classes, and MQS will handle the conversion to the actual runtime names for you.
*   **Global Packages:** As mentioned in [[The Scripting Environment]], top-level packages like `net.minecraft` are globally available. This means you can often access classes directly without `importClass`.

---

### `importClass('className')`

This is your gateway to accessing Java classes that are not part of the default global packages, or when you want a more explicit reference.

*   **Functionality:** It takes the fully-qualified Yarn name of a class and returns a JavaScript object that represents that Java class.
*   **What you can do with it:**
    *   Call `new` on it to create new instances (e.g., `new MyClass()`).
    *   Access its static methods and fields.

**Example:**
```javascript
// Import the Vec3d class
const Vec3d = importClass('net.minecraft.util.math.Vec3d');

// Create a new instance (call its constructor)
const myVector = new Vec3d(10, 20, 30);

// Access a static field
const zeroVector = Vec3d.ZERO;

println(`My vector's X is: ${myVector.getX()}`);
println(`The zero vector is: ${zeroVector}`);
```

---

### `wrap(javaObject)`

When you receive an object from a Java source (like an event callback or a method's return value), it's a "raw" Java object. The `wrap` function converts this raw object into a smart JavaScript proxy that understands Yarn mappings.

*   **Functionality:** Takes a raw Java object and returns a JavaScript proxy.
*   **Why use it?** The wrapped proxy allows you to call methods and access fields using their Yarn names, which is much more convenient and reliable than using obfuscated runtime names.

**Example:**
Let's say a hypothetical event gives you a raw `itemStack` object.

```javascript
// Assume `rawItemStack` is a raw Java object from an event.
const wrappedStack = wrap(rawItemStack);

// Now you can use Yarn names to interact with it.
// MQS automatically maps 'getName' to its runtime equivalent.
const itemName = wrappedStack.getName().getString();

// You can also access fields. The '$' suffix ensures you are
// accessing a field, not a method with the same name.
const count = wrappedStack.count$;

println(`Item: ${itemName}, Count: ${count}`);
```
> **Note:** MQS often wraps return values for you automatically, but `wrap()` is there for cases where you receive a raw object.

---

### `extendMapped({...})`

This is the most advanced interoperability tool. It allows you to create a new JavaScript class that **extends a Java class**, letting you override its methods with your own JavaScript logic.

#### Configuration Object

The `extendMapped` function takes a single configuration object with the following properties:

*   **`extends`**: The Java class you want to extend. This must be a reference obtained from `importClass` or a global package.
*   **`implements`**: (Optional) An array of Java interfaces your new class should implement.
*   **`overrides`**: An object containing the methods you want to override. The keys are the Yarn method names (as strings), and the values are your JavaScript functions.
*   **`addons`**: (Optional) An object for adding new, JavaScript-only properties and methods to your class instances.

#### Special Keywords in an Instance

When you are inside an overridden method, you have access to special keywords via `this`:

*   **`this._super`**: An object that allows you to call the original, non-overridden Java methods of the parent class.
*   **`this.instance`**: A *wrapped* proxy of the underlying Java instance. Use this to call other methods on the object using Yarn names.
*   **`this._self`**: The *raw*, unwrapped Java instance.

#### Example: Creating a Custom `Item`

This example creates a brand-new item that, when used, prints a message to chat.

```javascript
// @module(main='CustomItemScript', name='Custom Item', version='1.0.0')

// 1. Get references to the Java classes we will extend and use.
const Item = net.minecraft.item.Item;
const ItemGroup = net.minecraft.item.ItemGroup;
const World = net.minecraft.world.World;
const PlayerEntity = net.minecraft.entity.player.PlayerEntity;
const Hand = net.minecraft.util.Hand;
const TypedActionResult = net.minecraft.util.TypedActionResult;

// 2. Define our new class using extendMapped
const MyCustomItem = extendMapped({
    // We are extending the base Item class
    extends: Item,

    // Define the methods we want to override
    overrides: {
        // We override the 'use' method.
        // Its signature in Java is: use(World, PlayerEntity, Hand)
        'use': function(world, player, hand) {
            if (!world.isClient()) {
                // On the logical server, do nothing.
                return TypedActionResult.pass(player.getStackInHand(hand));
            }

            // On the client, print a message!
            MQSUtils.Chat.addSuccessChatMessage("You used the custom item!");

            // Call the original Java method using this._super
            // This ensures default behavior still runs if needed.
            return this._super.use(world, player, hand);
        }
    },

    // Add a new JS-only method
    addons: {
        'myJsMethod': function() {
            println("This is a method that only exists in JavaScript!");
        }
    }
});


class CustomItemScript {
    onEnable() {
        // 3. Create an instance of our new item class.
        // We pass constructor arguments just like any other class.
        // The Item constructor takes Item.Settings.
        const itemSettings = new Item.Settings().group(ItemGroup.MISC);
        const myItemInstance = new MyCustomItem(itemSettings);

        // You would typically register this item with the game here.
        // (Item registration is a complex topic beyond this example).

        // You can call your addon method
        myItemInstance.myJsMethod();
    }

    onDisable() {
        // Cleanup logic here
    }
}

exportModule(CustomItemScript);
```

This powerful feature allows for deep customization of game mechanics directly from your scripts.

---

This concludes the core developer documentation. The next section will provide concrete examples and recipes.

**➡️ Next Step: [[Examples & Recipes|Examples-and-Recipes]]**