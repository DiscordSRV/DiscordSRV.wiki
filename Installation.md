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
_If you use a chat-plugin with channel-support like HeroChat, LegendChat or VentureChat you can set up more channels here with their linked Discord-channels._

**Optionally:**
Copy the Channel ID of a second Discord-channel for use as console-channel and paste it into `config.yml`
```
DiscordConsoleChannelId: "219559838890459137"
```

**Optionally:** Run `/discord setpicture <url>` to set the bot's avatar.

***

**You're done with installing DiscordSRV!**

Now run through all the config's options in `config.yml`, you'll be surprised with how many features this plugin has.