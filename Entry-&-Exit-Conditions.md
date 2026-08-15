Information in this page applies for the following flags:
- `entry-condition`
- `exit-condition`

# What are conditions for?
These conditions allows owners to filter which players can enter/exit a region.

# What's the difference between condition and condition block?
## Condition
Is the condition that will be checked for the player before entering/exiting a region.\
Identifiers of each condition are NOT important, it's just to allow creating many of them.

> [!IMPORTANT]
> ⚠️ **Remember, you can have many conditions inside a condition block.**

## Condition block
Is the section that contains all conditions inside that will be checked.

> [!NOTE]
> ⚠️ **This is the value you will have to use to set the region flag.**

```yml
Options:
  Conditions:
    exclusive-area-for-experts: #This is the CONDITION BLOCK identifier (Use it for entry/exit flag)
      requires-vip: #This is the condition identifier (Not really important as it's not used)
        Type: HAS_PERMISSION
        Permission: "permission.vip"
        Success-message: ""
        Failed-message: "&cYou require &a[VIP]&c to access this region!"
      requires-level-10: #This is the condition identifier (Not really important as it's not used)
        Type: GREATHER_EQUAL_TAN
        Input: "%player_level%"
        Output: "10"
        Success-message: "&aYou meet all requirements to access this region!"
        Failed-message: "&cYou require &aLevel 10&c or above to access this region!"
```

In the previous example, the condition block is `exclusive-area-for-experts`.\
This means the command to be used will be:
```
/rg flag region-identifier entry-condition exclusive-area-for-experts
```

Once done, to access the region vip permission and level 10 will be required to enter.

**You can combine entry and exit conditions to make cool mechanisms! Posibilities are infinite!**

# Available conditions:
The full list of conditions will be detailed in this section.

> [!IMPORTANT]
> :warning: **Reminder:**\
> All conditions allow `Success-message` and `Failed-message`.\
> `Success-message` Message sent if player passes the condition.\
> `Failed-message` Message sent if player fails the condition.

> [!NOTE]
> _🍀 **It's recommended to set the success message only to the last**_\
> _**condition and set all fail messages in case player fails any of them.**_

