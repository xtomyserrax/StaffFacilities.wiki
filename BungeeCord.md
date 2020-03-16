# BungeeCord
Staff Facilities offers you BungeeCord support, so you can use relevant information between all your servers.

## How to enable BungeeCord support?
To add compability with StaffFacilities and BungeeCord you have to follow this instructions:

1. Download StaffFacilities jar and put it in all your servers plugins folder.
2. Put the same jar in your network plugins folder.
3. Load your servers and your network.
4. StaffFacilities will create a config.yml file in all your servers and your network. In each server you want SF to be compatible with BungeeCord, go to the config.yml, to the Enable section and set BungeeCord to true. (close to line 31)
5. Type /sf reload and now Staff Facilities is compatible with BungeeCord.

Note: Please take into account that you can enable/disable which features are Bungee compatible in each server in the config.yml file close to line 250. And also you can edit the features that only work with BungeeCord in the bungeeconfig.yml file (in the network's plugins folder).

## BungeeCord Features
The plugin actually offers you this BungeeCord compatible features:
* **Vanish and Staffvanish compability.** Stay hidden from /glist and /find from players not allowed to see vanished/staffvanished players. The permission to be allowed to see vanished players in those commands is sf.vanish.see and sf.staffvanish.see (take into account that this permissions are bungee level and are not compatible with vanish levels)
* **NetworkSpy.** A command which will show you all the commands performed by players in your network. You can config which commands are going to be sent to staff in the bungeeconfig.yml file in your Network server. Also you can blacklist servers.
* **StaffChat.** Be able to talk with your staff from across all your servers. Also compatible with the DiscordSRV staffchat hook.
* **Answer command.** Send and receive answers in any server.
* **Helpme command.** Request for help to staff in any server.
* **Report command.** Report things to staff in any server. (data will only be saved in the server it was reported).
* **Placeholder %stafffacilities_bungeetotal%.** Shows the total amount of players connected through all the network servers without considering vanished and staffvanished ones.
* More things to be added! Give ideas and stay tunned!