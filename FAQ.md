# Frequently Asked Questions
Here you can find the answer's of the most Frequently Asked Questions.

## 1. How can I install StaffFacilities with BungeeCord?
To add compability with StaffFacilities and BungeeCord you have to follow this instructions:

a. Download StaffFacilities jar and put it in all your servers plugins folder.

b. Put the same jar in your network plugins folder.

c. Load your servers and your network.

d. StaffFacilities will create a config.yml file in all your servers and your network. In each server you want SF to be compatible with BungeeCord, go to the config.yml, to the Enable section and set BungeeCord to true.

e. Type /sf reload and now Staff Facilities is compatible with BungeeCord.

Note: Please take into account that you can enable/disable which features are Bungee compatible and also you can edit the features that only work with BungeeCord in the bungeeconfig.yml file (in the network\'s plugins folder).

## 2. How can I disable a command, remove an alias or add a new alias?
SF uses Aikar Commands Framework (ACF, from the creator of paper) to handle commands. This makes it possible to add a lot of cool features!
Thanks to ACF, you can enable/disable commands really easily and also add aliases by the most easiest way.

How can you disable a command? Simply leave the string empty, with that the plugin will understand that you want the command to be disable. Example:
Alert: \'\' (as you can see, the text between \'\' is empty so the command is disabled)

How can you add an alias? Simple add new aliases separated by \"|\". Example:
Watchover: \'watchover|wo\' (watchover is the real command and wo is an alias. You can add as many as you want)

How can you remove an alias? Just removed the alias from the string. By using the example before:
Watchover: \'watchover\' (watchover now doesnt have an alias. You need to remove the alias and the \"|\" separating it)

Can you edit a command? Yes! You can name commands however you want! Using the example before:
Watchover: \'myowncustomname\' (now watchover command is called myowncustomname!)

Please take into account that you may need to restart the server when you edit commands.

## 3. Why is another plugin overriding Staff Facilities\' commands?
When two plugins have the same command name, deciding which one wins it is a kind of war. If Staff Facilities overrides another plugin\'s command, you can easily fix this by removing this command such I explain in question number 2.

But lets say a plugin wins all SF commands and you want SF to win. What should you do? In the commands.yml file, set ForceCommandPriority to true, this will give SF a lot more chances to win. What happens if still that plugin overrides SF command? You will need to disable that plugin\'s command or change the cmd of SF to another name.

## 4. When I join my server with auto toggle of watchover instead of joining with Creative mode it sets me to Survival. Is it a bug?
Do you have MultiverseCore installed? That is probably the reason. If you dont have permission \" mv.bypass.gamemode.* \", then everytime you join a server or change world your gamemode will be set to the gamemode rule.

## 5. My join/quit messages are duplicating. How can I fix this?
This is probably because you have another plugin trying to handle join/quit messages. Try to disable that in their config.yml file or you can disable SF from managing join/quit.

If you have Essentials you can easily disable them by doing this:

allow-silent-join-quit: false
custom-join-message: \"none\"
custom-quit-message: \"none\"

## 6. What are Permission Levels? How do they work?
There are two kind of permissions: sf.vanish.level.NUMBER and sf.vanish.see.level.NUMBER (same goes with staffvanish, replacing vanish word with staffvanish)

sf.vanish.level.NUMBER means the level a player needs to have to be able to see the player vanishing. For default it is level 1 and is given by sf.vanish

sf.vanish.see.level.NUMBER means the level the online player has to be able to see a vanished player. For default regular players have 0 in level and sf.vanish.see permission sets you to level 1

sf.* permission sets you to max level.

The max levels can be configured in the config.yml file. High numbers are not recommended. This feature for default is disabled.

## 7. How can I make vanish not remove players from TAB?
StaffFacilities vanish system actually combines two methods to give the best security it is able to. First the Bukkit API for player hiding and also ProtocolLib for packet removing.

The BukkitAPI vanish is actually really powerful but it has an only downside which is that we cannot choose what it does, for example, we cant remove the player TAB hiding. So how can you change this? You will need to disable the BukkitAPI hiding and only use the one from ProtocolLib. And here are the steps:

You need to go to the config.yml file and set BukkitAPIVanish to false (close to line 532 in VanishToggles configuration). Then you need to have ProtocolLib installed and in the ProtocolLibListeners section (close to line 592) set all toggles to true and just set to false PlayerInfoPacket. 

I dont really recommend doing this but this is the only way to make vanished players stay in the TAB.

## 8. Vanished players name turn to white in TAB. How can I fix that?
StaffFacilities vanish system has an option to prevent vanished players from colliding with other players. This system uses Scoreboards which might cause incompability with some TAB plugins. You can fix it by disabling it in the config file. You need to set VanishAvoidCollision to false.

## 9. How can I make Bungee TAB plugins compatible with vanish?
You need a plugin which hooks with vanish ones in order for this to happen. This are plugins I know that are compatible with StaffFaclities vanish system and from others plugins as well:

- [BungeeTabListPlus](https://www.spigotmc.org/resources/bungeetablistplus.313/) (by CodeCrafter47)

- [TAB](https://builtbybit.com/resources/tab-free-trial.20631/) (by NEZNAMY)

- [[Animated Tab] - TabList](https://www.spigotmc.org/resources/animated-tab-tablist.46229/) (by Toldi)