Beside the default system commands you can setup custom commands to represent a message.

For example you could create a custom command `!break`, which when used will
automatically have Biliomi say that you are going on a break for a length of time.

Commands also support basic arguments, for instance `!break 10` could state a message
that you are taking a break for 10 minutes.

## Available Commands
### !customcommand help
State a help message on what custom commands are and how to use them.

### !customcommand add [command] [message...]
Add a custom command.

The message supports the following replacement keys, which will be used when a user issues the command:
* `callername`: The display name of the user issuing the command.
* `callerpoints`: The current points balance of the user issuing the command.
* `callertime`: The amount of time the user issuing the command has been seen in the chat.
* `callergroup`: The user group the user issing the command is currently in.
* `firstargument`: The first argument of the command.
* `allarguments`: All arguments passed to the command.
* `firstargumentasuser`: The first argument converted to a display name of the matching user.

### !customcommand edit [command] [new message...]
Edit the message of a custom command.

### !customcommand remove [command]
Remove a custom command.

### !clearcooldownfor [username]
Clear any cooldown currently applying to a user.

### !editcommand cooldown [command] [cooldown in seconds]
Set a cooldown for issuing any command (also system commands).<br>
*Note that cooldowns also apply to the caster.* 

### !editcommand price [command] [amount of points]
Set a price in points for issuing any command (also system commands).<br>
*Note that prices also apply to the caster.*

### !editcommand group [command] [groupname]
Set the minimum group a user needs to be in in order to be able to issue the given command.

### !editcommand modcanalwaysactivate [command] [on/off]
Set a mark on a command which enables moderators and the caster to ALWAYS be able to issue the given command.<br>
*Note this option is meant for casters being able to enable moderators to change bot settings* 

### !editcommand alias [command] [add/remove] [alias]
Set an alias for a command.<br>
*Currently aliasses are direct shortcuts to base commmands, so `!editcommand alias break 10 add br` for instance will not work.*