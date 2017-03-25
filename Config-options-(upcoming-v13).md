# BotToken
This is the token that your bot will use to connect to DiscordSRV. You can find it at the developer page for your bot. https://discordapp.com/developers/applications/me

Example: `BotToken: "MTgxyzxyzxyzxyzxyzxyz.xyzxyzxyz.xyzxyzxyzxyzxyzxyzxyzxyzxyzxyzxyz"`

# Channels

This is a list of Minecraft text channels and their discord equivalent.

Example: `Channels: {"global":"123456789012345678","otherchannel":"123456789012345678"}`

Or: `Channels: {"global":"123456789012345678"}`

# DiscordConsoleChannelId

ID of the channel in which the Minecraft server console will be output. Leave empty to disable.

Example: `DiscordConsoleChannelId: "123456789012345678"`

# Debug Options

Don't touch this options unless you need those.

# DisabledPluginHooks

Plugin hooks to disable, normally you don't need this

Example: `["PLUGIN"]`

# DiscordGameStatus

Game Information shown for the bot in Discord.

Example: `DiscordGameStatus: "Minecraft"`

# Chat Channel Information

#### DiscordChatChannelDiscordToMinecraft

Whether or not to send messages from Discord to Minecraft. Either true or false

#### DiscordChatChannelMinecraftToDiscord

Whether or not to send messages from Minecraft to Discord. Either true or false

#### DiscordChatChannelTruncateLength

Maximum length of messages from Discord to Minecraft, longer messages are going to be cut off.