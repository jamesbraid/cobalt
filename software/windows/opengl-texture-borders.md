# Texture borders in the OpenGL driver

What the Windows OpenGL driver `sgcoicd.dll` 5.2.4 does with a texture border (the one-texel frame of `glTexImage` with
`border = 1`), which wrap modes make it send a border colour, what it gives the engine and what it leaves out. It extends
[textures.md](../../devices/cobalt-graphics/textures.md) (the words), [opengl-texture-levels.md](opengl-texture-levels.md) (levels and
tiles) and [opengl-expectations.md](opengl-expectations.md) (the extension list), and corrects one line of the first.

Grades are the repository's three ([AGENTS.md](../../AGENTS.md)). **Established**: read in the disassembly of the named build.
**Inferred**: a reasoned reading, with the reasoning. **Unknown**: nothing shipped or published decides it. Addresses are the
NT 4.0 5.2.4 build's (image base `0x69000000`); the Windows 2000 5.2.4 build is named where it was read. Nothing in either
driver reads a texel or a sampler result back, so every statement about what the engine does with a word is inferred at best.

Read in the disassembly for this page: `coComputeTexLevelSize@0x6901f596` (whole; Windows 2000 `0x6901fe98`, same prologue and
size arithmetic), the wrap, size and border-word build of `coSetTexParam@0x6901df5f` (Windows 2000 `0x6901ebbb`; the NT 4.0
build was read, the Windows 2000 one compared by its constants; NT 4.0 ranges: the wrap mapping and colour flag at
`0x6901e24e`..`0x6901e3ae`, the border-colour build at `0x6901e5a2`..`0x6901e61d`, and the word 4 write at
`0x6901eb0e`..`0x6901eb18` inside the packet head at `0x6901ead0`), the texture parameter setter at `0x69093d94` (Windows 2000
`0x69093633`), the colour clamp it calls at `0x69083ffc`, the `glTexImage2D` wrapper at `0x69022583` and the generic body at
`0x69095040`, the span set-up at `0x69094720`, the level-record fill in the creation routine at `0x6901fa53` (its two callers of
`coComputeTexLevelSize` are `0x6901f503` and `0x6901fad1`; Windows 2000 `0x6901fe06` and `0x690203ac`), and the small-level
copy in `coUpdateCommonTile@0x6901ec68`. `coStoreTexImage@0x690207ca` and `coXferTexImage@0x6902118a` were searched for any use of
the level's border field and read for the rectangle they send; the rest of the generic span code was not read.

## Short answers

| Question | Answer | Grade |
|---|---|---|
| Border texel layout in texture memory | The driver describes and sizes each level for the **interior** only, `(w - 2b)` by `(h - 2b)`. No descriptor field, tile count or packet carries the border width, and no routine places a border texel anywhere. Where, or whether, a bordered upload's extra texels land is not shown | established (what is sized), unknown (the placement) |
| Wrap modes that use the border | `GL_CLAMP`: wrap code 1, which makes the driver build and send the border colour word. The colour is built when **either** axis is `GL_CLAMP`, so `GL_REPEAT` (code 0) and `GL_CLAMP_TO_EDGE_SGIS` (code 2) on one axis still get it when the other axis is `GL_CLAMP` | established (driver), inferred (engine) |
| Border colour or border texels | The driver gives the engine a **border colour** (word 4 of the texture packet) and no border texels. Out-of-range sampling under `GL_CLAMP` can therefore only come from that colour | inferred |
| `GL_CLAMP_TO_BORDER` and its SGIS spelling | Not accepted: the parameter setter takes `0x2900`, `0x2901` and `0x812f` only, and the extension string has no border-clamp entry | established |
| Packets and fields | `0x93cc0080` word 2 (wrap S 25:24, wrap T 27:26, map size 23:16, all from the interior) and word 4 (colour); the class 11 descriptor words, sized from the interior | established (writers) |

## 1. How a border gets from the application to the engine

