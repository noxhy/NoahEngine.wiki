**Note:** A lot of the function and property documentation is in-engine. This page is just in general for common-use.

## Adding the sprite.
To attach a sprite to your character, create either an `AnimatedSprite2D`, `AnimateSymbol` or `AnimatedSprite3D` node and set the property `animation_player` to the node you've created.

## Animation ID's and names.
`animation_names` is a dictionary where every key is the animation ID and every value is the name of the animation in the `SpriteFrames` or JSON.
(ex: `"idle": "BF idle dance"`)

## Dance Animations
Dance animations are played every `dance_rate` amount of steps. Dance animations will cycle through each animation ID in the list.
(ex: `["idle_left, "idle_right"]` for Girlfriend and Nene.

## Animation Prefix
`animation_prefix` adds the prefix to every animation ID called in `play_animation()`.
(ex: `"left"` -> `"mom_left"`)

Common use ones are: 
General Character:
- `"idle"`, `"left"`, `"down"`, `"up"`, `"right"`
Playable Character:
- `"miss_left"`, `"miss_down"`, `"miss_up"`, `"miss_right"`, `cheer`
Metronome Character:
- `"idle_left"`, `"idle_right"`, `"cheer"` (Plays every 50 combo), `"cheer_200"` (Plays every 200 combo), `"cry"` (Plays when a note is missed)

## Hold Frames
A hold frame is the frame the animation will loop back to while waiting for the dance animation. (ex: DD and MM's eye flicker or Darnell's lighter animation).