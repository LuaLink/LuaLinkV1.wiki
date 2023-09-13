### Lua Utils (`LuaUtils`)

The `LuaUtils` class provides utility functions that can be accessed from Lua scripts using the `utils` global variable.

**Methods:**

1. `instanceOf(object, class)`: Checks if an object is an instance of a specified class.
   - Parameters:
     - `object` (userdata): The object to check.
     - `class` (string): The name of the class to check against.
   - Returns: `true` if the object is an instance of the class; otherwise, `false`.

   **Example:**
   ```lua
   -- Check if 'player' is an instance of 'Player' class
   local result = utils.instanceOf(player, "org.bukkit.entity.Player")
   print(result) -- true or false
   ```

2. `runTask(callback)`: Runs a task synchronously on the Bukkit main thread.
   - Parameters:
     - `callback` (function): The function to execute as the task.
   - Returns: A task object.

   **Example:**
   ```lua
   -- Run a task synchronously
   local task = utils.runTask(function()
       print("Task executed!")
   end)
   ```

3. `runTaskAsynchronously(callback)`: Runs a task asynchronously on a separate thread.
   - Parameters:
     - `callback` (function): The function to execute as the task.
   - Returns: A task object.

   **Example:**
   ```lua
   -- Run a task asynchronously
   local task = utils.runTaskAsynchronously(function()
       print("Task executed asynchronously!")
   end)
   ```

4. `scheduleSyncDelayedTask(callback, delay)`: Schedules a delayed synchronous task.
   - Parameters:
     - `callback` (function): The function to execute as the task.
     - `delay` (number): The delay in ticks before executing the task.
   - Returns: A task object.

   **Example:**
   ```lua
   -- Schedule a delayed synchronous task
   local task = utils.scheduleSyncDelayedTask(function()
       print("Delayed task executed!")
   end, 20)  -- 20 ticks delay (1 second)
   ```

5. `scheduleSyncRepeatingTask(callback, delay, period)`: Schedules a repeating synchronous task.
   - Parameters:
     - `callback` (function): The function to execute as the task.
     - `delay` (number): The initial delay in ticks before the first execution.
     - `period` (number): The time in ticks between consecutive executions.
   - Returns: A task object.

   **Example:**
   ```lua
   -- Schedule a repeating synchronous task
   local task = utils.scheduleSyncRepeatingTask(function()
       print("Repeating task executed!")
   end, 20, 40)  -- Initial delay: 20 ticks (1 second), Period: 40 ticks (2 seconds)
   ```

6. `runTaskLaterAsynchronously(callback, delay)`: Runs a task asynchronously after a delay.
   - Parameters:
     - `callback` (function): The function to execute as the task.
     - `delay` (number): The delay in ticks before executing the task.
   - Returns: A task object.

   **Example:**
   ```lua
   -- Run a task asynchronously after a delay
   local task = utils.runTaskLaterAsynchronously(function()
       print("Delayed asynchronous task executed!")
   end, 40)  -- 40 ticks delay (2 seconds)
   ```

