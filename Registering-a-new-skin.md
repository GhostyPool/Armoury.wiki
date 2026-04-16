Registering one or multiple new skins can be done in the following way:

### Step 1: Creating the armoury configuration file
Create a file with the `.armour` extension inside of your plugin's root directory like so:

```
YourMod/
├── YourMod.uplugin
├── YourMod.armour
```

This name should match both the name of your mod as well as the name of your `.uplugin` file.

### Step 2: Define your skins

Inside the `.armour` file, add INI entries in the following format:

```ini
[Armour0]
Character=<CharacterName>
BundleName=<BlueprintShortName>
BundleAsset=<BlueprintFullPath>
```
- _Character_: The name of the character this skin belongs to, as seen in the game files. (e.g.: Geras, Scorpion, SubZero)
- _BundleName_: The **short** name of your skin blueprint. (e.g. BP_MySkin)
- _BundleAsset_: The **full path** to the skin blueprint.
Must include the _C suffix for blueprint classes. (e.g. /MyPlugin/Path/To/BP_MyCharacter.BP_MyCharacter_C)

You may define multiple skins by adding additional sections ([Armour1], [Armour2], and so on).

## Example

```ini
[Armour0]
Character=Geras
BundleName=BP_Geras_CustomSkin_Char
BundleAsset=/MyPlugin/Geras/Skin/CustomSkin/Blueprint/BP_Geras_CustomSkin_Char.BP_Geras_CustomSkin_Char_C
```

### Notes
The asset path and name must match exactly.
The _C suffix is required for blueprint classes.
If the skin does not appear or is invisible in-game, verify that all fields are correct.