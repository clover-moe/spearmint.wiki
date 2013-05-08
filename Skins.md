# Skin changes

Skin changes from Quake III Arena 1.32b and ioquake3.

## tag_ keywords
Quake3 ignores keywords that have "tag_" in them (e.g. tag_torso, tag_head, h_neck_tag_back) and treats following token as a keyword / surfacename. So "tag_head,coolhead,models/players/sarge/head.tga" will cause a surface named "coolhead" to be created and remap to "models/players/sarge/head.tga".

Spearmint ignores lines that begin with "tag_" (e.g. tag_torso, tag_head).

I have no idea why tags are listed in skins. They're just ignored.

## RTCW/ET keywords
Spearmint ignores RTCW's "playerscale" and RTCW/ET's "md3_" lines. If you want to access them, parse the skin in cgame and get the info. New games that want (additional) per-skin settings should use a separate file, such as filename.skinsettings or something.
