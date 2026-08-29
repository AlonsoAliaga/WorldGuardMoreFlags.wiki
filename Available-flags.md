This plugin adds new useful flags to be used by server owners.\
Some of them are good for lobbies, spawns, events or even minigames!

This is the list of available flags:
## `action-on-sneak` 🧎🏻‍♂️‍➡️
Run actions when player sneaks.

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

If not specified, it will be sent as message to the player.

For multiple actions, join them using semicolons `;`.

**Usage:** `/rg flag region-identifier action-on-sneak [MESSAGE]&6You sneaked in this region. You will be send to spawn!;[CONSOLE]spawn %username%`
## `action-on-release-sneak` 🚶🏻‍♂️‍➡️
Run actions when player stops sneaking.

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

If not specified, it will be sent as message to the player.

For multiple actions, join them using semicolons `;`.

**Usage:** `/rg flag region-identifier action-on-release-sneak [MESSAGE]&6You released sneak in this region. You will be send to spawn!;[CONSOLE]spawn %username%`
## `teleport-on-sneak` 🧎🏻‍♂️‍➡️
Teleports the player to desired location when the player sneaks.

**Input:**
`here` Selects current player location.\
`x,y,z,yaw?,pitch?` Selects target location.

**Usage:** `/rg flag region-identifier teleport-on-sneak here`
## `teleport-on-release-sneak` 🚶🏻‍♂️‍➡️
Teleports the player to desired location when the player stops sneaking.

**Input:**
`here` Selects current player location.\
`x,y,z,yaw?,pitch?` Selects target location.

**Usage:** `/rg flag region-identifier teleport-on-release-sneak here`
## `teleport-on-jump` 🤾🏻 (Paper only)
Teleports the player to desired location when the player jumps.

> [!WARNING]
> ⛔ **Available only using latest versions of Paper.**

**Input:**
`here` Selects current player location.\
`x,y,z,yaw?,pitch?` Selects target location.

**Usage:** `/rg flag region-identifier teleport-on-jump here`
## `allow-block-place` 🔲
Allows players place only specified materials or receive a message.\
You can add many conditions, however only the first message of all conditions\
will be sent to the player if match is not found.

> [!IMPORTANT]
> ⛔ **This will override any `deny-block-place` flag if present.**

**Format:**\
`material,material2,material3=ErrorMessage`

**Allowed conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.

**Usage:** `/rg flag region-identifier allow-block-place OBSIDIAN,endsWith:WOOL=&cYou cannot place this block here.`
## `deny-block-place` 🔲
Prevents players from breaking specified materials and receive a message.

> [!WARNING]
> ⛔ **This is overriden by `allow-block-place` flag if present.**

**Format:**\
`material,material2,material3=ErrorMessage`

**Allowed conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.

**To add more than one condition use semicolons `;`!**

**Usage:** `/rg flag region-identifier deny-block-place OBSIDIAN,endsWith:WOOL=&cYou cannot break obsidian or wool here.`\
## `allow-block-break` 🔳
Allows players place only specified materials or receive a message.\
You can add many conditions, however only the first message of all conditions\
will be sent to the player if match is not found.

> [!IMPORTANT]
> ⛔ **This will override any `deny-block-break` flag if present.**

**Format:**\
`material,material2,material3=ErrorMessage`

**Allowed conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.

**Usage:** `/rg flag region-identifier allow-block-break OBSIDIAN,endsWith:WOOL=&cYou cannot break this block here.`
## `deny-block-break` 🔳
Prevents players from breaking specified materials and receive a message.

> [!WARNING]
> ⛔ **This is overriden by `allow-block-break` flag if present.**

**Format:**\
`material,material2,material3=ErrorMessage`

**Allowed conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.

**To add more than one condition use semicolons `;`!**

**Usage:** `/rg flag region-identifier deny-block-break OBSIDIAN,endsWith:WOOL=&cYou cannot break obsidian or wool here.`\
## `disable-chat` ✉️
Disables player from sending messages.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-chat &cYou cannot send messages here.`
## `villager-trade` 💎
Disables trade with villagers and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

This options disables:
- Right clicking villagers
- Opening merchant inventories (Cancels opening)
- Clicking merchant inventories (Closes inventory)

**Usage:** `/rg flag region-identifier villager-trade &cYou are not allowed to trade with villagers here.`

# Upcoming flags in future updates!
> [!WARNING]
> :warning: **THESE FLAGS ARE NOT AVAILABLE YET.**

This is the list of upcoming flags to be added in future updates.\
The list might be modified, some might be removed or new can be added.

## `custom-chat-format` 🪪
Gives chat a custom format. This might be overriden by other plugins.\
**AlonsoChat should support this correclty. Report issues in our Discord.**

**Format:**\
`&6[EVENT] &e%username%&f: &7%message%`

**Input:**\
Input must contain these two placeholders.\
`%username%` Replaced by player name.\
`%message%` Replaced by player message.

**Usage:** `/rg flag region-identifier custom-chat-format &6[EVENT] &e%username%&f: &7%message%`
## `mob-fire-on-day` 🧟
Prevents certain mobs from burning because of daylight.

**This flag cancel damage, adds fire protection effect and set fire ticks to zero for affected entities.**\
Only affects entities that burns on daylight. List is on config.yml file.

**Input:**
`Integer` Amount of ticks to for the fire protection effect. Recommended 40 (2 seconds).

**Usage:** `/rg flag region-identifier mob-fire-on-day 40`
## `mob-target` 🎯
Prevents mobs from targeting entities including players.

**Input**
`ALLOW` Entity behaves normally.
`DENY` Entities cannot target entities.

**Usage:** `/rg flag region-identifier mob-target deny`
## `mob-target-until-attacked` 🎯
Prevents mobs from targeting entities including players unless player has damaged the entity first.

**Input**
`ALLOW` Entity behaves normally.
`DENY` Entities cannot target entities.

**Usage:** `/rg flag region-identifier mob-target-until-attacked deny`
## `disable-fishing` 🎣
Prevents player from fishing and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-fishing &cYou cannot fish here.`
## `disable-damage-cause` 🚩
Prevents player from receiving damage of specified damage cause and sends message to player.

**Format:**\
`DAMAGE_CAUSE_1,DAMAGE_CAUSE_2=Message`

**Input:**\
`DAMAGE_CAUSE` Damage cause to disable. [Full list of DamageCause here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html).\
`Message` Message to be sent to the player when damage is cancelled.\
Supports `-e` to not send any message.

**To add more than one condition use semicolons `;`!**

