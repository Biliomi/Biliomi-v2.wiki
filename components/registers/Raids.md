Easilly register and throw raids or register incoming raids.

## Availble Commands
### !raid [channelname]
Throw an outgoing raid.

### !raider [channelname]
Register an incoming raid

### !raidregister message [Raid message...]
`Default setting: We are raiding {{channeldisplayname}} over at https://www.twitch.tv/{{channelname}}`

Set the notice to post in the chat on an outgoing raid.<br>
Usualy this notice contains the rad target, raid message and some instructions for your viewers.<br>
The notice supports the following replacement keys:
* `channeldisplayname`: The display name (proper casing) of the target.
* `channelname`: The channel name of the target.

### !raidregister incomingmessage [Raid message...]
`Default setting: We've just been raided by {{channelname}} for the {{ordinalrecordcount}} time! {{channelname}} was playing {{game}}.`

Set the notice to post in the chat when an incoming raid has been registered.<br>
The notice supports the following replacement keys:
* `channelname`: The display name (proper casing) of the raiding channel.
* `ordinalrecordcount`: The nth count this user has raided.
* `game`: The game the raiding channel was playing.