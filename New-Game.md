Spearmint aims to support running multiple games without modifying the engine. Though, if you want to add some new engine feature or make incompatible changes you may have to fork the engine and rebrand it.

There is essentially no difference between a game and a mod.

# CGame

You may want to add new CTF/1FCTF/Overload sounds for splitscreen, see [[New Sounds]] page.

Some cvars were moved from client to cgame, but haven't been renamed to keep Team Arena menu compatibility. (If you rename them, update q3_ui too).
* cl_freelook -> cg_freelook
* cl_run -> cg_run

# Auto load your game

Want to ship your game without having to add ```+set fs_game mygame``` to command line via shortcuts, bat files, or shell scripts?

You can change ```BASEGAME``` in Makefile and code/qcommon/q_shared.h from ```baseq3``` to ```mygame```. It will be fully network compatible with Spearmint.

You may also want to replace the Windows EXE icon ```misc/quake3.ico``` with a icon for your game.

The game window icon is located at ```code/sdl/sdl_icon.h```. You can replace it using GIMP. Export a 32x32 RGBA image to **sdl_icon.c**, not **.h**, and then rename it to sdl_icon.h. I'm planned to add support for load an icon from fs_game directory in the future, making this unnecessary.

# Rebrand Engine

If you change parts of the engine (not only game, cgame, and ui), you should probably rebrand the engine and/or submit your changes for inclusion in Spearmint.

- Change settings in Makefile. (BASEGAME, VERSION, CLIENT, SERVER, etc)
- Change defines at the top of code/qcommon/q_shared.h

In code/qcommon/q_shared.h, near the top of the file is the following:
```c
#define PRODUCT_NAME				"Spearmint"
#define HOMEPATH_NAME_UNIX			".spearmint"
#define HOMEPATH_NAME_WIN			"Spearmint"
#define HOMEPATH_NAME_MACOSX		HOMEPATH_NAME_WIN
#define GAMENAME_FOR_MASTER			"Spearmint"	// must NOT contain whitespace

#ifndef BASEGAME
	#define BASEGAME				"baseq3"
#endif

#ifndef PRODUCT_VERSION
	#define PRODUCT_VERSION "1.36"
#endif
```

Changing GAMENAME_FOR_MASTER will make your game is separated from other Spearmint games in the server browser. You should change it if your engine cannot run Spearmint games.

BASEGAME is the default loaded game. It only affects the default value for the fs_game console variable. You should keep it in sync with BASEGAME in Makefile.

PRODUCT_VERSION in q_shared.h is only used by Code::Blocks and MSVC projects. You should keep it in sync with PRODUCT_VERSION in Makefile.
