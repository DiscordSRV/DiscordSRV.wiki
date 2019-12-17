***
**Note: 🏗 This page is under construction.**
***  

### How can I disable a feature/message?
In most cases by clearing a value in the config like `option: ""`  
### Why won't messages send from Minecraft to Discord? I have TownyChat installed btw.
Towny's main channel is `general`, not `global`.  
### I reloaded the plugin/server and now it won't work.
Only reload the plugin using the plugin's reload command. ***Plugins that "reload plugins without needing to restart the server" in reality make those plugins stop working the way they're supposed to.***  
If that doesn't work, restart your server. Some changes need this for them to take effect.  
### When I join/quit my server, a message isn't sent in the chat channel for me. What gives?
You have one of DiscordSRV's permissions to join/quit silently. To disallow this, give yourself or the group one of the following permissions depending on what you want to deactivate.
```yml
groups:
  Owner:
    permissions:
    - -discordsrv.silentjoin
    - -discordsrv.silentquit
    - '*' #<-- every other "positive" permission like this one should be AFTER the negated ones
```  
### The plugin crashs at serverstart reporting "java.lang.NoClassDefFoundError: com/scarsz/discordsrv/jda/managers/AccountManager"
One of the libraries that DiscordSRV uses ([Reflections](https://github.com/ronmamo/reflections)) requires ASM version **5** to work. You're apparently running a server with an old ASM version (i.e. 4.x) such as kCauldron / Thermos. Sadly this is a server software dependent problem and we are unable to fix it within DiscordSRV without violating plugin guidelines.  
### How do I fix the error "Unsupported major.minor version 52.0?"
Update the server's Java JRE version to `Java 8` or contact your server provider and ask for an upgrade.  
#### Fix for Thermos, Cauldron and early KCauldron
The SpecialSource library included with Thermos uses ASM4. Updating it to the latest version will fix the issue.  
Instructions for updating to ASM5:  
    1. Navigate to the libraries\net\md-5\SpecialSource\1.7-SNAPSHOT folder of the server
    2. Delete the SpecialSource-1.7-SNAPSHOT.jar jar file
    3. Download SpecialSource v1.7.4 from http://central.maven.org/maven2/net/md-5/SpecialSource/1.7.4/SpecialSource-1.7.4.jar
    4. Copy the jar file to the libraries\net\md-5\SpecialSource\1.7-SNAPSHOT folder
    5. Rename the jar file you just copied to SpecialSource-1.7-SNAPSHOT.jar  
#### Fix for KCauldron
The SpecialSource library included with KCauldron uses ASM4. Updating it to the latest version will fix the issue.  
Instructions for updating to ASM5:  
    1. Navigate to the bin\net\md-5\SpecialSource\1.7-SNAPSHOT folder of the server
    2. Delete the SpecialSource-1.7-SNAPSHOT.jar jar file
    3. Download SpecialSource v1.7.4 from http://central.maven.org/maven2/net/md-5/SpecialSource/1.7.4/SpecialSource-1.7.4.jar
    4. Copy the jar file to the bin\net\md-5\SpecialSource\1.7-SNAPSHOT folder
    5. Rename the jar file you just copied to SpecialSource-1.7-SNAPSHOT.jar  