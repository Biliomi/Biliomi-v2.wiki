The subscriber watch keeps track of your current and new (un)subscribers.

> Note: When your channel does not support subscribers (you are not a Twitch partner or affiliate) Biliomi will
> automatically disable subscriber events.

## vailable Commands
### !subscriberwatch reward [amount of points]
`Default setting: Tier 1 (or Prime): 1000, Tier 2: 2000, Tier 3 3000`

Set the amount of points to be paid out to the (re)subscribing user.

### !subscriberwatch setsubnotice [message... or OFF to disable]
`Default setting: Wow @{{username}}, thank you for subscribing! Here's {{points}} for you!`

Set the notice the be posted in the chat when a new subscriber is registered.
The notice supports the following replacement keys:
* `username`: The username of the new follower.
* `points`: The amount of points being paid out to the subscribing user.

### !subscriberwatch setresubnotice [message... or OFF to disable]
`Default setting: Wow @{{username}}, thank you for resubscribing! Here's {{points}} for you!`

Set the notice the be posted in the chat when a user resubscribes.
The notice supports the following replacement keys:
* `username`: The username of the new follower.
* `points`: The amount of points being paid out to the resubscribing user.