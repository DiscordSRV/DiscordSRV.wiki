***
**Note: 🏗 This page is under construction.**
***  
### Table of Contents

>* [Minecraft chat to Discord chat doesn't work](FAQ#Minecraft-chat-to-Discord-chat-doesnt-work)
>* [I need help with Minecraft to Discord Role synchronization](FAQ#I-need-help-with-Minecraft-to-Discord-Role-synchronization)
>* [How can I disable a feature/message?](FAQ#how-can-i-disable-a-featuremessage)  
>* [How can I change a notification message embed back to plain text?](FAQ#how-can-i-change-a-notification-message-embed-back-to-plain-text)  
>* [Is DiscordSRV compatible with BungeeCord?](FAQ#is-discordsrv-compatible-with-bungeecord)
>* [Why won't messages send from Minecraft to Discord? I have TownyChat installed btw.](FAQ#why-wont-messages-send-from-minecraft-to-discord-i-have-townychat-installed-btw)  
>* [I reloaded the plugin/server and now it won't work.](FAQ#i-reloaded-the-pluginserver-and-now-it-wont-work)  
>* [When I join/quit my server, a message isn't sent in the chat channel for me. What gives?](FAQ#when-i-joinquit-my-server-a-message-isnt-sent-in-the-chat-channel-for-me-what-gives)  
>* [How do I fix the error "Unsupported major.minor version 52.0?"](FAQ#how-do-i-fix-the-error-unsupported-majorminor-version-520)  
>* [The plugin crashs at serverstart reporting "java.lang.NoClassDefFoundError: com/scarsz/discordsrv/jda/managers/AccountManager"](FAQ#the-plugin-crashs-at-serverstart-reporting-javalangnoclassdeffounderror-comscarszdiscordsrvjdamanagersaccountmanager)  
>	* [Fix for Thermos, Cauldron and early KCauldron](FAQ#fix-for-thermos-cauldron-and-early-kcauldron)  
>	* [Fix for KCauldron](FAQ#fix-for-kcauldron)  
>* [Only show errors in console-channel](FAQ#Only-show-errors-in-console-channel)
>* [Block special console-output from appearing in console-channel](FAQ#Block-special-console-output-from-appearing-in-console-channel)
>* [Can we op players from the discord console?](FAQ#Can-we-op-players-from-the-discord-console)

<hr>

### Minecraft chat to Discord chat doesn't work
![DiscordSRV Minecraft -> Discord chat flowchart](images/discordsrv_mc_to_discord_debugging_flowchart.png)

<hr>

### I need help with Minecraft group <-> Discord Role synchronization
![DiscordSRV Minecraft Chat <-> Discord chat flowchart](images/DiscordSRV_Group_Synchronization_Debugging.png)

<hr>

### How can I disable a feature/message?
In most cases by clearing a value in the config. `option: ""`

For example:
```yml
DiscordChatChannelServerStartupMessage: ":white_check_mark: **Server has started**"
```
would be
```yml
DiscordChatChannelServerStartupMessage: ""
```

For format options with embeds, you just set `Enabled` to `false`

For example:
```diff
MinecraftPlayerLeaveMessage:
-  Enabled: true
  Webhook:
    Enable: false
    AvatarUrl: "%botavatarurl%"
    Name: "%botname%"
  Content: ""
  Embed:
    Enabled: true
    Color: "#ff0000"
    Author:
      ImageUrl: "%embedavatarurl%"
      Name: "%username% left the server"
      Url: ""
    ...
```
would be
```diff
MinecraftPlayerLeaveMessage:
+  Enabled: false
  Webhook:
    Enable: false
    AvatarUrl: "%botavatarurl%"
    Name: "%botname%"
  Content: ""
  Embed:
    Enabled: true
    Color: "#ff0000"
    Author:
      ImageUrl: "%embedavatarurl%"
      Name: "%username% left the server"
      Url: ""
    ...
```

<hr>

### How can I change a notification message embed back to plain text?
By moving the value in `Embed.Author.Name` to `Content` and setting `Embed.Enabled` to `false`

For example:
```diff
MinecraftPlayerLeaveMessage:
  Enabled: true
  Webhook:
    Enable: false
    AvatarUrl: "%botavatarurl%"
    Name: "%botname%"
-  Content: ""
  Embed:
-    Enabled: true
    Color: "#ff0000"
    Author:
      ImageUrl: "%embedavatarurl%"
-      Name: "%username% left the server"
      Url: ""
    ...
```
would be
```diff
MinecraftPlayerLeaveMessage:
  Enabled: false
  Webhook:
    Enable: false
    AvatarUrl: "%botavatarurl%"
    Name: "%botname%"
+  Content: "%username% left the server"
  Embed:
+    Enabled: false
    Color: "#ff0000"
    Author:
      ImageUrl: "%embedavatarurl%"
+      Name: ""
      Url: ""
    ...
```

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

***  

### Only show errors in console-channel  
If you want to use your console-channel to only inform you about problems, you can achieve that by using:
```yml
DiscordConsoleChannelLevels: ["error"]
```  
***  

### Block special console-output from appearing in console-channel  
DiscordSRV allows you to hide phrases from appearing in console-channel. This can be achieved by making use of [regular expressions](https://en.wikipedia.org/wiki/Regular_expression).  
Some basic "placeholders" you have to know:  
![](https://courses.cs.washington.edu/courses/cse154/19su/lectures/lec15-regex/hidden/regex-reference.png)
*RegEx escaping must be done with `\\` instead of `\` in config files*  
Here are some examples to visualize how it works:  
#### Example 1: Block output of `/save-all`  
```css
 >> save-all
 [Mon, 20. Apr 2020 04:20:69 CDT INFO] Saving the game (this may take a moment!)
 [Mon, 20. Apr 2020 04:20:69 CDT INFO] Saved the game
```
```yml
DiscordConsoleChannelRegexFilter: "^Saving\\.\\.\\.$|^Saved the game$"
DiscordConsoleChannelRegexReplacement: ""
```  

```diff
 >> save-all
-[Mon, 20. Apr 2020 04:20:69 CDT INFO] Saving the game (this may take a moment!)
-[Mon, 20. Apr 2020 04:20:69 CDT INFO] Saved the game
```

#### Example 2: Hide lines which contain the string `The updater found an update:`  
```yml
DiscordConsoleChannelRegexFilter: "^.*The updater found an update:.*$"
DiscordConsoleChannelRegexReplacement: ""
```  
#### Example 3: Replace the ip address of those that join the game:  
```css
[Mon, 20. Apr 2020 04:20:69 CDT INFO] Scarsz[/192.168.1.2:58076] logged in with entity id 564875 at ([world]0.0, 0.0, 0.0)
```
```yml
DiscordConsoleChannelRegexFilter: "\\[\\/[0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+(?::[0-9]+)?\\]"
DiscordConsoleChannelRegexReplacement: ""
```  
```css
[Mon, 20. Apr 2020 04:20:69 CDT INFO] Scarsz logged in with entity id 564875 at ([world]0.0, 0.0, 0.0)
```  

### Can we op players from the discord console?  
DiscordSRV by default blacklists the use of a handful of commands through the console channel. This is done through the [DiscordConsoleChannelBlacklistedCommands](https://config.discordsrv.com/config/DiscordConsoleChannelBlacklistedCommands) option. Remove the `"op"` option to allow the command to be used.
```yml
# DiscordConsoleChannelBlacklistedCommands: phrases wrapped in quotation marks that users should not be able to send as commands to the console
...
DiscordConsoleChannelBlacklistedCommands: ["?", "op", "deop", "execute"]
```  
***  