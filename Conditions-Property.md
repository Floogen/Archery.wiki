`Conditions` allow frames to be skipped or only played when certain criteria are met.

If a frame's condition(s) fails to pass, then the frame will be skipped.

### Parameters

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The logical condition to check against<br/>[See the section below for more details.](https://github.com/Floogen/Archery/wiki/Conditions-Property#conditions-list) | `N/A`
`Value` | `true` | The value to check against, based on `Name`.<br/>This can utilize the [random function](https://github.com/Floogen/Archery/wiki/Random-Function). | `N/A`
`Operator` | `false` | Accepts a [comparison operator](https://github.com/Floogen/Archery/wiki/Conditions-Property/#comparison-operators), which allows for comparisons against the `Value` property. | `N/A`
`Inverse` | `false` | If `true`, the condition's expected value will be reversed. | `false`
`Independent` | `false` | If `false`, this condition will require all other conditions to be `true`.<br/><br/>If `true`, this condition will return `true` so long as it evaluates as `true`, regardless of the other conditions | `false`

&nbsp;
### Conditions List
Name | Description | Expected Value | Example Value
------------ | ------------- | ------------- | -------------
`CurrentChargingPercentage` | The current percentage when "charging" the weapon (i.e. pulling back the bow string).<br/>This value will always be `1.0` when fully charged. | `float` | `0.5`
`IsUsingSpecificArrow` | Checks against the current ammo's ID. | `bool` | `true`
`IsLoaded` | Whether or not the weapon currently has ammo loaded, regardless of what is attached to it.<br/>Only applicable to `WeaponType.Crossbow`. | `bool` | `true`
`IsFiring` | Whether or not the weapon is currently firing.<br/>Only applicable to `WeaponType.Crossbow` that are utilizing `CanAutoFire`. | `bool` | `true`
`FrameDuration` | The amount of milliseconds elapsed thus far for the sprite.<br/>The total amount of milliseconds resets after all conditions return false.<br/>This always uses the `LessThanOrEqualTo` operator. | `float` | `1000`
`GameStateQuery` | The [game state query](https://github.com/Floogen/Archery/wiki/Game-State-Queries) to check against. | `string` | `N/A`

&nbsp;
# Comparison Operators
Name | Description
------------ | -------------
`GreaterThan` | Returns `true` if the `Value` is greater than the `Condition`'s current value
`EqualTo` | Returns `true` if the `Value` is equal to the `Condition`'s current value
`LessThan` | Returns `true` if the `Value` is less than the `Condition`'s current value
`GreaterThanOrEqualTo` | Returns `true` if the `Value` is greater than or equal to the `Condition`'s current value
`LessThanOrEqualTo` | Returns `true` if the `Value` is less than or equal to the `Condition`'s current value