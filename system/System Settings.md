Biliomi is able to either use `@username` tags OR use whispers to direct a message to a user.<br>
Or you might want to mute Biliomi for some time.

> Known bug: Using the whisper system some users might not receive their messages.
> Why this happens is not clear, it might have something to do with the fact that the target
> user has to have had prior conversations with Biliomi. Twitch being twitchy I guess.

## Availabe Commands
### !mute [on|off]
Mute/unmute Biliomi.<br>
When this setting is active Biliomi can still be issued commands an will go about it's usual bussiness,
it will simply not be posted in the chat.<br>
*Note that Biliomi will still logs muted messages to the console and chat.log file.*

### !whispermode [on|off]
Enable/disable whispermode.<br>
When this setting is active messages directed to users will get sent via the Twitch whisper system.<br>
This includes messages like cooldows, insufficient points balance, etc...