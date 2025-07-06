`MQSUtils` is a global object that provides a collection of utility libraries for common scripting tasks. It helps simplify actions like rendering, sending chat messages, and getting information about the game state, so you don't have to write boilerplate code.

The `MQSUtils` object is structured as a container for other specialized utility objects.

### Accessing Utilities

You access each utility as a property of the main `MQSUtils` object. For example:

```javascript
// To send a chat message:
MQSUtils.Chat.addInfoChatMessage("Hello from MQSUtils!");

// To get the camera's position:
const camPos = MQSUtils.Camera.getCameraPos();
```

---

### Available Utility Libraries

Here is a summary of all the utility objects available under `MQSUtils`.

#### `MQSUtils.Chat`
Provides functions for interacting with the player's chat. Based on `ChatUtils.java`.
*   `addInfoChatMessage(message, [prefix=true])`: Shows a client-side message in chat with neutral formatting.
*   `addSuccessChatMessage(message, [prefix=true])`: Shows a message in green.
*   `addWarnChatMessage(message, [prefix=true])`: Shows a message in gold.
*   `addErrorChatMessage(message, [prefix=true])`: Shows a message in red.
*   `addRawMessage(message)`: Shows a message with no prefix or special coloring.
*   `sendChatMessage(message)`: Sends a message to the server as if the player typed it.
*   `sendChatCommand(command)`: Executes a command (e.g., `/home`).

#### `MQSUtils.Render2D`
Provides functions for drawing simple 2D shapes on the screen. This is typically used inside a render event. Based on `Render2DUtils.java`.
*   `drawRect(context, x, y, width, height, color)`
*   `drawOutline(context, x, y, width, height, lineWidth, color)`
*   `drawRoundedRect(context, x, y, width, height, radius, quality, color)`
*   `drawRoundedOutline(context, x, y, width, height, radius, lineWidth, quality, color)`
*   `drawImage(identifier, x1, y1, x2, y2, rotation, parity, color)`

#### `MQSUtils.TextRender`
Provides functions for drawing text on the screen. It uses a custom font for better readability and scaling. Based on `TextRenderUtils.java`.
*   `drawCustomText(context, text, x, y, color, shadow, scale)`
*   `drawCustomCenteredText(context, text, x, y, color, shadow, scale)`

#### `MQSUtils.Render3D`
Provides functions for drawing simple 3D shapes in the world. This is typically used inside a world render event. Based on `Render3DUtils.java`.
*   `drawLine(context, bufferBuilder, color, x1, y1, z1, x2, y2, z2, width, espMode)`
*   `drawBox(context, bufferBuilder, minX, minY, minZ, maxX, maxY, maxZ, color, espMode)`

#### `MQSUtils.Mc`
A small utility for conveniently getting core Minecraft client instances. Based on `McUtils.java`.
*   `getMc()`: Returns an `Optional<MinecraftClient>`.
*   `getPlayer()`: Returns an `Optional<ClientPlayerEntity>`.
*   `getWorld()`: Returns an `Optional<ClientWorld>`.
*   *(Note: Since you are in JavaScript, you'll need to handle the `Optional` by checking `isPresent()` and then calling `get()`)*

#### `MQSUtils.Camera`
A utility for getting information about the camera's position. Based on `CameraUtils.java`.
*   `getCameraPos()`: Returns the camera's `Vec3d` position.
*   `getCameraBlockPos()`: Returns the camera's `BlockPos`.

#### `MQSUtils.Color`
A utility for color manipulation. Based on `ColorUtils.java`.
*   `getRainbowColor(speed, saturation, brightness)`: Returns an integer color value that cycles through the rainbow.

---

This concludes the overview of the main MQS APIs. The final developer guide page will cover Java Interoperability in more detail.

**➡️ Next Step: [[Java Interoperability|Java-Interoperability]]**