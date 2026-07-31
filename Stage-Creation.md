# Setting up
To make the stage functional with the song: Add the `Stage` node to your song scene and name it `%Stage`. Since the variable is set up with that name in mind:
```
@onready var stage = %Stage
```
_(Obviously you can change the `NodePath` in the variable so you don't have t o name it `%Stage` every time)_

The default stage node has a function that needs to be connected to a conductor's new beat signal called `_on_conductor_new_beat`.
This signal is automatically connected.