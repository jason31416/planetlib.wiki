# Basic usages

## Initialization

To use this lib, please add

```java
PlanetLib.initialize(this);
```

to the beginning of your onEnable function (or onLoad if you wish to use it in it).

---

## Optional hooks

if you wish to use the optional features provided in this lib, you may add the corresponding `Required` value in the parameters of the initialize function:

```java
PlanetLib.initialize(this, Required.VAULT);
```

Possible dependencies:

- Required.VAULT: Vault hook for economical operations in the SimplePlayer class (This option will shut the plugin down if vault isn't present)
- Required.NBT: For GUI-related operations/NbtHook usages. (This option doesn't require any external plugin, but will load the NBTAPI on 
initialize)

---

## Wrappers

There are several wrapper classes in this lib to enhance the code structure:

#### SimplePlayer

This is the wrapper class for the Bukkit `OfflinePlayer` class, including several additional functions such as message sending, vault balance fetching/setting (requires vault), and teleporting (for Folia support).

Its `.getPlayer()` function can be used to retrieve the Player object. If the player is offline, it will return `null`.

#### SimpleLocation

This is the wrapper class for the Bukkit `Location` class, but with fixed final coordinate values.

Its `.getBukkitLocation()` can be used to get the Location object, its `getChunkLocation()` can be used to get the SimpleChunkLocation object of the chunk that its in, and its `.getRelative(dx, dy, dz)` function can be used to calculate a SimpleLocation relative to itself.

### SimpleChunkLocation

This is the wrapper class for the Bukkit `Chunk` class, except that it only stores the position of the chunk. It is useful for chunk-based land-claiming plugins and operations that relates to chunk calculations/storages.

### SimpleWorld

This is the wrapper class for the Bukkit `World` class, used in the SimpleLocation and SimpleChunkLocation wrappers.

### SimpleSender

This is the wrapper class for the Bukkit `CommandSender` class.


*All of them have `.equals()` and `.hashCode()` support, and their static `.of()` functions should be used to convert other objects to their type.*

---

## Folia support

The library contains [Folialib](https://github.com/TechnicallyCoded/FoliaLib) for Folia support. Instead of using BukkitRunnables/BukkitTasks, you should use the scheduler provided by the FoliaLib. To do this, you can always use `Planetlib.getScheduler()` to get a scheduler instance and use its functions to register tasks.

Also, teleportation should be replaced with either the `.teleport()` function in the `SimplePlayer` wrapper or the `Planetlib.getScheduler().teleportAsync()` function if you wish to support Folia.

For more information about Folia, you may read the official documentation at [its repository](https://github.com/PaperMC/Folia).

---

## Message system

The message system in Planetlib is handy if you wish to create customizable language files / display complex texts. The system supports the Bukkit color codes (`&` / `§`) and the MiniMessage format.

Every message is represented as a `Message` object in the library. It provides several functionalities:
- `.send()`: send the message (fully formatted) to the chat of a SimplePlayer (or every player in a `Collection<SimplePlayer>`) / the console.
- `.sendActionbar()`: send the message (partially formatted without any event handling) to a player's actionbar.
- `.broadcast()`: send the message (fully formatted) to everyone online.
- `.toString()`: Converts it to a Bukkit-compatible string (with no event handling such as click events).
- `.toFormatted()`: Converts it to a Minimessage string.
- `.add(key, value)`: replace the placeholder `%key%` in the message to `value`.

Messages can be either created by `Message.of(content)` or the MessageLoader.

### MessageLoader

MessageLoader provides a simple interface to load messages from a .yml file.

The message can be fetched from the predefined path in the file. As an example, if we have the following language file:
```yaml
hello:
    world: "message"
```
the path `hello.world` corresponds to the message `"message"`.

A simple example of the message loader would be:

```java
public final class YourPlugin extends JavaPlugin {
    public static MessageLoader messages;

    @Override
    public void onEnable() {
        // Plugin startup logic
        PlanetLib.initialize(this);
        messages=new MessageLoader(new File(getDataFolder(), "lang.yml")); // Load the lang.yml at the plugin directory
    }
    public static Message getMessage(String path, String default){
        return messages.getMessage(path, default); // the getMessage function 
    }
}
```

With this example, you can use the getMessage function to fetch any message in the language file.

---

## Commands

The command system in PlanetLib can help you in handling commands and subcommand in your plugin.

To create a custom command, you must add it in your plugin.yml as usual:
```yaml
commands:
  COMMAND_NAME:
    description: some description
```

Then, you can create a separate class extending the RootCommand class:
```java
public class YourCommand extends RootCommand { // class naming doesn't matter

    public YourCommand(String name) {
        super(name);

        // register sub-commands here
    }

    @Override
    public @Nullable Message execute(ICommandContext context) {
        // Execute logics when directly handing `/yourcommand` with no further arguments
    }
}
```

To add a subcommand to it, you can create a separate class extending the ChildCommand class:
```
public class YourSubCommand extends ChildCommand {
    public YourSubCommand(String name, IParentCommand parent) {
        super(name, parent);
    }

    @Override
    public @Nullable Message execute(ICommandContext context) {
        // Handles the execution of the command
    }

    @Override
    public List<String> tabComplete(ICommandContext context) {
        // Handles the tab-complete of the command
    }
}
```

To register this subcommand, you should create an instance of it at the constructor of its parent command, such as:

```java
public YourCommand(String name) {
    super(name);

    new YourSubCommand("COMMANDNAME", this);
}
```

The above examples are for flat command trees such as `/root subcommand`. If you wish to add a "middle" parent command to the command tree, such as `/root parent subcommand`, you can create another class extending the ParentCommand class:

```java
public class YourParentCommand extends ParentCommand {

    public YourParentCommand(String name, IParentCommand parent) {
        super(name, parent);

        // register its subcommands here
    }

    @Override
    public @Nullable Message executeRaw(ICommandContext context) {
        // Execute logics when directly handing `/yourcommand yourparentcommand` with no further arguments
    }
}
```
You should then register this in the root command or its parent command by creating an instance of it in the parent's constructor. In fact, the command tree can be infinitely extended by adding more and more parent commands in it.

All of the `execute`/`executeRaw` functions should return a Message object or null. If the function doesn't return null, it will then send the message to the sender of the command.

Please note that neither parent nor root commands can have any arguments, since its arguments would be parsed as a subcommand.

### CommandContext

You might notice the `ICommandContext` class in the above examples. It contains information such as the command's arguments and executor.

Some of its commonly used functions:
- `.getPlayer()` gets a SimplePlayer instance of its sender (null if sent by console)
- `.getSender()` gets a SimpleSender instance and you can then send messages to it
- `.getArg(pos)` gets the pos-th argument of the command (or null if it doesn't exist). You may also use the `.getIntArg()`/`.getDoubleArg()`/`.getPlayerArg()` to get arguments of specific types.