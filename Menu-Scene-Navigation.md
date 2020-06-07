In device/project.godot it is linked to ui/main_menu.tscn, that is the sceen for the start menu. (Alternatively you can follow [this](https://github.com/The-Villains/MajorelleMysteryApp/blob/master/docs/starting-a-game.md) to start a game).

![Main menu scene](https://github.com/The-Villains/techdoc/raw/master/screenshots/01_main_menu/01_01_02_main_menu_menu.JPG)

Here the event listener is registered programmatically (an alternative would have been using the node tab of the selected button to connect the pressed event to a function in script).

![Main menu start button action event listener](https://github.com/The-Villains/techdoc/raw/master/screenshots/01_main_menu/01_01_01_main_menu_connected.JPG)

The so triggered function invokes the Escoria script games/new_game.esc (now changed to trailer.esc). That file is unfortunately not visible within the Godot editor but only in file system (resp. Visual Studio Code).

![Main menu script new game event listener function](https://github.com/The-Villains/techdoc/raw/master/screenshots/01_main_menu/01_01_03_main_menu_action.JPG)

The esc script contains the actions to make the scene transition using a fade-out and fade-in effect. See also [here](https://github.com/The-Villains/MajorelleMysteryApp/blob/master/docs/telon.md).

![Trailer ESC Script](https://github.com/The-Villains/techdoc/raw/master/screenshots/02_trailer/02-02-01-screne-esc.JPG)

This telon is reference in main.scn 

![Telon scene transition](https://github.com/The-Villains/techdoc/raw/master/screenshots/01_main_menu/01_01_04_telon_scene_transition.JPG)

main.scn is referenced in device/project.godot. So it is used for all scenes.

In main.scn also the globally used background music is defined

![background music](https://github.com/The-Villains/techdoc/raw/master/screenshots/01_main_menu/01_02_background_music.JPG)

The music file can be exchanged here

![background music selection](https://github.com/The-Villains/techdoc/blob/master/screenshots/01_main_menu/01_02_01_background_music_details.JPG)

See also [here](https://github.com/The-Villains/MajorelleMysteryApp/blob/master/docs/music-and-sound.md) on how to control sound and music by using Escoria Scripts.

The globally used dialog player is also configured in main.scn

![dialog player](https://github.com/The-Villains/techdoc/blob/master/screenshots/01_main_menu/01_03_dialog.JPG)

See also [here](https://github.com/The-Villains/MajorelleMysteryApp/blob/master/docs/designing_dialogs.md) on how to customize dialogs.