1. **`glTexImage2D` entry (`0x69022583`).** The wrapper prints a debug line with the level, component count, width, height and
   border when the debug variable is on (the line's format string is at `0x69022512`), maps a few format and type pairs, then calls
   the generic body `0x69095040` with the arguments unchanged. Established.
2. **Generic body (`0x69095040`).** It validates the arguments (`0x69094b38`, which calls `0x69094b00` for width and height:
   `size - 2 * border` must be zero or a power of two, else the error `0x501`, `GL_INVALID_VALUE`; `0x69094b00`, read in full). For targets `0x8011` and `0x8012` an extra `(1 - B)` term applies
   when `B > 0`, where `B` is the record's `+0x30` field (`0x69094b61`..`0x69094b82`). Then calls the texture object's level-creation hook (`[texture+0xcc]`) with level, components, width, height, depth `2 * border + 1`,
   border and the dimension count. Width and height are the application's, **including** the border. Established.
3. **Level-creation routine (`0x6901fa53`, no symbol in the build held).** It calls `coComputeTexLevelSize` with the border,
   then fills the generic level record: `+0x08` and `+0x0c` the width and height as given, `+0x18` and `+0x1c` the interior width
   and height, `+0x30` and `+0x34` the log2 of the interior sizes, `+0x3c` the border (`0x6901fde0`..`0x6901fe2c`). Established.
4. **`coComputeTexLevelSize`.** It subtracts `2 * border` from both sizes first (`0x6901f5a7`..`0x6901f5af`); the 4096-texel limit
   (`gc+0x25b4`), the byte count it returns, the tile geometry and the test for the shared small tile (both interior sizes at most 16,
   `0x6901f748`..`0x6901f75f`) all use the interior sizes. Established ([the tile rules](../../devices/cobalt-graphics/textures.md#tile-geometry-of-a-level)).
5. **The page allocation** (`coAllocTextureTiles`, from `0x6901fd4a`) is asked for the interior byte count divided by the interior
   height. Established for the call arguments; the routine itself is the kernel escape and was not re-read.

So by the time the engine hears of a level, the border has been subtracted from every number it receives. That is the main
finding of this page.

## 2. Which wrap modes use a border, and what is sent

`glTexParameter` (`0x69093d94`; the wrap, filter and border-colour cases read, not the level-of-detail cases): `GL_TEXTURE_WRAP_S` (`0x2802`) and `GL_TEXTURE_WRAP_T` (`0x2803`) accept `0x2900`
(`GL_CLAMP`), `0x2901` (`GL_REPEAT`) and `0x812f` (`GL_CLAMP_TO_EDGE_SGIS`); anything else leaves the routine by the invalid-enum
exit. `GL_CLAMP_TO_BORDER_SGIS` (`0x812d`) is therefore refused, and the extension string
([opengl-expectations.md](opengl-expectations.md)) names `GL_SGI_texture_edge_clamp` and no border-clamp extension, in both builds.
`GL_TEXTURE_BORDER_COLOR` (`0x1004`) clamps each component to 0 through `gc+0x250c` (which the context sets to 1.0 with `fld1` at
`0x6907653b`; the lower bound is the zero at `0x69002590`) through `0x69083ffc` and stores four floats in the parameter record and
at texture object `+0x1c`..`+0x28`. Established.

`coSetTexParam` maps the stored wrap values like this (established). The range `0x6901e24e`..`0x6901e3ae` covers only the
wrap mapping and the flag; the colour build is at `0x6901e5a2`..`0x6901e61d`:

| GL wrap | Code | Wrap T bits 27:26 | Wrap S bits 25:24 | Border colour built by this axis |
|---|---:|---|---|---|
| `GL_REPEAT` | 0 | cleared | cleared | no; yes if the other axis is `GL_CLAMP` |
| `GL_CLAMP` | 1 | `01` | `01` | **yes** |
| `GL_CLAMP_TO_EDGE_SGIS` | 2 | `10` | `10` | no; yes if the other axis is `GL_CLAMP` |

The flag byte (`[esp+0x11]`) is set when either axis takes `GL_CLAMP`, and the test at `0x6901e5a2` gates the colour on
that flag. So a REPEAT or EDGE axis whose partner is CLAMP gets the colour too. The colour word is built only then
([word 4](../../devices/cobalt-graphics/textures.md#word-4-border-colour)). The packet is sent with a fourth word whether or not it was
built, so the word is stack garbage when no axis clamps and must not be read in that case. The default of a wrap parameter, and
the order of the two axes in the engine, are not decided here.

The driver never looks at the border **width** to choose a wrap code or to send the colour: a `GL_CLAMP` texture with `border = 1` and
one with `border = 0` send the same packets apart from the sizes. Established (no use of the level's border field exists in
`coSetTexParam`, `coBindTexture@0x6901cd56`, `coStoreTexImage`, `coXferTexImage` or `coUpdateCommonTile`; the only reads of the field
are the generic span set-up at `0x69094771` and the level-record fill, below).

## 3. What is in texture memory

- **Sized for the interior.** Established, section 1.
- **The upload.** The generic body describes the host image to the store hook as `width` by `height` as given (border included,
  `0x690947fe`), and the span set-up `0x69094720` zeroes the destination offsets and, for one texture kind (`[texture+0x5c]`
  equal to zero), sets the destination offset at span `+0x7c` to the level's border (`0x6909476e`..`0x69094771`). `coStoreTexImage`
  and `coXferTexImage` then send a rectangle of the host image's size from that offset through the engine transfer, or copy it
  into the host staging copy. What the rectangle's extra border texels overwrite, or whether the engine's transfer clips them to the
  level, is not decided by anything read; the sizes involved (the interior's byte count for the tile allocation, the full image for
  the rectangle) do not agree, which is why this is **unknown** and not "dropped". Established for the numbers, unknown for the effect.
- **The small shared tile.** `coUpdateCommonTile` copies each level of 16 by 16 or less row by row with the **interior** row length
  (`[level+0x18]` shifted by the format, `0x6901ed6a`..`0x6901ee17`) into the start rows of
  [the shared tile](opengl-texture-levels.md#the-shared-tile-for-small-levels), with no border offset. Established.
- **Descriptor.** The low nine bits of the descriptor word are whatever the record held (`0x6901f9cd`, `and edx,0x1ff`); no border bit
  is set by this routine. What the kernel puts there is the miniport's and was not matched to a border. Unknown.

## 4. The sampler: colour or texels

Evidence, all inferred (the engine is not described by any shipped document):

1. The only border state the driver sends is the colour word, and only under `GL_CLAMP`.
2. The word-2 size fields hold log2 of the interior sizes ([`0x6901e3ae`..`0x6901e3d0`](../../devices/cobalt-graphics/textures.md#word-2-sampler-mode),
   taken from the base level's `+0x30` and `+0x34`), so the engine's idea of the image is the interior.
3. Nothing in any packet or descriptor says how many border rows or columns surround the interior.

An engine cannot find texel `-1` from these inputs except by reading past the interior in tile memory, which no software puts
anything into on purpose. The consistent reading is that the hardware's border is the constant colour of word 4: at a clamped
coordinate it returns that colour (nearest) or blends it with the edge texel (linear), the behaviour OpenGL specifies for a texture
with no border. A bordered texture with non-uniform border texels would then sample its border colour instead of its border
texels. The filtering arithmetic itself stays unknown ([sampling](../../questions/open-questions.md#texture-and-pixel-pipeline-what-the-shipped-software-does-not-settle)).

## 5. What an implementation of the engine must do

1. Take wrap S from bits 25:24 and wrap T from bits 27:26 of word 2: 0 repeat, 1 clamp to the border colour, 2 clamp to the edge
   texel. Code 3 is never sent.
2. Treat the level's size as `2^w` by `2^h` from bits 19:16 and 23:20, the **interior**, and address tiles from the descriptor
   as sized for that interior ([tile rules](../../devices/cobalt-graphics/textures.md#tile-geometry-of-a-level)). Do not add a border to
   any address. This is the reading consistent with every packet; it is inferred.
3. Under code 1, return the word 4 colour (red in the top byte, then green, blue, alpha, each truncated from the float times 255)
   for a coordinate outside `[0, 1]`; under code 2 never use word 4. Do not read word 4 when neither axis is code 1.
4. Accept a host rectangle larger than the interior for a bordered level without faulting. What lands where is unobservable to the
   drivers; a straight row-major tile write is the simplest consistent choice. Choice, not evidence.
5. Reject nothing on account of the border: the driver has already refused `size - 2 * border` that is not a power of two (error
   `0x501`) before any packet exists.

## Still unknown, and what would settle it

- **Where the extra texels of a bordered upload go, and whether the engine clips them.** Read: the sizes and the rectangle. Not
  read: the generic span conversion after `0x690947fe` (`0x69098d3e`, `0x69097394`) and what the transfer packets do at a row
  longer than the level. Route: read those two routines and the transfer packet builder for a destination larger than the
  level; then a descriptor from a bordered upload could be compared with an unbordered one.
- **What the span set-up's border offset at `+0x7c` means** (which texture kind has `[texture+0x5c]` zero, and which coordinate
  the field is). Route: trace the field's readers in the store routines, or the texture-object constructor.
- **Whether the border is checked for 0 or 1 and for equality across levels.** The size rule is read; a border above 1 or a level
  with a different border was not traced. Route: the generic validation at `0x69094908` and the mipmap completeness test.
- **Engine sampling at a border:** which colour a linear filter blends with at an edge, and what an out-of-range texel does under code
  2 at a filter boundary. No shipped routine depends on it; nothing published describes the engine. An implementation chooses and
  documents the choice.
- **The low nine bits of a level's descriptor.** Route: `pCoMakeTlbDesc@0x170a2` in the miniport, which fills the field the
  OpenGL driver preserves.
