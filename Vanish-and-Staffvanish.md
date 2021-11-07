# Vanish and Staffvanish

Vanishing is one of many core features of StaffFacilities!

It has been developed to strongly keep your secrecy so other players don't even realize you are spectating them. It hooks with many plugins like ProtocolLib to enhance your security even more!

StaffFacilities works just as easy as other vanishing plugins but with the benefit of staying hidden from your staff as well to check their actions.

Everything you need to know about vanishing and staffvanishing on your server will be explained here. All features will be explained for the vanish command but will work the same for staffvanish.


# Listeners
The vanish system has many events working so others wont know what you are doing. What is an event? Well, it is a system which lets the plugin know when a certain task is performed. For example, lets say a player breaks a block, the plugin is alerted of this and it can cancel the event so the block is not broken. All vanish listeners can be enabled or disabled in the config.yml file, there is also the /v toggle and /sv toggle command, which will open a GUI so you can disable those events for yourself. So lets say that while you are vanished you still want to be able to break blocks, then you can disable Interact event and you will be allowed.

So let me list you all the events you can handle and what they do:
* PlayerPickUp: avoid picking up items while being vanished.
* PlayerDrop: avoid dropping items while being vanished.
* PlayerInteract: avoid interacting with items while being vanished. What is really interacting with items? It is basicly to right/left click an item you have in your hand or right/left clicking a block. This event is also called when you place or break a block.
* PlayerDamage: avoid damaging entities while being vanished, also avoid being damaged.
* PlayerChat: avoid sending messages to chat while being vanished. (This event is disabled for default)
* PlayerHangingBreak: avoid breaking hangings while being vanished. What are hangings? They are items hanged in walls such as paintings.
* PlayerVehicleCollision: avoid colliding with vehicles while vanished.
* PlayerVehicleDestroy: avoid destroying vehicles while vanished.
* PlayerTargeteable: avoid being targeted by mobs while being vanished.
* **SilentOpenChest**: open chests, trapped chests, shulkers, enderchests and barrels silently without anyone noticing it. This system doesnt support editing, if you want to edit the chest, you can open it while pressing SHIFT.

All this events can be enabled or disabled in the VanishListeners section in config.yml file (close to line 500).

How can youn also avoid this events? One way is by shifting while you perform them, so for example, if you break a block you wont be able to, but if you break it while pressing shift the action will be performed.

And you also can avoid this events by disabling them for yourself with /v toggle or /sv toggle.


# Invisibility Grade
The vanish system uses the actual vanish from the Bukkit API and combines it in a packet level with ProtocolLib to enhance your invisibility.

Some features included in the vanish system: (they can enabled or disabled in config.yml file)
* HideVanishedFromTargetCommands: this feature hides vanished players from Staff Faciltiies commands which use a target if the sender doesnt have the permission to see that vanished player. Example: player A is vanished and player B performs /tp A ; If player B cant see player A, then command will say player A couldnt be found.
* VanishAvoidJoinQuit: when you join/quit while vanished it will be silent.
* VanishAvoidCollision: it will let you avoid colliding with other players while you are vanished.
* Other features listed below.

## ProtocolLib
ProtocolLib is not a dependency so if you dont want to support this feature you can enable or disable in the config.yml file or you dont really need to install the plugin.
If you are going to use ProtocolLib, it is really important that you keep it up to date. 

What is a packet? It is information sent by the server so you can actually see other players and their animations.

What packets does Staff Facilities work with?
* GeneralEntityPacket: handles everything related to staying phisically hidden (actions, body, etc). Also handles destroying the packet of the vanished player so it cant be seen.
* NamedSoundPacket: prevents players from hearing sounds performed by a vanished player.
* PlayerInfoPacket: hides vanished players from the tablist.
* ServerInfoPacket: is used to edit the online number and the online player list in the server selector.
* TabCompletePacket: prevents players not allowed to see vanished players from seeing them with tab.
* WorldParticlesPacket hides the particles a vanished player may cause when falling to the ground.

You can Enable ProtocolLib hook in the config.yml file close to line 417 and you can enable this packets configuration close to line 600.

## Vanish Levels
Vanish Levels are permissions which will layer the ability to see a vanished player and to be allowed to be seen by others. This can be configured in the config.yml file close to line 540.

There are two kind of permissions: sf.vanish.level.NUMBER and sf.vanish.see.level.NUMBER (same goes with staffvanish, replacing vanish word with staffvanish)

sf.vanish.level.NUMBER means the level a player needs to have to be able to see the player vanishing. For default it is level 1 and is given by sf.vanish

sf.vanish.see.level.NUMBER means the level the online player has to be able to see a vanished player. For default regular players have 0 in level and sf.vanish.see permission sets you to level 1

sf.* permission sets you to max level.

The max levels can be configured in the config.yml file. High numbers are not recommended. This feature for default is disabled.

## Hooks with external plugins
Staff Facilities, in order to bring you a better experience hooks with other plugins. Hooking means that both plugins will communicate, in this case, to improve your secrecy.

The vanish system actually hooks with:
* Citizens: to avoid being talked while vanished.
* CMI: to avoid being set to AFK while vanished.
* DiscordSRV: to avoid being showed in commands such as "playerlist".
* Dynmap: to avoid being showed in the map while vanished.
* Essentials: to let the plugin know you are vanished so it can hide you of some of its features (such as /list).
* Pl3xMap: to avoid being showed in the map while vanished.
* ProtocolLib.
* SuperTrails: to avoid trails being showed while vanished.

### DiscordSRV and Vanish/StaffVanish
After DiscordSRV version 1.19.0 (released on june 2020), SF now hooks with this plugin preventing vanished players from appearing in commands such as "playerlist". If you want to prevent the join/quit message, add this permission to your staff players:discordsrv.silentjoin and discordsrv.silentquit

### TAB Plugins Compatible with Vanish
This are plugins I know that are compatible with StaffFaclities vanish system and from others plugins as well:
* [BungeeTabListPlus](https://www.spigotmc.org/resources/bungeetablistplus.313/) (by CodeCrafter47)
* [TAB](https://www.spigotmc.org/resources/bungeetablistplus.313/) (by NEZNAMY)
* [[Animated Tab] - TabList](https://www.spigotmc.org/resources/animated-tab-tablist.46229/) (by Toldi)