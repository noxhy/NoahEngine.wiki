Note types are set in the `NOTE_TYPES` dictionary in the constants script.
You can set entries for your own note types in your own constants script and set the script of the Autoload `Constants` to the new script in your init script.
Each key is the note type ID and the value is the animation prefix of the note type.

Notes added to the `ignored_note_types` list will not be pressed by botplay. (Common use for this would be mines)

Properties include:
* No Animation
* Alt Animation
* Health Multiplier
* Damage Multiplier
* Scoreable
* Bad Hit (Will count as a miss when pressed)

One way to edit properties for your note type is to connect the `play_note_created` signal from the `Signals` autoload to a function in your song script.
Here's an example:
```
func note_created(note: BasicNote, strum: Strum):
	match note.note_type == "Bad Note":
		note.mine = true