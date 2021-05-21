### API Usage

***

So, the API of this plugin is pretty easy to use and it's very easy to import into maven.

### Importing Into maven

* Create a ``libs`` folder inside of your project.
* Insert the JAR of the plugin into your ``libs`` folder.
* Inside of the poem.xml insert the following:

```xml
    <dependencies>
        <dependency>
            <groupId>xyz.damt</groupId>
            <artifactId>SoupPvP</artifactId>
            <version>LATEST</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/libs/souppvp.jar</systemPath>
        </dependency>
    <dependencies>
```

***

### Using the API

### Custom Events
Inside of the API there are custom events of which can be used. These custom events help you to customize and even use the plugin to it's max. The list of custom events are:

* ``CoinGainEvent`` - Applies whenever a player gains coins from kills.
* ``DeathGainEvent`` - Applies whenever a player dies.
* ``KillGainEvent`` - Applies whenever a player kills another.
* ``SoupUseEvent`` - Applies whenever a player uses a soup.
* ``KitApplyEvent`` - Applies whenever a player chooses a kit.

These custom events have their own configurability. You can use them wisely, if you'd like to see more on their usage, click [here](https://github.com/therealdamt/SoupPvP/blob/master/src/test/java/xyz/damt/APIExample.java).

### Main API Usage
There is also a main api to use inside of this plugin. You can access this API by using ``SoupAPI api = JavaPlugin.getPlugin(Soup.class).getSoupAPI();`` to get the api. The api has the following methods:

* ``getKills(UUID uuid)`` - Returns kills of the specified uuid.
* ``getDeaths(UUID uuid)`` - Returns deaths of the specified uuid.
* ``getCoins(UUID uuid)`` - Returns the coins of the specified uuid.
* ``getSoupsUsed(UUID uuid)`` - Returns the soups used of the specified uuid.
* ``getProfile(UUID uuid)`` - Returns the profile of the specified uuid.
* ``getKitByName(String name)`` - Returns a kit that of the specified name.

You can view more of the Main API Usage [here](https://github.com/therealdamt/SoupPvP/blob/9c981b3ac8e600173bfb0f12d7d026c760eb667e/src/test/java/xyz/damt/APIExample.java#L47).