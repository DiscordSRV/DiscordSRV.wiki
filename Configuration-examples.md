***
**Note: 🏗 This page is under construction.**
***  
When you first start up DiscordSRV, the files `config.yml`, `linking.yml`, `messages.yml`, and `voice.yml` are automatically generated within `plugins/DiscordSRV/`.  
Latest config files from stable branch: [config.yml](../blob/master/src/main/resources/config/en.yml) | [linking.yml](../blob/master/src/main/resources/linking/en.yml) | [messages.yml](../blob/master/src/main/resources/messages/en.yml) | [voice.yml](../blob/master/src/main/resources/voice/en.yml)  
Latest config files from development branch: [config.yml](../blob/develop/src/main/resources/config/en.yml) | [linking.yml](../blob/develop/src/main/resources/linking/en.yml) | [messages.yml](../blob/develop/src/main/resources/messages/en.yml) | [voice.yml](../blob/develop/src/main/resources/voice/en.yml)  

The following part contains some use cases to showcase the possibilities given by using DiscordSRV.  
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
*Due to how Java works, RegEx escaping must be done with `\\` instead of `\`*  
Here are some examples to visualize how it works:  
<b> Example 1: Block output of `/save-all` </b>  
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

<b> Example 2: Hide lines which contain the string `The updater found an update:` </b>  
```yml
DiscordConsoleChannelRegexFilter: "^.*The updater found an update:.*$"
DiscordConsoleChannelRegexReplacement: ""
```  
<b> Example 3: Replace the ip address of those that join the game:</b>  
```css
[Mon, 20. Apr 2020 04:20:69 CDT INFO] Scarsz[/192.168.1.2:58076] logged in with entity id 564875 at ([world]0.0, 0.0, 0.0)
```
```yml
DiscordConsoleChannelRegexFilter: "\\[\\/[0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+:[0-9]+\\]"
DiscordConsoleChannelRegexReplacement: ""
```  
```css
[Mon, 20. Apr 2020 04:20:69 CDT INFO] Scarsz logged in with entity id 564875 at ([world]0.0, 0.0, 0.0)
```  