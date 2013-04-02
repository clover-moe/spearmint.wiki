# New shader features

New shader features not found in Quake III Arena 1.32b or ioquake3.

## General Keywords

General Keywords are outside shader stages.

### fogvars (Origin: RTCW)

Sets the level's global fog. Might be best to put in sky shader.

Usage: `fogvars ( <red> <green> <blue> ) <density <= 1 or depth for opaque > 1>`

red/green/blue should be in range of 0.0 to 1.0.

If the last value is less than or equal to 1, it is the density for exponential fog, otherwise it is the distance for linear fog (depth at which fog is opaque).

### viewfogvars

Usage: `viewfogvars ( <red> <green> <blue> ) <density <= 1 or depth for opaque > 1 or 0 for using setting from global fog>`

red/green/blue should be in range of 0.0 to 1.0.

If the last value is 0, the value from the global fog is used (allowing just the color to be changed). If map has no global fog, than viewfog will have no effect either.

Like fogvars; If the last value is less than or equal to 1, it is the density for exponential fog. If the last value is more than 1, it is the distance for linear fog (depth at which fog is opaque).

Override global fog when view point is inside brush this shader is applied to. This only works if applied to a separate brush entity, such as func_static, not when used on a worldspawn brush.

### waterfogvars (Origin: RTCW)
waterfogvars was renamed to viewfogvars in Spearmint, waterfogvars is still supported in shaders for compatibility.

However, RTCW/ET didn't require water to be a separate brush (only supported one water fog per-map) so maps probably require changes to have water fog in Spearmint. (Ideally this will be unnecessary in the future.)

### implicitMap (Origin: WolfET)

TODO: document this.

### implicitMask (Origin: WolfET)

TODO: document this.

### implicitBlend (Origin: WolfET)

TODO: document this.

### distancecull (Origin: WolfET)

distancecull is used for foliage.

Usage: `distancecull <opaque distance> <transparent distance> <alpha threshold>`

NOTE: Foliage is currently not supported by OpenGL2 renderer.


## Per-Stage Keywords

### lightmap (Origin: WolfET)

NOTE: Currently not supported by OpenGL2 renderer.

Usage: `lightmap <string>`

- Custom lightmap: `lightmap path/to/image`
- Use lightmap set in map BSP: `lightmap $lightmap`
- Use image for dynamic lights: `lightmap $dlight`


## Waveform Types

### Noise (Origin: Elite Force)

Waveform is random values between min and max. It's a discontinuous function.

Noise keyword is recognized by Quake III, but is unusable. It's fixed in Spearmint using code from [Thilo's ioquake3 Elite Force MP patch](http://thilo.kickchat.com/efport-progress/).

### Random (Origin: Elite Force)

Waveform will be either on or off, randomly, each frame. It's a discontinuous function.

Added from [Thilo's ioquake3 Elite Force MP patch](http://thilo.kickchat.com/efport-progress/).
