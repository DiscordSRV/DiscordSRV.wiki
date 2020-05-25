***
**Note: 🏗 This page is under construction.**
***  
### Table of Contents

>* [Minecraft chat to Discord chat doesn't work](FAQ#Minecraft-chat-to-Discord-chat-doesnt-work)
>* [I need help with Minecraft to Discord Role synchronization](FAQ#I-need-help-with-Minecraft-to-Discord-Role-synchronization)
>* [How can I disable a feature/message?](FAQ#how-can-i-disable-a-featuremessage)  
>* [Is DiscordSRV compatible with BungeeCord?](FAQ#is-discordsrv-compatible-with-bungeecord)
>* [Why won't messages send from Minecraft to Discord? I have TownyChat installed btw.](FAQ#why-wont-messages-send-from-minecraft-to-discord-i-have-townychat-installed-btw)  
>* [I reloaded the plugin/server and now it won't work.](FAQ#i-reloaded-the-pluginserver-and-now-it-wont-work)  
>* [When I join/quit my server, a message isn't sent in the chat channel for me. What gives?](FAQ#when-i-joinquit-my-server-a-message-isnt-sent-in-the-chat-channel-for-me-what-gives)  
>* [How do I fix the error "Unsupported major.minor version 52.0?"](FAQ#how-do-i-fix-the-error-unsupported-majorminor-version-520)  
>* [The plugin crashs at serverstart reporting "java.lang.NoClassDefFoundError: com/scarsz/discordsrv/jda/managers/AccountManager"](FAQ#the-plugin-crashs-at-serverstart-reporting-javalangnoclassdeffounderror-comscarszdiscordsrvjdamanagersaccountmanager)  
>	* [Fix for Thermos, Cauldron and early KCauldron](FAQ#fix-for-thermos-cauldron-and-early-kcauldron)  
>	* [Fix for KCauldron](FAQ#fix-for-kcauldron)  

<hr>

### Minecraft chat to Discord chat doesn't work
![DiscordSRV Minecraft -> Discord chat flowchart](images/discordsrv_mc_to_discord_debugging_flowchart.png)

<hr>

### I need help with Minecraft to Discord Role synchronization
![DiscordSRV Minecraft -> Discord chat flowchart](images/discordsrv_-_diagnosing_role_synchronization_2.png)

<hr>

### How can I disable a feature/message?
In most cases by clearing a value in the config. `option: ""`<br>
For example:
```yml
MinecraftPlayerDeathMessageFormat: ":skull: **%deathmessage%**"
```
would be
```yml
MinecraftPlayerDeathMessageFormat: ""
```
if you wanted to disable player death messages

<hr>

### Is DiscordSRV compatible with BungeeCord?
No, but you can install the plugin on every Bukkit server. (Do **not** use the same token for more than 1 server!)  
  
If you would like to have linked accounts shared across servers, you can connect your DiscordSRV instances to a MySQL database (`Experiment_Jdbc` options)  

<hr>

### Why won't messages send from Minecraft to Discord? I have TownyChat installed btw.
Towny's main channel's name is usually `general`, instead of DiscordSRV's default, `global`.  

<hr>

### I reloaded the plugin/server and now it won't work.
Only reload the plugin using the plugin's specified reload command. (`/discordsrv:discord reload`)
If that doesn't work, restart your server. Some changes need this for them to take effect.  
**Note: Plugins made specifically for reloading/stopping/starting plugins (and the built-in server `/reload` command) can make those plugins stop working properly.**  

<hr>

### When I join/quit my server, a message isn't sent in the chat channel for me. What gives?
You have one of DiscordSRV's permissions to join/quit silently. To disallow this, give yourself or a group one of the following permissions depending on what you want to deactivate.
```yml
groups:
  Owner:
    permissions:
    - -discordsrv.silentjoin
    - -discordsrv.silentquit
    - '*' #<-- "positive" permissions like this one should be AFTER the negated permissions
```  
### How do I fix the error "Unsupported major.minor version 52.0?"
Update the server's Java JRE version to `Java 8` or contact your server provider and request an upgrade.  

<hr>

### The plugin crashs at serverstart reporting "java.lang.NoClassDefFoundError: com/scarsz/discordsrv/jda/managers/AccountManager"
One of the libraries that DiscordSRV uses [[Reflections](https://github.com/ronmamo/reflections)] requires ASM **Version 5** to work. You're supposedly running a server with an old ASM version (i.e. 4.x) such as kCauldron / Thermos. Sadly this is a server software dependent problem and we are unable to fix it within DiscordSRV without violating plugin guidelines.  
#### Fix for Thermos, Cauldron and early KCauldron
The SpecialSource library included with Thermos uses ASM4. Updating it to the latest version will fix the issue.  
Instructions for updating to ASM5:  
1. Navigate to the `libraries\net\md-5\SpecialSource\1.7-SNAPSHOT` folder of the server
2. Delete the SpecialSource-1.7-SNAPSHOT.jar file
3. Download SpecialSource v1.7.4 from https://repo1.maven.org/maven2/net/md-5/SpecialSource/1.7.4/SpecialSource-1.7.4.jar
4. Copy the jar file to the `libraries\net\md-5\SpecialSource\1.7-SNAPSHOT` folder
5. Rename the jar file you just copied to SpecialSource-1.7-SNAPSHOT.jar  
#### Fix for KCauldron
The SpecialSource library included with KCauldron uses ASM4. Updating it to the latest version will fix the issue.  
Instructions for updating to ASM5:  
1. Navigate to the `bin\net\md-5\SpecialSource\1.7-SNAPSHOT` folder of the server  
2. Delete the SpecialSource-1.7-SNAPSHOT.jar file  
3. Download SpecialSource v1.7.4 from https://repo1.maven.org/maven2/net/md-5/SpecialSource/1.7.4/SpecialSource-1.7.4.jar
4. Copy the jar file to the `bin\net\md-5\SpecialSource\1.7-SNAPSHOT` folder  
5. Rename the jar file you just copied to SpecialSource-1.7-SNAPSHOT.jar  