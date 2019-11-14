Require players to link their account to Discord before letting them play and optionally require a subscriber role.

# Screenshots
![](https://lol.scarsz.me/QYwTJC/javaw_12rAo3Y4RJ.png)
![](https://lol.scarsz.me/BvBWxm/javaw_uJSdOF2OAa.png)


### Table of Contents
[Enabled](Enabled) | [Listener priority](Listener-priority) | [Bypass names](Bypass-names) | [Whitelisted players bypass check](Whitelisted-players-bypass-check) | [Not linked message](Not-linked-message)  
>[Subscriber role](Subscriber-role) (`Require subscriber role to join`, `Subscriber roles`, `Require all of the listed roles`, `Kick message`)  

> [Messages](Messages) (`DiscordSRV still starting`, `Failed to find subscriber role`, `Failed for unknown reason`, `Kicked for unlinking`) 

### Enabled
Enable/Disable the `Require linked account to play` module.
### Listener priority
Control the priority `Require linked account to play`'s join listener is on.
### Bypass names
Minecraft IGNs to always allow (overrides )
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

[⁽¹⁾]: linking.yml#References