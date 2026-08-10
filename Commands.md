There is only one command: /worldguardmoreflags

Aliases available are:\
/worldguardmf\
/wgmf

# Sub commands
## /worldguardmoreflags givearmor
**Description:** Debugs flags in current player location.\
**Permission:** worldguardmoreflags.mod\
### Format: `/worldguardmoreflags givearmor [target] [armorpart] [options]`
`target` Supports `me`, `playername` and radius with `r=5` (supports `r=5,me` to include you).\
`armorpart` Available parts to give are `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS` and `ALL`.\
### Options:
`template` Optional specified template to use as base!\
`color` **OPTION REQUIRED!** Color for the item/set of items to give.\
`team` Name of the team. The word `{NAME}` will be replaced. (Usually the color name)\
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
`/worldguardmoreflags givearmor me ALL template=basic;color=#rrggbb;team=Blue;displayname={COLOR}&l{NAME} team;lore=&7You are in {COLOR}&l{NAME} team.,&fAttack the opposite team!,&r,&7Good luck!;unbreakable=true;enchantments=PROTECTION:1,PROTECTION_ENVIRONMENTAL:2;itemflags=ALL"
## /worldguardmoreflags debugflags <-console> <-onlyconsole>
**Description:** Debugs flags in current player location.\
**Permission:** worldguardmoreflags.admin

## /worldguardmoreflags reload
**Description:** Reload messages and some checks. (Restart recommended)\
**Permission:** worldguardmoreflags.admin