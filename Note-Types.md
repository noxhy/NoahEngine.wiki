Note types are set in the `NOTE_TYPES` dictionary in the `Strum` class.
Each key is the note type ID and the value is the animation prefix of the note type.

Notes added to the `ignored_note_types` list will not be pressed by botplay. (Common use for this would be mines)

You are able to customize the properties of notes in the `load_basic_type()` function.
Properties include:
* No Animation
* Alt Animation
* Health Multiplier
* Damage Multiplier
* Scoreable
* Bad Hit (Will count as a miss when pressed)