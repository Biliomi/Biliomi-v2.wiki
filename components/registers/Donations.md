Keep a registry of donations.

If you have the Stream Labs integration set up Biliomi will also respond to donations on Stream Labs.<br>
You can set up Stream Labs integration during install or update mode.

## Available Commands
### !donations add [username] [donation...]
Add a new donation to the register.

### !donations list [donator username]
List donations from a specific user.

### !donations remove [donation id]
Remove a specific donation.

### Usage: !donations setexternalnotice [message...]
Set the notice to post in the chat when a new donation is registered manually.<br>
The notice supports the following replacement keys:
* `username`: The username of the donator.
* `donation`: The "donation" entered when registering.

### !donations setexternalnotice [message... or OFF to disable]
Set the notice to post in the chat when a new donation is registered automatically (E.g. Via Stream Labs).<br>
The notice supports the following replacement keys:
* `username`: The username of the donator.
* `points`: The amount of points being paid out to the donator.<br>
*This is fixed to being 100 x donation amount.*
* `formattedamount`: The amount the donator donated (with currency sign).
* `message`: The message the donator supplied with the donation.
