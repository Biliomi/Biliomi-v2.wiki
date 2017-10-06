The Chat Moderator component is an automated chatmoderator.<br>
It supports moderating links, caps and repeated characters.<br>

## Strike tallying
Biliomi uses a basic tallying system for counting violation strikes.<br>
You are able to set different actions for each strike. Strikes are kept per user for a maximum of one hour.<br>
See the commands below on how to set up the strikes.

## Available Commands
### !purge [username]
Purge a user's messages from the chat.

### !timeout [username]
Temporarilly ban a user from posting chatmessages.

### !ban [username]
Ban a user from the chat.

### !unban [username]
Lift the ban on previously banned users

### !permit [username]
Permit a user to post a link if links are set to not being allowed.

### !linkwhitelist view
View a list of currently whitelisted links.

### !linkwhitelist add [uri]
Add a link to the whitelist.<br>
It is possible to use parts of links like "/juraji.nl" or "example.com/specific-page".

### !linkwhitelist remove [uri]
Remove a link from the whitelist.

### !chatmoderator linksallowed [on|off]
`Default setting: On (links are allowed)`

Turn link moderation on or off.

### !chatmoderator linkpermittime [time in minutes]
`Default setting: 1`

The time for a permit to last. If the user posts a link after expiry it will be treated as a violation.

### !chatmoderator capsallowed [on|off]
`Default setting: On (caps are allowed)`

Turn caps moderation on or off.

### !chatmoderator capstrigger [amount of caps]
`Default setting: 20`

The amount of caps having to present in the message before triggering moderation.

### !chatmoderator capsratio [ratio 0-100]
`Default setting: 0.4`

The ratio of caps to lowercase in a message to exceed before triggering moderation.

### !chatmoderator repititionallowed [on|off]
`Default setting: On (repeating characters are allowed)`

Turn repeating character moderation on or off.

### !chatmoderator repititiontrigger [amount of similar characters]
`Default setting: 15`

The minimal size of a chain of repeating characters to occur before triggering moderation.

### !chatmoderator exemptgroup [group name or "off" to disable]
`Default setting: Off`

Exempt a user group from the chat moderator (And all of the groups above).

### !chatmoderator setstrikes [strike 1] [strike 2] [strike 3]
`Default setting: 1. Warn, 2. Purge, 3. Purge`

Set the action to perform on a strike.<br>
Possible actions are: `WARN`, `PURGE`, `TIMEOUT`, `BAN`.

For instance `!chatmoderator setstrikes WARN PURGE TIMEOUT`
* Strike 1: The user will be warned via a message in the chat.
* Strike 2: The user will be warned via a message in the chat and all of their previous messages will be purged from the chat.
* Strike 3 (and beyond): The user will be warned via a message in the chat and timed out for 10 minutes.