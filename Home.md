Welcome to the NoahEngine wiki!

# Disclaimer
There are only three dedicated tools/editors: XML Converter, Chart Editor, Event Editor.
By default, I am talking about ****The Godot Editor**** unless explicitly saying a tool/editor in this project.

Be also sure to check out the built-in documentation in the Godot Editor itself by clicking "Open Documentation" when right clicking a node.

<img width="377" height="186" alt="image" src="https://github.com/user-attachments/assets/768d7890-b8fb-4461-8bc6-8f067d96df18" />

## Noah Folder
Default Funkin' assets are in the `funkin` folder and every essential file is in the `noah` folder. This is for easy deletion and updating of the default files of the engine. Any updates to the default NoahEngine mechanics or systems will be in the `noah` folder.

## Static References
Due to the limitations of [Godot Mod Loader](https://github.com/GodotModding/godot-mod-loader/tree/4.x-dev), static references will not work outside of the class it's written in. For any static values that need to be referenced, use the `static_values` dictionary in the `Global` autoload.