Spearmint reads pk3 checksums from PAKSUMS in each game directory set by fs_game and [gameconfig.txt](https://github.com/zturtleman/spearmint/wiki/Gameconfig.txt). The checksums are used to check for missing or modified pk3s, in which case enabling sv_pure is disabled and a warning is shown. Disabling sv_pure is mainly to prevent people from hosting servers that no one can join.

The pk3s listed in PAKSUMS are loaded in the order they're listed in and all other pk3s are loaded after them. Allows RTCW-MP to load pak0 before mp_pak#. Allows addons to take priority over default pk3s regardless of pk3 names.

To find out what a pk3 file's checksum is, add the pk3 to PAKSUMS in its game directory and run the game. The checksum will be in the log.

## Example PAKSUMS for baseq3 (Quake3)
```c
// pk3s listed here must be present with correct checksums to allow pure to be enabled.
// If you modify a pk3 and change it's checksum here,
// all you accomplish is being able to run a server no one can join
// without your modified pk3s.

// If you want to use modified pk3s (and don't want the annoying pop up), uncomment the following line:
//config noPakMismatchWarningDialog

// nodownload keyword tells server not to allow pk3 to be downloaded
pak0	4204185745	nodownload
pak1	4193093146	nodownload
pak2	2353701282	nodownload
pak3	3321918099	nodownload
pak4	2809125413	nodownload
pak5	1185311901	nodownload
pak6	750524939	nodownload
pak7	2842227859	nodownload
pak8	3662040954	nodownload
```

Note: Not downloading Quake 3 and Team Arena pk3s is hard coded in the engine, but the nodownload option allows other games to specify this behavior.

## PAKSUMS for Team Arena, RTCW, ET
See [spearmint-patch-data](https://github.com/zturtleman/spearmint-patch-data)
