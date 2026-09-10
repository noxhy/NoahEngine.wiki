## Setting Up
The week resource contains two properties: `week_name` and `song_list`.
`song_list` isn't directly used as a reference to the week's songs however, `GameManager` duplicates the song list so you can edit the song list without having to change the resource itself.

## Playing
In order to start a week or load into a song, you can use the functions `GameManager.load_songs()` or `GameManager.load_song()`.
A play mode will by default be set however you may override the play mode.

Types of play modes include:
* PLAYLIST - Plays the songs in the current song list consecutively
* FREEPLAY - Plays the song given, the scene after the song played will be determined by the `next_scene` property in the `Playstate` node.
* CHARTING - Only meant to be used for testing your chart from the chart editor, doesn't affect any scores.