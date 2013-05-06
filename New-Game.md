# Notes for creating new games

If you're making a new game using Spearmint, these are some suggested changes you may want to make.

## Engine

If your game isn't going to be a mod (only changing game, cgame, and ui), you should probably rebrand the engine.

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

Changing GAMENAME_FOR_MASTER will make sure your game is separated from other games in the server browser.

BASEGAME is the default loaded mod. You should probably keep it in sync with BASEGAME in Makefile.

PRODUCT_VERSION here is only used by Code::Blocks and MSVC projects. You should keep it in sync with PRODUCT_VERSION in Makefile.

## Cgame

You may want to add new CTF/1FCTF/Overload sounds for splitscreen, see [[New Sounds]] page.

Some cvars were moved from client to cgame, but haven't been renamed to keep Team Arena menu compatibility. (If you rename them, update q3_ui too).
* cl_freelook -> cg_freelook
* cl_run -> cg_run
