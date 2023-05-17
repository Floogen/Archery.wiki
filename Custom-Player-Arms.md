By default, Archery utilizes two internal sprite sheets for arms based on the [weapon's type](https://github.com/Floogen/Archery/wiki/Weapon-Types). These sprites are specifically used in the `Arms` section of [Directional Sprites](https://github.com/Floogen/Archery/wiki/Directional-Sprites).

This behavior can be overriden by attaching an `arms.png` in the same path as `weapon.png`. By doing so, the `Arms` section will refer to the local `arms.png` instead of the internal arm sprite files.

### Custom Arm Requirements
Using a custom `arms.png` has a couple of requirements to ensure that the player's sleeve and skin color are preserved. By following the requirements below, the custom `arms.png` will automatically match the player's settings.

Sleeve colors must consist of the following three grayscale colors:
- `[80, 80, 80, 255]`
- `[135, 135, 135, 255]`
- `[154, 154, 154, 255]`

Skin colors must consist of the following three vanilla colors:
- `[107, 0, 58, 255]`
- `[224, 107, 101, 255]`
- `[249, 174, 137, 255]`


### Example
For an example, see the [Magic Bow](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Magic%20Bow) which uses a custom `arms.png`.