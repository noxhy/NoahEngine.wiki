## Setting Up
In `story_mode.gd` there is a nested dictionary `options`.

To create a new week you must add the following keys:
- `animation` - The animation of the button that represents the week.
<img width="388" height="129" alt="image" src="https://github.com/user-attachments/assets/9767391f-1257-4e78-83b0-ae06ab71acf9" />

- `node` - The node that displays in the upper part of the UI
<img width="751" height="333" alt="image" src="https://github.com/user-attachments/assets/d19c4b15-03b8-4310-9734-2c13fc7677c9" />

- `scene` - The scene that you will be sent to upon selecting the week. This can be a cutscene or dialogue scene. If not, link the scene of the first song in the week.
- `name` - The displayed name of the week
<img width="207" height="64" alt="image" src="https://github.com/user-attachments/assets/b64bd6cf-c9e9-430e-a525-07f8c9d28f7f" />

- `display_song_list` the displayed track list.
<img width="223" height="270" alt="image" src="https://github.com/user-attachments/assets/1c319ab2-f53c-406e-88d8-4bb03f179fff" />

`song_list` - The actual song files list. This is required for selecting the week and determining if a week is valid.

## What makes a week valid?
A week is valid when:
- It has at least 1 song in `song_list`.
- Each song in `song_list` has the exact same difficulties. (`[easy, hard]` will not be valid with `[easy, normal, hard]`).

## Week Displays
Each week display node must be in the group `weeks`.
Each character within the node can be in one of two groups: `bop` and `smooth_bop`:
- `bop` and `smooth_bop` play the character's idle every other beat.
- - `smooth_bop` plays the idle smoothly between two beats.