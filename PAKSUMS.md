Spearmint reads pk3 checksums from com_basegame/PAKSUMS, fs_basegame/PAKSUMS, and fs_game/PAKSUMS. The checksums are used to check for missing or modified pk3s, in which case enabling sv_pure is disabled and a warning is shown. Disabling sv_pure is mainly to prevent people from hosting servers that no one can join.

To find out what a pk3 file's checksum is, add the pk3 to PAKSUMS in its mod directory and run the game. The checksum will be in the log.

## PAKSUMS for baseq3 (Quake3)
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

Note: Not downloading Quake 3 and Team Arena pk3s is hard coded in the engine, but the nodownload option allows new games to specify this behavior.

## PAKSUMS for missionpack (Team Arena)
```c
// pk3s listed here must be present with correct checksums to allow pure to be enabled.
// If you modify a pk3 and change it's checksum here,
// all you accomplish is being able to run a server no one can join
// without your modified pk3s.

// If you want to use modified pk3s (and don't want the annoying pop up), uncomment the following line:
//config noPakMismatchWarningDialog

// nodownload keyword tells server not to allow pk3 to be downloaded
pak0	946490770	nodownload
pak1	1414087181	nodownload
pak2	409244605	nodownload
pak3	648653547	nodownload
```

## PAKSUMS for demoq3 (Quake3 Demo)
```c
// pk3s listed here must be present with correct checksums to allow pure to be enabled.
// If you modify a pk3 and change it's checksum here,
// all you accomplish is being able to run a server no one can join
// without your modified pk3s.

// If you want to use modified pk3s (and don't want the annoying pop up), uncomment the following line:
//config noPakMismatchWarningDialog

// nodownload keyword tells server not to allow pk3 to be downloaded
pak0	1042450890	nodownload
```

## PAKSUMS for main (RTCW)
FIXME: Need to be able to specify that pak0 comes before mp_pak# and ignore sp_pak#

```c
// pk3s listed here must be present with correct checksums to allow pure to be enabled.
// If you modify a pk3 and change it's checksum here,
// all you accomplish is being able to run a server no one can join
// without your modified pk3s.

// If you want to use modified pk3s (and don't want the annoying pop up), uncomment the following line:
//config noPakMismatchWarningDialog

// nodownload keyword tells server not to allow pk3 to be downloaded
mp_pak0	825182904	nodownload
mp_pak1	1872082070	nodownload
mp_pak2	220365352	nodownload
pak0	1787286276	nodownload
sp_pak1	2334312393	nodownload
sp_pak2	1078227215	nodownload
```

## PAKSUMS for etmain (Enemy Territory)
```c
// pk3s listed here must be present with correct checksums to allow pure to be enabled.
// If you modify a pk3 and change it's checksum here,
// all you accomplish is being able to run a server no one can join
// without your modified pk3s.

// If you want to use modified pk3s (and don't want the annoying pop up), uncomment the following line:
//config noPakMismatchWarningDialog

// nodownload keyword tells server not to allow pk3 to be downloaded
pak0	1627565872	nodownload
pak1	1587932567	nodownload
pak2	3477493040	nodownload
```
