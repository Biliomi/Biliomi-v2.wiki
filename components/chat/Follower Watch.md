The follower watch keeps track of your current and new (un)followers.

> Note: Since Twitch does not yet have an event-like system for followers,
> Biliomi is forced to actively poll for new followers.
> Incremental updates occur every 30 seconds, full updates occur every hour.<br>
> This means that it can take up to 30 seconds for Biliomi noticing a new follower.

## Available Commands
### !followerwatch reward [amount of points]
`Default setting: 0`

Set the amount of points to hand out to new followers.<br>
*Point payouts only occur on first-time follow.*

### !followerwatch setfollowernotice [message... or OFF to disable]
`Default setting: Welcome @{{username}}, thank you for the follow! I've rewarded you {{points}} for use in botgames!`

Set the notice to be posted in the chat when a new follower is registered.<br>
The notice supports the following replacement keys:
* `username`: The username of the new follower.
* `points`: The amount of points being paid out to the following user.