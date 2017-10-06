Records incoming hosts.

> Note: The Host Watch is available only when the Stream Labs integration has been set up.<br>
> Biliomi presents this setup when being started in install or update mode.

## Available Commands
### !hostwatch reward [amount of points]
`Default setting: 0`

Set the amount of points being handed out to incoming hosters.

### !hostwatch sethostnotice [message... or OFF to disable]
`Default setting: Hey @{{username}}, thank you for hosting! I've rewarded you {{points}} cuz you're lovely!`

Set the notice to be posted in the chat on incoming hosts.<br>
The notice supports the following replacement keys:
* `username`: The username of the new follower.
* `points`: The amount of points being paid out to the hosting user.