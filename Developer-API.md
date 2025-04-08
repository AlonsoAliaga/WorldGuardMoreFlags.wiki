⚠️ **This section is for developers only!**

Lite version contains all classes from Premium version so you can use it to make conditions.

⚠️ **Project is not available on repository, you MUST add the jar to your project.**

💡**REMEMBER: There is a [huge list of available conditions](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Entry-&-Exit-Conditions) owners can use to create conditions.\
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
        return MyLevelPluginAPI.getPlayerLevel(player) > 25;
    }
}
```
**4.** Register the condition using our API.\

```java
   String successMessage = "&aYou have required level to enter this region!" //Or get it from your config.
   String failMessage = "&cYou need at least level 25 to enter this region. Come back later!" //Or get it from your config.
   Condition condition = new MyCustomCondition("require-plugin-level-25",successMessage,failMessage,yourPluginInstance);
   WorldGuardMoreFlagsAPI.registerCustomCondition("require-plugin-level-25",condition);
```



