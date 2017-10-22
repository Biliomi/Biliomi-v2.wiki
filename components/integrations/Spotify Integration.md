Biliomi can give viewers information from your spotify account, like which song currently is playing or even song requests.

> Note: These commands only work proper when you've set up the Spotify integration.
> Please read the instructions on [the Integrations page](https://github.com/Juraji/Biliomi/wiki/Integrations)
> for more information.

To enable song requests you wqill have to link up a Spotify playlist to Biliomi.<br>
When a user successfully requests a song it will get added to this playlist for you to play.

## Available Commands
### !currentsong
Posts the currently playing song in the chat.<br>
This command only posts information when the stream is live and Spotify is actually playing music.<br>
If none of the above apply Biliomi will state the fact that no music is playing.

### !requestsong [Spotify track url or search query]
Request a song.<br>
*Do note this command only works when a playlist is linked and songrequests are enabled.*<br>
This command supports direct spotify track urls (copied from Spotify) or a search query.<br>
The search query function works the same as searching via the Spotify client.
Biliomi will use the first result if one is available.
Too broad or weird searches will conjure up weird results 

### !spotify requests [on or off]
`Default setting: off`

Enable or disable song requests.

### !spotify setrequestsplaylist [Spotify playlist url]
`Default setting: None`

Link a sporify playlist by its full playlist url.<br>
A playlist url looks like `spotify:user:11174047916:playlist:1YDq88h8FlLQkvQ3sxoDOx`.

### !spotify setmaxduration [amount of minutes or 0 to disable]
`Default setting: 8 minutes`

Set a maximum duration for songs requested, this prevents users from requesting full album mixes, for instance.