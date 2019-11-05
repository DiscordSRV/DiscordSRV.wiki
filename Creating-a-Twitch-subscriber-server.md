## What you'll need
- DiscordSRV (v1.17.0 / dev build 104+) _(Required by RequireLinked4Gameplay)_
- RequireLinked4Gameplay (v1.3.0+ [Releases](https://github.com/DiscordSRV/RequireLinked4Gameplay/releases))

## Setting up
0. The server whitelist should be off; RequireLinked4Gameplay handles the player joining the server
1. Download both plugins and put them in the `plugins` folder
2. Set up DiscordSRV ([Installation guide](https://github.com/DiscordSRV/DiscordSRV/wiki/Installation))
* Configuring a chat and console channel __isn't__ required (you can disable them by setting them to: `Channels: {}` / `DiscordConsoleChannelId: ""`)
3. Configure RequireLinked4Gameplay  

### [RequireLinked4Gameplay Config](https://github.com/DiscordSRV/RequireLinked4Gameplay/blob/master/src/main/resources/config.yml)
**BypassNames**: players that will be able to join the server, not picky if they are linked or not (good for staff members)

**NotLinkedMessage**: the message that is sent to players that aren't linked (make sure to change the Discord server invite link)

**SubscriberRoleRequired**: if the players need a subscriber role[s] to join the server  

**SubscriberRolesRequireAll**:
* _true_: all of the roles is required
* _false_: only one of the roles is required

**SubscriberMessage**: the message when the player doesn't have the subscriber role or subscriber roles on the Discord server  

**SubscriberRoleIds**: the role ids for the roles mentioned above