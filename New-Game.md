Spearmint aims to support running multiple games without modifying the engine. Though, if you want to add some new engine feature or make incompatible changes you may have to fork the engine and rebrand it.

There is essentially no difference between a game and a mod.

# CGame improvements

You may want to add new CTF/1FCTF/Overload sounds for splitscreen, see [[New Sounds]] page.

Some cvars that were moved from client to cgame have not been renamed to keep Team Arena menu compatibility. If you rename them, update q3_ui too.
* cl_freelook -> cg_freelook
* cl_run -> cg_run

# Window branding

The engine loads the window title from `description.txt` in the game directory. Defaults to fs_game value (example: `baseq3`) if `description.txt` file is not found.

The engine loads the window icon from either windowicon32.png (32x32; Windows) or windowicon.png (1024x1024; GNU/Linux, OS X, or other platforms). For testing you enable/disable using windowicon32 using `r_forceWindowIcon32 1` or `r_forceWindowIcon32 0`.

# Auto load your game

Want to ship your game without having to add `+set fs_game mygame` to command line via shortcuts, bat files, or shell scripts?

You can change `BASEGAME` in Makefile and code/qcommon/q_shared.h from `baseq3` to `mygame`. It will be fully network compatible with Spearmint.

You may also want to replace the Windows EXE icon `misc/quake3.ico` with a icon for your game.

# Rebrand Engine
Rebranding the engine is optional, you can release a standalone game by just using the "auto load" method described above.

If you modify parts of the engine (not only game and cgame VMs), you should rebrand the engine to avoid confusion with Spearmint.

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
	#define PRODUCT_VERSION "Alpha"
#endif
```

If your engine cannot run Spearmint games;
  * Change PRODUCT_NAME to avoid confusion. It's used in various version strings.
  * Change HOMEPATH_NAME*. It will keep settings and games files separate from Spearmint-compatible games.
  * Change GAMENAME_FOR_MASTER. It will make your game is separated from other Spearmint games in the server browser.

BASEGAME is the default loaded game. It only affects the default value for the fs_game console variable. You should keep it in sync with BASEGAME in Makefile. Changing it does not affect compatibility with Spearmint.

PRODUCT_VERSION in q_shared.h is used by Code::Blocks and MSVC projects. You should keep it in sync with PRODUCT_VERSION in Makefile.
