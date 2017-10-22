Integrations are platforms Biliomi can connect to to retrieve relative data,
like donations from Stream Labs or current song information from Spotify.

Due to security reasons no OAuth keys are provided by default.
When you want to use a specific integration you must first register Biliomi as an application
on the concerning platform.

You can find information on how to setup these applications in the `integrations.yml` file, within the configuration directory.
Please read these instructions carefully and thoroughly.

When you've set up an application and you've set the appropriate application keys in `integrations.yml`,
start Biliomi in UPDATE mode. This can be done by opening `core.yml`, within the configuration directory, in your favorite editor and setting `updateMode` to "UPDATE".<br>
During update mode Biliomi will present you with the option to authorize each of the applications of which you've supplied the application keys.

> Note: I (Juraji) am still working on a way to supply these keys by default.
> The issue is that the keys contain secret information, which should not be shared publicly.
> This makes integrating these keys in a open-source/easilly decompileable application difficult. 