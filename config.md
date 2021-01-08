***
**Note: 🏗 This page is under construction.**
***  

### Table of Contents

[`ConfigVersion`](config#ConfigVersion) | [`BotToken`](config#BotToken)[¹] | [`Channels`](config#Channels) | [`DiscordConsoleChannelId`](config#DiscordConsoleChannelId)[¹]  | [`DiscordInviteLink`](config#DiscordInviteLink)  

> * [Debug..](config#Debug)
> 	* DebugLevel
> 	* DebugJDA
> 	* DebugJDARestActionStacks

[`CancelConsoleCommandIfLoggingFailed`](config#CancelConsoleCommandIfLoggingFailed) | [`RespectChatPlugins`](config#RespectChatPlugins) | [`ForcedLanguage`](config#ForcedLanguage)  

> * [Experiment_Jdbc..](config#Experiment_Jdbc)
> 	* Experiment_JdbcAccountLinkBackend
> 	* Experiment_JdbcTablePrefix
> 	* Experiment_JdbcUsername
> 	* Experiment_JdbcPassword

> * [Experiment_WebhookChatMessage..](config#Experiment_WebhookChatMessage)
>   * Experiment_WebhookChatMessageDelivery
>   * Experiment_WebhookChatMessageUsernameFormat
>   * Experiment_WebhookChatMessageUsernameFromDiscord
>   * Experiment_EmbedAvatarUrl

> * [Experiment_MCDiscordReserializer...](config#Experiment_MCDiscordReserializer)
>   * Experiment_MCDiscordReserializer_ToDiscord
>   * Experiment_MCDiscordReserializer_ToMinecraft
>   * Experiment_MCDiscordReserializer_InBroadcast

[`Experiment_Automatic_Color_Translations`](config#Experiment_Automatic_Color_Translations) | [`PrintGuildsAndChannels`](config#PrintGuildsAndChannels) | [`ForceTLSv12`](config#ForceTLSv12) | [`PartnerPebbleHost`](config#PartnerPebbleHost) | [`DisabledPluginHooks`](config#DisabledPluginHooks) | [`DiscordGameStatus`](config#DiscordGameStatus) | [`StatusUpdateRateInMinutes`](config#StatusUpdateRateInMinutes)  

> * [DiscordChatChannel..](config#DiscordChatChannel)
> 	* DiscordChatChannelDiscordToMinecraft
> 	* DiscordChatChannelMinecraftToDiscord
> 	* DiscordChatChannelTruncateLength
> 	* DiscordChatChannelTranslateMentions
> 	* DiscordChatChannelPrefix
> 	* DiscordChatChannelRolesAllowedToUseColorCodesInChat
> 	* DiscordChatChannelBroadcastDiscordMessagesToConsole
> 	* DiscordChatChannelRequireLinkedAccount
> 	* DiscordChatChannelBlockBots
> 	* DiscordChatChannelBlockedIds
> 	* DiscordChatChannelColorTranslations
> 	* DiscordChatChannelRolesSelectionAsWhitelist
> 	* DiscordChatChannelRolesSelection

> * [DiscordConsoleChannel..](config#DiscordConsoleChannel)
> 	* DiscordConsoleChannelLogRefreshRateInSeconds
> 	* DiscordConsoleChannelUsageLog
> 	* DiscordConsoleChannelBlacklistActsAsWhitelist
> 	* DiscordConsoleChannelBlacklistedCommands
> 	* DiscordConsoleChannelDoNotSendPhrasesActsAsWhitelist
> 	* DiscordConsoleChannelDoNotSendPhrases
> 	* DiscordConsoleChannelRegexFilter
> 	* DiscordConsoleChannelRegexReplacement
> 	* DiscordConsoleChannelLevels

> * [DiscordChatChannelConsoleCommand..](config#DiscordChatChannelConsoleCommand)	
> 	* DiscordChatChannelConsoleCommandEnabled
> 	* DiscordChatChannelConsoleCommandNotifyErrors
> 	* DiscordChatChannelConsoleCommandPrefix
> 	* DiscordChatChannelConsoleCommandRolesAllowed
> 	* DiscordChatChannelConsoleCommandWhitelist
> 	* DiscordChatChannelConsoleCommandWhitelistBypassRoles
> 	* DiscordChatChannelConsoleCommandWhitelistActsAsBlacklist
> 	* DiscordChatChannelConsoleCommandExpiration
> 	* DiscordChatChannelConsoleCommandExpirationDeleteRequest

> * [DiscordChatChannelListCommand..](config#DiscordChatChannelListCommand)
> 	* DiscordChatChannelListCommandEnabled
> 	* DiscordChatChannelListCommandMessage
> 	* DiscordChatChannelListCommandExpiration
> 	* DiscordChatChannelListCommandExpirationDeleteRequest

> * [DiscordChatChannel..](config#DiscordChatChannel)
> 	* DiscordChatChannelBlockedPhrases
> 	* DiscordChatChannelCutPhrases
> 	* DiscordChatChannelRegex
> 	* DiscordChatChannelRegexReplacement

> * [ChannelTopicUpdater..](config#ChannelTopicUpdater)
> 	* ChannelTopicUpdaterChannelTopicsAtShutdownEnabled
> 	* ChannelTopicUpdaterRateInMinutes

[`DiscordCannedResponses`](config#DiscordCannedResponses)  

> * [MinecraftDiscordAccount..](config#MinecraftDiscordAccount)
> 	* MinecraftDiscordAccountLinkedConsoleCommands
> 	* MinecraftDiscordAccountUnlinkedConsoleCommands
> 	* MinecraftDiscordAccountLinkedRoleNameToAddUserTo
> 	* MinecraftDiscordAccountLinkedSetDiscordNicknameAsInGameName
> 	* MinecraftDiscordAccountLinkedAllowRelinkBySendingANewCode

> * [GroupRoleSynchronization..](config#GroupRoleSynchronization)
> 	* GroupRoleSynchronizationRoleIdsToSync
> 	* GroupRoleSynchronizationCycleTime
> 	* GroupRoleSynchronizationRemoveRolesOnUnlink

> * [ServerWatchdog..](config#ServerWatchdog)
> 	* ServerWatchdogEnabled
> 	* ServerWatchdogTimeout
> 	* ServerWatchdogMessageCount

> * [BanSynchronization..](config#BanSynchronization)
> 	* DiscordToMinecraft
> 	* DiscordToMinecraftReason
> 	* MinecraftToDiscord

Clicking on `🔗` will lead you to the exact line it's located at in the config

---

### `ConfigVersion`[🔗](https://config.discordsrv.com/config/ConfigVersion)
This is for the plugin to handle config updates. This is not something you should modify manually.  

### `BotToken`[🔗](https://config.discordsrv.com/config/BotToken)[¹]
This is the token that your bot will use to connect to DiscordSRV. You can find it at the developer page for your bot. https://discord.com/developers/applications/me  

### `Channels`[🔗](https://config.discordsrv.com/config/Channels)
This is a list of Minecraft text channels and their discord equivalent. The first channel in the list is used as the main channel. All additional messages like start/stop/join/quit/death/etc go to it.  
All of DiscordSRV's messages will go to the first channel unless there's a channel for that type of messages defined:
| channel name | channel defined |
| :----------: | :---------- |
| `global` | for player chat messages <br> (when not using a chat plugin) |
| `awards` | for achievement/advancement messages |
| `deaths` | for death messages |
| `join` | for join messages |
| `leave` | for leave messages |
| `dynmap` | for dynmap messages |
| `watchdog` | for watchdog messages |
| `broadcasts` <br> (unless specified in the command) | for /discord broadcast |
The first part of channel pairs is not the Discord channel name!

The format is `{"Minecraft-Channel-Name": "Discord-Channel-ID"}`. If you have no special chat channel plugin installed, the default is always global. In Discord you can get a channel's ID by right clicking a channel and choosing "Copy ID" after enabling Developer Mode in `Settings → Appearance → Developer Mode`.  

If you have a plugin installed that supports additional chats, you can define more than one pair of linked channels. What you can't do is have multiple "Channels" with the same ID or Channel name.  
Example:
```yml
Channels: {"global": "219559668236681216", "admin": "221419146028646401"}
```
Supported chat channel plugins:
Herochat, Legendchat, LunaChat, TownyChat, UltimateChat, VentureChat, and others.  
#### `DiscordConsoleChannelId`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelId)[¹]  
This is the ID of the channel in which the Minecraft server console will be forwarded. It is highly recommended that you do not use the same Discord channel for chat and console!  

#### `DiscordInviteLink`[🔗](https://config.discordsrv.com/config/DiscordInviteLink)  
Invitation link shown to players when using /discord ([DiscordCommandFormat](https://config.discordsrv.com/config/DiscordCommandFormat)) and on the message shown to unlinked players when linking is enforced.  

--- 

### Debug:
These options allow you to debug several parts of DiscordSRV. It is recommended that you do not touch these unless specifically needed.  

#### `DebugLevel`[🔗](https://config.discordsrv.com/config/DebugLevel)
0. Disables debug messages.
1. Enables debug messages.
2. Enables debug messages w/ Stack Trace.
#### `DebugJDA`[🔗](https://config.discordsrv.com/config/DebugJDA)
Enables/Disables debug messages for JDA.
#### `DebugJDARestActionStacks`[🔗](https://config.discordsrv.com/config/DebugJDARestActionStacks)
Enables/Disables the creation of exceptions for **every** JDA execution.

---

### `CancelConsoleCommandIfLoggingFailed`[🔗](https://config.discordsrv.com/config/CancelConsoleCommandIfLoggingFailed)
This option disables running a console command through discord if logging is unsuccessful.  

### `RespectChatPlugins`[🔗](https://config.discordsrv.com/config/RespectChatPlugins)
This option makes it so if another chat plugin cancels a chat event, it doesn't get processed by DiscordSRV. Do not change this.  

### `ForcedLanguage`[🔗](https://config.discordsrv.com/config/ForcedLanguage)[¹]
This option forcefully changes the language to the specified type.  
Currently Supported Languages: `[EN,FR,DE,JA,KO,NL,ES,RU,ET,ZH]`  

---

### Experiment_Jdbc:
This allows the ability to connect to SQL databases.
#### `Experiment_JdbcAccountLinkBackend`[🔗](https://config.discordsrv.com/config/Experiment_JdbcAccountLinkBackend)
```elm
jdbc:mysql://HOST:PORT/DATABASE?autoReconnect=true&useSSL=false
```

Replace the capitalized words with the designated information.
#### `Experiment_JdbcTablePrefix`[🔗](https://config.discordsrv.com/config/Experiment_JdbcTablePrefix)
The table prefix for the database.
#### `Experiment_JdbcUsername`[🔗](https://config.discordsrv.com/config/Experiment_JdbcUsername)
The username for the database.
#### `Experiment_JdbcPassword`[🔗](https://config.discordsrv.com/config/Experiment_JdbcPassword)
You get the gist.

---

### Experiment_Webhook:
Replaces minecraft messages with a webhook of the minecraft player's username and skin.  

#### `Experiment_WebhookChatMessageDelivery`[🔗](https://config.discordsrv.com/config/Experiment_WebhookChatMessageDelivery)
Enable/disable the experimental webhook feature
#### `Experiment_WebhookChatMessageUsernameFormat`[🔗](https://config.discordsrv.com/config/Experiment_WebhookChatMessageUsernameFormat)
The username format when the message delivery is set to webhooks.
Placeholders: `%displayname%, %username%`
#### `Experiment_WebhookChatMessageUsernameFromDiscord`[🔗](https://config.discordsrv.com/config/Experiment_WebhookChatMessageUsernameFromDiscord)
Use the discord username instead of the minecraft username if the user is linked
#### `Experiment_EmbedAvatarUrl`[🔗](https://config.discordsrv.com/config/Experiment_EmbedAvatarUrl)
The link to pull the player's skin from. 
Placeholders: `{uuid-nodashes}, {uuid}, {username}, {timestamp}, {size}`

---

### `Experiment_MCDiscordReserializer`
Converts formatting between Discord and Minecraft (bold, italics, strikethrough, underline)
>`Minecraft Formatting` → "Output" ← `Discord Formatting`  
`&lHello&r &oWorld&r` → "**Hello** _World_" ← `**Hello** *World*`  

### `Experiment_MCDiscordReserializer_ToDiscord`[🔗](https://config.discordsrv.com/config/Experiment_MCDiscordReserializer_ToDiscord)
Converts minecraft messages formatted with format codes into Discord format

### `Experiment_MCDiscordReserializer_ToMinecraft`[🔗](https://config.discordsrv.com/config/Experiment_MCDiscordReserializer_ToMinecraft)
Converts discord messages formatted with format codes into the Minecraft format

### `Experiment_MCDiscordReserializer_InBroadcast`[🔗](https://config.discordsrv.com/config/Experiment_MCDiscordReserializer_InBroadcast)
Converts minecraft messages formatted with format codes into Discord format

---

### `Experiment_Automatic_Color_Translations`[🔗](https://config.discordsrv.com/config/Experiment_Automatic_Color_Translations)
Automatically determines the color to use for `%toprolecolor%`. This option will be removed as soon as we start using rgb for top role colors on mainstream builds.

### `PrintGuildsAndChannels`[🔗](https://config.discordsrv.com/config/PrintGuildsAndChannels)
Prints Guilds and Channels in the console on startup.  

### `ForceTLSv12`[🔗](https://config.discordsrv.com/config/ForceTLSv12)
Force set SSL to TLSv1.2
### `PartnerPebbleHost`[🔗](https://config.discordsrv.com/config/PartnerPebbleHost)
Sends a message on startup about our partner PebbleHost and how using our promo code `DiscordSRV` at checkout will give you 15% off the first three bills.  

### `DisabledPluginHooks`[🔗](https://config.discordsrv.com/config/DisabledPluginHooks)
It is highly recommended you don't mess with this option, as it can break the hooks for plugins.  
* [Available Hooks](Home#Plugins-we-hook-into)
* `LuckPerms-Contexts` - more info at [LPContext](LPContext)
### `DiscordGameStatus`[🔗](https://config.discordsrv.com/config/DiscordGameStatus)
This is the status "Playing ..." shown for the bot in Discord.
Preface the status with "playing", "watching", or "listening to" to set the activity type
Can be a single, static value, or cycle through multiple different options.
[PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) are supported.

```yaml
DiscordGameStatus: "Minecraft" # The activity type is "playing" by default if not defined
```
```yaml
DiscordGameStatus: "playing Minecraft"
```
```yaml
DiscordGameStatus: ["playing Minecraft","watching yourip.changeme.com", "listening to a song"]
```
Example using [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to show amount of online players (first one shows all, second one excludes the ones having the permission `discordsrv.hidden`). For this example you have to run `/papi ecloud download PlayerList` once to install the [required PlaceholderAPI extension](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#list-players).
```yaml
DiscordGameStatus: ["watching %playerlist_online,normal,yes,amount% players", "playing with %playerlist_online,perm,no,amount,discordsrv.hidden% players"]
```

### `StatusUpdateRateInMinutes`[🔗](https://config.discordsrv.com/config/StatusUpdateRateInMinutes)  
This sets the frequency of the status update. It can't be set below 2 minutes.

---

### DiscordChatChannel:  
#### `DiscordChatChannelDiscordToMinecraft`[🔗](https://config.discordsrv.com/config/DiscordChatChannelDiscordToMinecraft)
Whether or not to send messages from Discord to Minecraft. Either true or false.  

#### `DiscordChatChannelMinecraftToDiscord`[🔗](https://config.discordsrv.com/config/DiscordChatChannelMinecraftToDiscord)
Whether or not to send messages from Minecraft to Discord. Either true or false.  

#### `DiscordChatChannelTruncateLength`[🔗](https://config.discordsrv.com/config/DiscordChatChannelTruncateLength)
Maximum length of messages from Discord to Minecraft, longer messages are going to be cut off and the discord message will be reacted with "💬 ❗".  

#### `DiscordChatChannelTranslateMentions`[🔗](https://config.discordsrv.com/config/DiscordChatChannelTranslateMentions)
Whether or not to translate mentions like @Person for Minecraft to Discord messages
#### `DiscordChatChannelPrefix`[🔗](https://config.discordsrv.com/config/DiscordChatChannelPrefix)
The character(s) required at the start of a message for it to be sent from Minecraft to Discord. Set to "" to not require a prefix.  

#### `DiscordChatChannelRolesAllowedToUseColorCodesInChat`[🔗](https://config.discordsrv.com/config/DiscordChatChannelRolesAllowedToUseColorCodesInChat)
States which roles are enabled to use colors when sending messages from Discord to Minecraft. Set to [] to disable.  

#### `DiscordChatChannelBroadcastDiscordMessagesToConsole`[🔗](https://config.discordsrv.com/config/DiscordChatChannelBroadcastDiscordMessagesToConsole)
Whether or not to print messages sent to Discord in Minecraft console. 
*This will broadcast into the console channel if the console channel is enabled.*  

#### `DiscordChatChannelRequireLinkedAccount`[🔗](https://config.discordsrv.com/config/DiscordChatChannelRequireLinkedAccount)
Whether or not to require players have their Discord account linked to their Minecraft to have their Discord messages sent to Minecraft
#### `DiscordChatChannelBlockBots`[🔗](https://config.discordsrv.com/config/DiscordChatChannelBlockBots)
Whether or not bots should be blocked from Discord -> MC chat
#### `DiscordChatChannelBlockedIds`[🔗](https://config.discordsrv.com/config/DiscordChatChannelBlockedIds)
IDs of discord users (or bots) that should not have their messages processed & sent to MC
#### `DiscordChatChannelColorTranslations`[🔗](https://config.discordsrv.com/config/DiscordChatChannelColorTranslations)
States which codes are replaced with which colors. Author needs to have at least one of the roles configured in `DiscordChatChannelRolesAllowedToUseColorCodesInChat` for this to work. Don't touch anything unless you know what you are doing.  

#### `DiscordChatChannelRolesSelectionAsWhitelist`[🔗](https://config.discordsrv.com/config/DiscordChatChannelRolesSelectionAsWhitelist)
If the following list should be treated as a whitelist (true) or a blacklist (false)
#### `DiscordChatChannelRolesSelection`[🔗](https://config.discordsrv.com/config/DiscordChatChannelRolesSelection)
List of roles that get filtered from all of a user's roles  

---

### DiscordConsoleChannel:
The console channel is the text channel that receives messages which are then run as server commands by the console. This includes having the server's console being forwarded line by line.  

#### `DiscordConsoleChannelLogRefreshRateInSeconds`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelLogRefreshRateInSeconds)
Rate in seconds between new lines being sent. Unless you want really fast log, leave it at default. If you change it below 1.5 you can get ratelimited, so the bot is blocked from sending messages for a short time.  

#### `DiscordConsoleChannelUsageLog`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelUsageLog)
The file that logs all commands being executed by users in the console channel, and only those commands. Commands executed either in Minecraft or using the server console directly are not logged.  

#### `DiscordConsoleChannelBlacklistActsAsWhitelist`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelBlacklistActsAsWhitelist)
If the command blacklist should be interpreted as whitelist, so that only the commands on the list can be executed using the console channel. Either true (whitelist mode) or false (blacklist mode).  

#### `DiscordConsoleChannelBlacklistedCommands`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelBlacklistedCommands)
The blacklisted (or whitelisted) commands for the console channel. Include commands with huge outputs (Discord messages can only be 2000 characters long), commands bypassing the security system, etc. Replace with [] to not blacklist any commands.  

#### `DiscordConsoleChannelDoNotSendPhrasesActsAsWhitelist`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelDoNotSendPhrasesActsAsWhitelist)
If the `DiscordConsoleChannelDoNotSendPhrases` is used as a whitelist. If true, only matching messages are sent.  

#### `DiscordConsoleChannelDoNotSendPhrases`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelDoNotSendPhrases)
Phrases that should not be sent to the console channel
#### `DiscordConsoleChannelRegexFilter`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelRegexFilter)
The Regex-Filter to be applied to messages from the console sent to Discord. If you are unfamiliar with Regex, it is likely that you don't need this option.  

Some examples can be found in the FAQ: [Block special console-output from appearing in console-channel](FAQ#block-special-console-output-from-appearing-in-console-channel)  

#### `DiscordConsoleChannelRegexReplacement`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelRegexReplacement)
What the Regex-Filter matches are replaced with.  

#### `DiscordConsoleChannelLevels`[🔗](https://config.discordsrv.com/config/DiscordConsoleChannelLevels)
The different debug levels that are sent to the console.
Options: `["debug", "info", "warn", "error"]`  

---

### DiscordChatChannelConsoleCommand:
These options control the ability to say "!c kick Notch", or whatever the prefix is to run a command, as the console, from a registered chat channel.  

#### `DiscordChatChannelConsoleCommandEnabled`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandEnabled)
If this feature is enabled at all. Set to false to disable.  

#### `DiscordChatChannelConsoleCommandNotifyErrors`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandNotifyErrors)
Whether or not to send a user who tries to run a command without permission a message that they don't have permission.  

#### `DiscordChatChannelConsoleCommandPrefix`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandPrefix)
Prefix to use for console commands in the chat channel.  

#### `DiscordChatChannelConsoleCommandRolesAllowed`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandRolesAllowed)
List of roles for which this feature is enabled. If you don't want anyone to be able to use it, set DiscordChatChannelConsoleCommandEnabled to false.  

#### `DiscordChatChannelConsoleCommandWhitelist`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandWhitelist)
List of commands that can be run using the prefix set in DiscordChatChannelConsoleCommandPrefix and the command, e.g. `!c tps`  

#### `DiscordChatChannelConsoleCommandWhitelistBypassRoles`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandWhitelistBypassRoles)
List of roles which can bypass the whitelist, e.g. execute any command. Set to [] to disable.  

#### `DiscordChatChannelConsoleCommandWhitelistActsAsBlacklist`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandWhitelistActsAsBlacklist)
Whether or not to use the whitelist in blacklist mode, e.g. all commands except for listed ones can be run.  

#### `DiscordChatChannelConsoleCommandExpiration`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandExpiration)
Time in seconds until the response to a command is automatically removed. Set to 0 to disable.  

#### `DiscordChatChannelConsoleCommandExpirationDeleteRequest`[🔗](https://config.discordsrv.com/config/DiscordChatChannelConsoleCommandExpirationDeleteRequest)
Whether or not to also remove the original, user-sent command as well.  

---

### DiscordChatChannelListCommand:  
#### `DiscordChatChannelListCommandEnabled`[🔗](https://config.discordsrv.com/config/DiscordChatChannelListCommandEnabled)
Whether or not this command is enabled.
#### `DiscordChatChannelListCommandMessage`[🔗](https://config.discordsrv.com/config/DiscordChatChannelListCommandMessage)
The required message for the playerlist to be sent.  

#### `DiscordChatChannelListCommandExpiration`[🔗](https://config.discordsrv.com/config/DiscordChatChannelListCommandExpiration)
Time in seconds until the playerlist-message is going to be deleted again. Set to 0 to disable.
#### `DiscordChatChannelListCommandExpirationDeleteRequest`[🔗](https://config.discordsrv.com/config/DiscordChatChannelListCommandExpirationDeleteRequest)
hether or not the requesting message should be deleted as well.

---

### DiscordChatChannel:  
#### `DiscordChatChannelBlockedPhrases`[🔗](https://config.discordsrv.com/config/DiscordChatChannelBlockedPhrases)
DiscordSRV will not process messages that include these phrases  

#### `DiscordChatChannelCutPhrases`[🔗](https://config.discordsrv.com/config/DiscordChatChannelCutPhrases)
These phrases will be removed before being sent to Discord  

#### `DiscordChatChannelRegex`[🔗](https://config.discordsrv.com/config/DiscordChatChannelRegex)
Filter what gets sent from Discord->Minecraft using Regex  

#### `DiscordChatChannelRegexReplacement`[🔗](https://config.discordsrv.com/config/DiscordChatChannelRegexReplacement)
Regex replacement for above  

---

### ChannelTopicUpdater:  
#### `ChannelTopicUpdaterChannelTopicsAtShutdownEnabled`[🔗](https://config.discordsrv.com/config/ChannelTopicUpdaterChannelTopicsAtShutdownEnabled)
whether or not the channel topics should be changed at server shutdown. set to false to disable  

#### `ChannelTopicUpdaterRateInMinutes`[🔗](https://config.discordsrv.com/config/ChannelTopicUpdaterRateInMinutes)
amount of minutes between automatically updating the channel topics with fresh information. [Minimum is 5 minutes, which was suggested by a Discord Developer](../issues/238).  

---

### `DiscordCannedResponses`[🔗](https://config.discordsrv.com/config/DiscordCannedResponses)
These are commands that will be sent as a reply in the channel it was ran in. 
Syntax is `{"TRIGGER": "RESPONSE", "TRIGGER": "RESPONSE", ...}` If you do not want any canned responses, set this to just `{}`.
PlaceholderAPI placeholders are supported for the values  

---

### MinecraftDiscordAccount:  
#### `MinecraftDiscordAccountLinkedConsoleCommands`[🔗](https://config.discordsrv.com/config/MinecraftDiscordAccountLinkedConsoleCommands)
commands to run when an account is linked
#### `MinecraftDiscordAccountUnlinkedConsoleCommands`[🔗](https://config.discordsrv.com/config/MinecraftDiscordAccountUnlinkedConsoleCommands)
commands to run when an account is unlinked  

#### `MinecraftDiscordAccountLinkedRoleNameToAddUserTo`[🔗](https://config.discordsrv.com/config/MinecraftDiscordAccountLinkedRoleNameToAddUserTo)
the name of a discord role to add a discord user to when they link their account  

#### `MinecraftDiscordAccountLinkedSetDiscordNicknameAsInGameName`[🔗](https://config.discordsrv.com/config/MinecraftDiscordAccountLinkedSetDiscordNicknameAsInGameName)
whether or not to set the discord user's nickname to their in-game account name  
the in-game account name will be overridden by their in-game nickname

#### `MinecraftDiscordAccountLinkedAllowRelinkBySendingANewCode`[🔗](https://config.discordsrv.com/config/MinecraftDiscordAccountLinkedAllowRelinkBySendingANewCode)
allows sending a new code to the bot to unlink and relink with the new code  

---

### GroupRoleSynchronization:  
#### `GroupRoleSynchronizationRoleIdsToSync`[🔗](https://config.discordsrv.com/config/GroupRoleSynchronizationRoleIdsToSync)
these are Discord role IDs that you want to be synchronized from Minecraft to Discord. If a role ID is not here, the permission for it (discordsrv.sync.[role id]) will not work. To get your Discord guild's role IDs, run "/discord debug" and look at the first section or right click on a role in someone's profile  

#### `GroupRoleSynchronizationCycleTime`[🔗](https://config.discordsrv.com/config/GroupRoleSynchronizationCycleTime)
amount of minutes between repeatedly triggering synchronization for all online players  

#### `GroupRoleSynchronizationRemoveRolesOnUnlink`[🔗](https://config.discordsrv.com/config/GroupRoleSynchronizationRemoveRolesOnUnlink)
whether or not to remove synced roles from a Discord user when unlinking accounts  

---

### ServerWatchdog:  
#### `ServerWatchdogEnabled`[🔗](https://config.discordsrv.com/config/ServerWatchdogEnabled)
whether or not the watchdog is enabled at all  
#### `ServerWatchdogTimeout`[🔗](https://config.discordsrv.com/config/ServerWatchdogTimeout)
time in seconds that need to elapse before the watchdog takes action (Spigot's crash detection uses 60 for this) the minimum for this value is 10  
#### `ServerWatchdogMessageCount`[🔗](https://config.discordsrv.com/config/ServerWatchdogMessageCount)
the amount of times ServerWatchdogMessage is sent. useful if you really want to make sure you know something's up  

---

### BanSynchronization:  
#### `BanSynchronizationDiscordToMinecraft`[🔗](https://config.discordsrv.com/config/BanSynchronizationDiscordToMinecraft)
whether or not to ban people on the Minecraft server if they get banned from the Discord server  

#### `BanSynchronizationDiscordToMinecraftReason`[🔗](https://config.discordsrv.com/config/BanSynchronizationDiscordToMinecraftReason)
the message to be used as the ban reason for banning players from the Minecraft server  

#### `BanSynchronizationMinecraftToDiscord`[🔗](https://config.discordsrv.com/config/BanSynchronizationMinecraftToDiscord)
whether or not to ban people on the Discord server if they get banned from the Minecraft server  

---

# References
1. Requires a server restart for changes to take effect.  

[¹]: config#References