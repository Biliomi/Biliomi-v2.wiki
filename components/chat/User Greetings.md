User greetings are greetings users can set themselves.<br>
When a user comes back after the set time out of actually not being
in the chat Biliomi will post their greeting in the chat.<br>

> Note: Biliomi will post the greeting as soon as it sees the user in the chat, even when the user has not posted any message yet.

## Available Commands
### !setgreeting [message... or OFF to disable]
Set your own personal greeting. or use "OFF" to remove your current greeting.<br>
*Users have free access to this command unless it has been disabled or set to a higher user group.*

### !greetingsettings enabled [on|off]
`Default setting: true`

Enable/Disable the ability for users to set a greeting

### !greetingsettings timeout [hours, 1 or more]
`Default setting: 6`

Set the timeout to minimally have to have ellapsed before Biliomi posts a greeting again.<br>
*Timeouts are reset on restart.*