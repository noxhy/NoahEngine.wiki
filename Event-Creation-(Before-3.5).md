**Note:** In versions starting 3.5 events are now a class with built-in docs.

Events are stored in the nested dictionary `EVENT_DATA` in `constants.gd`.
Each key is a new event with the following values:
- `parameters`: A list of the names of the parameter values
- **(Optional)** `texture`: Path to a texture that will show in the chart/event editors
- **(Optional)** `description`: Text description of the event

You can add more events to your own constants script override, simply set the key of `EVENT_DATA` in your own constants script and set the script of the `Constants` AutoLoad to your new script in your init script.

<img width="370" height="135" alt="image" src="https://github.com/user-attachments/assets/c29b5f42-7036-42a1-aa91-7d8fbb57ae41" />
<img width="542" height="293" alt="image" src="https://github.com/user-attachments/assets/33d7cddb-c1b7-4668-be8c-188f36eec015" />

