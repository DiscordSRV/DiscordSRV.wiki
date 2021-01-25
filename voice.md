***
**Note: 🏗 This page is under construction.**
***  

This is the configuration file for the Voice module. You gain the ability to connect your Discord Voice channels directly to Minecraft, and updates communicative access in real time.

Here's a video of it in action:
https://www.youtube.com/watch?v=R3GRFPUIqGE

### Table of Contents

* [`Voice enabled`](voice#Voice-enabled) | [`Tick speed`](voice#Tick-speed) | [`Voice category`](voice#Voice-category) | [`Lobby channel`](voice#Lobby-channel) | [`Mute users who bypass speak permissions in the lobby`](voice#Mute-users-who-bypass-speak-permissions-in-the-lobby)  
* [Network](voice#Network)  
	* `Vertical Strength`  
	* `Horizontal Strength`  
	* `Strength`  
	* `Falloff`  
	* `Allow voice activation detection`  

Clicking on `🔗` will lead you to the exact line it's located at in the config

---

### `Voice enabled`[🔗](https://config.discordsrv.com/voice/Voice%20enabled)
Enables/Disables the voice module.
### `Tick speed`[🔗](https://config.discordsrv.com/voice/Tick%20speed)
The tick delay between network updates.
### `Voice category`[🔗](https://config.discordsrv.com/voice/Voice%20category)
The category that will handle voice channels in
### `Lobby channel`[🔗](https://config.discordsrv.com/voice/Lobby%20channel)
The voice channel (inside the voice category) that people will be moved to  
### `Mute users who bypass speak permissions in the lobby`[🔗](https://config.discordsrv.com/voice/Mute%20users%20who%20bypass%20speak%20permissions%20in%20the%20lobby)
The voice channel (inside the voice category) that people will be moved to  

---

### `Network`[🔗](https://config.discordsrv.com/voice/Network)
#### `Vertical Strength`[🔗](https://config.discordsrv.com/voice/Vertical%20Strength)
Maximum vertical distance between players in order to be connected.
#### `Horizontal Strength`[🔗](https://config.discordsrv.com/voice/Horizontal%20Strength)
Maximum horizontal distance between players in order to be connected.
#### `Strength`[🔗](https://config.discordsrv.com/voice/Strength)
Maximum distance between players in order to be connected.
#### `Falloff`[🔗](https://config.discordsrv.com/voice/Falloff)
Once a player has joined a network, they can be `Strength` + `Falloff` blocks away from the other player before being disconnected.
#### `Allow voice activation detection`[🔗](https://config.discordsrv.com/voice/Allow%20voice%20activation%20detection)
Whether or not to allow VAD in voice channels.  

---

# References
1. Requires a server restart for changes to take effect.  

[⁽¹⁾]: voice#References