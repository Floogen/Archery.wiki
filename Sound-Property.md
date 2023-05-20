`Sound` is an optional property which enables the use of vanilla or custom sound effects (the latter via other frameworks).

See the [fan-maintained sound ID bank](https://docs.google.com/spreadsheets/d/1CpDrw23peQiq-C7F2FjYOMePaYe0Rc9BwQsj3h6sjyo/edit#gid=239695361) for an incomplete list of vanilla sound names.

`Sound` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The NPC's shop to add the item to.<br/>This must be given if `Context` is not populated. | `N/A`
`Pitch` | `false` | The amount to pitch the sound by. | `N/A`
`PitchRandomness` | `false` | The range to offset `Pitch` by.<br/>Uses the [random range](https://github.com/Floogen/Archery/wiki/Random-Function#randomrange) property. | `N/A`
`Volume` | `false` | The max volume percentage of the sound. | `1.0`
`MaxDistance` | `false` | The max distance in pixels for the sound to be heard by players. | `1024.0`