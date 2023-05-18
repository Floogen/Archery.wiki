`Conditions` allow frames to be skipped or only played when certain criteria are met.

If a frame's condition(s) fails to pass, then the frame will be skipped.

### Parameters

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The logical condition to check against<br/>[See the section below for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties#conditions-list) | `N/A`
`Value` | `true` | The value to check against, based on `Name`.<br/>This can utilize the [random function](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties/#random-function). | `N/A`
`Operator` | `false` | Accepts a [comparison operator](https://github.com/Floogen/Archery/wiki/Conditions-Properties/#comparison-operators), which allows for comparisons against the `Value` property. | `N/A`
`Inverse` | `false` | If `true`, the condition's expected value will be reversed. | `false`
`Independent` | `false` | If `false`, this condition will require all other conditions to be `true`.<br/><br/>If `true`, this condition will return `true` so long as it evaluates as `true`, regardless of the other conditions | `false`

&nbsp;
### Conditions List
Name | Description | Expected Value | Example Value
------------ | ------------- | ------------- | -------------
`CurrentChargingPercentage` | TBF. | `float` | `0.5`
`IsUsingSpecificArrow` | TBF. | `bool` | `true`
`IsLoaded` | TBF. | `bool` | `true`
`FrameDuration` | TBF. | `float` | `1000`

&nbsp;
# Comparison Operators
Name | Description
------------ | -------------
`GreaterThan` | Returns `true` if the `Value` is greater than the `Condition`'s current value
`EqualTo` | Returns `true` if the `Value` is equal to the `Condition`'s current value
`LessThan` | Returns `true` if the `Value` is less than the `Condition`'s current value
`GreaterThanOrEqualTo` | Returns `true` if the `Value` is greater than or equal to the `Condition`'s current value
`LessThanOrEqualTo` | Returns `true` if the `Value` is less than or equal to the `Condition`'s current value