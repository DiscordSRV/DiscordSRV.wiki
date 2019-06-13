## What you'll need
- DiscordSRV (v1.17.0 / dev build 104+) _(Required by RequireLinked4Gameplay)_
- RequireLinked4Gameplay (v1.3.0+ [Releases](https://github.com/DiscordSRV/RequireLinked4Gameplay/releases))

## Setting up
0. The whitelist should be off, controlling players joining is handled by RequireLinked4Gameplay
1. Download both plugins and put them in the `plugins` folder
2. Set up DiscordSRV: [Installation guide](https://github.com/DiscordSRV/DiscordSRV/wiki/Installation)  
* Configuring a chat and console channel __isn't__ required (you can disable them by settings them to: `Channels: {}` / `DiscordConsoleChannelId: ""`)
3. Configure RequireLinked4Gameplay  
  
**BypassNames**: players that will be able to join the server no matter if they are linked or not (good for staff members)  
**NotLinkedMessage**: the message that is sent to players that aren't linked (make sure to change the Discord server invite link)  
  
**SubscriberRoleRequired**: if the players need a subscriber role or subscriber roles to join the server  
**SubscriberRolesRequireAll**: _true_: all of the roles is required, _false_: one of the roles is required  
**SubscriberMessage**: the message when the player doesn't have the subscriber role or subscriber roles on the Discord server
**SubscriberRoleIds**: the role ids for the roles mentioned above