**Usage:** `/rg flag region-identifier disable-damage-cause FALL,DROWNING=&cYou cannot receive this kind of damage!`
## `disable-bow` 🏹
Prevents player from shooting arrows using bows and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-bow &cYou cannot use bows here.`
## `disable-crafting` ⚒️
Prevents player from crafting items and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-crafting &cYou cannot craft items in this place.`
## `teleport-on-death` ⛑️
Teleports the player to desired location when the player dies.

**This flag force player's respawn and teleports it to the desired location.**

**Input:**
`here` Selects current player location.\
`x,y,z,yaw?,pitch?` Selects target location.

> [!WARNING]
> :warning: **Respawn is delayed due to minecraft behavior, teleportation is not instant, it takes some ticks.**

**Usage:** `/rg flag region-identifier teleport-on-death here`
## `action-on-death` ✝️
Run actions when player dies.

**Actions:**\
Allows [all available actions from this list](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F).\
Includes one additional action available for this flag:\
`[RESPAWN]` This allows forcing player's respawn (Takes at least a tick).\
`[REMOVE_DROPS]` Removes the drops directly from the event using `PlayerDeathEvent#getDrops().clear();`\
`[KEEP_INVENTORY]` Set keep inventory rule for the event using `PlayerDeathEvent#setKeepInventory(true);` Can be ignored by other plugins.\
`[KEEP_EXPERIENCE]` Removes the drops directly from the event using `PlayerDeathEvent#setKeepLevel(true);` Can be ignored by other plugins.\

> [!WARNING]
> :warning: **If [RESPAWN] is present, all actions will be executed after player respawns. (Probably, after some ticks)**\
> :warning: **If you want to execute an action before player respawns add `[PRE_RESPAWN]` before the action.**

For multiple actions, join them using semicolons `;`.

**Usage:** `/rg flag region-identifier action-on-death [RESPAWN];[MESSAGE]&6You just died in this region.`
## `disable-enderpearl-throw` 🟢
Prevents player from throwing enderpearls and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-enderpearl-throw &cYou cannot throw ender pearls here.`
## `disable-enderpearl-teleport-from` 🟢
Prevents player from teleporting using ender pearls from current region and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-enderpearl-teleport-from &cYou cannot quit this region using ender pearls.`
## `disable-enderpearl-teleport-to` 🟢
Prevents player from teleporting using ender pearls to current region and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-enderpearl-teleport-to &cYou cannot enter this region using ender pearls.`
## `clear-chat-on-entry` 📄
Clears player chat when entering a region.

> [!WARNING]
> ⛔ **This will generate specified amount of lines with random colors (empty content) to prevent some mods to group them like** `Empty line [x25]`

**Input:**\
Amount of lines to be sent to the player.

**Usage:** `/rg flag region-identifier clear-chat-on-entry 25`
## `disable-consume` 🍎
Prevents player from eating certain materials and send a message.

**Format:**\
`MaterialCondition1,Material2=Message`

**Input:**\
`MaterialCondition` Material to be blocked, there are some conditions too.\
`Message` Message to send if a match is found.

**Material conditions:**\
`Material` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with a word.\
`endssWith:word` Check if material ends with a word.\
`ALL` Blocks all materials.

**To add more than one condition use semicolons `;`!**

**Example:** `POTION,endsWith:GOLDEN_APPLE=&cYou cannot buffs here!;ALL=&cYou cannot eat anything here.`

**Usage:** `/rg flag region-identifier disable-consume POTION,endsWith:GOLDEN_APPLE=&cYou cannot buffs here!`
## `disable-sprint` 🏃🏻‍➡️
Prevents player from sprinting and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-sprint &cYou cannot sprint here.`
## `disable-jump` 🤸🏻 (Paper only)
Prevents player from jumping and sends a message to player.

> [!WARNING]
> ⛔ **Available only using latest versions of Paper.**

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-jump &cYou cannot jump in this region.`
## `auto-fly` 🪽
Auto enable fly for players, supports also by permission, set flying state and messages.

**Input:**\
Format: `permission;flying;Enabled message;Disable message`\
`permission` Permission required. Supports `null` and `none` for no permission.\
`flying` Should player enabled flying state too? Start flying without double jump?\
`Enabled message` Message to be sent when fly is enabled. Supports `-e` for no message.\
`Disable message` Message to be sent when fly is disabled. Supports `-e` for no message.\

**Usage:** `/rg flag region-identifier auto-fly null;true;&aFly has been enabled!;&cFly has been disabled. Be careful!`
## `knockback` 🤾🏻‍♂️
Controls players' knockback when damaged (and probably by other causes).

`ALLOW` Knockback works as intended.\
`DENY` Removes player knockback.

**Usage:** `/rg flag region-identifier knockback deny`
## `keep-moving` 🏃🏻‍➡️🏃🏻
Performs action if player doesn't move in a second.

**Format:**\
`WarningSeconds;Message before actions;IgnoreAxisY?;Actions joined by semicolons`

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

**Input:**\
`WarningSeconds` Amount of seconds before stopping is forbidden.\
`Warning Message` Message to be sent each second. Supports `-e` for no message.\
`IgnoreAxisY?` Optional. If false, player is required to move in 3 axis. Default: true\
`Actions joined by semicolons` Actions to be executed.

**Usage:** `/rg flag region-identifier keep-moving 3;&eKeep moving or your will receive damage. Starts in &b{TIME} seconds&e!;[DAMAGE]2;[MESSAGE]&c&lKeep moving or you will receive damage!`
## `force-crawl` 🏊🏻
Force player to crawl and sends a message.

> [!WARNING]
> ⛔ **Requires [GSit](www.spigotmc.org/resources/62325/) plugin to work. Without it, it will NOT work.**

**Input:**\
`Message` Message sent when player start crawling. Supports `-e` for no message.

**Usage:** `/rg flag region-identifier force-crawl &eYou started crawling in this region!`
## `damage-multiplier` ⚔️
Multiplies damage checking the cause.

**Format:**\
`DamageCause1,DamageCause2=MultiplierValue`

**Input:**\
`DamageCause` Damage cause to be multiplied. [Full list of Damage Causes here.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)\
`MultiplierValue` Double. Multiplier value for the received damage.

You can also use `ALL` as DamageCause to multiply all damages.

**To add more than one condition use semicolons `;`!**

Following example will multiply damage from projectiles and fire by 2.0 and the rest by 1.5 only.\
**Usage:** `/rg flag region-identifier damage-multiplier PROJECTILE,FIRE=2;ALL=1.5`
## `jump-multiplier` 🤾🏻 (Paper only)
Multiplies the jump force when player jumps.

> [!WARNING]
> ⛔ **Available only using latest versions of Paper.**\
> ⛔ **Do not use with `knockback` flag or it will bug.**

**Input:**\
`Double` The amount to multiply the force.

**Usage:** `/rg flag region-identifier jump-multiplier 1.5`
## `size-multiplier` 💪🏻
Increases size of the player with the new attribute called SCALE and sends message.

> [!WARNING]
> ⛔ **Available only using latest versions of Spigot/Paper. Requires at least 1.20.5 or newer!**

**Format:**\
`SizeValue;IncreaseMessage;DecreaseMessage`

**Input:**\
`SizeValue` Double. The new player size in the region.\
`IncreaseMessage` Message to be sent when player increases. Supports -e for no message.\
`DecreaseMessage` Message to be sent when player size return to normal. Supports -e for no message.

**Usage:** `/rg flag region-identifier size-multiplier 2.5;&aYou are bigger now!;&cYou are normal size now.`
## `disable-held-slot-change` 🫲🏻
Prevents player from changing held slot from hot bar and sends a message to player.

> [!CAUTION]
> ⛔ **THIS FLAG DOES NOT PREVENT PLAYERS FROM CHANGING ITEM BY USING THE MOUSE OR DROPPING.**

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-held-slot-change &cYou cannot change held slot here.`
## `damage-activator` 💢
Execute some actions when player receives an spefic damage cause.

