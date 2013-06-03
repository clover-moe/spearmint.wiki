New entities and entity settings not found in Quake III Arena 1.32b or ioquake3.

# New General Entity Keys
## !gametypes (Origin: Open Arena)
Similar to "gamtypes", it contain list of game types to NOT spawn the entity in. Gametype names should be separated with a comma or space.

Example: "!gametype" "ctf,ffa"

Gamtype Names:
* ffa
* tournament
* single
* team
* ctf
* oneflag
* obelisk
* harvester

# New Entities
## misc_vis_dummy (Origin: RTCW)
If this entity is "visible" (in player's PVS) then it's target is forced to be active whether it is in the player's PVS or not. This entity itself is never visible or transmitted to clients.

You should have each dummy only point at one entity (however, it's okay to have many dummies pointing at one entity).

## misc_vis_dummy_multiple (Origin: WolfET)
Point target_speaker entities to this. See target_speaker for more info.

## misc_gamemodel (Origin: RTCW)
Model placed in the game at runtime (rather than in the bsp).

```
"origin"		origin of the model
"model"			arbitrary .md3 file to display
"modelscale"		scale multiplier (defaults to 1x, and scales uniformly)
"modelscale_vec"	scale multiplier (defaults to 1 1 1, scales each axis as requested), overrides "modelscale"
"angle"			set yaw angle
"angles"		set pitch, yaw, and roll, overrides "angle"
```

Note: Currently it is just loaded by cgame, like static misc_gamemodels in ET.

# New Entity Settings
## target_speaker
### spawnflags & 16 (Origin: WolfET)
spawnflags & 16 now targets misc_vis_dummy_multiple, so that if the vis dummy is in players vis speaker will be sent.