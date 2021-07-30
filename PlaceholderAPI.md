# PlaceholderAPI
Staff Facilities offers you PAPI support, so you can use placeholders from other plugins in StaffFacilities and also use some placeholders from SF in other plugins!

SF is also compatible with MVdWPlaceholderAPI, the only difference is that placeholders from PAPI are like this: %stafffacilities_dutysize% and placeholders from MVdW are: {stafffacilities_dutysize}

## How to install PAPI Support?
To add compability between StaffFacilities and PlaceholderAPI you have to follow this instructions:

For **PlaceholderAPI**:
1. Download the latest version of Staff Facilities and PlaceholderAPI.
2. Put both jars in the plugins folder and start your server.
3. Stop your server and then start it.
4. Run this command: /papi ecloud download StaffFacilities
5. Run this command: /papi reload

For Manual installation: https://api.extendedclip.com/expansions/stafffacilities/

Everytime you need to update the expansion, you just need to follow instruction number 4 and 5 (of course always have SF and PAPI up to date).

Note: for **MVdWPlaceholderAPI** you just need to have any MAXIMDVW plugin and to have the hook enabled in the config.yml file (it is enabled for default), then everything is done automatically.

## Placeholders
This are the actual placeholders SF has so you can use them with other plugins. All examples will be done as if you used them with PAPI.

For example, you may put in a message plugin: Staff on duty: **%stafffacilities_dutysize%**/**%stafffacilities_staffonline%** ; This will show the staff on duty and the staff online!
This example would result as: Staff on duty: **2**/**5** (2 On Duty, 5 Staff Online)

### Placeholder List:
* %stafffacilities_bungeetotal% ; Will say the amount of online players in the entire network without counting vanished/staffvanished ones.
* %stafffacilities_staffonline% ; Will say the amount of staff online
* %stafffacilities_onlineplayers% ; Will say the amount of online players except the ones vanished or staffvanished
* %stafffacilities_dutysize% ; Will say the amount of players on duty
* %stafffacilities_ischatmuted% ; Will say with a true or false if the chat is muted
* %stafffacilities_playergamemode% ; Will say the player's gamemode
* %stafffacilities_isplayerfrozen% ; Will say with a true or false if the player is frozen
* %stafffacilities_maintenancemode% ; Will say with a true or false if the server is in maintenance mode
* %stafffacilities_amountofreports% ; Will say the amount of reports
* %stafffacilities_onduty% ; Will say with a true or false if the player is on duty
* %stafffacilities_ongodmode% ; Will say with a true or false if the player is on god mode
* %stafffacilities_onfly% ; Will say with a true or false if the player has fly activated
* %stafffacilities_vanished% ; Will say with a true or false if the player is vanished
* %stafffacilities_fakeleaved% ; Will say with a true or false if the player is fakeleaved
* %stafffacilities_watchovered% ; Will say with a true or false if the player is on watchover
* %stafffacilities_staffwatched% ; Will say with a true or false if the player is on staffwatch
* %stafffacilities_staffvanished% ; Will say with a true or false if the player is staffvanished
* %stafffacilities_tab_duty% ; Will set the OnDuty prefix if player is on duty. If player is offduty it wont set a message.
* %stafffacilities_tab_fakeleave% ; Will set the Fakeleft prefix if player is fakeleaved. If player is not fakeleaved it wont set a message.
* %stafffacilities_tab_freeze% ; Will set the Frozen prefix if player is frozen. If player is not frozen it wont set a message.
* %stafffacilities_tab_staffvanish% ; Will set the StaffVanished prefix if player is staffvanished. If player is not staffvanished it wont set a message.
* %stafffacilities_tab_vanish% ; Will set the Vanished prefix if player is vanished. If player is not vanished it wont set a message.