This is the full list of conditions available:
## `HAS_PERMISSION`
This condition checks if the player has an specific permission.\
```yml
Options:
  Conditions:
    requires-vip-to-enter: #This is the condition block identifier (Use it for entry/exit flag)
      requires-vip: #This is the condition identifier
        Type: HAS_PERMISSION
        Permission: "permission.vip"
        Success-message: "&aYou have permission to access this region!"
        Failed-message: "&cYou require &a[VIP]&c to access this region!"
```
## `LACKS_PERMISSION`
This condition checks if the player lacks an specific permission.\
(This means the player can only pass the condition if doesn't have the permission)
```yml
Options:
  Conditions:
    only-regular-can-enter: #This is the condition block identifier (Use it for entry/exit flag)
      no-vips: #This is the condition identifier
        Type: LACKS_PERMISSION
        Permission: "permission.vip"
        Success-message: "&aYou can access this region!"
        Failed-message: "&cOnly &7[REGULAR]&c players can access this region!"
```
## `GREATER_THAN`
This condition checks if the parsed input for player is greater (NOT EQUAL) than the output.\
```yml
Options:
  Conditions:
    only-experts: #This is the condition block identifier (Use it for entry/exit flag)
      require-level-10-or-above: #This is the condition identifier
        Type: GREATER_THAN
        Input: "%player_level%" #Supports PlaceholderAPI
        Output: "9"
        Success-message: "&aYou have the level required for this region!"
        Failed-message: "&cYou need at least &aLevel 10&c to access this region!"
```
## `GREATER_EQUAL_THAN`
This condition checks if the parsed input for player is greater or equal than the output.\
```yml
Options:
  Conditions:
    only-experts: #This is the condition block identifier (Use it for entry/exit flag)
      require-level-10-or-above: #This is the condition identifier
        Type: GREATER_EQUAL_THAN
        Input: "%player_level%" #Supports PlaceholderAPI
        Output: "10"
        Success-message: "&aYou have the level required for this region!"
        Failed-message: "&cYou need at least &aLevel 10&c to access this region!"
```
## `LOWER_THAN`
This condition checks if the parsed input for player is lower (NOT EQUAL) than the output.\
```yml
Options:
  Conditions:
    only-newbies: #This is the condition block identifier (Use it for entry/exit flag)
      require-level-5-or-below: #This is the condition identifier
        Type: LOWER_THAN
        Input: "%player_level%" #Supports PlaceholderAPI
        Output: "6"
        Success-message: "&aYou have the level required for this region!"
        Failed-message: "&cYou need at most &aLevel 5&c to access this region!"
```
## `LOWER_EQUAL_THAN`
This condition checks if the parsed input for player is lower or equal than the output.\
```yml
Options:
  Conditions:
    only-newbies: #This is the condition block identifier (Use it for entry/exit flag)
      require-level-5-or-below: #This is the condition identifier
        Type: LOWER_EQUAL_THAN
        Input: "%player_level%" #Supports PlaceholderAPI
        Output: "5"
        Success-message: "&aYou have the level required for this region!"
        Failed-message: "&cYou need at most &aLevel 5&c to access this region!"
```
## `EQUALS`
This condition checks if the parsed input for player is equal than the output.\
```yml
Options:
  Conditions:
    only-pacific: #This is the condition block identifier (Use it for entry/exit flag)
      not-in-combat: #This is the condition identifier
        Type: EQUALS
        Input: "%deluxecombat_in_combat%" #Supports PlaceholderAPI
        Output: "false"
        Success-message: ""
        Failed-message: "&cYou cannot enter this region while in combat!"
```
## `NOT_EQUALS`
This condition checks if the parsed input for player is NOT equal than the output.\
```yml
Options:
  Conditions:
    only-pacific: #This is the condition block identifier (Use it for entry/exit flag)
      not-in-combat: #This is the condition identifier
        Type: NOT_EQUALS
        Input: "%deluxecombat_in_combat%" #Supports PlaceholderAPI
        Output: "true"
        Success-message: ""
        Failed-message: "&cYou cannot enter this region while in combat!"
```
## `CONTAINS`
This condition checks if the parsed input for player contains the specified word.\
```yml
Options:
  Conditions:
    requires-holding-sword: #This is the condition block identifier (Use it for entry/exit flag)
      requires-sword: #This is the condition identifier
        Type: CONTAINS
        Input: "%player_item_in_hand%" #Supports PlaceholderAPI
        Contains: "SWORD"
        Ignore-case: true #Ignore case when checking? Default if not specified: false
        Success-message: ""
        Failed-message: "&cYou need to hold a sword to join this region!"
```
## `NOT_CONTAINS`
This condition checks if the parsed input for player NOT contains the specified word.\
```yml
Options:
  Conditions:
    requires-not-holding-sword: #This is the condition block identifier (Use it for entry/exit flag)
      requires-not-sword: #This is the condition identifier
        Type: NOT_CONTAINS
        Input: "%player_item_in_hand%" #Supports PlaceholderAPI
        Not-contains: "SWORD"
        Ignore-case: true #Ignore case when checking? Default if not specified: false
        Success-message: ""
        Failed-message: "&cYou cannot enter a region while holding a sword!"
```
## `IN_LIST`
This condition checks if the parsed input for player is in the list provided.\
```yml
Options:
  Conditions:
    requires-holding-diamond-tool: #This is the condition block identifier (Use it for entry/exit flag)
      requires-diamond: #This is the condition identifier
        Type: IN_LIST
        Input: "%player_item_in_hand%" #Supports PlaceholderAPI
        List: "DIAMOND_SWORD,DIAMOND_AXE,DIAMOND_PICKAXE,DIAMOND_SHOVEL,DIAMOND_HOE,DIAMOND_SPADE"
        Ignore-case: true #Ignore case when checking? Default if not specified: false
        Success-message: ""
        Failed-message: "&cYou must hold a diamond tool in your hand to enter this region!"
```
## `NOT_IN_LIST`
This condition checks if the parsed input for player is NOT in the list provided.\
```yml
Options:
  Conditions:
    requires-not-holding-iron: #This is the condition block identifier (Use it for entry/exit flag)
      requires-not-iron: #This is the condition identifier
        Type: NOT_IN_LIST
        Input: "%player_item_in_hand%" #Supports PlaceholderAPI
        List: "IRON_SWORD,IRON_AXE,IRON_PICKAXE,IRON_SHOVEL,IRON_HOE,IRON_SPADE"
        Ignore-case: true #Ignore case when checking? Default if not specified: false
        Success-message: ""
        Failed-message: "&cYou cannot hold an iron tool to enter this region!"
```
## `IS_PLAYER_VERSION`
This condition checks if the parsed input for player is in the versions provided.\
Listed-versions option allows some range checks:\
`Number+` All protocols above specified version.\
`-Number` All protocols below specified version.\
`Number-Number` All protocols between specified versions.

💡 **[Check available protocol versions here.](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Protocol_History)**

> [!NOTE]
> ⚠️ **You can use many range conditions using commas like `-57,120-250,422-650,700+`**

```yml
Options:
  Conditions:
    only-1-20-and-above: #This is the condition block identifier (Use it for entry/exit flag)
      requires-1-20: #This is the condition identifier
        Type: IS_PLAYER_VERSION
        Listed-versions: "763+"
        Success-message: ""
        Failed-message: "&cYou need to use 1.20+ to enter this region!"
```
## `IS_NOT_PLAYER_VERSION`
This condition checks if the parsed input for player is NOT in the versions provided.\
Listed-versions option allows some range checks:\
`Number+` All protocols above specified version.\
`-Number` All protocols below specified version.\
`Number-Number` All protocols between specified versions.

💡 **[Check available protocol versions here.](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Protocol_History)**

> [!NOTE]
> ⚠️ **You can use many range conditions using commas like `-57,120-250,422-650,700+`**

```yml
Options:
  Conditions:
    only-1-9-and-above: #This is the condition block identifier (Use it for entry/exit flag)
      deny-1-8: #This is the condition identifier
        Type: IS_NOT_PLAYER_VERSION
        Listed-versions: "-47"
        Success-message: ""
        Failed-message: "&cYou cannot enter this region using 1.8.8 or older!"
```
## `CUSTOM`
This is to allow other plugins to create specific conditions for this plugin.\
The other plugin MUST create the full condition so WorldGuardMoreFlags parse it.

> [!CAUTION]
> ⚠️ **All data from this type is controlled by the other plugin including ranges or bounds checks.**

You might not need this ever, but it's here in case a developer decides to add support.\
Follow intructions from the plugin adding the condition or ask in his support server.

> [!IMPORTANT]
> ⚠️ **The custom identifier is created by other plugin, so if you don't find it, ask the developer of that plugin.**

```yml
Options:
  Conditions:
    custom-condition-1: #This is the condition block identifier (Use it for entry/exit flag)
      condition-from-plugin: #This is the condition identifier
        Type: CUSTOM
        Custom-identifier: "custom-identifier-from-other-plugin"
        Default-if-absent: true #If condition is not found, allow entry/exit?
```