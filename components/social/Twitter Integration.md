Biliomi can update your Twittetr with current game info or even listen for tweets and respond in the chat.

> Note: These functions only work proper when you've set up the Twitter integration.
> Please read the instructions on [the Integrations page](https://github.com/Juraji/Biliomi/wiki/Integrations)
> for more information.

> Note: The Tweet listen function is meant to be used for showing gratitude to users
> tweeting out the stream or even mentioning it.

## Available Commands
### !tweetstatus [status... or nothing to use the update template]
Have Biliomi post a tweet.<br>

When no arguments are supplied Biliomi will use the update template and post it to Twitter.
This could come in handy to easilly let your Twitter followers know your channel's gone live.

If arguments are supplied Biliomi will post the message as-is to Twitter.

### !twitter setupdatetemplate [message...]
`Default setting: {{channel}} is live now with {{game}}. Join while the coffee is hot! ^{{botname}}`

The template to use when no arguments are supplied to `!tweetstatus`.<br>
The notice supports the following replacement keys:
* `channel`: The current channel name.
* `botname`: The current bot username.
* `game`: The current game title.
* `status`: The current channel status.

### !twitter settrackedwords [tracked words... or OFF to disable]
`Default setting: None`

Set the words Biliomi should listen to on Twitter.<br>
The word-matched template will be posted in the chat whenever ANY of these words is matched.

### !twitter setwordmatchedtemplate [template...]
`Default setting: Hey @{{username}}! Thanks for tweeting out the stream <3`

Set the template to use when a tweet is matched using the tracked words.<br>
The notice supports the following replacement keys:
* `username`: The Twitter screen name of the tweeting user.