# Setting up
To make the stage functional with the song: Add the `Stage` node to your song scene and name it `%Stage`. Since the variable is set up with that name in mind:
```
@onready var stage = %Stage
```
_(Obviously you can change the `NodePath` in the variable so you don't have t o name it `%Stage` every time)_

***

The default stage node has a function that needs to be connected to a conductor's new beat signal called `_on_conductor_new_beat`.
This signal is automatically connected in `basic_song.gd`:
```
if stage:
	playstate_host.conductor.connect(&"new_beat", stage._on_conductor_new_beat)
```

# Default Functionality
There are three groups that `stage.gd` utilizes: `slow_bop`, `tween_bop`, `fast_bop`:
* `slow_bop` and `tween_bop` should be added to nodes where the idle plays every other beat.
* * `tween_bop` smoothly plays the animation between two beats. (ex: The girls in the school stage)
* `fast_bop` should be added to nodes where the idle plays every beat. (ex: The Mall stage)