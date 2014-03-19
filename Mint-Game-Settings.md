**mint-game.settings** (formerly gameconfig.txt) is a new file loaded by Spearmint's server/client. It allows specifying additional game/mod directories to add to the search path.

ioquake3 uses com_basegame, fs_basegame, and fs_game to add 1 to 3 game directories to the search path. Spearmint has only fs_game and loads up to 16 additional game directories from gameconfig.txt in game directory set by fs_game (either in a pk3 or unzipped).

# addGameDir
Add a game directory to the search path, in paths set by each of following console variables; fs_basepath, fs_homepath, and on Mac OSX fs_apppath.

Game directories are searched in order added. fs_game will be searched before all other game directories.

Example for mod using content from Quake III and Team Arena:
```c
// Mod for Quake III: Team Arena
addGameDir missionpack
addGameDir baseq3
```

# addLoadingScreen
Adds a loading screen for the client to display at startup and vid_restart. The image will always be drawn aspect correct and entirely on the screen. You set the background color that is seen when image is different aspect than window.

You can add 200 different ones. Each time loading screen is shown the next one is used. You can control the next displayed loading screen by setting the cl_loadingScreenIndex cvar (starts at 0). CGame could cause it to reset when it gets to a certain value, allowing more screen to be available over time. CGame could set it to a random value opposed to letting client loop though them in order (though you'll need to hardcode the maximum).

Usage:
```c
addLoadingScreen <shader name> ( R G B ) <aspect>
```
R, G, B are in the range of 0.0 to 1.0. Aspect is width divided by height so for a 4:3 image use 1.333333.

Example:
```c
addLoadingScreen menuback ( 0 0 0 ) 1.333333
```

# cvarDefault

Change cvar default value.

Usage:
```c
cvarDefault <cvar name> <value>
```

Example:
```c
cvarDefault r_flares 0
```
