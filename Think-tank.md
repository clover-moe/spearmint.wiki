Issues that aren't clear what exactly I want to do about. And possibly new features that I haven't decided if or how to handle, etc. Arguably these could go in the issue tracker, but mainly self discussion. (Seems easier to just put these on github, instead of various text files on my computers.)

## Multi-game Support Issues

Initially Spearmint was intended to be rebranded for each game, but I changed to wanting to support single engine binary running multiple games. Trying to support *both* methods for all games causes some logic issues though.

Issues:

If games are released and installed separately, they need to change homepath or else downloaded mods for other games could show up in UI and not be usable because of missing basegame data. The server browser currently has the same issue. Without changing GAMENAME_FOR_MASTER, all games will show up even though games are installed separate.

Allowing games to be separate on master server / server browser is probably a good idea in general, I'm not really fond of Q3 servers showing up in Turtle Arena. 1) Q3 data isn't downloadable, so you have to install it (no point showing it if don't have it?). 2) Turtle Arena is suppose to be 'kid friendly' so having M-rated games in server browser, and joinable, is bad.

I do like the idea of showing all Spearmint games I have installed in one server list (especially since there probably won't be that many servers), but can't list 'only' the installed games because we want mods to show up. Though this would still have the issue of; I have Q3, RTCW, and Turtle Arena installed and leave a kid playing TA and come back and find them in Q3. Bad, bad, bad.

Could let gameconfig.txt set com_gamename, with four recommended 'channels'. Everyone/Mature, Free/Proprietary. Arguably, proprietary games should all be separate though. And games that install separate from 'Spearmint' (have their own client, etc) should be separate. So basically all separate. :-/

I'm not overly fond of letting each game set homepath, but it's probably the only way that Spearmint-installed and Per-game installs could be fully compatible. I'd like them to at least all be in a Spearmint homepath subdirectory (better cross-platform handling and keeps mods from say, reading/writing settings from other software), but people distributing standalone Spearmint-compatible games probably wouldn't like it. Example: Why confuse people by putting it in 'Spearmint/MyApp' instead of MyCompany/MyApp??? :-/

Could let gameconfig.txt set string "MyApp" to use for both gamename for master and homepath, since they should always to paired together.

## Mods menu displays all games/mods
The homepath separation discussed above would have the 'benefit' of separating mods for different games and standalone games (in the UI).

I'm not overly fond of having an external launcher, but probably shouldn't use games as the game launcher / selector. Currently Spearmint requires everyone to have and install Q3 or use command line to run another game. Not ideal at all. Creating a launcher that runs as a cgame VM is appealing to me, I like living in my CGame VM sandbox. It will work on every platform supported by Spearmint and doesn't require learning how to create and ship Qt5 application on Win, OS X, Linux, etc. I really like the idea, however I'm not sure about integrated update system and other issues. UI won't match OS, but neither does Steam or other 'cool kids'.
