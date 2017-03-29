**Step by step instructions with lots of pictures**

Create a new application at https://discordapp.com/developers/applications/me/create  
Choose a cool name for your bot, skip the other fields and click on `Create Application`

![New Application](https://androkai.net/bilder/discordsrv-docu/Step_01_Create_New_Application.png)

On the application's page, click `Create a Bot User` and confirm with `Yes, do it!`

![Create a Bot User](https://androkai.net/bilder/discordsrv-docu/Step_02_Create_a_Bot_User.png)
![Confirm action](https://androkai.net/bilder/discordsrv-docu/Step_03_Confirm_action.png)

Install the plugin by putting the DiscordSRV.jar in the `plugins`-folder and restarting your server.  
Then open the configuration file which can be found in `plugins/DiscordSRV/config.yml`

Copy the `Token` of the bot from the application page.

![Copy bottoken](https://androkai.net/bilder/discordsrv-docu/Step_04_Get_Bot_Token.png)

Paste it into the `config.yml`
```
BotToken: "MjE5NTE5OTk0MDUxMDM1MTQ3.CqTCYw.SFAbKtfK3ydTy1jx2-fTHUJqsPo"
```

Copy the `Client ID` from the application page.

![Copy applicationID](https://androkai.net/bilder/discordsrv-docu/Step_05_Get_Client_ID.png)

Go to the following URL and paste your `Client ID` to the page with `Ctrl + v`: http://Scarsz.tech/authorize

Select your guild, then click `Authorize`

![Authorize the Bot](https://androkai.net/bilder/discordsrv-docu/Step_06_Authorize_Bot.png)

Open Discord. Go to setting by clicking on the cog on the bottom left of Discord.

![Open Discord settings](https://androkai.net/bilder/discordsrv-docu/Step_07_Open_Settings.png)

Go to the `Appearance` tab and enable `Developer Mode`

![Enable Developer Mode](https://androkai.net/bilder/discordsrv-docu/Step_08_Enable_Developer_Mode.png)

Right click the Discord-channel you want to use for chat between Discord and Minecraft and click on `Copy ID`

![Copy Channel ID](https://androkai.net/bilder/discordsrv-docu/Step_09_Copy_Channel_ID.png)

Open the config.yml file again.  
Search for the option `Channels` and replace `NUMERICALCHANNELID` with the copied channel ID.
```
Channels: {"global": "219559668236681216"}
```
_If you use a chat-plugin with channel-support like HeroChat, LegendChat, LunaChat, TownyChat or VentureChat you can set up more channels here with their linked Discord-channels. For example if you want to add an admin-channel it should look like this:_
```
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

![Open Submenu](https://androkai.net/bilder/discordsrv-docu/Step_10_Open_Server_Options.png)  
![Click on Server Settings](https://androkai.net/bilder/discordsrv-docu/Step_11_Open_Server_Settings.png)

Go to the `Roles` tab and create a new role `Bot`. Add the `Administrator` permission to the new role. Make sure that the new Bot role is on top of the list or role synchronization feature will probably not work!

![Click on Server Settings](https://androkai.net/bilder/discordsrv-docu/Step_12_Create_Bot_Role_v2.png)

_**For experienced users:** it is also possible to set up rights restricted to single channels. The bot needs this permissions:_  
`Manage Roles` - for role synchronization and adding roles to linked players  
`Manage Channels` - for channel topic updater  
`Ban Members` - for ban synchronization  
`Manage Nicknames` - for name synchronization  
`Read Messages` - for chat from Discord to Minecraft  
`Send Messages` - for chat from Minecraft to Discord, console-channel and some command-output  
`Embed Links` - optional for embedding ingame-posted links  
`Read Message History` - for clearchat command  
`Mention Everyone` - for mentioning if activated in config.yml

***

(Re)start your server.

Switch to the `Members` tab and add the new `Bot` role to your bot by clicking on the `+` under the bots name and choosing the role.

![Add Bot-rule to bot](https://androkai.net/bilder/discordsrv-docu/Step_13_Add_Role_to_Bot.png)

***

**Optionally:** Run `/discord setpicture <url>` to set the bot's avatar.

***

**You're done with installing DiscordSRV!**

Now run through all the config's options in [`config.yml`](https://github.com/Scarsz/DiscordSRV/blob/master/src/main/resources/config/en.yml), you'll be surprised with how many features this plugin has.