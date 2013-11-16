*This is a work-in-progress specification/idea, no software actually supports this format. Format name subject to change, like everything else.*

Many of id Tech 3 based games use similar but incompatible BSP map formats. The goal of Spearmint BSP format is to allow identify the data in BSP files and allow optional new data to be added.

## Compatibility (external)
Hmm, it's probably good to support SBSP extension in a separate file. That way you could have "SBSP" patch data for a game, without say modifying all of the BSPs and redistributing them (which is probably copyright infringement and a waste of bandwidth/space).

Actually it's debatable whether internal SBSP extension is worth having at all.

Idea: Support loading SBSP from .sbsp extension. Add support for a lump to specific checksum, length and filename of legacy BSP file. If file doesn't exist or checksums/length mismatch, fallback to loading .bsp extension.

TODO: We'll need a way to know which lumps are in the legacy file and which are in the .sbsp file. I don't think there is a reason to support having lumps in more than two BSPs, so a single bit flag for each lump would work.

NOTE: I only had this idea after writing most of the article, so it doesn't reflect this idea yet.

## Non-compat
For regular (non-backward compatible) BSPs, can use the same header style as id Tech BSPs, with the first lump being Spearmint BSP info lump. This will allow loading all BSPs that contain "Spearmint BSP" the same way, looking through all lumps until find SBSP info lump.

For sanity, it will have a different ident and version than existing games.

```
typedef struct {
int fileofs;
int filelen;
} lump_t;

typedef struct {
int ident;
int version;

lump_t lumps[unknownNumberOfLump];
} header_t;
```

EDIT: Per the above external compat support, the file extension could be .sbsp or .bsp.

## Spearmint BSP info lump

The info lump acts as an identifier for existing lumps in backward compatible BSPs as well as identifying new lumps.

### Header
```c
int ident;
int version;

int numLumps;
// followed by lumps
```

### Lumps
Lump definitions will be a flexible size. `sizeof (int) * 2 + strlen(lump->filename) + 1`

Lumps will be identified by filename rather than number.

Lump fileofs will be based on the overall file, allowing referencing legacy lumps in backward compatible BSPs.

```c
int filelen;
int fileofs;
char *filename;
```

## Lumps

The SBSP format itself can have lumps with any name that are any format. It's up to the loader to know what the names mean and what format the data is. For this reason lumps should not have generic names such as "brushsides" or "hdrlight".

### Reserved lump names
(q3map2 has support for writing all of these.)

* q3_* will be the Quake 3 / Team Arena / RTCW / ET / Elite Force format lumps.
* rbsp_* will be used the two lumps that Raven changed from q3 format in SoF2/JK2/JA (brush sides and draw surfaces)
  * Could include both q3_* and rbsp_* brush sides and draw surfaces in the same BSP (incase loader only supports/wants one or the other).
  * Might want to create new lumps that contain *only* the new stuff added to rbsp? Doesn't help compat with Raven engines, it would save space in q3-compatible BSPs though. I want all maps to have brushside draw surface indexes (for cool point as surface get shader name {Spearmint's cg_drawShaderInfo}, if nothing else).
* ql_ads will be the QuakeLive advertisements lump format.

## New lumps for cross-game compatibility

### bsp_external (name subject to change)
Set external bsp to load data from. All lumps after bsp_external are assumed to be in the external bsp.

TODO: Should there be support for multiple bsp_external lumps?

This could be used for referencing data in a legacy BSP or another SBSP. The header doesn't need to be read from the referenced BSP. The main SBSP file has the lump info.

### legacy_bitflags (name subject to change)
Define strings for surface flags and content flags, allowing engine to identify and convert bit flags to it's own internal bits. Might get a little complicated supporting SOF2/JK2/JA material bits.

The BSP itself is likely dependent on external textures and/or game entities. It would be useful for the Spearmint Engine as it attempts to load BSPs/gamelogic for multiple games.

Not sure you could make a BSP that was fully useable in both Q3 and RTCW-MP, due to different items and weapons names etc. Could add "notRtcw" key to rtcw-mp (so vanilla rtcw-mp would just spam about some missing entity classes. (Q3 and Team Arena already have notq3 and notta entity keys.)
