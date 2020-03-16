# Wathover and Staffwatch

This features are the core of spectating. When you enable them, you get into a staff mode where you can spectate your players while taking advantage of different tools. And the most fascinating thing is that when you get back to normal, you will be teleported to your last location with your last inventory and gamemode!

Both systems share similar features and configurations, one is intended to spectate regular players while with the other one you have some tools to spectate your staff!

You can find configurations for both systems close to line 600 and for the items at the bottom of the config.yml file!

# Watchover

When you enable watchover, your location, inventory and gamemode will be saved so when you disable it they can be restored!
Also some commands will be performed, to for example vanish you, and your inventory will be replaced with the watchover tools which you can also modify!

## Configuration Settings
This settings can be found close to line 600 of the config.yml file and the header is Watchover.

You can enable or disable:
* Creative: set creative gamemode to the player enabling watchover. You this permission to be given this: sf.watchover.creative
* Fakeleave: fakeleave the player when enabling watchover. For this you need to be allowed to perform the /fakeleave command. (Feature disabled for default)
* God: set the player with god mode and fly when enabling watchover. This will be called if player isnt allowed to be set to creative. You need to have this permission to be given this: sf.watchover.god
* ItemsDrop: allow dropping Watchover and Staffwatch items to the floor. If true, player will be able to drop them. (Feature disabled for default)
* KeepInventoryDie: allow keeping your inventory and xp level if you die while being in watchover.
* LastGameMode: allow saving the player's last gamemode before he turn watchover on, so when he turns it off he gets back the gamemode he had. If this is disabled, the Creative toggle wont work.
* LastLocation: allow saving the player's last location before he turn watchover on, so when he turns it off he gets back where he was.
* Nightvision: allow setting nightvision on the player when enabling watchover and to set it off when disabling watchover!
* Notification: allow to send a notification of who has toggled watchover on/off to players with sf.watchover.notification
* SaveInventory: allow saving the player's inventory before he turn watchover on, so when he turns it off he gets his old inventory back.
* StayInGamemode: if you want a player to stay in their gamemode when watchover gives them god enable this feature. If you set this to false, the player gamemode will be set to survival.
* Vanish: allow vanishing the player when enabling watchover and to unvanish the player when disabling watchover!
* VanishCommand: set the vanish command that will be issued when setting watchover on and off. For default it is the Staff Facilities vanish command.
* VanishDisableOff: allow disabling vanish when the player sets watchover off. If true, when you get out of watchover, your vanish will be removed and you will be seen.
* CommandsSystem: this is to enable the commands that will be performed when watchover is set on or off. This feature will be explained bellow.

## Commands System
This configuration section is close to line 650. Watchover Commands is a system that will execute a number of commands when you enable and disable watchover. This can be useful, for example, to add your player to a watchover permission group when he sets it on, and remove the player from that permission group when he leaves watchover.

In order for the commands to be executed, the player needs to have the permission for each command you configured. The permission will be like this: sf.watchover.command.LISTNUMBER (being LISTNUMBER the number you are setting for each command).

PerformedByPlayer: If this is true, then the player is performing the command (and will need permision to do it, if false, the CONSOLE is performing the command)

# Watchover and Staffwatch Items
Configuration for both items systems can be found at the end of the configuration file, close to line 1400. This will be explained for Watchover but works the same for Staffwatch.

You can configure the items that will be added to the player inventory when he toggles watchover mode on. You can add as many items as you want. You can follow my working example in the config.yml and/or edit it.

* The 1, 2, 3, etc. is the item number and it is just a way of organizing and if there is a problem, in the console error the number will be shown (or what you write).
* In DisplayName you can set the name of the item.
* In Material you can set the type of item it will be.
* Slot Number is the place of the inventory it will be located. Hotbar slots goes from 0 to 8. (Yes, there are 9 slots but it starts in 0)
* In event you can set two of them: INTERACT or INTERACTENTITY (will be explained later)
* In PerformsCommand you can set in Enable if you want a command to be performed. In PerformedByPlayer if true, player is performing the command, if false, CONSOLE is performing the command, and in command you can set the command that will be executed (without /)
* In PerformsAction you can set in Enable if you want an action to be performed. And in Action, the type of action. The actions list will be explained later.
* In both commands or actions you can use: %player% for both INTERACT and INTERACTENTITY, and you can use %target% ONLY in INTERACTENTITY (in INTERACT event it wont work as it doesnt recognize if a player is clicked or not)

## Events types
In events you can set the way the item will be called to perform its action or command. You can set two types of events, which will work different depending on what you are expecting the items to do:
* INTERACT: If you write INTERACT, then every time the player interacts witht he item (left or right click), the command or action will be performed.
* INTERACTENTITY: If you write INTERACTENTITY, then every time the player right clicks another player with the item, the command or action will be performed.

## Actions types
In actions you can set the action that the item will perform when called. An action, is some code Staff Facilities offers you to do something specific. Some actions, require target (this means that the event must be INTERACTENTITY) and some others just need the item to be clicked (which requires the event to be INTERACT). Here is the actions the plugin actually has:
* CPS: will perform a CPS test to the target ; This action requires INTERACTENTITY event
* FOLLOW: will ride a target player ; This action requires INTERACTENTITY event
* RANDOMTELEPORT: will randomly teleport you to a player ; This action requires INTERACT event
* STAFFVIEWER: will open the Staff Viewer GUI to see all online staff players ; This action requires INTERACT event
* XRAYFINDER: will open the xRay Finder GUI to see players below an specified Y block; This action requires INTERACT event