# Lowbrain Core
Lowbrain Core is a plugin I created to add a new aspect of RPG to minecraft. And the main goal was to make it as customizable as it could be, meaning that every aspect of the gameplay / features can be accessed and modify directly from config file (yaml) without touching the code source.

In-game screenshots are available [HERE](https://github.com/mofortin/LowbrainCore/wiki/Screenshots)

## Main features :
* [Classes](https://github.com/mofortin/LowbrainCore/wiki/Classes)
* [Races](https://github.com/mofortin/LowbrainCore/wiki/Races)
* [Multiple attributes (health, strength, dexterity, …)](https://github.com/mofortin/LowbrainCore/wiki/Attributes)
* Levels
* On screen stats board
* [Custom item requirements](https://github.com/mofortin/LowbrainCore/wiki/Item-requirements)
* [Custom spells / powers](https://github.com/mofortin/LowbrainCore/wiki/Powers-(Spells))
* [Custom skills](https://github.com/mofortin/LowbrainCore/wiki/Skills)
* [Commands](https://github.com/mofortin/LowbrainCore/wiki/Commands)
* [Permissions](https://github.com/mofortin/LowbrainCore/wiki/Permissions)
* [Highly customizable configurations](https://github.com/mofortin/LowbrainCore/wiki/Configurations) / [Parameters](https://github.com/mofortin/LowbrainCore/wiki/Parameters)

## Additional gameplay features :
* Health
* Mana
* Damage multiplier (offensive and defensive)
* Bow speed
* Bow precision
* Movement speed
* Attack speed
* Luck, Knockback resistance
* Mana regeneration
* Dodging or missing attacks
* Critical hits damage multiplier
* Backstab damage multiplier
* Magic / potion effects on attack
* Consuming potion

## Future plans :
* MySQL database support
* SQlite database support
* Custom attributes (make your own attributes and adjust configuration with yours)
* Implement new skills
* Implement new powers/spells
* Make it compatible with popular plugins (need suggestions)
* * Vault, CraftEconnomy, etc
* Overall improvements
* Implements passive skills
* Improve attributes API capability

## Other thoughts :
The hard part when implementing such features is actually to balanced them all. The default configuration are just a suggestion and you are free to customize everything to your needs and likes.

## Requirements :
The plugin was coded using the latest version of JAVA 1.8 so it might not work with older version. It also currently runs on Spigot 1.12.1.

## Soft dependencies :
* [HolographicDisplay](https://dev.bukkit.org/projects/holographic-displays) : to display damages, critical hit, dodged
* [Parties](https://dev.bukkit.org/projects/parties) : if enabled, can set xp to shared within a group
* [ArmorEquipEvent](https://github.com/mofortin/ArmorEquipEvent) : to detect when a player equips different types of equipment for item requirements.
* [LowbrainItems](https://github.com/mofortin/LowbrainItems) : to create customized items and staffs
* [LowbrainMobs](https://github.com/mofortin/LowbrainMobs) : to change mob level depending on connected player's average level



