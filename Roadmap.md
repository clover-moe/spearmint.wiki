# Spearmint 1.0 Roadmap

Roadmap subject to change. Spearmint 1.0 ETA Jan 2014. (It was June 2013, but was pushed back to add RTCW-MP and ET features.)

The plan is to be compatible with Spearmint 1.0 mods forever, so I want to make all the large compatibility breaking changes now.

## Future Compatible
- Don't have refEntity_t/refdef_t be part of the VM API [issue 161](https://github.com/zturtleman/spearmint/issues/161)
- Make demo format / network protocol more explicit of what all the data is? [issue 159](https://github.com/zturtleman/spearmint/issues/159)
- Generalize VM system call arguments. [issue 158](https://github.com/zturtleman/spearmint/issues/158)
- Ignore unknown extra shader arguments for known keywords [issue 98](https://github.com/zturtleman/spearmint/issues/98)

## Support More Engine Features (VM API calls, shaders, ...)
Spearmint 1.0 may only have partial support for features from some of the listed game engine. The plan would be to add missing things later without breaking mod compatibility with 1.0.

- Done: Quake 3, Team Arena
- Done: Turtle Arena
- Basically done: Tremulous (missing two system calls for get news and send game stats)
- Almost done: Elite Force (see [issue 168](https://github.com/zturtleman/spearmint/issues/168).)
- Partial: RTCW-MP
- Partial: WolfET

I need to review these more to find all the changes...
- Partial: World of Padman
- Smokin' Guns

## Improve Mod Support

- Done: Make playerState_t and entityState_t modable.
- Done: Merge cgame and ui VMs.
- Done: Move game-specific cvars out of client into cgame.
- Done: Add API major and minor version to game and cgame. Major changes when API compatibility to broken, minor is increased when new API functions are added.
- Done: Don't allow vms to make syscalls when engine asks for API version. (Engine don't know if it's compatible yet.)
- Done: Move console and message mode from client to cgame.

## Improve Handling Multiple Separate Games

Allow changing window icon/title and proper networking with varying BASEGAME.

- Done: Get base game(s) from [gameconfig.txt](https://github.com/zturtleman/spearmint/wiki/Gameconfig.txt) in fs_game directory.
- Done: Add support for games to set window title. (description.txt in fs_game directory is used.)
- Done: Load window icon from windowicon32.png (Windows) or windowicon.png (GNU/Linux, OS X, other platforms) from game search paths.

## Extend Base Game (Q3A)

As all games have to be ported to Spearmint, it's definitely worth improving the central core they share.

- Done: Use clip region feature from Tremulous for clipping scrolling text in Team Arena UI and scoreboard.
- Done: Added "addbot random" to add a random bot. Also added to bot select in UI.
- Done: Add support for "!gametype" entity key for specifying which gametypes to not spawn an entity. (From OpenArena.)

Possibly, only benefits new maps:
- Make more entity sounds configurable, based on code in Turtle Arena.
- Fix func_train to be able to play sounds.
- Ladder support, mainly so rtcw/et maps are navigable in Q3A. (Quake3 players lack animations for climbing ladders).

## Input

- Possibly: Add touch-screen event API for cgame/ui VM.

## Sound

- Add support for multiple listeners, mainly for splitscreen.
  - Currently the internal sound mixer code supports this, but the OpenAL sound code does not.
- Done: Add support for playing Ogg Opus sounds.
- Possibly: Use Opus, instead of Speex, for VOIP.

## Video

- Possibly: Add support for Ogg Theora video playback.

## Models

- Done: Add support for loading models in game to get tag locations.
- Possibly: Add support for modifying IQM skeletons in cgame/ui and game for rendering / getting tags.

## i10n

- Possibly: Add support for UTF-8 in game chat messages, only usable with games that use TrueType fonts.
- Possibly: Support for translating server/client/game/cgame/ui using textget will be considered.

## Platforms

- Possibly: Add support for running client on Android, Ouya, and GameStick.

## Documentation

- Document how to create a 'game' and 'mod' running on unmodified Spearmint.
- Document new/changed mod API functions (might try to document them all).
- Exists: Document new entity types and new entity keys.
- Exists: Document new shader stuff, like the new waveform types noise and random.
- Exists: Create credits list.