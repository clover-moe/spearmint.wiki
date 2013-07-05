**gameconfig.txt** is a new file loaded by Spearmint's server/client. It allows specifying additional game/mod directories to add to the search path.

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
