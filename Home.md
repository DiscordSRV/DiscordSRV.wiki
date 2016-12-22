![DiscordSRV](https://camo.githubusercontent.com/9cc1efdcac8dbb65b27fce0fd960e9bb306484d3/687474703a2f2f692e696d6775722e636f6d2f56544a746c6c692e706e67)

# DiscordSRV
**The most powerful, configurable, open-source Discord bridge plugin out there.**

![Discord-icon](https://androkai.net/bilder/discord_favicon.ico) [DiscordSRV's Discord channel](https://discord.gg/0kyJX9eYcsFcdzPa) - come here for quick support and to tell us feature requests  
![Jenkins-icon](https://androkai.net/bilder/jenkins_favicon.ico) [Build server](http://scarsz.tech:8080/job/DiscordSRV/) - get the absolute latest builds (or old ones) here  
![BukkitDev-icon](https://bukkit.org/favicon.ico) [DiscordSRV on BukkitDev](https://dev.bukkit.org/bukkit-plugins/discordsrv/) - project page on dev.bukkit.org  
![SpigotMC-icon](https://www.spigotmc.org/favicon.ico) [DiscordSRV on SpigotMC](https://www.spigotmc.org/resources/discordsrv.18494/) - project page on spigotmc.org

_All versions of DiscordSRV support Craftbukkit/Spigot up from Minecraft 1.7.9_

## Features
- Bridge Minecraft and Discord chats
- Console-channel - manage your server from everywhere
- Highly customize-able
- Support for popular chat-plugins (EssentialsChat, HeroChat, LegendChat, LunaChat, MChat, TownyChat, VentureChat, ...)
- Support for popular vanish-plugins (Essentials, VanishNoPacket, SuperVanish, PremiumVanish)

## Intended usage
Using this plugin, you are able to give players the ability to chat in-game with players on your Discord server as well as having people on the Discord server be able to chat with people in the server - this is useful for the situation of someone not being at their computer and being able to talk in-game.

As well as that, this plugin also has a remote console feature. You can designate a text channel for the plugin to listen on where messages sent to that channel are run as commands by the server console. You should restrict sending this channel to a developer or high ranking role only. Due to how Discord's permissions work, though, you can have some server roles being able to see the console, yet not being able to send messages in that channel, thus creating a read-only console for trusted staff members.

Both the chat and console link are togglable through the configuration file. Some, but not all, options can be refreshed with `/discord reload`, by an OP. VanishNoPacket's permissions like silent join/quit, fake join/quit, and join without announce are checked when sending player join messages in the chat channel.

## Installation

_If you wish for more detailed instructions visit the [Installation](https://github.com/Scarsz/DiscordSRV/wiki/Installation)-page!_

- Create a new application at https://discordapp.com/developers/applications/me/create
- On the application's page, click "Create a Bot User" and confirm
- Install the plugin, run & stop the server, then open the configuration file
- Paste in the token from the application page to the config
- Go to https://discordapp.com/oauth2/authorize?scope=bot&client_id=1234567890, replacing the client_id value with your application's client ID and authorize the bot to your server
- In the channels.json file, input your global chat channel's ID under "global"  
If you use a chat-plugin with channel-support like HeroChat, LegendChat, LunaChat, TownyChat or VentureChat you can set up more channels here with their linked Discord-channels.  
_For reference, to obtain a channel ID, go to the cog on the bottom left of Discord, go to the appearances tab, enable developer mode. From there you can right click a guild, channel, user or role and there will be a "Copy ID" option_
- Optionally add a console channel's ID in the main config.yml
- Give your bot rights to read/write and manage channels
- Run through all the config's options, you'll be surprised with how many features this plugin has
- Have fun!

## Commands
`/discord`  
Shows the message set for `DiscordCommandFormat` in `config.yml`

`/discord help` or `/discord ?`  
Get a full list of DiscordSRV's commands you're allowed to use.

`/discord toggle`  
`/discord subscribe`  
`/discord unsubscribe`  
Enable/disable receiving messages from Discord for yourself.

`/discord bcast <message>` - AdminCommand  
Send a message from console to your Discord-server's global-channel.

`/discord setpicture <url>` - AdminCommand  
Set the avatar for the bot within Discord.

`/discord reload` - AdminCommand  
Reload the plugin - Keep in mind that some changes need a restart!

`/discord debug` - AdminCommand  
This sends information for debugging to hastebin.com and returns you a link. If you need help with debugging visit us on [Discord](https://discord.gg/0kyJX9eYcsFcdzPa) and send us the link. You can also use the command within Discord by typing `debug` in any channel but you need to be owner of the server for this.

## Permissions
`discordsrv.chat`  
Allows people to have their chat sent to Discord. Go figure. Given by default, only exists so you can negate this permission from people/groups.

`OP`  
All admin commands for DiscordSRV require you to be an OP.

`discordsrv.silentjoin` *available since DiscordSRV v12.2*  
`discordsrv.silentquit`  *available since DiscordSRV v12.2*  
You need these permissions to hide join/quit messages.

`vanish.fakeannounce` *available till DiscordSRV v12.1*  
If you're using a vanish-plugin this permission is needed to fake join/quit messages.

`vanish.silentjoin` *available till DiscordSRV v12.1*  
`vanish.silentquit` *available till DiscordSRV v12.1*  
`vanish.joinwithoutannounce` *available till DiscordSRV v12.1*  
If you have VanishNoPacket installed DiscordSRV checks for this permissions to hide join/quit messages.

`essentials.silentjoin` *available till DiscordSRV v12.1*  
`essentials.silentquit` *available till DiscordSRV v12.1*  
If you have Essentials installed DiscordSRV checks for this permissions to hide join/quit messages.

## FAQ
### How do I fix the error "Unsupported major.minor version 52.0?"
Update the server's Java JRE version to `Java 8` or contact your server provider and ask for an upgrade.

### I reloaded the plugin/server and now it won't work.
Restart your server.

### When I join/quit my server, a message isn't sent in the chat channel for me. What gives?
You have one of DiscordSRV's permissions to join/quit silently. To disallow this, give yourself or the group one of the following permissions depending on what you want to deactivate.
```
groups:
  Owner:
    permissions:
    - -discordsrv.silentjoin
    - -discordsrv.silentquit
    - '*' <-- every other "positive" permission like this one should be AFTER the negated ones
```

### My console is spamming "waiting 1 ms"- how do I turn that off?
Open the config and change the `RateLimitSleepVerbose` option to `false`

### The plugin crashs at serverstart reporting "java.lang.NoClassDefFoundError: com/scarsz/discordsrv/jda/managers/AccountManager"
The Discord-API "[JDA](https://github.com/DV8FromTheWorld/JDA)", DiscordSRV is using needs something called ASM5 to work. You're apparently running a server with an old ASM version like KCauldron / Thermos. Sadly this is a server software dependent problem and we are unable to fix it within DiscordSRV.

#### Fix for Thermos
The SpecialSource library included with Thermos uses ASM4. Updating it to the latest version will fix the issue.

Instructions for updating to ASM5:

    1. Navigate to the libraries\net\md-5\SpecialSource\1.7-SNAPSHOT folder of the server
    2. Delete the SpecialSource-1.7-SNAPSHOT.jar jar file
    3. Download SpecialSource v1.7.4 from http://central.maven.org/maven2/net/md-5/SpecialSource/1.7.4/SpecialSource-1.7.4.jar
    4. Copy the jar file to the libraries\net\md-5\SpecialSource\1.7-SNAPSHOT folder
    5. Rename the jar file you just copied to SpecialSource-1.7-SNAPSHOT.jar

#### Fix for (K)Cauldron
We're sorry but there is no known fix at the moment. Ask the KCauldron team to update to ASM5.

## Donations
First off, thank you from the bottom of my heart for the pizza. If you would like to donate, please send it as friends/family through PayPal to truescarsz@gmail.com - in the note put your Discord username and if you're in DiscordSRV's channel you'll be set as a donator and you'll receive some neat perks in the future. If you donated without the note, send me a PM on Discord and I'll manually check it.

## Developers
If you want to interface DiscordSRV with your plugin, you can do so by adding the Maven dependency or adding the plugin jar (DiscordSRV version 11.0+) to your project, extending `DiscordSRVListener`, then overriding the methods in it. For an example of this, see https://github.com/Scarsz/DiscordSRV-ApiTest. Be sure to add "DiscordSRV" to your plugin's plugin.yml depends or softdepends list.
```
<repository>
    <id>Scarsz-Jenkins</id>
    <url>http://scarsz.tech:8080/plugin/repository/everything/</url>
</repository>

...

<dependency>
    <groupId>github.scarsz.discordsrv</groupId>
    <artifactId>DiscordSRV</artifactId>
    <version>13.0</version>
    <scope>provided</scope>
</dependency>
```

## Data usage
### Data collection
Anything and everything shown at http://mcstats.org/plugin/DiscordSRV/view will be visible to the public with your server included in the statistics. This is only for statistics, no private information of your server is sent. If you don't want your server included in this, specify the config option `MetricsDisabled` and set it to `true` in the config.

[![statistics](http://i.mcstats.org/DiscordSRV/Global+Statistics.borderless.png)](http://mcstats.org/plugin/DiscordSRV/view#Global+Statistics)

### Update checking
I have absolutely no clue why you would want to disable this, but if you do, set the `UpdateCheckDisabled` config option to `true`.