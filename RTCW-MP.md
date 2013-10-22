RTCW-MP engine features missing from Spearmint.

## Currently not planning to support these RTCW-MP API calls
* translation support
* auto update
* open URL

## ZTM: Does MP need these API calls?
* trap_S_StartSoundEx
* trap_S_GetVoiceAmplitude (not used in MP, used in SP)
* trap_S_StartStreamingSound

## Only used by SP?
* spline camera support (only needed for SP afaik)
* get tag (only needed for SP, plus I want to redo the VM code so it isn't needed)
* missing some bot system calls (only needed for SP, MP doesn't have bots)

## Renderer
* MDC, compressed version of MD3
* MDS, skeleton model format. Integrated torso/legs in format. Has dynamic LOD collapse.
* some stuff from tr_types.h
* unknown other things?

## port notes
* Console background should be changed for RTCW-MP in CGame VM.
