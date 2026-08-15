> [!CAUTION]
> ⚠️ **This section is for developers only!**

Lite version contains all classes from Premium version so you can use it to make conditions.

> [!NOTE]
> ⚠️ **Project is not available on repository, you MUST add the jar to your project.**

> [!WARNING]
>💡**REMEMBER: There is a [huge list of available conditions](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Entry-&-Exit-Conditions) owners can use to create conditions.\
That should be the first option in case you want them to use your data. If it's something complex,\
you can use the following tutorial to add your own condition.**

# How to hook with WorldGuardMoreFlags
Download lite/premium version and add it to your project.

Plugin API is located at:
```
com.alonsoaliaga.worldguardmoreflags.api.WorldGuardMoreFlagsAPI
```

## Entry/Exit conditions
You can add conditions, however Premium version is required to use these conditions.

Condition class is located at:
```
com.alonsoaliaga.worldguardmoreflags.common.api.Condition
```
**<ins>Creating and registering a condition</ins>** 🪪

**1.** Create a class and extend Condition
```java
public class MyCustomCondition extends Condition {
}
```
**2.** Implement methods and constructor
```java
public class MyCustomCondition extends Condition {
    public MyCustomCondition(String identifier, String successMessage, String failMessage, JavaPlugin javaPlugin) {
        super(identifier, successMessage, failMessage, javaPlugin);
    }
    @Override
    public boolean isAllowed(Player player) {
        return false;
    }
}
```
**3.** Modify the code to work with your plugin.\
Method `isAllowed` is called to check if player meets the condition or not.\
Use your API to check if player meets the conditions for the region.

In the next example we will use our **imaginary "api"** to check if player has at least level 25 in our plugin.

```java
public class MyCustomCondition extends Condition {
    public MyCustomCondition(String identifier, String successMessage, String failMessage, JavaPlugin javaPlugin) {
        super(identifier, successMessage, failMessage, javaPlugin);
    }
    @Override
    public boolean isAllowed(Player player) {
        return MyLevelPluginAPI.getPlayerLevel(player) >= 25;
    }
}
```
**4.** Register the condition using our API.\
Make sure you use your plugin instance when creating the condition.
```java
   String successMessage = "&aYou have required level to enter this region!" //Or get it from your config.
   String failMessage = "&cYou need at least level 25 to enter this region. Come back later!" //Or get it from your config.
   Condition condition = new MyCustomCondition("require-plugin-level-25",successMessage,failMessage,yourPluginInstance);
   WorldGuardMoreFlagsAPI.registerCustomCondition("require-plugin-level-25",condition);
```
**<ins>How to modify a condition you registered?</ins>** 🔁

You have two options:

**1.** You can keep an instance of it and modify inside it.\
**2.** You can register the condition again with the same identifier.\
⠀⠀(If the JavaPlugin instance provided is not the same of the previous, it will fail.)

**<ins>How to use the registered condition?</ins>** 🪽

It's recommended that you allow owners to select the identifier so they can recognize them when using them.

> [!IMPORTANT]
> ⚠️ **Remember that identifiers are lowercased internally so it will detect Custom-Identifier as custom-identifier.**

The new custom identifier must be used in the next format:
```yml
Options:
  Conditions:
    only-experts-in-team: #This is the condition block identifier (Use it for entry/exit flag)
      level-25: #This is the condition identifier (Not used, just to make the config organized)
        Type: CUSTOM #This is required to recognize the custom identifier.
        Custom-identifier: "require-plugin-level-25"
        Default-if-absent: true #If condition is not found, allow entry/exit?
      is-member-team: #This is the condition identifier (Not used, just to make the config organized)
        Type: CUSTOM #This is required to recognize the custom identifier.
        Custom-identifier: "is-member-of-a-team"
        Default-if-absent: true #If condition is not found, allow entry/exit?
```
In the example above one first condition requires level 25 and the second requires the player to be part of a team.

> [!NOTE]
> ⚠️ **The second condition is an imaginary one, you can create it too using the API.**\
> Players are able to combine many conditions as in the example, allowing high customization.