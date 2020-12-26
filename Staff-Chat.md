# Staff Chat

Communicating with your staff is really important, that is why Staff Facilities offers you a Staff Chat.

It has been developed so you can secretly talk with your staff team in a private way. It is compatible with BungeeCord and also with DiscordSRV!

## Configuration Settings
This settings can be found close to line 820 of the config.yml file.

As placeholders you can use %name% to just put the name of the player, %displayname% to put the name with the rank/color the player has, %server% to put the server of player (only BungeeCord compatible) and %message% is to put the message the player is sending. Also, all StaffChat messages are compatible with PlaceholderAPI.

Firstly, you can set the format of the StaffChat messages that will be sent ingame! For default you have:
* StaffChatFormat: '&8[&bStaff Chat&8] &9%name%&7: &r&f%message%' (This one will be sent to non BungeeCord servers)
* StaffChatFormatBungee: '&8[&bStaff Chat &8- &b%server%&8] &9%name%&7: &r&f%message%' (This one will be sent to servers compatible with BungeeCord)
* StaffChatFormatDiscord: '&8[&bStaff Chat &8- &bDiscord&8] &9%name%&7: &r&f%message%' (This one is the one that will be sent from the discord channel if people talk there)

Secondly, you can set the format of the StaffChat messages that will be sent to your discord channel! For default you have:
* StaffChatFormatDiscordServer: '[Staff Chat] %name%: %message%' (This one will be sent if your server is not BungeeCord compatible)
* StaffChatFormatDiscordServerBungee: '[Staff Chat - %server%] %name%: %message%' (This one will be sent if your server is BungeeCord compatible)

And last but not least, you can also set an alias for staffchat. If you start your message with this alias, then the plugin will send your message to your staffchat even though you are not in staffchat mode. If you want the alias to be disabled, just leave it empty (like this: '')

## BungeeCord
You dont really need to do much to make StaffChat compatible with BungeeCord. You just need to enable BungeeCord compability with StaffFacilities and there you go! Explanation on how to do it can be found here: [BungeeCord Support Explanation](https://sfwiki.tk/index.php?page=faq)

## DiscordSRV
Making StaffChat compatible with DiscordSRV is really easy. First you need to install DiscordSRV which is explained here: [DiscordSRV Instalation](https://www.spigotmc.org/resources/discordsrv.18494/)

Then you need to check that in StaffFacilities' config.yml file that DiscordSRV hook is enabled. For this, go to GeneralHooks (close to line 380) and set DiscordSRV to true (for default it is true).

Now go to DiscordSRV's config.yml file. In Channels, add "sf:staffchat" as the game name channel, and then add the discord channel ID. Like in this example

**Channels: {"global": "000000000000000000","sf:staffchat": "111111111111111111"}**

Dont add sf:staffchat first because then DiscordSRV will use it as a general channel, and it will send server messages such as join/quit/death/etc. Also, as you are adding a new channel, you need to name the first one "global", as that is how DiscordSRV knows that there it needs to send chat/join/quit/death/etc messages.

This channel you create on your discord server, will receive staffchat messages from ingame and also will send the messages written there to people allowed to read staffchat messages.

### DiscordSRV and BungeeCord
As you might probably know, DiscordSRV wont be compatible with BungeeCord until the 2.0.0 version they are planning to release on Summer. So in the meantime, I made a workaround to make the hooking compatible with BungeeCord. What do you need to do? You just need to set the DiscordSRV hooking only in one server using Staff Facilities, just one.

Lets say you have 3 servers: A, B and C. And lets say all three servers are using StaffFacilities and are bungee compatible. Well, then you just need to follow my instructions and set DiscordSRV sf:staffchat channel only on one of those three servers, then StaffFacilities will do the rest. For this to work fine I recommend you to add DiscordSRV in the most crowded server you have.

### DiscordSRV and Vanish
SF hooks with this plugin preventing vanished players from appearing in commands such as "playerlist". If you want to prevent the join/quit message, add this permission to your staff players:discordsrv.silentjoin and discordsrv.silentquit
Also, if you use fakeleave, SF will send fake leave/join to your discord channel (only for players who send join/quit messages when they really do that. If you have silent join/quit permissions then no message will be sent)