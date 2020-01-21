***
**Note: 🏗 This page is under construction.**
***  
<table>
    <thead>
        <tr>
            <th>Command</th>
            <th>Alias</th>
            <th>Description</th>
        </tr>
    </thead>
    <tr>
        <td>
            <div><code>/discord</code></div>
        </td>
        <td>
            <div><code>/discordsrv</code></div>
        </td>
        <td>
            Shows whatever is defined for "<a href="../blob/master/src/main/resources/messages/en.yml#L188">DiscordCommandFormat</a>" in the <a href="../blob/master/src/main/resources/messages/en.yml"><code>messages.yml</code></a> file
        </td>
    </tr>
</table>

**The following tables are options to the above command.**

## Player Options  

<table>
    <thead>
        <tr>
            <th>Options</th>
            <th>Alias</th>
            <th>Permission</th>
            <th>Description</th>
        </tr>
    </thead>
    <tr>
        <td>
            <div><h4><code>help</code></h4></div>
        </td>
        <td>
            <div><code>?</code></div>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvhelp"><code>discordsrv.help</code></a> (true)
        </td>
        <td>
            Shows a list of all the options you have permissions for.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>linked</code></h4></div>
        </td>
        <td>
            <!-- comment -->
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvlinked"><code>discordsrv.linked</code></a> (true)
        </td>
        <td>
            Shows if your Minecraft account is linked with a discord account.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>link</code></h4></div>
        </td>
        <td>
            <!-- comment -->
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvlink"><code>discordsrv.link</code></a> (true)
        </td>
        <td>
            Sends you instructions to link your Minecraft account with your Discord account.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>unlink</code></h4></div>
        </td>
        <td>
            <div><h4><code>clearlinked</code></h4></div>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvunlink"><code>discordsrv.unlink</code></a> (op)
        </td>
        <td>
            Unlink your Discord account from your Minecraft account.
        </td>
    </tr>
</table>

## Staff Options  

<table>
    <thead>
        <tr>
            <th>Options</th>
            <th>Alias</th>
            <th>Target</th>
            <th>Permission</th>
            <th>Description</th>
        </tr>
    </thead>
    <tr>
        <td>
            <div><h4><code>broadcast</code></h4></div>
        </td>
        <td>
            <div><h4><code>bcast</code></h4></div>
        </td>
        <td>
            <code>&lt;ChannelID/ChannelName> &lt;Message></code>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvbcast"><code>discordsrv.bcast</code></a> (op)
        </td>
        <td>
            Broadcasts a message to the &lt;ChannelID/ChannelName> Discord channel. (Main channel by default)
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>setpicture</code></h4> </div>
        </td>
            <!-- comment -->
        <td>
        </td>
        <td>
            <code>&lt;URL></code>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvsetpicture"><code>discordsrv.setpicture</code></a> (op)
        </td>
        <td>
            Sets the avatar for the bot within Discord.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>linked</code></h4></div>
        </td>
        <td>
        </td>
            <!-- comment -->
        <td>
            <code>&lt;Name/UUID/DiscordID></code>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvlinkedothers"><code>discordsrv.linked.others</code></a> (op)
        </td>
        <td>
            Shows if the players Minecraft account is linked with a Discord account.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>unlink</code></h4></div>
        </td>
        <td>
            <div><h4><code>clearlinked</code></h4></div>
        </td>
        <td>
            <code>&lt;Name/UUID/DiscordID></code>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvunlinkothers"><code>discordsrv.unlink.others</code></a> (op)
        </td>
        <td>
            Unlink a player's Minecraft account from their Discord account.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>debug</code></h4></div>
        </td>
        <td>
            <!-- comment -->
        </td>
        <td>
            <!-- comment -->
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvdebug"><code>discordsrv.debug</code></a> (op)
        </td>
        <td>
            Sends information for debugging to <a href="https://bin.scarsz.me">Scarsz's bin</a> and returns a debug link. If you need help with DiscordSRV, visit our <a href="https://discordsrv.com/discord">Discord server</a> and send us the link in the <i><a href="https://discordapp.com/channels/135634590575493120/509491993035014154/">#support</a></i> channel with a description of your problem.
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>reload</code></h4></div>
        </td>
        <td>
            <!-- comment -->
        </td>
        <td>
            <!-- comment -->
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvreload"><code>discordsrv.reload</code></a> (op)
        </td>
        <td>
            Reloads the plugin. (Some changes require a server restart.)
        </td>
    </tr>
</table>

## Deprecated Options  

<table>
    <thead>
        <tr>
            <th>Options</th>
            <th>Permission</th>
            <th>Description</th>
        </tr>
    </thead>
    <tr>
        <td>
            <div><h4><code>subscribe</code></h4></div>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvsubscribe"><code>discordsrv.subscribe</code></a> (true)
        </td>
        <td>
            Enables receiving messages from Discord for yourself. <b>(removed since v15.3)</b>
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>unsubscribe</code></h4></div>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvunsubscribe"><code>discordsrv.unsubscribe</code></a> (true)
        </td>
        <td>
            Disables receiving messages from Discord for yourself. <b>(removed since v15.3)</b>
        </td>
    </tr>
    <tr>
        <td>
            <div><h4><code>toggle</code></h4></div>
        </td>
        <td>
            <a href="../wiki/Permissions#discordsrvtoggle"><code>discordsrv.toggle</code></a> (true)
        </td>
        <td>
            Toggles receiving messages from Discord for yourself. <b>(removed since v15.3)</b>
        </td>
    </tr>
</table>
