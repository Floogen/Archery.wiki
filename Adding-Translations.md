It is recommended to read the [Stardew Valley's Wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation) page on adding translations to content packs before proceeding.

## Adding i18n
To add add i18n support to your Archery content pack, you will need create a folder labelled `i18n` underneath your content pack's parent folder.

Example:
```
[Archery] Example Pack
├── manifest.json
│
├── i18n
│   └── default.json
│
├── Weapons
│   ├── Basic Bow
│   │   ├── weapon.json
│   │   └── weapon.png
│   └── Basic Crossbow
│       ├── weapon.json
│       └── weapon.png
└── Ammo
    ├── Basic Arrow
    │   ├── ammo.json
    │   └── ammo.png
    └── Basic Bolt
        ├── ammo.json
        └── ammo.png
```

Under the `i18n` folder, you will need to create the `default.json` file which will hold the default keys and values of the translatable text.

An example of a `default.json`:
```jsonc
{
  // Example usage of setting weapon names
  "Weapon.Name.BasicBow": "Basic Bow",

  // Exampel usage of setting weapon description
  "Weapon.Description.BasicBow": "A basic bow made of wood and string."
}
```

The `"Weapon.Name.BasicBow"` value is one of the keys which will be shared across the different translation files (such as `ko.json`).

For more details on configuring the i18n files or adding translation, see the [Stardew Valley's Wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation).

## Using i18n
To use the translatable text, simply add the key's value to the supported properties values.

For example, you can set the `Name` and `Description` properties within `weapon.json`:
```jsonc
{
  "Name": "Weapon.Name.ForgottenShrine",
  "Description": "Weapon.Description.ForgottenShrine",
}
```

**Note:** Translation keys are case-sensitive.