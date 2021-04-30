## Setup the API

For repositories, more info can be found here: [jitpack](https://jitpack.io/#xtomyserrax/StaffFacilities)

### JAR
In case you want to manually add the API jar, you can download it here: [releases](https://github.com/xtomyserrax/StaffFacilities/releases)

### Maven Repository
If you are using Maven you can use this to download the dependency:

```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>

<dependency>
  <groupId>com.github.xtomyserrax</groupId>
  <artifactId>StaffFacilities</artifactId>
  <version>5.0.6.0</version>
</dependency>
```

### Gradle Repository
If you are using Gradle you can use this to download the dependency:

```xml
allprojects {
	repositories {
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
	implementation 'com.github.xtomyserrax:StaffFacilities:5.0.6.0'
}
```

## API
Once you have already added the API to your build path, you can start using our API. Remember to add StaffFacilities as a depend or soft-depend on your plugin.yml file!

### Events

All API events are located in the me.xtomyserrax.StaffFacilities.api.events package. Current Events:
* PlayerDutyEvent
* PlayerFakeleaveEvent
* PlayerStaffvanishEvent
* PlayerStaffwatchEvent
* PlayerVanishEvent
* PlayerWatchoverEvent

You can see what those events do and its methods here: [Events Package](https://github.com/xtomyserrax/StaffFacilities/tree/master/src/main/java/me/xtomyserrax/StaffFacilities/api/events)

### Vanish Check (without dependency)

```java
    public static boolean isVanished(Player player) {
        if (player.hasMetadata("vanished") && !player.getMetadata("vanished").isEmpty()) {
            return player.getMetadata("vanished").get(0).asBoolean();
        }
        return false;
    }
```

### Methods

All API methods are located in the me.xtomyserrax.StaffFacilities.SFAPI class. You can simply access them by doing SFAPI.isPlayerVanished(player);

You can check here: [SFAPI Class](https://github.com/xtomyserrax/StaffFacilities/blob/master/src/main/java/me/xtomyserrax/StaffFacilities/SFAPI.java)

```java
    /**
     * Returns if a player can see a hidden one.
     * @param p the player to check
     * @param hidden the vanished/staffvanished player
     * @return true if player can see the vanished/staffvanished player.
     */
    boolean canSee(Player p, Player hidden);

    /**
     * Returns if player is Vanished
     * @param p the player to test
     * @return whether or not the player is Vanished
     */
    boolean isPlayerVanished(Player p);
    
    /**
     * Returns if player is in staffchat
     * @param p the player to test
     * @return whether or not the player is in staffchat
     */
    boolean isPlayerInStaffchat(Player p);

    /**
     * Returns if player is StaffVanished
     * @param p the player to test
     * @return whether or not the player is StaffVanished
     */
    boolean isPlayerStaffVanished(Player p);

    /**
     * Returns if the player has Watchover enabled
     * @param p the player to test
     * @return whether or not the player has Watchover enabled
     */
    boolean isPlayerOnWatchover(Player p);

    /**
     * Returns if the player has Staffwatch enabled
     * @param p the player to test
     * @return whether or not the player has Staffwatch enabled
     */
    boolean isPlayerOnStaffwatch(Player p);

    /**
     * Returns if the player has Fly enabled
     * @param p the player to test
     * @return whether or not the player has Fly enabled
     */
    boolean isPlayerOnFlymode(Player p);

    /**
     * Returns if the player has Fly enabled
     * @param p the player to test
     * @return whether or not the player has God enabled
     */
    boolean isPlayerOnGodmode(Player p);

    /**
     * Returns if the player has Fakeleaved
     * @param p the player to test
     * @return whether or not the player has Fakeleaved
     */
    boolean isPlayerFakeleaved(Player p);

    /**
     * Returns if the player is on duty
     * @param p the player to test
     * @return whether or not the player is on duty
     */
    boolean isPlayerOnDuty(Player p);

    /**
     * Returns if the player has been frozen
     * @param p the player to test
     * @return whether or not the player is frozen
     */
    boolean isPlayerFrozen(Player p);

    /**
     * Returns if the server is in Maintenance Mode
     * @return whether or not the server is in Maintenance Mode
     */
    boolean isServerOnMaintenanceMode();

    /**
     * Returns if the chat is muted
     * @return whether or not the chat is muted
     */
    boolean isChatMuted();

    /**
     * Gets the number of staff on duty
     * @return the number of staff on duty
     */
    int staffOnDuty();

    /**
     * Gets the number of staff online
     * @param fakeLeave if fakeLeaved players should be included in the count
     * @return the number of staff online given if fakeLeaved staff should be counted
     */
    int staffOnline(boolean fakeLeave);

    /**
     * Gets a list of staff online on the server
     * @param fakeLeave if fakeLeaved players should be included
     * @return an {@link ArrayList} of staff who are online (or who appear online)
     */
    ArrayList<Player> staffList(boolean fakeLeave);

    /**
     * Gets a list of staff who are presently on duty
     * @return an {@link ArrayList} of staff who are presently on duty
     */
    ArrayList<Player> staffOnDutyList();

    /**
     * Gets a list of all players who are vanished
     * @return an {@link ArrayList} of all vanished players
     */
    ArrayList<Player> vanishedPlayersList();

    /**
     * Gets a list of all players who are StaffVanished
     * @return an {@link ArrayList} of all players who are StaffVanished
     */
    ArrayList<Player> staffvanishedPlayersList();

    /**
     * Gets a list of all players who are fakeleaved
     * @return an {@link ArrayList} of all players who are fakeleaved
     */
    ArrayList<Player> fakeleavedPlayersList();

    /**
     * Gets a list of all players who are XRay Suspects
     * @return an {@link ArrayList} of all players who are suspected XRayers
     */
    ArrayList<Player> xRaySuspectPlayers();
```

### Example

Prevent players that are off duty to vanish.

```java
@EventHandler(ignoreCancelled=true)
public void onVanishEvent(PlayerVanishEvent e) {
    Player player = e.getPlayer();
    if (!SFAPI.isPlayerOnDuty(player)) {
        event.setCancelled(true);
        player.sendMessage("You must be On Duty to vanish");
    }
}
```