***
**Note: 🏗 This page is under construction.**
***  

Require players to link their account to Discord before letting them play and optionally require a subscriber role.

## Not about the RequireLink4Gameplay external plugin
The plugin has been removed & is no longer required, the functionality is built into DiscordSRV.

# Screenshots
![](https://lol.scarsz.me/QYwTJC/javaw_12rAo3Y4RJ.png)
![](https://lol.scarsz.me/BvBWxm/javaw_uJSdOF2OAa.png)


### Table of Contents
[Enabled](linking#Enabled) | [Listener priority](linking#Listener-priority) | [Listener event](linking#Listener-event) | [Bypass names](linking#Bypass-names) | [Whitelisted players bypass check](linking#Whitelisted-players-bypass-check) | [Not linked message](linking#Not-linked-message)  
>[Subscriber role](linking#Subscriber-role) (`Require subscriber role to join`, `Subscriber roles`, `Require all of the listed roles`, `Kick message`)  

> [Messages](linking#Messages) (`DiscordSRV still starting`, `Failed to find subscriber role`, `Failed for unknown reason`, `Kicked for unlinking`)  



### Enabled
Enable/Disable the `RequireLink4Gameplay` module.
### Listener priority
Control the priority `RequireLink4Gameplay`'s join listener is on.
If 
Available values are [`LOWEST`, `LOW`, `NORMAL`, `HIGH`, `HIGHEST`]
### Listener event[⁽²⁾]
The event that the link module should listen and disallow logins on.
If your whitelist plugin doesn't seem to work with the default, change it to the other available value.
Available values are [`AsyncPlayerPreLoginEvent`,`PlayerLoginEvent`]
### Bypass names
Minecraft IGNs to always allow (overrides)
### Whitelisted players bypass check
Whether to bypass players listed in the vanilla whitelist or not.
### Not linked message
The kick message that gets displayed if the user's account isn't linked
Placeholders:
* `{BOT}` The Bot's name. [DiscordSRVBot#1234]
* `{CODE}` The verification code required for DMing the bot. [4321]
### Subscriber role:
Optionally require people to not only be linked but to have one/all specified role[s].
##### Require subscriber role to join
Enable/Disable requiring a discord role to join Minecraft server.
##### Subscriber roles
The roles required to join the server.
##### Require all of the listed roles
Enable/Disable requiring all listed roles. When false, only one of the roles listed in `Subscriber roles` is required.
##### Kick message
The message that gets displayed when a user gets kicked for not having a/all role/s.
### Messages:
##### DiscordSRV still starting
What gets displayed as the kick reason if someone attempts to join before DiscordSRV loads up.
##### Failed to find subscriber role
What gets displayed as the kick reason if the required role[s] were not found on the server.
##### Failed for unknown reason
What gets displayed as the kick reason if an error occurs.
##### Kicked for unlinking
What gets displayed as the kick reason if the player unlinks in-game.  


# References
1. Requires a server restart for changes to take effect.  
2. Only available in the Development build.

[⁽¹⁾]: linking#References
[⁽²⁾]: linking#References