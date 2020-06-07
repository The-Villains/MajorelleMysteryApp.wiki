By introducing exported variables within a script 

![variable export](https://github.com/The-Villains/techdoc/blob/master/screenshots/02_trailer/02-01-02-game-export.JPG)

You can configure them in your scene where you have instanciated the scene using the script in, in our case globals/game.scn (with its associated script globals/game.gd)

![game config](https://github.com/The-Villains/techdoc/blob/master/screenshots/02_trailer/02-01-01-game-config.JPG)

You can do additional stuff inside the setter

![variable setter](https://github.com/The-Villains/techdoc/blob/master/screenshots/02_trailer/02-01-03-game-setter.JPG)

but this would not work in our case, because we need access to the loaded inventory scene which is only available here

![adpat HUD visibility](https://github.com/The-Villains/techdoc/raw/master/screenshots/02_trailer/02-01-04-game-hud-adapt.JPG)

*Update*: Actually it can be done easier, as described [here](https://github.com/The-Villains/MajorelleMysteryApp/blob/master/docs/esc_reference.md): `set_hud_visible visible`

so we change visibility of inventory and action button dependent on the set variable values in our scene 