The status of ioquake3 and Spearmint master (SDL 1.2) and sdl2 branches. This is not an official statement for the ioquake3 project, merely my (zturtleman's) understanding of the situation.

The plan for ioquake3 is to have one more ioq3 SDL 1.2 release before switching to SDL 2. Before there is a new ioq3 release, the plan is to have an auto updater because this may be the last ioq3 release that will get press attention.

I don't think I've heard an exact reason why another SDL 1.2 release will be done. I assume it's because the sdl2 branch haven't been tested enough. Whereas the SDL 1.2 branch has been tested for years. Eventually, SDL 1.2 will not be supported by ioq3. SDL 1.2 isn't officially supported by libsdl.org anymore.

The SDL 2 port in ioq3/Spearmint's sdl2 branch is considered done, but it hasn't been thoroughly tested (at least, that is my opinion after finding and fixing a few issues). The sdl2 branches do work however.

While I maintain both SDL 1.2 and SDL 2 branches for Spearmint, I'm not sure the SDL 1.2 branch will ever be released (SDL 1.2 will be dropped by ioq3 and SDL 2 is better). I don't test the ioq3/Spearmint sdl2 branches very much because it's problematic to switch back and forward while I'm testing and committing changes to the master branches (I've almost committed things to sdl2 multiple times). I don't know how exactly sdl2 will become master in ioq3, so I don't want to drop the SDL 1.2 branch and have a mess to deal with later. I look forward to only supporting SDL 2.

As for why sdl2 is not ioq3 master with a separate sdl1.2 branch; It could be done (though the git history would be kind of messy), but would be simpler to just wait until SDL 1.2 support can be dropped. A ReactionQ3 developer has asked about SDL 2 being in master multiple times, but was told to use the sdl2 branch. So I don't expect ioq3 to make sdl2 the master branch before SDL 1.2 is dropped.