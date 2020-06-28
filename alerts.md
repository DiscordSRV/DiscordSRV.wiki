***
**Note: 🏗 This page is under construction.**
***  

  
This is an *advanced* feature of DiscordSRV that allows you to send messages to Discord when a game event happens or when a command is run. You will need a working knowledge of how Bukkit events work and their properties. If you aren't sure about what you're doing here, maybe ask a developer or join our support server @ discordsrv.com/discord

Refer to the Bukkit API javadoc to find events & properties to use:
* https://hub.spigotmc.org/javadocs/bukkit  

Helpful resources for learning how to use SpEL:
* https://docs.spring.io/spring/docs/4.2.x/spring-framework-reference/html/expressions.html
* https://dzone.com/articles/learn-spring-expression-language-with-examples

### Table of Contents
>* [Available Placeholders](#Available%20Placeholders)
>* [SpEL expression examples](#SpEL%20expression%20examples)
>* [Available SpEL expression placeholders](#Available%20SpEL%20expression%20placeholders)
>* [Usage examples](#Usage%20examples)
>	* [Example of sending Matrix anti-cheat messages](#Example%20of%20sending%20Matrix%20anti-cheat%20messages)
>	* [Example of sending /gamemode messages](#Example%20of%20sending%20gamemode%20messages)
>	* [Example of sending `/me` commands](#Example%20of%20sending%20me%20commands)


### Available Placeholders
* `{tps}` - server TPS
* `{time}` - formatted time
* `{date}` - formatted date
* `{name}` - if alert is for a player event, the name of the player
* `{ping}` - if alert is for a player event, the ping of the player
* `{username}` - if alert is for a player event, the username of the player
* `{displayname}` - if alert is for a player event, the display name of the player
* `{world}` - if alert is for a player event, the world the player is in
* `{embedavatarurl}` - if alert is for a player event, the avatar url for the player's head, otherwise, the bot's avatar url
* `{botavatarurl}` - the bot's avatar url
* `{botname}` - the bot's name
* `%placeholder%` - any PlaceholderAPI placeholders, can only use player ones when alert is for a player event

### SpEL expression examples
- Getting a player's IP: `${player.address.address.hostAddress}`
- Getting a player's game mode: `${player.gameMode.name()}`
- Getting a player's linked Discord account ID: `${discordsrv.accountLinkManager.getDiscordId(player.uniqueId)}`
- Getting the online player count: `${server.onlinePlayers.size()}`
- Getting the status of DiscordSRV's connection to Discord: `${jda.status.name()}`
- Checking if a player is in a specific world: `${player.world.name == 'world_the_end'}`
- Checking if it's day in the world that the player is in: `${player.world.time > 0 && player.world.time < 13000}`

### Available SpEL expression placeholders
* `plugins.<plugin>` - the specified plugin instance, <ins>null if doesn't exist</ins>
* `event` - the event that's triggering the alert <ins>if this alert is an event alert</ins>
* `server` - the Bukkit API server instance, equivalent to Bukkit#getServer
* `discordsrv` - the DiscordSRV plugin instance
* `player` - the player that the event is for, <ins>if this is a player event or command</ins>
* `sender` - the command sender, <ins>if this is a command alert</ins>
* `command` - the full command, with no leading slash, <ins>if this is a command alert</ins>
* `args` - the command arguments, <ins>if this is a command alert</ins>
* `allArgs` - the command arguments as one string, <ins>if this is a command alert</ins>
* `channel` - the destination channel for this alert
* `jda` - DiscordSRV's JDA instance that it uses to communicate with Discord

### Usage examples

#### Example of sending Matrix anti-cheat messages

```yml
- Trigger: Player0ViolationEvent
  Channel: matrix
  Conditions:
    - violations >= 5 # don't send events for players with < 5 violations
  Embed:
    Color: "#ff0000"
    Author:
      ImageUrl: "{embedavatarurl}"
      Name: "{username} failed ${hackType.name().toLowerCase()} check | ${component} | vl:${violations} ping:${player.handle.ping} tps:{tps}"
```

#### Example of sending /gamemode messages

```yml
- Trigger: /gamemode
  Channel: gamemode
  Embed:
    Color: "#ff0000"
    Author:
      ImageUrl: "{embedavatarurl}"
      Name: "{username} changed game mode to ${player.gameMode.name().toLowerCase()}"
```

#### Example of sending `/me` commands

```yml
- Trigger: /me
  Channel: me
  Embed:
    Color: "#ff0000"
    Author:
      ImageUrl: "{embedavatarurl}"
      Name: "*{username} ${allArgs}*"
```
