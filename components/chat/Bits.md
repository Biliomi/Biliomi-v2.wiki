Biliomi can respond when users cheer bits in your channel.<br>
By default Biliomi will respond to bits by stating who and how much has been cheered.<br>
But it's also possible to hand out points to the cheerer or even all current viewers.

> Note: Currently the only way to edit the bits notice is via ./l10n/BitsComponent.properties.
> These notices will become templates, editable by commands in the future.

## Available Commands
### !bitstopoints enable [on or off]
`Default setting: On`

Enable or disable handing out points when bits are cheered.<br>
By default enableing this means Biliomi will give the cheerer points proportional to the amount of bits being cheered. 

### !bitstopoints tochatters [on or off]
`Default setting: On`

Enable or disable handing out points to ALL viewers when bits are cheered.<br>
Points are handed out to all viewers in the chat proportional to the amount of bits being cheered.<br>
*This setting only has an effect when bitstopoints is enabled using the command above.*

### !bitstopoints multiplier [number higher than 0]
`Default setting: 1`

The number of points handed out is the amount of bits cheered times this setting.<br>
For instance a user cheeres 500 bits:
* With a multiplier of `0.5`: 250 points will be handed out.
* With a multiplier of `1`: 500 points will be handed out.
* With a multiplier of `3`: 1500 points will be handed out.