**Format:**\
`mindamage=MinDamage;causes=DamageCauses?;Action1;Action2;etc`

**Input:**\
`MinDamage` Minimum damage to active the actions.\
`DamageCauses?` Optional. Add all damage causes you want. [Full list here.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)\
`Actions` All actions that will be executed.

**Actions:**\
Supports [all available actions listed here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F) except `[DAMAGE]`.\
Includes two additional actions available for this flag:\
`[CANCEL_EVENT]` Cancels the event (including the damage).\
`[SET_DAMAGE]amount` Sets the damage dealt in the event.

**Usage:** `/rg flag region-identifier damage-activator mindamage=0.5;causes=FALL;[CANCEL_EVENT];[TELEPORT]here;[MESSAGE]&cYou failed! Try again.`
## `disable-shield` 🛡️ (BETA - Might have bugs)
Prevents player from using shield to block attacks and sends a message to player.

> [!WARNING]
> ⛔ **Available only using latest versions of Minecraft. Not available for 1.11.1 and older.**

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-shield &cYou cannot use shields in this region.`
## `disable-totem` 🚑
Prevents player from using totems to resurrect and sends a message to player.

> [!WARNING]
> ⛔ **Available only using latest versions of Minecraft. Not availabe for 1.10.x and older.**

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-totem &cYou cannot use totems in this region.`
## `disable-exp-gain` 🟡
Prevents player from gaining experience and sends a message to player.

> [!WARNING]
> ⛔ **Players might still gain exp if plugins force setting player experience.**

> [!IMPORTANT]
> ⛔ **This only affects experience obtained naturally from mining ores, using furnaces, etc..**

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-exp-gain &cYou cannot gain experience in this region.`
## `disable-armor-equip` 🥼🧥
Prevents player from equipping armor and sends a message to player.

> [!WARNING]
> ⛔ **Players might still be able to bypass this check using bugs or other plugins.**

**Format:**\
`ArmorType,Material=Message`

**Input:**\
`ArmorType` Can be HELMET, CHESTPLATE, LEGGINGS, BOOTS or ALL (to affect all slots).\
`Material` Can be any material. [Full list here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)\
`Message` Message that will be sent to player. Supports `-e` to not send any message.

**To add more than one condition use semicolons `;`!**

**Usage:** `/rg flag region-identifier disable-armor-equip CHESPLATE=&cYou cannot equip chestplates here;ALL=&cYou cannot equip armor here.`
## `disable-armor-unequip` 🧥
Prevents player from unequipping armor and sends a message to player.

> [!WARNING]
> ⛔ **Players might still be able to bypass this check using bugs or other plugins.**

**Format:**\
`ArmorType,Material=Message`

**Input:**\
`ArmorType` Can be HELMET, CHESTPLATE, LEGGINGS, BOOTS or ALL (to affect all slots).\
`Material` Can be any material. [Full list here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)\
`Message` Message that will be sent to player. Supports `-e` to not send any message.

**To add more than one condition use semicolons `;`!**

**Usage:** `/rg flag region-identifier disable-armor-unequip CHESPLATE=&cYou cannot unequip chestplates here;ALL=&cYou cannot unequip armor here.`
## `void-action` 🕳️
Execute some actions when player receives damage from void. (Useful for void teleport or similar)

> [!WARNING]
> ⛔ **This flag must be added to `__global__` region.**\
> ❓ **Why? Because player will not receive VOID damage unless it is 64 blocks below lowest buildable area and no regions can be placed there.**\
> ➕ Additionally, this way it affects the whole world void.

**Format:**\
`Action1;Action2;Action3;etc`

**Input:**\
`Action` All actions that will be executed joined with semicolons `;`.

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

**Usage:** `/rg flag region-identifier void-action [CANCEL_EVENT];[TELEPORT]here;[MESSAGE]&aBoom! You are in spawn again.`
## `disable-bed` 🛏️
Prevents player from right clicking bed and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-bed &cYou cannot use beds in this region.`
## `natural-exp-multiplier` 🟢
Multiplies experience obtained by players obtained naturally.

> [!IMPORTANT]
> ⛔ **This only affects experience obtained naturally from mining ores, using furnaces, etc..**

**Format:**\
`Permission1=Multiplier;Permission2=Multiplier;default=Multiplier`

**Input:**\
`Permission` Permission required to get specific multiplier. If `default` no permission is required.\
`Multiplier` Multiplier to apply if player has the permission.\

**Usage:** `/rg flag region-identifier natural-exp-multiplier permission.mvp=2.5;permission.vip=2;default=1.2`
## `custom-death-message` ☠️
Set custom death message if player dies in a region.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier custom-death-message &c☠️ Player %username% died but how?`
## `disable-crop-trample` 🌱
Prevents player from trampling (destroying soil/farmland blocks) and sends a message to player.

**Input:**\
Message to be sent to the player.\
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-crop-trample &cYou cannot destroy crops here.`
## `action-repeater` 🔁
Execute actions every X seconds

> [!NOTE]
> **When specifying a new `delay` interval, following actions will have the specified interval.**

**Format:**\
`delay=time;Action1;Action2;Action3;etc`

**Input:**\
`delay` The amount of seconds between group of actions.\
`Action` All actions that will be executed joined with semicolons `;`.

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

**Usage #1:** `/rg flag region-identifier action-repeater delay=1;[POTION_EFFECT]BLINDNESS,40,0;delay=5;[DAMAGE]2`\
_Example above applies blindness effect every second and damages one heart every 5 seconds. (This is per player)_

