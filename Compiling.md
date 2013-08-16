##GNU/Linux
###Terminal
Run 'make'

###Code::Blocks
Doesn't work. Need to update for cgame-ui VM merger.

1. Open misc/code_blocks/ioq3.workspace
2. Build Release Linux ARCH or Debug Linux ARCH

Select build for x86 or x86_64 based on system arch. Building for different arch is not supported.

##Mac OSX
###Terminal
Run 'make'

TODO: Fix running './make-macosx.sh' to build .app bundle.

###Xcode
Doesn't work. Need to update for cgame-ui VM merger.

Project directory: misc/xcode

##Windows
MinGW is the recommended build method.

###MinGW
Run 'make'

###Code::Blocks
Doesn't work. Need to update for cgame-ui VM merger.

1. Open misc/code_blocks/ioq3.workspace
2. Build Release Win32 or Debug Win32

###Visual C++ (2008)
Doesn't work.
* SDL lib needs updating?
* Need to update for cgame-ui VM merger.

Project directory: misc/msvc/

###Visual C++ (2010)
Doesn't work. There are project files from ioq3 that could be updated for Spearmint though.

Project directory: misc/msvc10/