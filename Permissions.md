# Master permissions
These are super permissions that grant a bunch of standard permissions for your use case. Generally, these two parent permissions are the ones you should use.

## discordsrv.player
**Description:** parent permission of player-related functions of DiscordSRV

**Default:** true

**Children:**
* [discordsrv.chat](#discordsrvchat)
* [discordsrv.help](#discordsrvhelp)
* ~~[discordsrv.subscribe](#discordsrvsubscribe)~~ (removed since v15.3)
* ~~[discordsrv.unsubscribe](#discordsrvunsubscribe)~~ (removed since v15.3)
* ~~[discordsrv.toggle](#discordsrvtoggle)~~ (removed since v15.3)
* [discordsrv.link](#discordsrvlink)
* [discordsrv.linked](#discordsrvlinked)

## discordsrv.admin

**Description:** parent permission of admin-related functions of DiscordSRV

**Default:** op

**Children:**
* [discordsrv.player](#discordsrvplayer)
* [discordsrv.updatenotification](#discordsrvupdatenotification)
* [discordsrv.bcast](#discordsrvbcast)
* [discordsrv.setpicture](#discordsrvsetpicture)
* [discordsrv.reload](#discordsrvreload)
* [discordsrv.debug](#discordsrvdebug)
* [discordsrv.linked.others](#discordsrv.linkedothers)
* [discordsrv.unlink](#discordsrv.unlink)
* [discordsrv.unlink.others](#discordsrv.unlink.others)

# Singular permissions
These are individual permissions that can be given or taken away to fine tune what players are able to do.

## discordsrv.chat
**Description:** whether or not the user is able to have their chat forwarded to Discord

**Default:** true

## discordsrv.silentjoin
**Description:** whether or not to have join messages silenced for players with this permission

**Default:** false

## discordsrv.silentquit
**Description:** whether or not to have quit messages silenced for players with this permission

**Default:** false

## discordsrv.help
**Description:** whether or not the player is able to run DiscordSRV's help command

**Default:** true

## discordsrv.updatenotification
**Description:** whether or not the player should be told if there's an update to DiscordSRV upon joining

**Default:** op

## discordsrv.bcast
**Description:** whether or not the player is able to run DiscordSRV's broadcast command

**Default:** op

## discordsrv.setpicture
**Description:** whether or not the player is able to set the bot's avatar picture

**Default:** op

## discordsrv.reload
**Description:** whether or not the player is able to reload DiscordSRV's configuration

**Default:** op

## discordsrv.debug
**Description:** whether or not the player is able to run a debug report

**Default:** op

## ~~discordsrv.subscribe~~
**Description:** whether or not the player is able to subscribe to Discord messages being sent to them  
**Notice:** The subscription system was removed in version 15.3 due to low usage and unrecoverable problems with use of chat channel supporting plugins.

**Default:** true

## ~~discordsrv.unsubscribe~~
**Description:** whether or not the player is able to unsubscribe from Discord messages being sent to them  
**Notice:** The subscription system was removed in version 15.3 due to low usage and unrecoverable problems with use of chat channel supporting plugins.

**Default:** true

## ~~discordsrv.toggle~~
**Description:** whether or not the player is able to toggle their subscription status to Discord messages  
**Notice:** The subscription system was removed in version 15.3 due to low usage and unrecoverable problems with use of chat channel supporting plugins.

**Default:** true

## discordsrv.link
**Description:** whether or not the player is able to link their Minecraft account to their Discord account

**Default:** true

## discordsrv.unlink
**Description:** whether or not the player is able to unlink their Minecraft account from their Discord account

**Default:** op

## discordsrv.unlink.others
**Description:** whether or not the player is able to unlink other people's Minecraft accounts from their Discord accounts

**Default:** op

## discordsrv.linked
**Description:** whether or not the player is able to check what Discord account their Minecraft account is linked to

**Default:** true

## discordsrv.linked.others
**Description:** whether or not the player is able to check what Discord account other Minecraft accounts are linked to

**Default:** op

## discordsrv.sync.<roleid\>
**Description:** roles which should be added to the player after account was linked, each role-id must be added to the [config.yml](https://github.com/DiscordSRV/DiscordSRV/blob/master/src/main/resources/config/en.yml) first

**Default:** false