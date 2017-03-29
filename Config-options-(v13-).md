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
Herochat, Legendchat, LunaChat, TownyChat and VentureChat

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