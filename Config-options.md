***
**Note: 🏗 This page is under construction and some parts are probably not up to date.** (Updated as of DiscordSRV v1.17.1)
***


When you first start up DiscordSRV, a new `config.yml` and `messages.yml` is automatically generated within `plugins/DiscordSRV/`. These config files contain lots of comments to explain all the different config options.

Latest config from stable branch: [config.yml](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml) | [messages.yml](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/messages/en.yml)  
Latest config from development branch: [config.yml](https://github.com/DiscordSRV/DiscordSRV/blob/develop/src/main/resources/en/config.yml) | [messages.yml](https://github.com/DiscordSRV/DiscordSRV/blob/develop/src/main/resources/messages/en.yml)  

The explanations below are here to better explain what each option does.

# config.yml

## [ConfigVersion](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L2)
This is for the plugin to handle config updates. This is not something you should modify manually.

## [BotToken](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L5) [Server Restart Required]
This is the token that your bot will use to connect to DiscordSRV. You can find it at the developer page for your bot. https://discordapp.com/developers/applications/me

**Example:**
```yml
BotToken: "MjE5NTE5OTk0MDUxMDM1MTQ3.CqTCYw.SFAbKtfK3ydTy1jx2-fTHUJqsPo"
```

## [Channels](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L11) 
This is a list of Minecraft text channels and their discord equivalent. The first channel in the list is used as the main channel. All additional messages like start/stop/join/quit/death/etc go to it.

The format is `"Minecraft-Channel-Name": "Discord-Channel-ID"`. If you have no special chat channel plugin installed, the default is always **`global`**. In Discord you can get a channel's ID by right clicking a channel and choosing "Copy ID" after enabling Developer Mode in settings → Appearance → Developer Mode.

**Example:**
```yml
Channels: {"global": "219559668236681216"}
```

If you have a plugin installed that supports additional chats, you can define more than one pair of linked channels. What you **can't** do is have multiple "Channels" with the same ID or Channel name.

**Example:**   
```yml
Channels: {"global": "219559668236681216", "admin": "221419146028646401"}
```

**Supported chat channel plugins:**   
Herochat, Legendchat, LunaChat, TownyChat, UltimateChat, VentureChat, etc.

## [DiscordConsoleChannelId](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L14) 
This is the ID of the channel in which the Minecraft server console will be forwarded. To disable this feature set it to `""`. It is highly recommended that you do not use the same Discord channel for chat and console!

**Example:**   
```yml
DiscordConsoleChannelId: "219559838890459137"
```

## [Debug Options](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L16) 
* DebugLevel
* DebugJDA

These options allow you to debug several parts of DiscordSRV. It is recommended that you do not touch these unless specifically needed.

**Default:**
```yml
DebugLevel: 0
DebugJDA: false
```

## [CancelConsoleCommandIfLoggingFailed](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L22) 

This option disables running a console command through discord if logging is unsuccessful.

**Default:**
```yml
CancelConsoleCommandIfLoggingFailed: true
```

## [RespectChatPlugins](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L23) 
This option makes it so if another chat plugin cancels a chat event, it doesn't get processed by DiscordSRV.

**Default:**
```yml
RespectChatPlugins: true
```

## [ForcedLanguage](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L24) [Server Restart required]
This option force changes the language to the specified type.

**Currently Supported Languages:** `[EN,FR,DE,JA,KO,NL,ES,RU,ET,ZH]`

## [Experimental_ Options](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L25) [Not fully Supported]
**JDBC** - This allows the ability to connect to databases that are supported by JDBC, with MYSQL as default.
```yml
Experiment_JdbcAccountLinkBackend: "jdbc:mysql://HOST:PORT/DATABASE?useSSL=false"
Experiment_JdbcTablePrefix: "discordsrv"
Experiment_JdbcUsername: "username"
Experiment_JdbcPassword: "password"
```
**Webhook** - Replaces minecraft messages with a webhook of the minecraft player's  username and skin
```yml
Experiment_WebhookChatMessageDelivery: false  
```
**MCDiscordReserializer** - Transforms minecraft messages formatted with format codes into Discord format, and vice versa  
(`&lHello &oWorld` -> "**Hello** *World*" <- `**Hello** *World*`)
```yml
Experiment_MCDiscordReserializer: false  
```
## [WebhookAvatarsAre3d](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L31)
Makes the Webhook Avatar 3D
```yml
WebhookAvatarsAre3d: false
```

## [PrintGuildsAndChannels](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L32)
Prints Guilds and Channels in the console on startup
```yml
PrintGuildsAndChannels: true
```

## [ForceTLSV12](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L33)
Force set SSL to TLSv1.2
```yml
ForceTLSv12: true
```

## SponsorPebbleHost
Send a sponsored message on startup on how good [PebbleHost](https://pebblehost.com/) is with our promo code `DiscordSRV` at checkout for 15% off the first three bills.
```yml
SponsorPebbleHost: true
```



## [DisabledPluginHooks](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L39) 
This is a list of disabled Plugin hooks. It is highly not recommended to mess with this option.

**Example:** _not case sensitive_   
```yml
DisabledPluginHooks: ["townychat"]
```

**[Available hooks are:](https://github.com/DiscordSRV/DiscordSRV/tree/master/src/main/java/github/scarsz/discordsrv/hooks)**  
* [**Chat**](https://github.com/DiscordSRV/DiscordSRV/tree/master/src/main/java/github/scarsz/discordsrv/hooks/chat)
    * `FancyChat, Herochat, LegendChat, LunaChat, TownyChat, UltimateChat, VentureChat`
* [**Vanish**](https://github.com/DiscordSRV/DiscordSRV/tree/master/src/main/java/github/scarsz/discordsrv/hooks/vanish)
    * `Essentials, PhantomAdmin, SuperVanish, VanishNoPacket`
* [**World**](https://github.com/DiscordSRV/DiscordSRV/tree/master/src/main/java/github/scarsz/discordsrv/hooks/world)
    * `Multiverse`  
* `Vault`

## DiscordGameStatus 
This is the game information "Playing ..." shown for the bot in Discord.

**Example:**   
```yml
DiscordGameStatus: "Minecraft"
```

# [Chat Channel Information](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L44)
**DiscordChatChannelDiscordToMinecraft:**   
Whether or not to send messages from Discord to Minecraft. Either true or false

**DiscordChatChannelMinecraftToDiscord:**   
Whether or not to send messages from Minecraft to Discord. Either true or false

**DiscordChatChannelTruncateLength:**   
Maximum length of messages from Discord to Minecraft, longer messages are going to be cut off and the discord message will be reacted with "💬 ❗".

**DiscordChatChannelPrefix**
The character(s) required at the start of a message for it to be sent from Minecraft to Discord. Set to "" to not require a prefix.

**DiscordChatChannelRolesAllowedToUseColorCodesInChat**
States which roles are enabled to use colors when sending messages from Discord to Minecraft. Set to [] to disable.

**DiscordChatChannelBroadcastDiscordMessagesToConsole**
Whether or not to print messages sent to Discord in Minecraft console.

**DiscordChatChannelColorTranslations**
States which codes are replaced with which colors. Author needs to have at least one of the roles stated in DiscordChatChannelRolesAllowedToUseColorCodesInChat for this to work. Don't change unless you know what you are doing.

# [Console Channel Information](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L98) 
The console channel is the text channel that receives messages which are then run as server commands by the console as well as having the server's console being streamed to line by line.

**DiscordConsoleChannelLogRefreshRateInSeconds**
Rate in seconds between new lines being sent. Unless you want really fast log, leave it at default. If you change it below 1.5 you can get ratelimited, so the bot is blocked from sending messages for a short time.

**DiscordConsoleChannelUsageLog**
The file that logs all commands being executed by users in the console channel, and only those commands. Commands executed either in Minecraft or using the server console directly are not logged.

**DiscordConsoleChannelBlacklistActsAsWhitelist**
If the command blacklist should be interpreted as whitelist, so that only the commands on the list can be executed using the console channel. Either true (whitelist mode) or false (blacklist mode).

**DiscordConsoleChannelBlacklistedCommands**
The blacklisted (or whitelisted) commands for the console channel. Include commands with huge outputs (Discord messages can only be 2000 characters long), commands bypassing the security system, etc. Replace with [] to not blacklist any commands.

**DiscordConsoleChannelDoNotSendPhrasesActsAsWhitelist**
If the DoNotSendPhrases-List is used as whitelist. If true, only matching messages are sent.

**DiscordConsoleChannelDoNotSendPhrases**
Phrases wrapped in quotation marks that should not be sent to the console channel

**DiscordConsoleChannelRegexFilter**
The Regex-Filter to be applied to messages from the console sent to Discord. If you are unfamiliar with Regex, it is likely that you don't need this option.

**DiscordConsoleChannelRegexReplacement**
What the Regex-Filter matches are replaced with.

**DiscordConsoleChannelLevels**
The different debug levels send to the console. Options are "debug", "info", "warn", "error". If you have no idea what those are, leave at default.

# [Chat Channel Command Execute Command](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L124) 
These options control the ability to say "!c kick Notch", or whatever the prefix is to run a command, as the console, from a registered chat channel.

**DiscordChatChannelConsoleCommandEnabled**
If this feature is enabled at all. Set to false to disable.

**DiscordChatChannelConsoleCommandNotifyErrors**
Whether or not to send a user who tries to run a command without permission a message that they don't have permission.

**DiscordChatChannelConsoleCommandPrefix**
Prefix to use for console commands, for example `!console`, `?c` or `command`.

**DiscordChatChannelConsoleCommandRolesAllowed**
List of roles for which this feature is enabled. If you don't want anyone to be able to use it, set DiscordChatChannelConsoleCommandEnabled to false.

**DiscordChatChannelConsoleCommandWhitelist**
List of commands that can be run using the prefix set in DiscordChatChannelConsoleCommandPrefix and the command, e.g. `!c tps`

**DiscordChatChannelConsoleCommandWhitelistBypassRoles**
List of roles which can bypass the whitelist, e.g. execute any command. Set to [] to disable.

**DiscordChatChannelConsoleCommandWhitelistActsAsBlacklist**
Whether or not to use the whitelist in blacklist mode, e.g. all commands except for listed ones can be run.

**DiscordChatChannelConsoleCommandExpiration**
Time in seconds until the response to a command is automatically removed. Set to 0 to disable.

**DiscordChatChannelConsoleCommandExpirationDeleteRequest**
Whether or not to also remove the original, user-sent command as well.

# [Chat Channel Playerlist Command](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L148) 
All the config stuff for the playerlist command

**DiscordChatChannelListCommandEnabled**
Whether or not this command is enabled.

**DiscordChatChannelListCommandMessage**
The required message for the playerlist to be sent, for example `!playerlist`, `list`, `[players]` (don't actually use the last one, it is hard to type on non-english keyboards)

**DiscordChatChannelListCommandExpiration**
Time in seconds until the playerlist-message is going to be deleted again. Set to 0 to disable.

**DiscordChatChannelListCommandExpirationDeleteRequest**
Whether or not the requesting message should be deleted as well.

# [Chat Channel Blacklisted Phrases & RegEx](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L161)
**DiscordChatChannelBlockedPhrases** DiscordSRV will not process messages that include these phrases

**DiscordChatChannelCutPhrases** These phrases will be removed before being sent to Discord

**DiscordChatChannelRegex** Filter what gets sent from Minecraft->Discord using Regex

**DiscordChatChannelRegexReplacement** Regex replacement for above

# [Channel topic updater settings](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L173)
**ChannelTopicUpdaterChannelTopicsAtShutdownEnabled** whether or not the channel topics should be changed at server shutdown. set to false to disable

**ChannelTopicUpdaterRateInMinutes** amount of minutes between automatically updating the channel topics with fresh information. [Minimum is 5 minutes, which was suggested by a Discord Developer](https://github.com/DiscordSRV/DiscordSRV/issues/238)

# [Discord canned responses](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L181)
These are commands that will be sent as a reply in the channel it was ran
Syntax is {"TRIGGER": "RESPONSE", "TRIGGER": "RESPONSE", ...}
If you do not want any canned responses, set this to just {}
PlaceholderAPI placeholders are supported for the values

**Example**
```yml
DiscordCannedResponses: {"!ip": "yourserveripchange.me", "!site": "http://yoursiteurl.net"}
```

# [Minecraft to Discord Account Linking](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L191)
**MinecraftDiscordAccountLinkedConsoleCommands** commands to run when an account is linked

**MinecraftDiscordAccountUnlinkedConsoleCommands** commands to run when an account is unlinked

**MinecraftDiscordAccountLinkedRoleToAddUserTo** the name of a discord role to add a discord user to when they link their account

**MinecraftDiscordAccountLinkedSetDiscordNicknameAsInGameName** whether or not to set the discord user's nickname to their in-game account name

**MinecraftDiscordAccountLinkedAllowRelinkBySendingANewCode** allows sending a new code to the bot to unlink and relink with the new code

# [Minecraft Group -> Discord Role Synchronization](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L215)
**GroupRoleSynchronizationRoleIdsToSync** these are Discord role IDs that you want to be synchronized from Minecraft to Discord. If a role ID is not here, the permission for it (discordsrv.sync.[role id]) will not work. To get your Discord guild's role IDs, run "/discord debug" and look at the first section or right click on a role in someone's profile

**GroupRoleSynchronizationCycleTime** amount of minutes between repeatedly triggering synchronization for all online players

**GroupRoleSynchronizationRemoveRolesOnUnlink** whether or not to remove synced roles from a Discord user when unlinking accounts

# [Server Watchdog](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L227)
**ServerWatchdogEnabled** whether or not the watchdog is enabled at all

**ServerWatchdogTimeout** time in seconds that need to elapse before the watchdog takes action (Spigot's crash detection uses 60 for this) the minimum for this value is 10

**ServerWatchdogMessageCount** the amount of times ServerWatchdogMessage is sent. useful if you *really* want to make sure you know something's up

# [Ban Synchronization](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L241)
**BanSynchronizationDiscordToMinecraft** whether or not to ban people on the Minecraft server if they get banned from the Discord server

**BanSynchronizationDiscordToMinecraftReason** the message to be used as the ban reason for banning players from the Minecraft server

**BanSynchronizationMinecraftToDiscord** whether or not to ban people on the Discord server if they get banned from the Minecraft server