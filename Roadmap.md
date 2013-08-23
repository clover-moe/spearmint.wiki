# Spearmint 1.0 Roadmap

Roadmap subject to change. Spearmint 1.0 ETA Jan 2014. (It was June 2013, but was pushed back to add RTCW-MP and ET features.)

The plan is to be compatible with Spearmint 1.0 mods forever, so I want to make Spearmint as complete/flexible as I reasonably can make it.

## Support More Engine Features (VM API calls, shaders, ...)
Spearmint 1.0 may only have partial support for features from some of the listed game engine. The plan would be to add missing things later without breaking mod compatibility with 1.0.

- Done (full): Quake 3, Team Arena
- Almost done: Tremulous
- Partial: RTCW-MP
- Partial: WolfET
- Partial: Turtle Arena

I need to review these more to find all the changes...
- Partial: World of Padman
- Smokin' Guns

## Improve Mod Support

- Done: Improve mod API handling.
- Done: Don't allow vms to make syscalls when engine asks for API version. (Engine don't know if it's compatible yet.)
- Done: Add API version to game and cgame.
- Done: Add major and minor numbers for API. Major changes when API compatibility to broken, minor is increased when API is extended in ways able to still run previous minor versions.
- Done: Move game-specific cvars out of client into cgame/ui.
- Done: Make playerState_t and entityState_t modable.
- Done: Merge cgame and ui VMs.

## Improve Handling Multiple Separate Games

Allow changing window icon/title and proper networking with varying BASEGAME.

- Done: Add support for games to set window title. (description.txt in fs_game directory is used.)
- Done: Load window icon from windowicon32.imageext (Windows) or windowicon.ext (other platforms) from game search paths.
- Done: Get base game(s) from [gameconfig.txt](https://github.com/zturtleman/spearmint/wiki/Gameconfig.txt) in fs_game directory.

## Extend Base Game (Q3A)

As all games have to be ported to Spearmint, it's diffidently worth improving the central core they share.

- Done: Use clip region feature added from Tremulous.
- Done: Added "addbot random" to add a random bot. Also added to bot select in UI.
- Done: Add support for "!gametype" entity key for specifying which gametypes to not spawn an entity. (From OpenArena.)
- Make more entity sounds configurable, based on code in Turtle Arena.

Possibly:
- Ladder support (though, quake3 players lack animations for climbing ladders).
- Fix func_train to be able to play sounds.

## Input

- Possibly: Touch-screen controls (added in cgame/ui VM so mods can control them).

## Sound

- Add support multiple listeners, mainly for splitscreen.
  - SDL sound code supports this, but OpenAL sound code does not.
- Possibly: Add support for sound shaders similar to Doom 3 to cgame/ui vm.
- Done: Add support for playing Ogg Opus sounds.
- Use Opus, instead of Speex, for VOIP.

## Video

- Possibly: Add support for Ogg Theora video playback.

## Models

- Done: Add support for loading models in game to get tag locations.
- Add support for modifying IQM skeletons in cgame, ui, and game for rendering / getting tags.

## i10n

- Add support for UTF-8 in game chat messages, only usable with games that use TrueType fonts.
- Possibly: Support for translating server/client/game/cgame/ui using textget will be considered.

## Platforms

- Add support for running client on Android.
- Add support for running client on Ouya.
- Add support for running client on GameStick.

## Documentation

- Document how to create a 'game' and 'mod' running on unmodified Spearmint.
- Document new/changed mod API functions (might try to document them all).
- Exists: Document new entity types and new entity keys.
- Exists: Document new shader stuff, like the new waveform types noise and random.
- Document (yet-to-be-made) sound shader system.
- Exists: Create credits list.