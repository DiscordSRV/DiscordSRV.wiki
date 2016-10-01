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

Paste it at the end of the following URL:  
`https://discordapp.com/oauth2/authorize?scope=bot&client_id=`

Then it should look like this one:  
`https://discordapp.com/oauth2/authorize?scope=bot&client_id=219519994051035147`

Open the URL in your browser, select your server in the drop-down menu and click on `Authorize`

![Authorize the Bot](https://androkai.net/bilder/discordsrv-docu/Step_06_Authorize_Bot.png)

Open Discord. Go to setting by clicking on the cog on the bottom left of Discord.

![Open Discord settings](https://androkai.net/bilder/discordsrv-docu/Step_07_Open_Settings.png)

Go to the `Appearance` tab and enable `Developer Mode`

![Enable Developer Mode](https://androkai.net/bilder/discordsrv-docu/Step_08_Enable_Developer_Mode.png)

Right click the Discord-channel you want to use for chat between Discord and Minecraft and click on `Copy ID`

![Copy Channel ID](https://androkai.net/bilder/discordsrv-docu/Step_09_Copy_Channel_ID.png)

Open the channels file which can be found in `plugins/DiscordSRV/channels.json`  
Paste the Channel ID into the `channels.json`
```
[
  {
    "channelname":"global",
    "channelid":"219559668236681216"
  }
]
```
_If you use a chat-plugin with channel-support like HeroChat, LegendChat, LunaChat, TownyChat or VentureChat you can set up more channels here with their linked Discord-channels. For example if you want to add an admin-channel it should look like this:_
```
[
  {
    "channelname":"global",
    "channelid":"219559668236681216"
  },
  {
    "channelname":"admin", 
    "channelid":"221419146028646401"
  }
]
```
_Keep in mind that channelnames are case-sensitive!_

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

Go to the `Roles` tab and create a new role `Bot`. Add the `Manage Channels` permission to the new role.

![Click on Server Settings](https://androkai.net/bilder/discordsrv-docu/Step_12_Create_Bot_Role.png)

_**For experienced users:** it is also possible to set up rights restricted to single channels. The bot needs this permissions:_  
`Read Messages` - for chat from Discord to Minecraft  
`Send Messages` - for chat from Minecraft to Discord, console-channel and some command-output  
`Manage Channels` - for channel topic updater  
`Embed Links` - for embedding ingame-posted links and some command-output  
`Mention Everyone` - for mentioning if activated in config.yml

***

(Re)start your server.

Switch to the `Members` tab and add the new `Bot` role to your bot by clicking on the `+` under the bots name and choosing the role.

![Add Bot-rule to bot](https://androkai.net/bilder/discordsrv-docu/Step_13_Add_Role_to_Bot.png)

***

**Optionally:** Run `/discord setpicture <url>` to set the bot's avatar.

***

**You're done with installing DiscordSRV!**

Now run through all the config's options in `config.yml`, you'll be surprised with how many features this plugin has.