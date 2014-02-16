IQM support is somewhat under tested, so if your IQM renderers incorrectly it may be a bug in ioq3/Spearmint. Though people have successfully gotten animated and unanimated IQMs in-game using Blender and Noesis.

## Blender
[Blender IQM export](http://sauerbraten.org/iqm/) notes based on an email from [exidl](https://github.com/exidl);
  * Select object/mesh in outliner. (If your using a version from before July 28 2013, you'll need to select the object/mesh and armature in outliner.)
  * Then export it under the IQM format, don't forget to check "Meshes" "Skeleton" and "Bounding boxes".
  * Add animations to textbox in export window in the order you want them separated by commas: "IdleBase,IdleTop,RunBase,RunTop" (these are just whatever names you used for animations in Blender, nothing special.)

If you want an unanimated model, leave the animations box blank. Skeleton is optional for unanimated models, though if you want to get joints (aka tags) like "tag_head", "tag_weapon", "tag_torso", etc you need to export a skeleton.

## Noesis
It's been reported that Noesis exported IQMs work too. I think the main page for Noesis is http://oasis.xentax.com/index.php?content=downloads .

## Separate Model and Animation files
Spearmint supports using animations from a separate IQM file. It requires changes in the game code to load and use separate files.

Load IQM model/animation files using `trap_R_RegisterModel(...)`. In `refEntity_t` set `frameModel` (for `frame`) and `oldframeModel` (for `oldframe`) to model handles returned by `trap_R_RegisterModel(...)`. If you don't set `oldframeModel` it uses the `oldframe` from the model (`hModel` in `refEntity_t`). The same applies to `frameModel` and `frame`.

It doesn't matter if "animation files" contain meshes. The file is treated the same whether it has meshes or not.

Make sure to use `trap_R_LerpTagFrameModel(...)` if using separate animation files for rendering, otherwise an incorrect orientation will be returned. `trap_R_LerpTagFrameModel(...)` is fine to use in any case, it just takes extra parameters for start frame model and end frame model.