**Usage #2:** `/rg flag region-identifier action-repeater delay=5;[HEAL]2;delay=20;[SWAP_HANDS]`\
_Example above heals one heart every 5 seconds and swap items in hands every 20 seconds. (This is per player)_
## `respawn-location` 🏴‍☠️
Sets respawn location when a player dies inside a region.

> [!NOTE]
> **This can be modified by other plugins.**

**Format:**\
`Location`

**Input:**\
`Location` The target location for respawn. Supports `here`.

**Usage:** `/rg flag region-identifier respawn-location here`
## `keep-inventory` 🎾
Sets keep inventory rule when a player dies inside a region.

> [!NOTE]
> ⚠️ **This can be modified by other plugins.**\
> ⛔ **Setting deny will not disable the rule.**

**Usage:** `/rg flag region-identifier keep-inventory allow`
## `keep-experience` 🎾
Sets keep experience rule when a player dies inside a region.

> [!NOTE]
> ⚠️ **This can be modified by other plugins.**\
> ⛔ **Setting deny will not disable the rule.**

**Usage:** `/rg flag region-identifier keep-experience allow`
## `item-durability` ⚒️
Modifies used durability when using a tool.

**Format:**\
`MaterialCondition1,MaterialCondition2=multiplier`

**Input:**\
`multiplier` The amount to multiply the damage taken by the tool. Set to zero to prevent damage.

**Material conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with a word.\
`endssWith:word` Check if material ends with a word.\
`ALL` Affects the rest of materials that doesn't match the previous conditions.

**Usage:** `/rg flag region-identifier item-durability DIAMOND_AXE,IRON_AXE=0;endsWith:_PICKAXE=1;ALL=5`
## `disable-offhand-swap` 🪓
Prevents player from swapping items in hands and sends a message to player.

> [!WARNING]
> ⛔ **This flag only prevents swaping items pressing F key. Doesn't prevent changing items using mouse.**

**Input:**\
Message to be sent to the player.
Supports `-e` to not send any message.

**Usage:** `/rg flag region-identifier disable-offhand-swap &cSwapping items here is not allowed!`
## `exp-bottle-multiplier` 🧪
Multiplies thrown experience from bottles thrown inside the region.

> [!CAUTION]
> ⛔ **If experience is not used to repair armor, player will receive the experience.**\
> ⛔ **If experience is important in your server or players can withdraw exp in bottles, DO NOT USE!**\
> ❌ **As they could potencially withdraw and multiply the experience by repeating the action!**

> [!IMPORTANT]
> ⚠️ **Useful to make regions in which exp bottles repairs armor with mending faster.**

**Format:**\
`Multiplier`

**Input**\
`Multiplier` Value to multiply the thrown experience from bottle.

**Usage:** `/rg flag region-identifier exp-bottle-multiplier 2.5`\
_The example above multiplies experience dropped by experience bottle by x2.5 inside region._
## `disable-regeneration` 🖤
Disable specific (or all) type of regenerations in a region.\
Useful to simulate the regeneration mechanic from UHC games.

> [!WARNING]
> ⛔ **This flag does not disable health gained by other plugins.**

> [!CAUTION]
> ⚠️ **Some regain health reasons are available for players so they will never be checked.**

**Format:**\
`RegainReason1;RegainReason2;RegainReason3;etc`

**Input**\
`RegainReason` The regain reason to disable, [check full list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityRegainHealthEvent.RegainReason.html). Supports `ALL`.

**Usage #1:** `/rg flag region-identifier disable-regeneration ALL`\
_The example above disables all type of health regeneration for players._

**Usage #2:** `/rg flag region-identifier disable-regeneration REGEN;SATIATED;EATING`\
_The example above disables almost all types of regeneration except potions and effects (like UHC, you need to eat a gapple)._
## `life-steal` 🩸
Executes life steal when a player damages an entity.

> [!CAUTION]
> ⛔ **The `[LIFE_STEAL]` action is mandatory to run the other actions. If not present, all action will be ignored.**

> [!WARNING]
> ⛔ **Actions are executed only when life steal is not in cooldown and takes effect.**

**Format:**\
`Action1;Action2;Action3;etc`

**Input:**\
`Action` All actions that will be executed joined with semicolons `;`.

