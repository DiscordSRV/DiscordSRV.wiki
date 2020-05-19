***
**Note: 🏗 This page is under construction.**
***  

### Table of Contents

> * [DiscordToMinecraft..](messages#DiscordToMinecraft)
> 	* `ChatMessageFormat`
> 	* `ChatMessageFormatNoRole`
> 	* `AllRolesSeparator`
> * [MinecraftChatToDiscordMessage..](messages#MinecraftChatToDiscordMessage)
> 	* `Format`
> 	* `FormatNoPrimaryGroup`  

[`ChatChannelHookMessageFormat`](messages#ChatChannelHookMessageFormat) | [`DiscordConsoleChannelFormat`](messages#DiscordConsoleChannelFormat) | [`DiscordChatChannelConsoleCommandNotifyErrorsFormat`](messages#DiscordChatChannelConsoleCommandNotifyErrorsFormat)  

> * [DiscordChatChannelListCommand..](messages#DiscordChatChannelListCommand)
> 	* `FormatOnlinePlayers`
> 	* `FormatNoOnlinePlayers`
> 	* `PlayerFormat`
> 	* `AllPlayersSeparator`)  
> * [MinecraftPlayer..](messages#MinecraftPlayer)
> 	* `JoinMessageFormat`
> 	* `FirstJoinMessageFormat`
> 	* `LeaveMessageFormat`
> 	* `DeathMessageFormat`
> 	* `AchievementMessagesFormat`
> * [ChannelTopicUpdater..](messages#ChannelTopicUpdater)
> 	* `ChatChannelTopicFormat`
> 	* `ConsoleChannelTopicFormat`
> 	* `ChatChannelTopicAtServerShutdownFormat`
> 	* `ConsoleChannelTopicAtServerShutdownFormat`)  

[`DiscordCommandFormat`](messages#DiscordCommandFormat)  

> * [DiscordChatChannelServer..](messages#DiscordChatChannelServer)
> 	* `StartupMessage`
> 	* `ShutdownMessage`  

[`ServerWatchdogMessage`](messages#ServerWatchdogMessage) | [`CodeGenerated`](messages#CodeGenerated) | [`DiscordAccountLinked`](messages#DiscordAccountLinked) | [`MinecraftAccountLinked`](messages#MinecraftAccountLinked)

Clicking on `🔗` will lead you to the exact line it's located at in the config of our source


---

### DiscordToMinecraft:
Placeholders:
* `%allroles%` All the user's roles separated by **`DiscordToMinecraftAllRolesSeparator`**
[Owner | Developer | Boss man]
* `%message%` The Message content. [Hello!]
* `%toprole%` The user's highest ranking role. [Owner]
* `%toproleinitial%` The first initial of the user's highest ranking role. [O]
* `%toprolecolor%` The approximate color of that role defined in **`DiscordChatChannelColorTranslations`** [&4]
* `%username%` The user's username/nickname if set [scarsz]
* `%channelname%` The name of the Discord channel the message is coming from. []
#### `DiscordToMinecraftChatMessageFormat`[🔗](https://config.discordsrv.com/messages/DiscordToMinecraftChatMessageFormat)
The format used when sending messages from Discord to Minecraft.
#### `DiscordToMinecraftChatMessageFormatNoRole`[🔗](https://config.discordsrv.com/messages/DiscordToMinecraftChatMessageFormatNoRole)
The format used when sending messages from Discord to Minecraft for the user with no roles.
#### `DiscordToMinecraftAllRolesSeparator`[🔗](https://config.discordsrv.com/messages/DiscordToMinecraftAllRolesSeparator)
The separator used in between roles in `%allroles%`

---

### MinecraftChatToDiscordMessage:
Placeholders (PlaceholderAPI supported):
* `%username%` raw player username
* `%displayname%` display name from things like nicknames
* `%message%` message content
* `%primarygroup%` the name of the user's primary group
* `%world%` name of world player is in
* `%worldalias%` alias of world player is in via Multiverse-Core
* `%date%` current date & time
* `%channelname%` the name of the channel that the message was sent in, if the message was sent in a channel at all
#### `MinecraftChatToDiscordMessageFormat`[🔗](https://config.discordsrv.com/messages/MinecraftChatToDiscordMessageFormat)
the format used when sending messages from Minecraft to Discord.
#### `MinecraftChatToDiscordMessageFormatNoPrimaryGroup`[🔗](https://config.discordsrv.com/messages/MinecraftChatToDiscordMessageFormatNoPrimaryGroup)
used in place of `MinecraftChatToDiscordMessageFormat` when no primary group for the player was found.

---

### `ChatChannelHookMessageFormat`[🔗](https://config.discordsrv.com/messages/ChatChannelHookMessageFormat)
This is a special message that's only used when a supported chat channel plugin is hooked.
It modifies what the message would be like in-game to include information related to the channel the message is from.  
Placeholders:
* `%channelcolor%` the color character corresponding to the channel
* `%channelname%` the literal name of the channel, usually the name only the server sees internally
* `%channelnickname%` the formal nickname of the channel, usually the name of the channel that players see
* `%message%` the message after processing through `DiscordToMinecraftChatMessageFormat`/`DiscordToMinecraftChatMessageFormatNoRole`
### `DiscordConsoleChannelFormat`[🔗](https://config.discordsrv.com/messages/DiscordConsoleChannelFormat)
This is the format used when sending a line from the console to the console channel, if enabled  
Placeholders:
* `%date%` current date & time
* `%level%` message severity level
* `%line%` line from the console  
### `DiscordChatChannelConsoleCommandNotifyErrorsFormat`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelConsoleCommandNotifyErrorsFormat)
Used when an error occurs with permissions for the player to run the command, not an error running the command itself. This is sent as a PM to the user.  
Placeholders:
* `%user%` the name of the user that tried running the command.
* `%error%` the reason for the error.  

---

### DiscordChatChannelListCommand [Format]:
#### `DiscordChatChannelListCommandFormatOnlinePlayers`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelListCommandFormatOnlinePlayers)
the message at the beginning of the list, before all of the player names.
#### `DiscordChatChannelListCommandFormatNoOnlinePlayers`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelListCommandFormatNoOnlinePlayers)
used instead for when no players are online
#### `DiscordChatChannelListCommandPlayerFormat`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelListCommandPlayerFormat)
the format of how each player should appear in the list  
Placeholders (PlaceholderAPI supported):
* `%username%`:     raw player username
* `%displayname%`:  display name from things like nicknames
* `%primarygroup%`: the name of the user's primary group
* `%world%`:        name of world player is in
* `%worldalias%`:   alias of world player is in via Multiverse-Core  
#### `DiscordChatChannelListCommandAllPlayersSeparator`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelListCommandAllPlayersSeparator)
the separator used in between players  

---

### MinecraftPlayer:
Placeholders (PlaceholderAPI supported):
* `%displayname%` display name from things like nicknames
* `%username%` raw player username
* `%date%` current date & time
#### `MinecraftPlayerJoinMessageFormat`[🔗](https://config.discordsrv.com/messages/MinecraftPlayerJoinMessageFormat)
* `%message%` join message as seen in-game
The message that gets broadcasted when a player joins the server.
#### `MinecraftPlayerFirstJoinMessageFormat`[🔗](https://config.discordsrv.com/messages/MinecraftPlayerFirstJoinMessageFormat)
* `%message%` join message as seen in-game
The message that gets broadcasted when a player joins for the first time.
#### `MinecraftPlayerLeaveMessageFormat`[🔗](https://config.discordsrv.com/messages/MinecraftPlayerLeaveMessageFormat)
The message that gets broadcasted when a player leaves.
#### `MinecraftPlayerDeathMessageFormat`[🔗](https://config.discordsrv.com/messages/MinecraftPlayerDeathMessageFormat)
The message that gets broadcasted on player death.  
Placeholder specific to this option:
* `%deathmessage%` Raw death message.  
#### `MinecraftPlayerAchievementMessagesFormat`[🔗](https://config.discordsrv.com/messages/MinecraftPlayerAchievementMessagesFormat)
The message that gets broadcasted when a player gets an achievement.
Placeholder specific to this option:
* `%achievement%` Title of the achievement/advancement.  

---

### ChannelTopicUpdater:
Placeholders:
* `%playercount%` current player count
* `%playermax%` maximum player count
* `%date%` current date
* `%totalplayers%` total amount of players to ever join the main world
* `%uptimemins%` amount of minutes since DiscordSRV has started
* `%uptimehours%` amount of hours since DiscordSRV has started
* `%motd%` motto of the day of the server
* `%serverversion%` server version such as Spigot-1.9
* `%freememory%` free memory of the JVM in MB
* `%usedmemory%` used memory of the JVM in MB
* `%totalmemory%` total memory of the JVM in MB
* `%maxmemory%` max memory of the JVM in MB
* `%freememorygb%` free memory of the JVM in GB
* `%usedmemorygb%` used memory of the JVM in GB
* `%totalmemorygb%` total memory of the JVM in GB
* `%maxmemorygb%` max memory of the JVM in GB
* `%tps%` average TPS of the server
#### `ChannelTopicUpdaterChatChannelTopicFormat`[🔗](https://config.discordsrv.com/messages/ChannelTopicUpdaterChatChannelTopicFormat)
message to set the chat channel's topic to every X seconds
#### `ChannelTopicUpdaterConsoleChannelTopicFormat`[🔗](https://config.discordsrv.com/messages/ChannelTopicUpdaterConsoleChannelTopicFormat)
message to set the console channel's topic to every X seconds
#### `ChannelTopicUpdaterChatChannelTopicAtServerShutdownFormat`[🔗](https://config.discordsrv.com/messages/ChannelTopicUpdaterChatChannelTopicAtServerShutdownFormat)
message to set the chat channel's topic when the server shuts down
#### `ChannelTopicUpdaterConsoleChannelTopicAtServerShutdownFormat`[🔗](https://config.discordsrv.com/messages/ChannelTopicUpdaterConsoleChannelTopicAtServerShutdownFormat)
message to set the console channel's topic when the server shuts down  

---

### `DiscordCommandFormat`[🔗](https://config.discordsrv.com/messages/DiscordCommandFormat)
This is the message sent to players when they run "/discord". It's recommended to leave command syntax as a part of this.  

---

### DiscordChatChannelServer:
#### `DiscordChatChannelServerStartupMessage`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelServerStartupMessage)
message to be sent when server starts; leave blank to disable
#### `DiscordChatChannelServerShutdownMessage`[🔗](https://config.discordsrv.com/messages/DiscordChatChannelServerShutdownMessage)
message to be sent when server shuts down; leave blank to disable  

---

### `ServerWatchdogMessage`[🔗](https://config.discordsrv.com/messages/ServerWatchdogMessage)
The watchdog constantly monitors the last time your server performed a game tick.
If the time since the last tick goes above the set interval in seconds, Discord messages can be triggered.  
Placeholders:
* `%guildowner%` The guild owner's mention tag.
* `%date%` The date & time when the message gets sent.  
### `CodeGenerated`[🔗](https://config.discordsrv.com/messages/CodeGenerated)  

Placeholders:
* `%code%` the code generated for the player to link their account with
* `%botname%` the name of the bot on Discord  
### `DiscordAccountLinked`[🔗](https://config.discordsrv.com/messages/DiscordAccountLinked)  
Placeholders:
* `%name%` the name of the Minecraft player that the user's Discord account was linked to
* `%uuid%` the uuid of the Minecraft player that the user's Discord account was linked to  
### `MinecraftAccountLinked`[🔗](https://config.discordsrv.com/messages/MinecraftAccountLinked)  
Placeholders:
* `%id%` the discord id of the Discord user that the user's Minecraft account was linked to
* `%username%` the discord name of the Discord user that the user's Minecraft account was linked to  

---

# References
1. Requires a server restart for changes to take effect.  

[¹]: messages#References