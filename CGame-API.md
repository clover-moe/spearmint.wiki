In the future this page will document the CGame/UI API functions, structures, and enums. (It may primarily focus on new things and changes compared to quake3.)

For now see [code/cgame/cg_public.h](https://github.com/zturtleman/spearmint/tree/master/code/cgame/cg_public.h), [code/cgame/cg_syscalls.h](https://github.com/zturtleman/spearmint/tree/master/code/cgame/cg_syscalls.h), bottom of [code/game/bg_misc.h](https://github.com/zturtleman/spearmint/tree/master/code/game/bg_misc.h), and [code/renderercommon/tr_types.h](https://github.com/zturtleman/spearmint/tree/master/code/renderercommon/tr_types.h).

# Cinematics

Note: trap_CIN_PlayCinematic and trap_CIN_SetExtents in Spearmint expect x, y, width, and height to be in window coords (like all other draw system calls), Q3 expects virtual 640x480 coords. Changed in commit [62f36a](https://github.com/zturtleman/spearmint/commit/62f36a684d8293bb046c94719716d6c34db6ff79).