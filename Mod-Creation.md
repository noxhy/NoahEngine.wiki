Since NoahEngine is just a set of tools, mods are more like standalone projects rather than modifying an existing game.
**Disclaimer**:
* Mods must be in a .zip
* Mods cannot create new keybinds/use new addons (Unless someone can prove me otherwise)
* Mods cannot create new AutoLoads

## Setting Up
Create a folder in your project. In that folder create two files: `meta.json` and `init.gd`. These are required files for your mod to work.

### Init Script
In this script, this is where you'll move onto your mod's main scene. Other initial values or functions can also be called in the `_init` function.

If you want to replace/add onto an AutoLoad, create a new script that extends the autoload and set the script of the autoload. Here's an example:
`Constants.set_script(preload(path))`
The script must be preloaded to work.

### Metadata JSON
In the metadata JSON create a dictionary with these keys:
* `name: String` - The display name of your mod
* `credits: String` - The credits of your mod
* `version: String` - The version of your mod (Used for version checking)
* `supported_versions: Array[String]` - The versions of NoahEngine the mod supports
* `description: String` - The display description of the mod. Supports BBCode and links.
* `meta_link: String` - (Optional) Use this to link to a `meta.json` for version checking

