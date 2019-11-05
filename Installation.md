**Step by step instructions with lots of pictures**

Create a new application at https://discordapp.com/developers/applications/ by clicking "New Application". Choose a cool name for your bot and click `Create`.

![create application](images/create_application.png)

Under the `Settings` tab, click `Bot`, then click `Add Bot` and confirm with `Yes, do it!` 

![create a bot](images/create_bot.png)
![confirm action](images/create_bot_confirm.png)

***
**Optional**: The bot's avatar can be changed here
***

Install the plugin by putting the DiscordSRV.jar in the `plugins` folder and restarting your server. Then open the configuration file which can be found in `plugins/DiscordSRV/config.yml`

Copy the `Token` of the bot from the application page.

![copy bot token](images/copy_token.png)

Paste it into the `config.yml`
```yml
BotToken: "MjE5NTE5OTk0MDUxMDM1MTQ3.CqTCYw.SFAbKtfK3ydTy1jx2-fTHUJqsPo"
```

Copy the `Client ID` from the application's `General Information` page.

![copy client id](images/copy_client_id.png)

Go to the following URL and paste your `Client ID` to the page with `Ctrl + V`: https://scarsz.me/authorize

*Hint: The page loads a small client side running script which checks for a valid client ID length and redirects back to discordapp.com for OAuth 2 authorization of your bot. Alternatively, you can manually append the client ID to the end of the following link and open it: `https://discordapp.com/oauth2/authorize?scope=bot&client_id=`*

Select your guild, then click `Authorize`

![authorize the bot](images/authorize_bot.png)

Open Discord. Go to settings by clicking on the cog on the bottom left of Discord.

![open discord settings](images/open_discord_settings.png)

Go to the `Appearance` tab and enable `Developer Mode`

![enable developer mode](images/enable_developer_mode.png)

Right click the Discord-channel you want to use for chat between Discord and Minecraft and click on `Copy ID`

![copy channel id](images/copy_channel_id.png)

Open the config.yml file again.  
Search for the option `Channels` and replace `000000000000000000` with the copied channel ID.
```yml
Channels: {"global": "219559668236681216"}
```
_If you use a chat plugin with channel support like HeroChat, LegendChat, LunaChat, TownyChat or VentureChat, you can set up more channels here with their linked Discord channels. For example, if you want to add an "admin" channel it would look like this:_
```yml
Channels: {"global": "219559668236681216", "admin": "221419146028646401"}
```
_Keep in mind that "channelname" means ingame channels, not Discord channels!_

***

**Optionally:**
Copy the Channel ID of a second Discord-channel for use as console-channel and paste it into `config.yml`
```
DiscordConsoleChannelId: "219559838890459137"
```

***

Open the Discord-server's settings by clicking on the 3 parallel lines right to the servername in the top left corner within Discord and choose `Server Settings`

![open server settings](images/open_server_settings.png)

Go to the `Roles` tab and create a new role `Bot`. Add the `Administrator` permission to the new role.  
_Make sure the the new Bot role is on top of the list above all the roles or the role synchronization feature will not work!_

![create bot role](images/create_bot_role.png)

_**For experienced users:** it is also possible to set up rights restricted to single channels. The bot needs these permissions:_  
`Manage Roles` - for [role synchronization](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L215) and [adding roles to linked players](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L191)  
`Manage Channels` - for [channel topic updater](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L173)  
`Ban Members` - for [ban synchronization](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L241)  
`Manage Nicknames` - for [name synchronization](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L206)  
`Manage Webhooks` - for [experimental webhook usage](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L29)  
`Read Text Channels & See Voice Channels` - for chat from [Discord to Minecraft](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L44)  
`Send Messages` - for chat from [Minecraft to Discord](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L44), [console channel](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L98) and some [command-output](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L124)  
`Manage Messages` - for Message deletion features  
`Embed Links` - optionally for embedding ingame-posted links  
`Mention Everyone` - for mentioning @everyone if removed from [cut phrases in config.yml](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L169)  
`Add Reactions` - for when the bot reacts with "💬" and "❗" to notify a [truncated message](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml#L50) is being sent from Discord to Minecraft

***

(Re)start your server.

Switch to the `Members` tab and add the new `Bot` role to your bot by clicking on the `+` next to the bot's name and choosing the role.

![Add Bot-rule to bot](images/add_role.png)

**You're done with installing DiscordSRV!**

Now run through all the config's options in [`config.yml`](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml). You'll be surprised with how many features this plugin has.