[Jump to Globals Set](#globals-set-in-every-script)

### Lua Import (`LuaImport`)

The `LuaImport` class allows you to import Java classes by name into your Lua scripts using the `import` global function.

**Method:**

1. `import(classname)`: Imports a Java class by name.
   - Parameters:
     - `classname` (string): The fully-qualified name of the Java class to import.
   - Returns: A reference to the imported Java class.

   **Example:**
   ```lua
   -- Import the 'org.bukkit.entity.Player' class
   local Player = import("org.bukkit.entity.Player")
   ```

[Jump to Globals Set](#globals-set-in-every-script)

### Lua Addons (`LuaAddons`)

The `LuaAddons` class provides a way to access LuaLink addons from your Lua scripts using the `addons` global variable.

**Method:**

1. `get(addonName)`: Retrieves an addon by name and returns its functions and tables as a Lua table.
   - Parameters:
     - `addonName` (string): The name of the addon to retrieve.
   - Returns: A Lua table containing the functions and tables provided by the addon.

   **Example:**
   ```lua
   -- Get the 'exampleAddon' and access its functions and tables


   local addon = addons.get("exampleAddon")
   print(addon.someFunction())  -- Call a function from the addon
   ```

[Jump to Globals Set](#globals-set-in-every-script)

### Lua Enum Wrapper (`LuaEnumWrapper`)

The `LuaEnumWrapper` class provides access to various enums as Lua tables for use in your scripts.

**Enums Available:**

1. `Sound`: Provides access to Bukkit's `Sound` enum.
   - Example:
     ```lua
     -- Access a sound from the 'Sound' enum
     local sound = enums.Sound.BLOCK_ANVIL_FALL
     ```

2. `Material`: Provides access to Bukkit's `Material` enum.
   - Example:
     ```lua
     -- Access a material from the 'Material' enum
     local material = enums.Material.DIAMOND_SWORD
     ```

3. `EntityType`: Provides access to Bukkit's `EntityType` enum.
   - Example:
     ```lua
     -- Access an entity type from the 'EntityType' enum
     local entityType = enums.EntityType.PLAYER
     ```

[Jump to Globals Set](#globals-set-in-every-script)

### Lua Script (`LuaScript`)

The `LuaScript` class represents a Lua script that can be executed within your LuaLink plugin. It provides callbacks for `onLoad`, `onEnable`, and `onDisable`, as well as methods for registering commands and event hooks.

**Callbacks:**

1. `onLoad(callback)`: Sets the callback function to be executed when the script is loaded.
   - Parameters:
     - `callback` (function): The function to execute on script load.

   **Example:**
   ```lua
   -- Set the onLoad callback
   script.onLoad(function()
       print("Script loaded!")
   end)
   ```

2. `onEnable(callback)`: Sets the callback function to be executed when the script is enabled.
   - Parameters:
     - `callback` (function): The function to execute on script enablement.

   **Example:**
   ```lua
   -- Set the onEnable callback
   script.onEnable(function()
       print("Script enabled!")
   end)
   ```

3. `onDisable(callback)`: Sets the callback function to be executed when the script is disabled.
   - Parameters:
     - `callback` (function): The function to execute on script disablement.

   **Example:**
   ```lua
   -- Set the onDisable callback
   script.onDisable(function()
       print("Script disabled!")
   end)
   ```

**Commands:**

You can register custom commands in your script using the `registerSimpleCommand` method. This method allows you to define the command's behavior.

- `registerSimpleCommand(callback, metadata)`: Registers a custom command.
  - Parameters:
    - `callback` (function): The function to execute when the command is run.
    - `metadata` (table): Metadata for the command, including `name`, `description`, `usage`, `permission`, and `aliases`.

   **Example:**
   ```lua
   -- Register a custom command
   script.registerSimpleCommand(function(sender, args)
       sender:sendMessage("Command executed with args: " .. table.concat(args, " "))
   end, {
       name = "mycommand",
       description = "Custom command example",
       usage = "/mycommand <args>",
       permission = "myplugin.command.mycommand",
       aliases = {"mc", "customcmd"}
   })
   ```

**Event Hooks:**

You can register event hooks in your script to listen for specific Bukkit events using the `hook` method.

- `hook(eventName, callback)`: Registers an event hook.
  - Parameters:
    - `eventName` (string): The name of the event to hook.
    - `callback` (function): The function to execute when the event occurs.

   **Example:**
   ```lua
   -- Register an event hook
   script.hook("org.bukkit.event.player.PlayerJoinEvent", function(event)
       local player = event:getPlayer()
       player:sendMessage("Welcome to the server, " .. player:getName() .. "!")
   end)
   ```

**Globals Set:**

In your Lua scripts, you have access to the following global variables that are set in every script:

- `script`: Represents the current Lua script.
- `print`: Overrides the default `print` function to log messages to the plugin's logger.
- `utils`: Provides utility functions. [Read more](#lua-utils-luautils)
- `enums`: Provides access to various enums. [Read more](#lua-enum-wrapper-luaenumwrapper)
- `import`: Allows importing Java classes by name. [Read more](#lua-import-luaimport)
- `addons`: Provides access to LuaLink addons. [Read more](#lua-addons-luaaddons)

[Jump to Globals Set](#globals-set-in-every-script)

### Lua Logger (`LuaLogger`)

The `LuaLogger` class allows you to log messages from your Lua scripts.

**Methods:**

1. `info(message)`: Logs an informational message.
   - Parameters:
     - `message` (string): The message to log as information.

   **Example:**
   ```lua
   -- Log an informational message
   logger.info("This is an informational message.")
   ```

2. `warning(message)`: Logs a warning message.
   - Parameters:
     - `message` (string): The message to log as a warning.

   **Example:**
   ```lua
   -- Log a warning message
   logger.warning("This is a warning message.")
   ```

3. `severe(message)`: Logs a severe (error) message.
   - Parameters:
     - `message` (string): The message to log as an error.

   **Example:**
   ```lua
   -- Log a severe message (error)
   logger.severe("This is a severe error message.")
   ```

[Jump to Globals Set](#globals-set-in-every-script)

### Print Override (`PrintOverride`)

The `PrintOverride` class provides an override for the `print` function to log messages to the plugin's logger.

**Method:**

1. `call(message)`: Logs a message to the plugin's logger.
   - Parameters:
     - `message` (string): The message to log.

   **Example:**
   ```lua
   -- Log a message using the overridden 'print' function
   print("This message will be logged using the INFO type.")
   ```

[Jump to Globals Set](#globals-set-in-every-script)

### Lua Command Handler (`LuaCommandHandler`)

The `LuaCommandHandler` class allows you to define custom command handlers for your Lua scripts.

**Methods:**

1. `execute(sender, commandLabel, args)`: Executes the custom command.
   - Parameters:
     - `sender` (object): The command sender (e.g., player or console).
     - `commandLabel` (string): The label used to invoke the command.
     - `args` (table): An array of command arguments.
   - Returns: `true` if the command executed successfully; otherwise, `false`.

2. `tabComplete(sender, alias, args)`: Handles tab completion for the custom command.
   - Parameters:
     - `sender` (object): The command sender (e.g., player or console).
     - `alias` (string): The alias used to invoke the command.
     - `args` (table): An array of command arguments.
   - Returns: A list of tab completion suggestions.

[Jump to Globals Set](#globals-set-in-every-script)
