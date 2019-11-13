Aliases: `discord`/`discordsrv`  
## Commands for players  
#### `/discord`
Shows whatever is defined for "[DiscordCommandFormat](../blob/35bc27bf421604a08ea637646123433ee9794e69/src/main/resources/messages/en.yml#L188)" in the [`messages.yml`](../blob/master/src/main/resources/messages/en.yml) file
* no permission available  
#### `/discord help` or `/discord ?`
Shows a list of all commands you have permission for.
* discordsrv.help (true)  
#### `/discord linked`
Shows if your Minecraft account is linked with a discord account.
* discordsrv.linked (true)  
#### `/discord link`
Sends you instructions to link your Minecraft account with your Discord account.
* discordsrv.link (true)  
#### `/discord unlink` or `/discord clearlinked`
Unlink your Discord account from your Minecraft account.
* discordsrv.unlink (op)  

## Commands for staff  
#### `/discord broadcast <ChannelID/ChannelName> <message>` or `/discord bcast <ChannelID/ChannelName> <message>`
Broadcasts a message to the **default** Discord channel.
* discordsrv.bcast (op)  
#### `/discord setpicture <url>`
Sets the avatar for the bot within Discord.
* discordsrv.setpicture (op)  
#### `/discord linked <name/uuid/discord id>`
Shows if the players Minecraft account is linked with a Discord account.
* discordsrv.linked.others (op)  
#### `/discord unlink <name/uuid/discord id>` or `/discord clearlinked <name/uuid/discord id>`
Unlink a player's Minecraft account from their Discord account.
* discordsrv.unlink.others (op)  
#### `/discord debug`
Sends information for debugging to [Scarsz's bin](https://bin.scarsz.me) and returns a debug link. If you need help with DiscordSRV, visit our [Discord](https://scarsz.me/discord) server and send us the link in the *[#support](https://discordapp.com/channels/135634590575493120/509491993035014154/)* channel with a description of your problem.
* discordsrv.debug (op)  
#### `/discord reload`
Reloads the plugin. (Some changes require a server restart.)
* discordsrv.reload (op)  
## Deprecated  
#### ~~`/discord subscribe`~~ (removed since v15.3)
~~Enables receiving messages from Discord for yourself.~~
* ~~discordsrv.subscribe (true)~~  
#### ~~`/discord unsubscribe`~~ (removed since v15.3)
~~Disables receiving messages from Discord for yourself.~~
* ~~discordsrv.unsubscribe (true)~~  
#### ~~`/discord toggle`~~ (removed since v15.3)
~~Toggles receiving messages from Discord for yourself.~~
* ~~discordsrv.toggle (true)~~  