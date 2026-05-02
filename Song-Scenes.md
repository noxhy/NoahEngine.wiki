## Adding Characters
In `basic_song.gd` there are two variables, `player` and `enemy`. These two variables are used to grab the player and enemy's icons and health bar colors.
To make the characters interact with the notes and conductor, add them to one of three groups: `player`, `enemy` and `metronome`:
- `player`: Plays idle every other beat and animations based off the player's hit and missed notes.
- `enemy`: Plays idle every other beat and animations based off the enemy's hit and missed notes.
- `metronome`: Plays idle smoothly between two beats and cries on combo break.