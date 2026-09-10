# Song Stage
## Adding Characters
In `basic_song.gd` there are two variables, `player` and `enemy`. These two variables are used to grab the player and enemy's icons and health bar colors.
To make the characters interact with the notes and conductor, add them to one of three groups: `player`, `enemy` and `metronome`:
- `player`: Plays idle every other beat and animations based off the player's hit and missed notes.
- `enemy`: Plays idle every other beat and animations based off the enemy's hit and missed notes.
- `metronome`: Plays idle every other beat, cries on combo break and cheers based off note combo.

**Note:** In `basic_song.gd`, for the ui, a player and enemy node must exist under the unique node names: `%Player` and `%Enemy`.

# Camera
## Camera Positions
Camera positions are either `Marker2D` or `Marker3D` nodes in the group `camera_positions`. 

**Note:** The camera position index is determined by the **natural order** of the nodes.

<img width="226" height="68" alt="image" src="https://github.com/user-attachments/assets/26ac66dd-9a09-4872-be16-5f5d2ba7a3e6" />

## Camera Controller
The `CameraController` node is made to handle all the functions needed during the gameplay phase of the game. It requires either a `Camera2D` or `Camera3D` to connect to. This node will need to be added to the `cameras` group to be found by the `Playstate` node.

The default camera zoom is determined by the base zoom/FOV of the controlled camera.

**Note:** This node has built-in documentation.

In order to access the controlled camera, call `get_direct()` of the camera controller.

# UI
Any UI nodes will need to be added to the `ui` group to be found by the `Playstate` node.