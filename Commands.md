There is only one command: /worldguardmoreflags

Aliases available are:\
/worldguardmf\
/wgmf

# Sub commands
## /worldguardmoreflags givearmor
**Description:** Debugs flags in current player location.\
**Permission:** worldguardmoreflags.mod\
### Format: `/worldguardmoreflags givearmor [target] [armorpart] [options]`
`target` Supports `me`, `playername`, radius with `r=5` and region identifier with `rg=identifier`.
- _Supports `r=5,me` or `rg=identifier,me` to include yourself._

`armorpart` Available parts to give are `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS` and `ALL`.

> [!IMPORTANT]
> ⛔ If there are more than one region with the same identifier, you must select a different region or use the command in game to use the player world to get the region.

### Required options:
`color` **OPTION REQUIRED!** Color for the item/set of items to give. Example: `#6f009e`
### Optional options:
`template` Optional specified template to use as base!\
`team` Name of the team to replace the word `{NAME}`. (Usually the color name)\
`displayname` Displayname of the item. Supports `{COLOR}` and `{NAME}`.\
`lore` Lore of the item. Supports `{COLOR}` and `{NAME}`. Diferent lines using `\n`\
`unbreakable` _true_/_false_ Should item be unbreakable?\
`enchantments` Supports [Enchantments](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) in format `ENCHANTMENT:LEVEL` joined by commas.\
`itemflags` Supports [ItemFlags](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html) joined by commas. Supports `ALL`.\
`success` Message to send to targets when receiving the items. Supports .\
`sound` [Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) to be played for target when receiving the armor. Default is item pickup sound.\
`force` _true_/_false_ Force armor equip? Will replace any equipped armor.\
`me` _true_/_false_ Include yourself?.

### Examples:
#### `/worldguardmoreflags givearmor AlonsoAliaga ALL color=#0000ff;team=Blue;displayname={COLOR}&l{NAME} team;lore=&7You are in {COLOR}&l{NAME} team.,&fAttack the opposite team!,&r,&aGood luck!;itemflags=ALL"`
- Example above gives AlonsoAliaga all armor parts using `basic` template with specified options.
<img width="306" height="165" alt="image" src="https://github.com/user-attachments/assets/4401c63a-3435-48a6-8843-35802893b5fe" />

#### `/worldguardmoreflags givearmor me HELMET color=#ff0000;team=Red;displayname={COLOR}&l{NAME} team;lore=&7You are in {COLOR}&l{NAME} team.,&fAttack the opposite team!,&r,&aGood luck!;unbreakable=true;itemflags=ALL"`
- Example above gives the invoker a helmet with specified options. (Color red)
<img width="301" height="161" alt="image" src="https://github.com/user-attachments/assets/e768fe7a-73a5-42ad-af2f-c8a90dfe7226" />

#### `/worldguardmoreflags givearmor r=5 BOOTS color=#00ff00;team=Lime;displayname={COLOR}&l{NAME} team;lore=&7You are in {COLOR}&l{NAME} team.,&fAttack the opposite team!,&r,&aGood luck!;unbreakable=true;itemflags=ALL"`
- Example above gives players in a radius of 5 boots with specified options. (Color lime)
<img width="302" height="160" alt="image" src="https://github.com/user-attachments/assets/6fc35591-b724-4611-9ab9-4bc7a69d115e" />

#### `/worldguardmoreflags givearmor r=6,me HELMET color=#ffff00;team=Yellow;displayname={COLOR}&l{NAME} team;lore=&7You are in {COLOR}&l{NAME} team.,&fAttack the opposite team!,&r,&aGood luck!;unbreakable=true;itemflags=ALL"`
- Example above gives the invoker and players in a radius of 6 a helmet with specified options. (Color yellow)
<img width="307" height="163" alt="image" src="https://github.com/user-attachments/assets/b11e876a-ec9a-49d8-aaf2-0be14d023d6c" />

#### `/worldguardmoreflags givearmor r=7 ALL color=#6f009e;team=Purple;displayname=&fYou are {COLOR}&l{NAME} team!;unbreakable=true;itemflags=ALL"`
- Example above gives players in a radius of 7 all armor parts with specified options. (Color purple)
<img width="279" height="62" alt="image" src="https://github.com/user-attachments/assets/106eb81d-9b06-487f-bfbc-08080970ba1e" />

## /worldguardmoreflags debugflags <-console> <-onlyconsole> <-global>
**Description:** Debugs flags in current player location.\
**Permission:** worldguardmoreflags.admin

`-console` Logs information in player chat and console.\
`-onlyconsole` Logs information console only. (Overrides `-console` option)\
`-global` Logs information about `__global__` region in the world.

## /worldguardmoreflags setdefault <explosive/headshot/switch>
**Description:** Changes default data for some projectiles related data for `[SHOOT_PROJECTILE]` action.\
**Permission:** worldguardmoreflags.admin

> [!NOTE]
> This data is used when the `[SHOOT_PROJECTILE]` action is used but target location doesn't have the respective flag to grab the information.\
> In that case, this default information is used as a backup to still be able to customize the projectile data.

## /worldguardmoreflags reload
**Description:** Reload messages and some checks. (Restart recommended)\
**Permission:** worldguardmoreflags.admin