Biliomi is able to update channel information using commands.

## Available Commands
### !online or !online [channelname]
Check if a channel is currently broadcasting or not.<br>
When the channel name is omitted it will state the broadcasting status of the current channel.

### !uptime
Get an estimate of how long the current channel has been broadcasting.<br>
If the channel is offline Biliomi will state so.

### !game
Find out what game currently is being broadcasted.

### !channel game [game name...]
Update the current game.<br>
The input is checked against Twitch's game database, this will automatically fix any casing if a game is found.

### !channel status [new status...]
Update the current channel status/title.<br>
If a title template is set your input will be inserted into the template and sent to Twitch.

### !channel titletemplate [template...] or !channel titletemplate off
`Default setting: None`

Set the template to use when updating the channel title.<br>
This is useful for applying a default branding, e.g. "[PC][ENG] {{input}}".
The template supports the following replacement keys:
* `input`: Your channel title input.