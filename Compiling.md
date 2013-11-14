Spearmint can be built on GNU/Linux, Mac OS X, and Windows in various ways.

##General
* Get the source using git (see [main page right column](https://github.com/zturtleman/spearmint)) or download a [zip](https://github.com/zturtleman/spearmint/zipball/master) or [tar](https://github.com/zturtleman/spearmint/tarball/master).
* Compile (using guides below).
* Copy data files into subdirectories of the *binaries directory listed* for the compile method you used.
  * Copy your Quake III Arena data files (baseq3/pak[0-8].pk3) to baseq3 subdirectory.
  * Optionally copy Quake III: Team Arena data files (missionpack/pak[0-3].pk3) to missionpack subdirectory.
  * Download the [Spearmint patch data](https://github.com/zturtleman/spearmint-patch-data) (direct download: [zip](https://github.com/zturtleman/spearmint-patch-data/zipball/master) or [tar](https://github.com/zturtleman/spearmint-patch-data/tarball/master)) and copy the Quake III Arena and optionally Quake III: Team Arena data files to baseq3 and missionpack subdirectories.
* Run spearmint binary in the *binaries directory listed* for the compile method you used.

If you don't own Quake III Arena or Quake III: Team Arena you can buy them on [Steam](http://store.steampowered.com/sub/433/), Amazon, eBay, etc.

##GNU/Linux
Install the libsdl 1.2 dev and runtime packages for your distro.

###Terminal
Run `make`.

Binaries will be in `build/release-linux-ARCHNAME/`.

###Code::Blocks (gcc)
1. Open `misc/code_blocks/spearmint.workspace`
2. Build Release Linux ARCH or Debug Linux ARCH

Select build for x86 or x86_64 based on system arch. Building for different arch is not supported.

Binaries will be in `build/release-codeblocks-ARCHNAME/`.

##Mac OS X
###Terminal
####App Bundle
Build Universal Bundle: *Recommend to build on Max OS X 10.6 or later with 10.5 SDK installed.*
* Run `./make-macosx-ub.sh`

App will be in `build/release-darwin-ub/`

Build single platform .app bundle:
* Run `./make-macosx.sh x86_64`
* Run `./make-macosx.sh ppc`
* Run `./make-macosx.sh x86`

App will be in `build/release-darwin-ARCHNAME/`

####Unpackaged (run using Terminal.app)
* Run `make`

Binaries will be in `build/release-darwin-x86/` (x86 or x86_64 Mac) or `build/release-darwin-ppc/` (PowerPC Mac).

You'll need to copy `code/libs/macosx/libSDL-1.2.0.dylib` to `build/release-darwin-*/`.

###Xcode
Project directory: `misc/xcode`

##Windows
MSYS (a command line shell) is the recommended build method.

###MSYS (MinGW)
Run `make`

Binaries will be in `build/release-mingw-x86/` or `build/release-mingw-x86_64/`.

You'll need to download [SDL 1.2.15 runtime DLL](http://libsdl.org/download-1.2.php) and copy into the `build/release-mingw-*/` directory. The x64 runtime must be renamed to SDL64.dll.

###Cygwin (MinGW)
Run `make PLATFORM=mingw32`

Binaries will be in `build/release-mingw-x86/` or `build/release-mingw-x86_64/`.

You'll need to download [SDL 1.2.15 runtime DLL](http://libsdl.org/download-1.2.php) and copy into the `build/release-mingw-*/` directory. The x64 runtime must be renamed to SDL64.dll.

###Code::Blocks (MinGW)
1. Open `misc/code_blocks/spearmint.workspace`
2. Build Release Win32 or Debug Win32

Binaries will be in `build/release-codeblocks-ARCHNAME/`.

You'll need to download [SDL 1.2.15 runtime DLL](http://libsdl.org/download-1.2.php) and copy into the `build/release-codeblocks-*/` directory. The x64 runtime must be renamed to SDL64.dll.

###Visual C++ (2008)
Unsupported. Building does not work.
* SDL lib needs updating?
* Need to update for cgame-ui VM merger.

Project directory: `misc/msvc/`

###Visual C++ (2010)
Unsupported. Building does not work. There are project files from ioq3 that could be updated for Spearmint though.

Project directory: `misc/msvc10/`