# Commands for players

#### `/discord`
Shows the link to the Discord server or whatever is defined for "DiscordCommandFormat" in the [`messages.yml`](https://github.com/Scarsz/DiscordSRV/blob/master/src/main/resources/messages/en.yml) file
* no permission available

#### `/discord help` or `/discord ?`
Shows a list of all commands you have permission for.
* discordsrv.help (true)

#### `/discord subscribe` (removed since v15.3)
Enables receiving messages from Discord for yourself.
* discordsrv.subscribe (true)

#### `/discord unsubscribe` (removed since v15.3)
Disables receiving messages from Discord for yourself.
* discordsrv.unsubscribe (true)

#### `/discord toggle` (removed since v15.3)
Toggles receiving messages from Discord for yourself.
* discordsrv.toggle (true)

#### `/discord linked`
Shows if your Minecraft-account is linked with a discord one.
* discordsrv.linked (true)

#### `/discord link`
Sends you instructions to link your Minecraft- with your Discord-account.
* discordsrv.link (true)

#### `/discord unlink` or `/discord clearlinked`
Unlink your Minecraft- from your Discord-account.
* discordsrv.unlink (op)


# Commands for stuff

#### `/discord broadcast <message>` or `/discord bcast <message>`
Broadcasts a message to the default Discord channel.
* discordsrv.bcast (op)

#### `/discord setpicture <url>`
Sets the avatar for the bot within Discord.
* discordsrv.setpicture (op)

#### `/discord linked <name/uuid>`
Shows if the players Minecraft-account is linked with a Discord one.
* discordsrv.linked.others (op)

#### `/discord unlink <name/uuid>` or `/discord clearlinked <name/uuid>`
Unlink a players Minecraft- from his Discord-account.
* discordsrv.unlink.others (op)

#### `/discord debug`
Sends information for debugging to [GitHubGist](https://gist.github.com/) and returns you a link. If you need help with DiscordSRV visit our [Discord server](https://scarsz.me/discord) and send us the link in the *#support* channel.
* discordsrv.debug (op)

#### `/discord reload`
Reloads the plugin. (Some changes need a server restart.)
* discordsrv.reload (op)