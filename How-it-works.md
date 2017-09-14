# For server owner (admin)
This section will present you how to install and to start configuring LowbrainCore to your Spigot/Bukkit server.

First, you need a compatible Spigot/Bukkit server. For now the plugin works on the latest build (1.12.1 @ the moment). Plus, since my plugin never directly use additional Spigot implementations (classes), it should also work with Craftbukkit and PaperMC. To run your server properly, you will also need Java @ 1.8 or later.

Second, download the latest build (.jar) of LowbrainCore and all the necessary dependencies (HolographicDisplay, ArmorEquipEvent, etc.) and drop them in the "plugin" folder at the root of your server's folder.

Once you dropped the files in the proper directory, you can start your server. If you would like to pre-configure your server, you can get the ressource files (.yml) from [HERE](https://github.com/mofortin/LowbrainCore/tree/master/resources) or unzip the .jar with any zip utility, then create a folder "LowbrainCore" in your plugin directory and drop the ressource files there. Otherwise, the plugin will create them at the first start.

Finally, after all this is done, you can either keep the default configuration or edit them as you like. Your server should be running fine now.

When a new client (player) connects to your server, a new file name with his GUID will be generated in the "PlayerDB" directory. This file contains the saved data.

# For client (player)

When you first connect, your player will be initiated will all the initial values set by the server admin. To begin your new character, you must first set your class and your race. To do so, you will need to use the command "/lbcore setclass {name}" and "/lbcore setrace {name}". But first, you can list the available classes and races using the command "/lbcore classes" and "/lbcore races". More on avaible command [HERE](https://github.com/mofortin/LowbrainCore/wiki/Commands).

One your race and class are set, you can now start your journey. Your stats board will be available for you to quickly check you current status (level, mana, experience, etc.).

## Attributes
Depending on the configuration set by the admin, you should start with a certain amounts of points (default to 3). Theses points are gained every time you level up. The server admin might also have set some bonus attributes gained on each level depending on your class or race. These points are then use to increase your attributes (dexterity, vitality, strength, etc.) as you like. You can check again the list of available command to see how to use them.

Your attributes will determine many thing. Depending on how the server admin configured the server, it can determine how much damage you take (from any type of source, entity, fire, magic, etc.), how much damage you inflict, your precision with bow, etc. So you should choose what type of character you wanna be and set your attributes according to it.

## Powers / spells
After choosing your race and class, you will be presented with a list of powers that is available to you, also depending on how the server is configured. You can list your powers with the following command : "/lbcore mypowers". Unlike skills, powers cannot be upgrade, instead your attributes will determine how strong your spells are.

To cast a spell, you simply need to use the following command : "/lbcore cast {name} {player}". The second parameter "{player}" is for the player you wish to cast the spell to and is optional. If the parameter is not set, the cast will apply to yourself. Each powers have different cooldown timeout, cast range, duration and amplifier.

## Skills
<div style="text-align: justify">
Skills are special abilities that can be executed when attacking (with bow, handheld weapon or both). Unlike powers, each player will start with all implemented skills. But, skills start @ level 0, and need to be upgrade to at least level 1 to be used. To upgrade your skills you will need skill points. Each skills have different requirements such as : needed skill points to upgrade, player level, etc.

You should choose where you use your skill points because, by default, you gain one skill point each 5 level. At this rate you should not be able to upgrade all skills.

One you have chosen the skill you wish to upgrade that you meat the requirements, you can use the command "/lbcore upskill {name}". This will upgrade the specified skill to the next level. Now, to use your skill you must first set it as your active one with the following command : "/lbcore setskill {name}". Once everything is set, you can use it by holding the SHIFT KEY while performing an attackt. Some skills can only be performed while shooting with a bow, some with an handheld and others can be used while performing both types of attack.
</div>