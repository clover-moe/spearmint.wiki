**Spearmint** is a fork of [ioquake3](https://github.com/ioquake/ioq3) with two main goals; 1) provide a flexible engine for creating new games and mods, 2) support features from (and running) various id Tech 3-based games.

Spearmint can be used to play Quake III Arena, Quake III: Team Arena, and Turtle Arena. Progress has been made toward running Return to Castle Wolfenstein (MP) and Wolfenstein: Enemy Territory, there is still quite a bit left before it's possible though. Spearmint is not compatible with existing mods (the QVM/DLL files) or demos (game recordings) for any game.

New Spearmint *0.X* releases will likely break VM and demo compatibility with previous releases.

## Git branches

* [`master` branch](https://github.com/zturtleman/spearmint) is compatible with Spearmint 0.1.
* [`devil` branch](https://github.com/zturtleman/spearmint/tree/devil) is for Spearmint 0.2 API development ([devil](http://kazenokaze.deviantart.com/art/Devil-Homura-469621300)-op-[mint](https://www.youtube.com/watch?v=9S39YCKVxgI)) &mdash; it's often out of date compared to master.

## Download

Pre-built packages for Windows, GNU/Linux, and Mac OS X are available at the [Spearmint website](http://spearmint.pw).

## Discuss
  * IRC: http://webchat.freenode.net/?channels=#spearmint
  * Forum: https://groups.google.com/forum/#!forum/spearmint-engine

## Major Features
  * Four player splitscreen
  * Moved a lot of code from server and client to Game and CGame VMs;
    * including [console](https://github.com/zturtleman/mint-arena/blob/master/code/cgame/cg_console.c), chat input overlay, [usercmd_t creation](https://github.com/zturtleman/mint-arena/blob/master/code/cgame/cg_input.c), and a lot of [bot AI code](https://github.com/zturtleman/mint-arena/tree/master/code/game).
  * Allow games to modify `entityState_t` and `playerState_t` without changing the engine.
  * Extended API for [[Game|Game API]] and [[CGame/UI|CGame API]], includes some of the features from;
    * RTCW, WolfET, Tremulous, Turtle Arena, and World of Padman
  * Merged UI VM into CGame VM, easier to modify as a whole / more flexible.
  * Additional [[shader|Shaders]] keywords.

Also see [[Features Overview|Features]]. See [[Roadmap]] and [issues list](https://github.com/zturtleman/spearmint/issues) for future plans.

## Documentation
* [[Compiling and running|Compiling]]
* [[Gamepad Controls]]

### Features
Also see [[Features Overview|Features]].

* [[Mint Game Settings]]
* [[Game API]]
* [[CGame/UI API|CGame API]]
* [[Entities]]
* [[Shaders]]
* [[Skins]]

### Tutorials
- [[New Game]] -- Information about changing the engine game, data paths, etc.
- [[New Sounds]] -- Information about sounds new games might want to add.

## License
Spearmint is licensed under a [modified version of the GNU GPLv3](https://github.com/zturtleman/spearmint/blob/master/COPYING.txt#L625) (or at your option, any later version). The license is also used by Return to Castle Wolfenstein, Wolfenstein: Enemy Territory, and Doom 3.

## Credits

* Zack Middleton (main developer)
* Tobias Kuehnhammer (feedback / bug reports / Bot AI fixes)
* And other contributors

Spearmint is based on ioquake3 and also contains code from;
* RTCW SP - Gray Matter Interactive
* RTCW MP - Nerve Software
* Wolfenstein: Enemy Territory - Splash Damage
* Tremulous - Dark Legion Development
* World of Padman - Padworld Entertainment
* [ioquake3 Elite Force MP patch](http://thilo.kickchat.com/efport-progress/) - Thilo Schulz
* NetRadiant's q3map2 - Rudolf Polzer
* OpenArena - OpenArena contributors
* OpenMoHAA - OpenMoHAA contributors
* Xreal (triangle mesh collision) - Robert Beckebans

## Game Support
Spearmint is not compatible with QVMs/DLLs for existing games. Many source code changes are required to port a game/mod to Spearmint.

Many games have the game code (aka mod code) released. However, most cannot be ported to Spearmint because of the incompatible code licenses. Elite Force, SoF2, FAKK, and Elite Force 2 are under restrictive EULAs. JK2/JA are (apparently?) GPLv2 only. No code for Alice or MoHAA has been released. Currently, if any of these games are going to be made to run on Spearmint, they must be rewritten starting from Q3 code.

Tremulous, World of Padman, Smokin' Guns, Q3Rally, OpenArena, RTCW, and Wolf: ET use compatible licenses (GPLv2+ or GPLv3+) and can be ported. The engine doesn't support all the needed features for all games yet though.

### Playable games
* Quake 3, Team Arena. See [mint-arena](https://github.com/zturtleman/mint-arena).
* Turtle Arena. See [TA](https://github.com/Turtle-Arena/turtle-arena-code)

### Semi-usable
You're probably not going to have much fun playing it, but it _sort of_ works.

* Elite Force. See [mint-voyager](https://github.com/zturtleman/mint-voyager).

### Map testing
Lightly modified Q3 code for testing map and shader compatibility.

* RTCW and ET maps are tested using [mint-arena](https://github.com/zturtleman/mint-arena).
* SoF2, JK2, JA. See [mint-helix](https://github.com/zturtleman/mint-helix).
* FAKK, Alice, EF2. See [mint-metal](https://github.com/zturtleman/mint-metal).

## Engine Feature Support
Game | All Needed Features | Lacking Areas | Status
--- | --- | --- | --- | ---
Quake III Arena       | yes | none | Complete (inherited from ioquake3)
Quake III: Team Arena | yes | none | Complete (inherited from ioquake3)
[[OpenArena]] 0.8.8   | yes | none | Complete (based on Debian ioq3 patches)
Q3Rally (Standalone)  | yes | none | Complete
Turtle Arena          | yes | none | Complete
Tremulous             | yes | game, ui | Missing system traps for getting news (ui) and sending game stats to master server (game)
World of Padman       | yes | client, botlib | Missing Ogg Theora playback for intro video and botlib aas debugging changes. Added WoP VM API calls for getting VoIP info. Related issues <s>[#183](https://github.com/zturtleman/spearmint/issues/183)</s>, <s>[#184](https://github.com/zturtleman/spearmint/issues/184)</s>, and <s>[#185](https://github.com/zturtleman/spearmint/issues/185)</s>.
[[Return to Castle Wolfenstien (SP)|RTCW-SP]] | no | renderer, cgame/ui, game, server, botlib | On hold until RTCW MP and ET support are done.
[[Return to Castle Wolfenstien (MP)|RTCW-MP]] | no | renderer, cgame/ui, game, server | Added most shader keywords, MDC and MDS model support (missing torso control), some new system calls
[[Wolfenstien: Enemy Territory|EnemyTerritory]] | no | renderer, cgame/ui, game, server | Added ET shader keywords, foliage, MDX/MDM support (missing torso control), some new system calls
Smokin' Guns          | no | need to fully review the code | Not started
[[Elite Force (MP)|EliteForce]] | no  | mp3, renderer | Added new shader keywords and made it possible to register LIGHTMAP_NONE shaders in cgame. Missing MP3 support and rendering primitives [#168](https://github.com/zturtleman/spearmint/issues/168).
Soldier of Fortune II (MP) | no | unsure | Added a few shader related things and partial BSP support (missing lightstyles). Full support is a low priority right now.
Jedi Outcast (MP)     | no | unsure | Full support for JK2/JKA is a low priority right now. Added some shader keywords.
Jedi Academy (MP)     | no | unsure | Same status as Jedi Outcast.
Heavy Metal: F.A.K.K.2 (FAKK) | no | unsure | Added a few shader related things and partial BSP support. Low priority.
American McGee's Alice | no | unsure | Added a few shader related things. (Same BSP format as FAKK.) Low priority.
Star Trek: Elite Force 2 (EF2) | no | unsure | Added a few shader related things and partial BSP support. Low priority.
Medal of Honor: Allied Assault | no | unsure | Added partial BSP format support. Low priority.