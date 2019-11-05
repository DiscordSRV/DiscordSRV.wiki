![DiscordSRV](https://camo.githubusercontent.com/9cc1efdcac8dbb65b27fce0fd960e9bb306484d3/687474703a2f2f692e696d6775722e636f6d2f56544a746c6c692e706e67)

# DiscordSRV
**The most powerful, configurable, open-source Discord bridge plugin out there.**

![Discord-icon](https://cdn.discordapp.com/emojis/230375733996814336.png?size=16) [DiscordSRV on Discord](http://scarsz.me/discord) - come here for quick support and to tell us feature requests  
![SpigotMC-icon](https://www.spigotmc.org/favicon.ico) [DiscordSRV on SpigotMC](https://www.spigotmc.org/resources/discordsrv.18494/) - project page on spigotmc.org  
![BukkitDev-icon](https://bukkit.org/favicon.ico) [DiscordSRV on BukkitDev](https://dev.bukkit.org/projects/discordsrv) - project page on dev.bukkit.org  
~![Jenkins-icon](https://jenkins.io/favicon-16x16.png) [DiscordSRV's build server](http://ci.scarsz.me/project.html?projectId=DiscordSRV) - get the absolute latest builds (or old ones) here~  
Currently, builds are handled in the [#builds](https://discordapp.com/channels/135634590575493120/393152728043487243/) channel of our [Discord](http://scarsz.me/discord) server.

_All versions of DiscordSRV support Craftbukkit/Spigot from Minecraft 1.7.9 to Minecraft 1.14.4+_

## Features
- Bridge between Minecraft and Discord chats
- Forward your Minecraft Console to a text channel
- Highly customizable
- Support for popular chat plugins (EssentialsChat, HeroChat, LegendChat, LunaChat, MChat, TownyChat, UltimateChat, VentureChat, etc.)

## Intended usage
By using this plugin, you are able to give players the ability to chat in-game with players on your Discord server as well as having people on the Discord server be able to chat with people in the server - This can be useful for players that still want to communicate with players in-game, but can't access the Minecraft server for whatever reason.

This plugin also has a remote console feature. You can designate a text channel for the plugin to forward console messages to, which also run all messages sent as commands by the server console. (You should restrict sending this channel to a developer or high ranking role only.) Due to how Discord's permissions work, you can have some server roles have access to see the console, while also not allowing them to send messages in that channel, thus creating a read-only console for trusted staff members.

Both chat and console are toggleable through the configuration file. Some, but not all, options can be refreshed with `/discord reload`, by an OP.

## Installation

_If you wish for more detailed instructions visit the [Installation](Installation) page!_

- Create a new application at https://discordapp.com/developers/applications/ and click "New Application"
- On the application's `Bot` page, click "Add Bot" and then confirm
- Install the plugin, run & stop the server, then open the configuration file
- Paste in the token from the application page to the config
- Go to https\://discordapp.com/oauth2/authorize?scope=bot&client_id=1234567890, replacing the client_id value with your application's client ID (in the `General Information` tab) and authorize the bot to your server
- In the config.json file, input your global chat channel's ID under "global"  
If you use a chat plugin with channel support (like the list of supported plugins in [Features](Features)) you can set up more channels here with their linked Discord channels.  
_For reference, to obtain a channel ID, go to the cog on the bottom left of Discord, go to the appearances tab, enable developer mode. From there you can right click a guild, channel, user or role and there will be a "Copy ID" option_
- Optionally add a console channel's ID in the main config.yml
- Give your bot rights to read/write and manage channels
- Run through all the config's options, you'll be surprised with how many features this plugin has
- Have fun!

## Donations
First off, thank you from the bottom of my heart for the pizza. If you would like to donate, please send it as friends/family through PayPal to truescarsz@gmail.com - in the note put your Discord username and if you're in DiscordSRV's channel you'll be set as a donator and you'll receive some neat perks in the future. If you donated without the note, send me a PM on Discord and I'll manually check it.

## Developers
If you want to interface DiscordSRV with your plugin, you can do so by adding the Maven dependency or adding the plugin jar (DiscordSRV version 11.0+) to your project, extending `DiscordSRVListener`, then overriding the methods in it. For an example of this, see https://github.com/DiscordSRV/DiscordSRV-ApiTest. Be sure to add "DiscordSRV" to your plugin's plugin.yml depends or softdepends list.

### Maven
```
<repository>
    <id>Scarsz-Nexus</id>
    <url>https://nexus.scarsz.me/content/groups/public/</url>
</repository>

...

<dependency>
    <groupId>com.discordsrv</groupId>
    <artifactId>discordsrv</artifactId>
    <version>1.16.6</version>
    <scope>provided</scope>
</dependency>
```

### Gradle
```
repositories {
    maven { url 'https://nexus.scarsz.me/content/groups/public/' }
}

dependencies {
    compile 'com.discordsrv:discordsrv:1.16.6'
}
```

## Data usage
### Data collection
Anything and everything shown at https://bstats.org/plugin/bukkit/DiscordSRV will be visible to the public with your server included in the statistics. This is only for statistics; no private information of your server is sent. If you don't want your server included in this, specify the config option `MetricsDisabled` and set it to `true` in the config.yml file.

### Update checking
I have absolutely no clue why you would want to disable this, but if you do, specify the config option `UpdateCheckDisabled` and set it to `true` in the config.yml file.