**Actions:**\
Supports [all available actions listed here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F) however is not recommended to use `[DAMAGE]`.
Includes two additional actions available for this flag:\
`[CANCEL_EVENT]` Cancels the event (life steal will still have effect).\
`[SET_DAMAGE]amount` Sets the damage dealt in the event (doesn't affect stolen health).

**Life Steal flag:** Converts part of the damage into healing.\
`[LIFE_STEAL]percentage,cooldown,stoleMessage,cooldownMessage,readyMessage,useOriginalDamage?`\
`percentage` Percentage of damage convert into healing. **Min:** 1 **Max:** 100\
`cooldown` Cooldown before life steal is ready again. **Recommended:** 10\
`stoleMessage` Message for player when life steal is success.\
`cooldownMessage` Message for player when life steal is not ready.\
`readyMessage` Message for player when life steal is ready.\
`useOriginalDamage?` Should life steal be based on original damage or after `damage-multiplier` if present.

**Usage:** `/rg flag region-identifier life-steal [LIFE_STEAL]20.0,5,&aYou stole &c{STOLEN} ❤&a from {TARGET}!,&cLife steal is in cooldown for &b{TIME}s&c!,&aLife steal is ready!;[PLAY_SOUND]DRINK|ENTITY_GENERIC_DRINK,1f,1f`
## `disable-friendly-fire` 🔥
Prevents damaging/taking damage between players using the same equipment.

> [!CAUTION]
> ⛔ **This option only works when using the same colored leather equipment.**\
> ⛔ **This check is done before all other damage modifiers.**

> [!IMPORTANT]
> ✅ **Recommended to use together with `disable-armor-unequip` flag.**

> [!NOTE]
> 💻 **To make it easy for you, we have made [a command to easily obtain/give the equipment](Commands#worldguardmoreflags-givearmor)!**

**Format:**\
`ArmorPart` Armor part to check. Available: `HELMET`,`CHESTPLATE`,`LEGGINGS` and `BOOTS`.

**Usage:** `/rg flag region-identifier disable-friendly-fire HELMET`\
_The example above will check if players use the **same color in HELMET**._
## `whitelist-death-drops` 🍏
When a player dies and items are dropped, it removes the items that don't match whitelisted conditions.

> [!WARNING]
> ⛔ **This flag overrides `blacklist-death-drops`.**

> [!NOTE]
> ⚠️ **Depending on the event priority, other plugins might modify the list after the flag.**

**Format:**\
`Conditon1;Conditon2;Conditon3;etc`

**Input:**\
`Conditon` Condition to whitelist an item material joined by semicolons `;`.

**Allowed conditions:**\
`MATERIAL` The [material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) itself.\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.

**Usage:** `/rg flag region-identifier whitelist-death-drops startsWith:NETHERITE_;ENCHANTED_GOLDEN_APPLE;TOTEM;TOTEM_OF_UNDYING`\
_The example above prevents all items EXCEPT **netherite items**, **enchanted golden apples** and **totems** from being droped on the floor._
## `blacklist-death-drops` 🍎
When a player dies and items are dropped, it removes the items that match blacklisted conditions.

> [!WARNING]
> ⛔ **This flag is overriden `whitelist-death-drops` if present.**

> [!NOTE]
> ⚠️ **Depending on the event priority, other plugins might modify the list after the flag.**

**Format:**\
`Conditon1;Conditon2;Conditon3;etc`

**Input:**\
`Conditon` Condition to blacklist an item material joined by semicolons `;`.

**Allowed conditions:**\
`MATERIAL` The [material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) itself.\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.

**Usage:** `/rg flag region-identifier blacklist-death-drops startsWith:LEATHER_;endsWith:GOLDEN_APPLE;TOTEM;TOTEM_OF_UNDYING`\
_The example above prevents all **leather items**, **enchanted golden apples**, **golden apples** and **totems** from being droped on the floor._
## `whitelist-item-drops` 🍏
Allows players to drop items that match the material conditions. 

> [!CAUTION]
> ⛔ **This flag overrides `blacklist-item-drops` flag.**

> [!WARNING]
> ⚠️ **Make sure you use the correct material available for your server version.**\
> ⚠️ **Might conflict with other drop flags.**

> [!IMPORTANT]
> ✅ **This is processed at the end of the event priority, so it should respect other plugins cancelling drop event.**\
> 🔰 **The delay applies for all items or material conditions specified.**

**Format:**\
`MaterialCondition1;MaterialCondition2;etc`\
`MaterialCondition1;MaterialCondition2;etc=ForbiddenMessage`

**Material conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.\
`ALL` Applies as global condition making the delay affect to all materials dropped.

**Input**\
`ForbiddenMessage` This is optional, it's the message to be sent to player if material is not whitelisted.

**Usage:** `/rg flag region-identifier whitelist-item-drops BOWL;BOTTLE=&cYou can only drop empty bowls and bottles!`\
The example above allows player to drop only empty bowls and bottles.
## `blacklist-item-drops` 🍎
Prevents players from dropping items that match the material conditions. 

> [!CAUTION]
> ⛔ **This flag is overridden `blacklist-item-drops` flag.**

> [!WARNING]
> ⚠️ **Make sure you use the correct material available for your server version.**\
> ⚠️ **Might conflict with other drop flags.**

> [!IMPORTANT]
> ✅ **This is processed at the end of the event priority, so it should respect other plugins cancelling drop event.**\
> 🔰 **The delay applies for all items or material conditions specified.**

**Format:**\
`MaterialCondition1;MaterialCondition2;etc`\
`MaterialCondition1;MaterialCondition2;etc=ForbiddenMessage`

**Material conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.\
`ALL` Applies as global condition making the delay affect to all materials dropped.

**Input**\
`ForbiddenMessage` This is optional, it's the message to be sent to player if material is blacklisted.

**Usage:** `/rg flag region-identifier blacklist-item-drops endsWith:_HELMET;endsWith:_CHESTPLATE;endsWith:_LEGGINGS;endsWith:_BOOTS=&cYou cannot drop armor here!`\
The example above prevents player from dropping any part of armor.
## `action-on-consume` 🍪
Executes actions when consuming an item that meets the conditions.

> [!IMPORTANT]
> ✅ **Make sure you test the behavior of your configuration before using in production.**\
> 🔰 **More than one group of Material=Action can be used using `;|;` between them.**

> [!WARNING]
> ⚠️ **Make sure you use the correct material available for your server version.**

**Format:**\
`MaterialCondition1;MaterialCondition2;etc=Action1;Action2;etc`

**Material conditions:**\
`MATERIAL` The material itself. [Full list of materials here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).\
`startsWith:word` Check if material starts with the specified word.\
`endsWith:word` Check if material ends with the specified word.\
`ALL` Applies as global condition in case material doesn't match previous conditions.

**Actions:**\
Supports [all available actions listed here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F).\
Includes two additional actions available for this flag:\
`[CANCEL_EVENT]` Cancels the interact event.\
`[SET_MATERIAL_COOLDOWN]material,seconds` Set cooldown for material to specified seconds. Supports `CURRENT` for current consumed material.

**Usage:** `/rg flag region-identifier action-on-consume endsWith:GOLDEN_APPLE=[PUSH_ENTITIES]3,2,2,true;[MESSAGE]&6Enemies were thrown back!;[PLAY_SOUND]EXPLODE|ENTITY_GENERIC_EXPLODE,1,1`\
_The example above will push players back in a radius of 3 when player eats an (enchanted)golden apple._
## `action-on-item-interact` 🍜
Executes actions when interacting with a material that meets the conditions.

> [!CAUTION]
> ⛔ **Cancelled interact event is ignored, it still runs the logic for this flag.**

> [!IMPORTANT]
> ✅ **Make sure you test the behavior of your configuration before using in production.**\
> 🔰 **You can add more groups using `;|;` between them.**

**Format:**\
`[InteractType]MaterialCondition1;MaterialCondition2,etc=Action1;Action2;etc`

**Input:**\
`[InteractType]` Can be `[LEFT]`, `[RIGHT]` or `[ANY]`. If not specified, `[RIGHT]` will be used.\
`MaterialCondition` Material condition to check. Supports `startsWith:`, `endsWith:` and `MATERIAL`.\
`Action` Action to execute when interacting with the itemstack.

**Actions:**\
Supports [all available actions listed here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F).\
Includes five additional actions available for this flag:\
`[CANCEL_EVENT]` Cancels the interact event.\
`[SET_MATERIAL_COOLDOWN]material,seconds` Set cooldown for material to specified seconds. Supports `CURRENT` for current interacted material.\
`[SET_MATERIAL]material` Changes interacted item to the target material. This **replaces** the item in main hand or offhand.\
`[DAMAGE_ITEM]damageToTake` Damages the interacted item with specified damage. Supports `%` at the end to damage based on max durability.\
`[REDUCE_AMOUNT]amountToReduce` Reduces the interacted item amount in the specified value. If result is zero, item is removed.

**Usage:** `/rg flag region-identifier action-on-item-interact MUSHROOM_SOUP;MUSHROOM_STEW=[CANCEL_EVENT];[SET_MATERIAL]BOWL;[HEAL]4`\
_The example above will heal player when right clicking a mushroom soup and will convert the item to an empty bowl._
## `drop-item-remover` 🗑️
When an item is dropped (if not cancelled), it prevents players from picking it up again and removes it after specified seconds.

> [!CAUTION]
> ⛔ **Test this flag before using in production server.**
> ⛔ **Dropped items cannot be picked up by players anymore, they will be lost.**

> [!IMPORTANT]
> ⚠️ **This flag makes the item unavailable to be picked up by players.**
> ⚠️ **Items can still be collected by hoppers or similar.**

**Format:**\
`delay=time;MaterialCondition1;MaterialCondition2;etc`

**Input**\
`time` Time in seconds before the item is removed.\
`MaterialCondition` The material condition to match. Supports `ALL`.

**Usage:** `/rg flag region-identifier drop-item-remover delay=2;BOWL;MUSHROOM_SOUP;MUSHROOM_STEW;BOTTLE`\
_The example above will remove bowls, mushroom soups and bottles after 2 seconds._
## `action-on-jump` 🦘 (Paper only)
Run actions when player jumps.

> [!WARNING]
> ⛔ **Available only using latest versions of Paper.**

> [!CAUTION]
> ⚠️ **This is overriden by `disable-jump` and `teleport-on-jump`.**\
> ⚠️ **Do not use those flags when using this flag as this will not work.**

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)\
Includes one additional actions available for this flag:\
`[CANCEL_EVENT]` Cancels the event.

For multiple actions, join them using semicolons `;`.

**Usage:** `/rg flag region-identifier action-on-jump [CANCEL_EVENT];[MESSAGE]&c&lYou cannot jump here!`
## `switch-on-projectile` 🚶🏻‍➡️🔛🚶🏻
When launching an allowed projectile, switches places with hit player.

> [!CAUTION]
> ⛔ **Flag does NOT prevent players from launching the projectile if in cooldown.**

> [!IMPORTANT]
> ⚠️ **Both, shooter and target must be in a region with `switch-projectile` flag.**\
> ⚠️ **This is excluded when using `[SHOOT_PROJECTILE]` action in any region.**

**Format:**\
`EntityType1;EntityType2;etc;cooldown:time;messages=switchMessage,cooldownMessage,availableMessage`

**Input**\
`EntityType` Allowed projectile type to mark as switch projectile. Supports `ALL`.\
`time` Cooldown in seconds before switch is available again.\
`switchMessage` Message sent to player when to player places are switched. Supports `-e`.\
`cooldownMessage` Message sent to player when to player is in cooldown. Supports `-e`.\
`availableMessage` Message sent to player when ability is available again. Supports `-e`.

**Usage:** `/rg flag region-identifier switch-on-projectile SNOWBALL;cooldown=5;messages=&eYou switched places with &a{TARGET}&e!,&cSwitch ability in cooldown for &b{COOLDOWN}s&c!,&aSwitch ability is now available!`\
_The example above enables switch projectiles for snowballs with a cooldown of 5 seconds._
## `headshot-projectile` 🎯
Allows headshots in the area when hitting near the head.

> [!CAUTION]
> ⛔ **Flag does NOT prevent players from launching the projectile if in cooldown.**\
> ⛔ **Test this flag before using in production server.**

> [!IMPORTANT]
> ⚠️ **Both, shooter and target must be in a region with `headshot-projectile` flag.**\
> ⚠️ **This is excluded when using `[SHOOT_PROJECTILE]` action in any region.**

**Format:**\
`EntityType1;EntityType2;etc;force=modifier;Action1;Action2;etc`

**Input**\
`EntityType` Allowed projectile type to mark as headshot projectile. Supports `ALL`.\
`modifier` Value to modify the damage. Supports `modifier` to set and `xmodifier` to multiply it.\
`Action` Supports [all available actions listed here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F).

**Usage:** `/rg flag region-identifier headshot-projectile ARROW;force=1.5;[ACTION_BAR]&cHeadshot for &b{TARGET}&c from &b{DISTANCE}&c blocks!;[PLAY_SOUND]ENTITY_ARROW_HIT_PLAYER|ARROW_HIT,1,1`\
_The example above allows headshots for arrows._
## `explosive-projectile` 🧨
Projectiles shot in a region are explosive when hit a block.

> [!CAUTION]
> ⛔ **Test this flag before using in production server.**

> [!IMPORTANT]
> ⚠️ **Both, shooter and target block must be in a region with `explosive-projectile` flag.**\
> ⚠️ **This is excluded when using `[SHOOT_PROJECTILE]` action in any region.**

**Format:**\
`EntityType1,EntityType2,etc=force,setFire,breakBlocks`

**Input**\
`EntityType` Allowed projectile type to mark as headshot projectile. Supports `ALL`.\
`force` Explosion strength.\
`setFire` Should explosion produce fire? Default `false`\
`breakBlocks` Should explosion break blocks? Default `false`

**Usage:** `/rg flag region-identifier headshot-projectile ARROW,SPECTRAL_ARROW=1.5,false,false`
## `auto-replant-crops` 🌱
Crops are replanted after broken by a player.

> [!CAUTION]
> ⛔ **Test this flag before using in production server.**

> [!IMPORTANT]
> ⚠️ **Flag sets block type to the broken block again after one tick.**\
> ⚠️ **This does not prevent breaking other blocks. Use `allow-break-block` flag.**

> [!NOTE]
> ❓ **This flag checks if broken block is a crop (internally) to decide if replant or not.**

**Format:**\
`state`

**Input**\
`state` Supports `allow` and `deny`. Requires `allow` for auto replant.

**Usage:** `/rg flag region-identifier auto-replant-crops allow`
## `infinite-dispenser` ♾️
Activated dispenser inside a region will restock the same item that was dispensed.

> [!CAUTION]
> ⛔ **Test this flag before using in production server.**

**Format:**\
`state`

**Input**\
`state` Supports `allow` and `deny`. Requires `allow` for infinite dispense.

**Usage:** `/rg flag region-identifier infinite-dispenser allow`
## `infinite-dropper` ♾️
Activated dropper inside a region will restock the same item that was dropped.

> [!CAUTION]
> ⛔ **Test this flag before using in production server.**

**Format:**\
`state`

**Input**\
`state` Supports `allow` and `deny`. Requires `allow` for infinite dropper.

**Usage:** `/rg flag region-identifier infinite-dropper allow`
## `disguise-player` 🐦‍🔥
Disguise player when entering a region, undisguise it when leaving a region.

> [!WARNING]
> ⛔ **Requires [LibsDisguises](www.spigotmc.org/resources/81/) plugin to work. Without it, it will NOT work.**\
> ⛔ **Latest version is required, old versions might not be compatible.**

> [!CAUTION]
> ⚠️ **Overlaping two regions with this flag might cause big issues. Do NOT do it!**

> [!IMPORTANT]
> 🔰 **A known issue with LibsDisguises makes the disguised players to be**\
> 🔰 **pushed in a direction and that cannot be 'fixed' from our side.**

**Formats:**\
1) `id:disguiseIdentifier`
2) `EntityType:data,customname:CustomName`

