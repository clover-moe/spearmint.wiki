# Skin changes

Skin changes from Quake III Arena 1.32b and ioquake3. Actually, this just documents ignoring stuff.

## tag_ keywords
I have no idea why tags (e.g. tag_torse, tag_head) are listed in skins. They're just ignored.

Stuff you most likely don't need to know:

Quake3 ignores keywords that have "tag_" **anywhere** in them (e.g. tag_torso, h_neck_tag_back) and treats following token as a keyword / surfacename. So "h_neck_tag_back,models/players/guy/head" will cause a surface named "models/players/guy/head" to be created and remap to "" (blank name).

Spearmint ignores whole lines that **begin** with "tag_".

## RTCW/ET keywords
Spearmint ignores RTCW's "playerscale" and RTCW/ET's "md3_" lines.

If you want to access them, parse the skin in cgame and get the info. New games that want (additional) per-skin settings should use a separate file, such as filename.skinsettings or something.
