***
**Note: 🏗 This page is under construction and some parts are probably not up to date.**
***

# BotToken
This is the token that your bot will use to connect to DiscordSRV. You can find it at the developer page for your bot. https://discordapp.com/developers/applications/me

**Example:**   
`BotToken: "MjE5NTE5OTk0MDUxMDM1MTQ3.CqTCYw.SFAbKtfK3ydTy1jx2-fTHUJqsPo"`

# Channels
This is a list of Minecraft text channels and their discord equivalent. The first channel in the list is used as the main channel there all additional messages like start/stop/join/quit/death/etc goes to.

The format is `"Minecraft-channelname": "Discord-channelID"`. If you have no special chat plugin installed the Minecraft-channelname is always `global`. You can get a channel's ID in Discord by right clicking a channel and choosing "Copy ID" after enabling Developer Mode in settings → Appearance → Developer Mode.

**Example:**   
`Channels: {"global": "219559668236681216"}`

If you have a chatchannel supporting plugin installed you can define more than one pair of linked channels but every channel booth sides can only have one partner, never two or more!

**Example:**   
`Channels: {"global": "219559668236681216", "admin": "221419146028646401"}`

**Supported chatchannel plugins:**   
Herochat, Legendchat, LunaChat, TownyChat, UltimateChat and VentureChat

# DiscordConsoleChannelId
This is the ID of the channel in which the Minecraft server console will be output. To disable this feature set it to `""`. Please do not use the same Discord-channel for chat and console!

**Example:**   
`DiscordConsoleChannelId: "219559838890459137"`

# Debug Options
This options allows you to debug several parts of DiscordSRV. Don't touch anything unless you need them.

# DisabledPluginHooks
This is a list of disabled Plugin hooks. Normally you don't need this but in some cases you maybe want to disable one of them.

**Example:**   
`DisabledPluginHooks: ["townychat"]`

**Available hooks are:**   
essentials, herochat, legendchat, lunachat, placeholderapi, premiumvanish, supervanish, townychat, vanishnopacket and venturechat

# DiscordGameStatus
This is the game information "Playing ..." shown for the bot in Discord.

**Example:**   
`DiscordGameStatus: "Minecraft"`

# Chat Channel Information
**DiscordChatChannelDiscordToMinecraft:**   
Whether or not to send messages from Discord to Minecraft. Either true or false

**DiscordChatChannelMinecraftToDiscord:**   
Whether or not to send messages from Minecraft to Discord. Either true or false

**DiscordChatChannelTruncateLength:**   
Maximum length of messages from Discord to Minecraft, longer messages are going to be cut off.

**DiscordChatChannelPrefix**
The character(s) required at the start of a message for it to be sent from Minecraft to Discord. Set to "" to not require a prefix.

**DiscordChatChannelRolesAllowedToUseColorCodesInChat**
States which roles are enabled to use colors when sending messages from Discord to Minecraft. Set to [] to disable.

**DiscordChatChannelBroadcastDiscordMessagesToConsole**
Whether or not to print messages sent to Discord in Minecraft console.

**DiscordChatChannelColorTranslations**
States which codes are replaced with which colors. Author needs to have at least one of the roles stated in DiscordChatChannelRolesAllowedToUseColorCodesInChat for this to work. Don't change unless you know what you are doing.

# Console Channel Information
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

# Chat Channel Command Execute Command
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

# Chat Channel Playerlist Command
All the config stuff for the playerlist command

**DiscordChatChannelListCommandEnabled**
Whether or not this command is enabled.

**DiscordChatChannelListCommandMessage**
The required message for the playerlist to be sent, for example `!playerlist`, `list`, `[players]` (don't actually use the last one, it is hard to type on non-english keyboards)

**DiscordChatChannelListCommandExpiration**
Time in seconds until the playerlist-message is going to be deleted again. Set to 0 to disable.

**DiscordChatChannelListCommandExpirationDeleteRequest**
Whether or not the requesting message should be deleted as well.

# Chat Channel Blacklisted Phrases & RegEx