**Input**\
`disguiseIdentifier` This is the identifier in case you created one in config.yml file.\
`EntityType` The entity type you want the disguise to be. Supports `PLAYER`.\
`data` Optional in some types. If type is `PLAYER`, use the target skin username.\
`CustomName` Text in the nametag above player disguise.

**Usage #1:** `/rg flag region-identifier disguise-player PLAYER:AlonsoAliaga,customname:&2&lDEVELOPER &aAlonsoAliaga &6[STAFF]`\
_The example above will disguise the player as other player with skin name AlonsoAliaga with that custom name above._

**Usage #2:** `/rg flag region-identifier disguise-player CHICKEN`\
_The example above will disguise the player as chicken._
## `action-on-entry` ⬆️
Execute actions when player enters a region.

> [!CAUTION]
> ⛔ **Be careful when combining with other flags.**

**Format:**\
`Action1;Action2;Action3;etc`

**Input:**\
`Action` All actions that will be executed joined with semicolons `;`.

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

**Usage:** `/rg flag region-identifier action-on-entry [TELEPORT]here;[MESSAGE]&aYou joined this region!`
## `action-on-exit` ⬇️
Execute actions when player leaves a region.

> [!CAUTION]
> ⛔ **Be careful when combining with other flags.**

**Format:**\
`Action1;Action2;Action3;etc`

