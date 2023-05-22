`WeightedInternalAmmoIds` is an optional property which allows weapons to use a random given ammo. The internal ammo is randomly selected each time the weapon is fired.

&nbsp;
**Note:** Using the `InternalAmmoId` property will cause the `WeightedInternalAmmoIds` property to be ignored.

`Shop` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Id` | `true` | The full ID of the ammo to use internally. | `N/A`
`ChanceWeight` | `false` | A decimal value from `0.0` to `1.0` which determines the likelihood of it being selected. | `1.0`