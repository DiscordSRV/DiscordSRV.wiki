At first start of DiscordSRV a new `config.yml` is automatically generated within `plugins/DiscordSRV/` which contains lots of comments to explain all the different config-options.

Latest config from stable branch: [config.yml](https://github.com/Scarsz/DiscordSRV/blob/master/src/main/resources/config.yml) | [channels.json](https://github.com/Scarsz/DiscordSRV/blob/master/src/main/resources/channels.json) | [colors.json](https://github.com/Scarsz/DiscordSRV/blob/master/src/main/resources/colors.json)  
Latest config from development branch: [config.yml](https://github.com/Scarsz/DiscordSRV/blob/develop/src/main/resources/config.yml) | [channels.json](https://github.com/Scarsz/DiscordSRV/blob/develop/src/main/resources/channels.json) | [colors.json](https://github.com/Scarsz/DiscordSRV/blob/develop/src/main/resources/colors.json)

The following part contains some examples to show the possibilities given by DiscordSRV.

***

**Only show errors in console-channel**

If you want to use your console-channel to only inform you about problems you can achieve that by using:
```
DiscordConsoleChannelLevels: ["error"]
```

***

**Block special console-output from appearing in console-channel**

DiscordSRV allows you to hide phrases from appearing in console-channel. This can be achieved by making use of [regular expressions](https://en.wikipedia.org/wiki/Regular_expression).

Some basic "placeholders" you have to know:  
`.` Matches any single character.  
`[ ]` Matches a single character that is contained within the brackets.  
Ranges can be combined with `-` (e.g. [A-Za-z0-9])  
`[^ ]` Matches a single character that is not contained within the brackets.  
`^` Matches the starting position of a line.  
`$` Matches the ending position of a line.  
`*` Matches the preceding element zero or more times.  
`+` Matches the preceding element one or more times.  
`?` Matches the preceding element zero or one time.  
`|` The "or" operator to combine two expression (e.g. "Max|Tom" matches "Max" and "Tom").  
`\` Removes special meanings from the following character (e.g. "\\." matches a normal dot).

*Hint: Divergent to normal REGEXP escaping must be done with `\\` instead of `\`*

Here are some examples to visualize how it works:

Example 1: Block output of `/save-all`  
*The `save-all` command creates 2 lines of output. The first one contains `Saving...`, the second one `Saved the world`*
```
DiscordConsoleChannelRegexFilter: "^Saving\\.\\.\\.$|^Saved the world$"
DiscordConsoleChannelRegexReplacement: ""
```

Example 2: Hide lines which contain the string `The updater found an update:`
```
DiscordConsoleChannelRegexFilter: "^.*The updater found an update:.*$"
DiscordConsoleChannelRegexReplacement: ""
```

Example 3: Replace the string `The updater found an update:` with `Update:`
```
DiscordConsoleChannelRegexFilter: "The updater found an update:"
DiscordConsoleChannelRegexReplacement: "Update:"
```