**Input:**\
`Action` All actions that will be executed joined with semicolons `;`.

**Actions:**\
[Full list of all available actions here](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Available-flags#available-actions-%EF%B8%8F)

**Usage:** `/rg flag region-identifier action-on-exit [TELEPORT]here;[MESSAGE]&aYou left this region!`
## `entry-condition` 🏠
[More information about entry conditions in this guide.](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Entry-&-Exit-Conditions)

## `exit-condition` ⛩️
[More information about exit conditions in this guide.](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Entry-&-Exit-Conditions)

# Available actions ⚔️
These actions are available in some flags when specified.

## `[CONSOLE]`
Executes a command as console.\
**Example:** `[CONSOLE]say %username% has sneaked in a region!`
## `[PLAYER]`
Executes a command as player.\
**Example:** `[PLAYER]/me My name is %username% and this is a command!`
## `[CHAT]`
Sends a message as player.\
**Example:** `[CHAT]Hello, my name is %username% and this is a message!`
## `[MESSAGE]`
Sends a message to the player.\
**Example:** `[MESSAGE]&cThis message has been send to %username%!`
## `[ACTION_BAR]`
Sends a message to the player in action bar.
> [!CAUTION]
> ⛔ **Requires newer versions of Minecraft. Might not be allowed in old versions!**

**Example:** `[ACTION_BAR]&cThis message has been send to %username% in action bar!`
## `[TITLE]`
Sends a message to the player in title.
> [!CAUTION]
> ⛔ **Might stop working in future versions due to changes in PaperMC!**

**Format:**\
`Title,Subtitle,FadeIn,StayTime,FadeOut`

**Input:**\
`Title` Title to send. Supports `-e`.\
`Subtitle` Subtitle to send. Supports `-e`.\
`FadeIn` Optional. Time the title takes to fully appear. Default: 15.\
`StayTime` Optional. Time the title stays on screen. Default: 30.\
`FadeOut` Optional. Time the title takes to fully disappear. Default: 15.

**Example:** `[TITLE]&c&lHey %username%,&4&lYou cannot do that here!,15,30,15`
## `[DAMAGE]`
Causes damage to player.\
**Format:** `[DAMAGE]amount`\
`amount` The amount of damage dealt to player.\
**Example:** `[DAMAGE]5`
## `[POTION_EFFECT]`
Gives potion effect to player.\
> [!IMPORTANT]
> ⛔ **Make sure you use a valid effect for your server version!**

**Format:** `[POTION_EFFECT]type,ticks,amplifier`\
`type` The amount of damage dealt to player. [Full list here!](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)\
`ticks` Duration for the effect in ticks.\
`amplifier` The amplifier for effect. (Applied level is amplifier value + 1)\
**Example:** `[POTION_EFFECT]SPEED,60,0`
## `[TELEPORT]`
Teleports player to desired location.\
**Format:** `[TELEPORT]location`\
`location` Can be `here` or `world,x,y,z,yaw,pitch`.\
**Example:** `[TELEPORT]here`
## `[SET_FALL_DAMAGE]`
Set player fall damage.\
**Format:** `[SET_FALL_DAMAGE]damage`\
`damage` Amount of damage to take when landing.\
**Example:** `[SET_FALL_DAMAGE]2.5`
## `[VELOCITY]`
Set player velocity.\
**Format:** `[VELOCITY]x,y,z`\
`x,y,z` Values for the vector to apply.\
**Example:** `[VELOCITY]0,2,0`
## `[LAUNCH]`
Launch player in the direction it's lookint at.\
**Format:** `[LAUNCH]value`\
`value` Value to multiply player direction.\
**Example:** `[LAUNCH]2`
## `[CLEAR_EFFECTS]`
Clears target effects from player.\
**Format:** `[CLEAR_EFFECTS]effects`\
`effects` Can be `ALL`, `GOOD`, `BAD` or [PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) joined with commas.\
**Example:** `[CLEAR_EFFECTS]ALL` or `[CLEAR_EFFECTS]SPEED,JUMP_BOOST`
## `[FORCE_SPIN]`
Force player yaw and pitch.\
**Format:** `[FORCE_SPIN]yaw,pitch`\
`yaw` Yaw to set to the player. Can be `null` to ignore.\
`pitch` Pitch to set to the player. Can be `null` to ignore.\
**Example:** `[FORCE_SPIN]1.5,2.5`
## `[EXPLOSION]`
Creates an explosion in player location.\
> [!IMPORTANT]
> ⛔ **Explosion doesn't break blocks or creates fire.**

**Format:** `[EXPLOSION]power`\
`power` Power for the explosion.\
**Example:** `[EXPLOSION]power`
## `[CLEAR_INVENTORY]`
Clears player inventory.\
**Format:** `[CLEAR_INVENTORY]clearArmor`\
`clearArmor` Can be `true` or `false` to clear armor too.\
**Example:** `[CLEAR_INVENTORY]true`
## `[PLAY_SOUND]`
Play sound to player.
> [!WARNING]
> ⚠️ **Make sure you use a valid sound for your server version!**.

**Format:** `[PLAY_SOUND]sound,volume,pitch`\
`sound` Sound to play. Full list of [Available Sounds](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).\
`volume` Volume for the sound.\
`pitch` Pitch for the sound.\
**Example:** `[PLAY_SOUND]LEVEL_UP,1,1`
## `[PLAY_CUSTOM_SOUND]`
Play custom sound for player.\
**Format:** `[PLAY_CUSTOM_SOUND]sound,volume,pitch`\
`sound` Sound to play, can be custom using internal sound name.\
`volume` Volume for the sound.\
`pitch` Pitch for the sound.\
**Example:** `[PLAY_CUSTOM_SOUND]custom.sound.name,1,1`
## `[IGNITE]`
Set player on fire for X ticks.\
**Format:** `[IGNITE]ticks`\
`ticks` Fire duration in ticks.\
**Example:** `[IGNITE]100`
## `[EXTINGUISH]`
Extinguishes fire from player.\
**Example:** `[EXTINGUISH]`
## `[FREEZE]`
Gives freeze effect for X ticks.\
**Format:** `[FREEZE]ticks`\
`ticks` Freeze duration in ticks.\
**Example:** `[FREEZE]100`
## `[CLEAR_FREEZE]`
Clears freeze effect.\
**Example:** `[CLEAR_FREEZE]`
## `[HEAL]`
Heals player.
> [!WARNING]
> ⚠️ **Might have unexpected results when using it in `action-on-death`.**

**Format:** `[HEAL]value`\
`value` Value to add to health for player.\
**Example:** `[HEAL]2.0`
## `[SET_HEALTH]`
Set player's health.
> [!WARNING]
> ⚠️ **When using it in `action-on-death`, health will be set after respawn.**

> [!CAUTION]
> ⛔ Might cause issues when using in damage related flags! Test before using in production!

**Format:** `[SET_HEALTH]value`\
`value` New health level for player.\
**Example:** `[SET_HEALTH]10.0`
## `[ADD_FOOD]`
Set player's food level.\
**Format:** `[ADD_FOOD]value`\
`value` Value to add to food level for player.\
**Example:** `[ADD_FOOD]5`
## `[SET_FOOD]`
Set player's food level.
> [!WARNING]
> ⚠️ **When using it in `action-on-death`, food will be set after respawn.**

**Format:** `[SET_FOOD]value`\
`value` New food level for player.\
**Example:** `[SET_FOOD]10`
## `[ADD_SATURATION]`
Set player's saturation level.\
**Format:** `[ADD_SATURATION]value`\
`value` Value to add to player saturation level for player.\
**Example:** `[ADD_SATURATION]5.0`
## `[SET_SATURATION]`
Set player's saturation level.
> [!WARNING]
> ⚠️ **When using it in `action-on-death`, saturation will be set after respawn.**

**Format:** `[SET_SATURATION]value`\
`value` New saturation level for player.\
**Example:** `[SET_SATURATION]10.0`
## `[BLINK]`
Teleports player to a location in view direction if enough space is available.
> [!CAUTION]
> ⛔ **This action can be bugged, use with caution.**

**Format:** `[BLINK]distance`\
`distance` Maximum distance to blink in player view direction.\
**Example:** `[BLINK]4`
## `[DROP_HAND]`
Drop item in player hand.
> [!WARNING]
> ⚠️ **This action is not blocked by drop related flags.**


**Format:** `[DROP_HAND]mainHand`\
`mainHand` Drop item in main or offhand. _true/false_\
**Example:** `[DROP_HAND]true`
## `[SWAP_HANDS]` (🔰 Only 1.9+)
Switchs items in player hands.\
**Example:** `[SWAP_HANDS]`
## `[PULL_ENTITIES]`
Pull entities to player location.
> [!WARNING]
> ⚠️ **This action affects all living entities excluding ArmorStands by default.**\
> You can modify this in `config.yml` in option `Options.Actions.push-pull-entities`.


**Format:** `[PULL_ENTITIES]radius,yRadius,force,ignoreKnockBackFlag?`\
`radius` Radius in x/z axis to search for targets.\
`yRadius` Radius in y axis to search for targets.\
`force` Force applied to the vector with multiply method.\
`ignoreKnockBackFlag?` Should plugin register the vector to prevent knockback denegation?. _true/false_ (Default: false)\
**Example:** `[PULL_ENTITIES]3,2,1.5,false`
## `[PUSH_ENTITIES]`
Push entities from player location.
> [!WARNING]
> ⚠️ **This action affects all living entities excluding ArmorStands by default.**\
> You can modify this in `config.yml` in option `Options.Actions.push-pull-entities`.


**Format:** `[PUSH_ENTITIES]radius,yRadius,force,ignoreKnockBackFlag?`\
`radius` Radius in x/z axis to search for targets.\
`yRadius` Radius in y axis to search for targets.\
`force` Force applied to the vector with multiply method.\
`ignoreKnockBackFlag?` Should plugin register the vector to prevent knockback denegation?. _true/false_ (Default: false)\
**Example:** `[PUSH_ENTITIES]3,2,1.5,false`
## `[ELYTRA_BOOST]`
Boost player velocity only if player is gliding.
> [!WARNING]
> ⚠️ **This only applies if player is gliding. It doesn't check if player has ELYTRA.**

**Format:** `[ELYTRA_BOOST]force,effect?,amount`\
`force` What force should we apply when boosting.\
`effect?` Should particles should be spawned when boosted? Default: true\
`amount?` Amount of particles to spawn when boosting. Default: 3\
**Example:** `[ELYTRA_BOOST]2,true,2`
## `[SHOOT_PROJECTILE]`
Shoot projectile using player as source.
> [!WARNING]
> ⚠️ **Only entity types marked as Projectile can be used.**\
> ⚠️ **Read important information about this action usage [in this link](https://github.com/AlonsoAliaga/WorldGuardMoreFlags/wiki/Commands#worldguardmoreflags-setdefault-explosiveheadshotswitch)**.

**Format:** `[SHOOT_PROJECTILE]type,force,metadata:metadatainfo?`\
`type` Entity type to be shot as projectile. [Full list of entity types](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) (not all are projectiles)\
`force` Force applied to the vector with multiply method.\
`metadatainfo?` Optional. Supports `explosive`, `switch` and `headshot`.\
⠀⠀Additionally, allows setting custom metadata string if none of the above.\
**Example:** `[SHOOT_PROJECTILE]SNOWBALL,1.5`