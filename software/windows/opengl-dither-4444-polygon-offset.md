# Dither, 4:4:4:4 colour buffers and polygon offset: what the OpenGL driver sends and when

Three questions about the engine's colour and depth arithmetic, answered from what `sgcoicd.dll`, `sgcodd.dll` and `sgcomp.sys` of
the 5.2.4 packs (NT 4.0 addresses unless marked; Windows 2000 in brackets) put in the packet stream. It re-reads and extends
[the dither](../../devices/cobalt-graphics/draw-and-buffers.md#dither) and
[polygon offset](../../devices/cobalt-graphics/draw-and-buffers.md#polygon-offset) sections, which stay the owners of the packet layouts.
Grades as in [AGENTS.md](../../AGENTS.md). Builds compared: NT 4.0 5.2.4, Windows 2000 5.2.4, the April 1999 OEM build and the
Supplemental Software Kit 5.1 driver, for the dither and offset routines; the colour-format routines for the first two.

## Short answers

`gc` is the OpenGL context record the ICD passes around, and the `gc+0x...` offsets on this page are relative to it.

- **Dither matrix: unknown.** No driver packet, register or table carries one, in any of the four builds. The matrices that do exist in
  the files are not the engine's: the host span store's 4 by 4 table (`0x690f6168`) and the display driver's 8 by 8 table for 8-bit palette
  brushes (`sgcodd.dll` from `0x30a04`, values 0 to 63) are CPU code. Established that nothing is sent; the matrix itself unknown.
- **Dither is enabled by `GL_DITHER`, which a context has on from its first make-current validation; no creation-time path was found.** The engine's pixel-pipe mode word (packet `0x80003020`) bit 25 is
  that state and nothing else, at every colour depth and for every primitive. Established.
- **No 3D draw into a window ever stores 4:4:4:4.** A window's pixel format comes from the display driver's plain list, which offers colour
  index (8 bits), 5:5:5 (15 bits) and 8:8:8:8 (32 bits) according to the desktop depth and never the 12-bit kind. Established.
- **The only way to a 4:4:4:4 colour buffer is the extended pixel-format list** (`WGL_EXT_pixel_format`) with `wglCreatePbufferEXT`
  (single-buffered formats only). `__glCoInitRGB` then picks colour type 3 for it. Whether a context can then draw into such a
  buffer was read up to the pbuffer record and the escape, not to the first draw: inferred. No shipped program calls any of those
  entry points. Established for the code and the absence.
- **The colour-buffer type is chosen in two places for type 3**: `__glCoInitRGB` (draw buffer, from `gc+0x2460`, the red bit count) and a
  second writer for the read-side word `gc+0x2e314` (from `gc+0x24b8`). Texture levels of the formats RGB4, RGBA4, RGBA2 and R3_G3_B2 also use type 3, in
  texture memory, written by transfer draws that carry **mode word `0x000c0000`, so no dither**. Established.
- **Polygon offset words.** Packet `0x932ac040`: word 1 = the `factor` argument, as given (an IEEE single); word 2 = the `units`
  argument multiplied, as a single, by `r = 1 / 2^bits`, where `bits` is the depth buffer's bit count: `r` is `2^-16` for 16 bits and
  `2^-24` for 24. `glPolygonOffsetEXT(factor, bias)` stores `bias / r` as the units, so word 2 is `bias` again. Established. What the packet
  applies to: depth only, and only for primitives drawn with pixel-pipe mode word bit 28 set (established: the driver sets the bit for filled
  triangles when depth test and an offset enable are on and a word is non-zero, and the display driver never sets it). That the engine adds
  `m * word1 + word2` to window depth is inferred, from the driver pre-multiplying `r` and passing the factor raw. Unknown: the slope measure
  `m`, the number format and rounding of the sum, the clamp and the sign with a reversed depth range. No shipped software or document states
  them; they would be settled by a published depth read-back or coplanar-decal screenshot from a 320 or 540, or the engine's specification.

## 1. Dither

| Item | NT 4.0 | Windows 2000 | April 1999 |
|---|---|---|---|
| State bit: enable word, bit 3 (`GL_DITHER`) | `gc+0x1c4c` | same | `gc+0x1a64` |
| set on first validation (make-current); single caller `0x6901a14b`; no creation-time path found | `0x690770d1` | `0x69076b7f` | `0x6907e234` |
| Setter, `__glCoEnableDither` | `0x6902c9ba` | `0x6902d012` | `0x69030c90` |
| Mode word it edits (bit 25, byte `+3` bit 1) | `gc+0x2db9c` (`+0x2db9f`) | same | `gc+0x2eac4` |
| Last word sent | `gc+0x2dba0` | same | `gc+0x2eac8` |
| Skip when the thread's context phase word is 2 | `[fs:0xbf0]+0x2448` | same | `+0x1f60` |
| Packets sent, if the word changed | `0x98804000`, `0x80003020`, word | same | same |

Callers of the setter, NT 4.0: the hardware-state update `0x6901918a` (call site `0x690191b0`), `glEnable` (`0x6902b740`),
`glDisable` (`0x6902c0c5`) and two attribute restores (`0x6902abe1`, `0x6902acb3`). So the word reaches the engine at the first make-current, at
every `glEnable` or `glDisable` of `GL_DITHER` and when attributes are popped. The phase word is `TEB.GlContext` (`fs:[0xbf0]`) plus `0x2448`: it is 1 inside
`glBegin` (the polygon-offset calls reject it with error `0x502`), and the make-current path stores 2 (`0x6901a060`, "needs
validation"), so no packet is sent until a validation has run. Read in full (setter, both builds); the phase word's name is inferred
from those three uses.

Every other writer of the mode word either copies it, keeps bits 31:21 of it for pixel transfers to a colour buffer (so dither stays as
the context has it, [pixel transfers](opengl-pixel-transfers.md)) or sets it to `word & 0x4000000` for the host span store (dither off, and the
host dithers with its own table). **Two further cases this page adds:**

- **Transfers whose destination is a texture level** (`__glCoLinearToTileXfer` `0x6903b471`, branch on `gc+0x2db56`, `0x6903b594`..`0x6903b6f9`): the mode word is built
  from 0: bits 19:18 (`0xc0000`) and, when the colour matrix is on (`gc+0x2db52`), bit 20. Bit 25 is never set, so a texture upload is not dithered, whatever the
  context's dither state. Established. The copy-into-texture routine (`__glCoTileToTileXfer`, the branch at `0x6903d117`) was not read to its mode word:
  inferred the same.
- **Sending is not conditioned on colour format, depth, blend or alpha.** `__glCoEnableDither` reads none of them. Established.

Not in any driver: a matrix, a seed, a per-frame change, a choice of channels, an alpha rule, a rounding rule, a position against blend or the
logic operation. The published feature lists name dithering for 4- and 5-bit RGB components
([board data](../../devices/cobalt-graphics/board-data.md), [the sections above](../../devices/cobalt-graphics/draw-and-buffers.md#dither)): established as statements. Nothing in the
firmware, miniport or display block touches it ([prom-init.md](../../devices/cobalt-graphics/prom-init.md): the dither is not among the registers written).

## 2. Colour-buffer type 3 and 4:4:4:4

The descriptor word `0x91aa0020` carries the colour type in bits 30:27 and the size class in bits 26:25
([textures.md](../../devices/cobalt-graphics/textures.md#type-codes)). Type 3 depth 1 is `0x1a000000`.

| Writer of type 3 | What selects it | Address |
|---|---|---|
| `__glCoInitRGB` (draw buffer, `gc+0x2e30c`) | `gc+0x2460` (red bits) equals 4: clears bits 30, 29 and 26 with `0x9bffffff`, then ORs `0x1a000000` (setting bits 28, 27 and 25). Red 5 gives `0x12000000` (type 2), 8 gives `0x24000000` (type 4), any other value leaves the field alone | NT 4.0 `0x69044b18`, stores at `0x69044cba`..`0x69044cc4` (Windows 2000 `0x69044cd9`) |
| read-side format word `gc+0x2e314` | `gc+0x24b8`: 0 gives 0, 4 gives `0x1a000000`, 5 `0x12000000`, 8 `0x24000000` | NT 4.0 `0x690194ff`..`0x69019549` (Windows 2000 `0x6901aad2`..`0x6901ab12`) |
| texture destination descriptor `gc+0x2db94` | bits 30:27 from the texture parameter's type field (`& 0xf`), 26:25 from its depth field (`& 3`): type 3 for RGB4, RGBA4, RGBA2 and R3_G3_B2 textures | `0x6902173f`..`0x690217ae` (the other stores of `gc+0x2db94`, `0x6901ef2a` and `0x69020962`, were not read) |

`gc+0x2460` is the `redBits` member of the 0x58-byte mode block the driver builds from the pixel format (`0x69014543`: `pfd.cRedBits` at `+0x0a` goes to
`+0x0c`, so block `+0x0c` is `gc+0x2460`); the block at `gc+0x24ac` is a second copy (its flags at `+0x24b2`, `+0x24b3`, `+0x24b5` mirror `+0x245a`, `+0x245b`, `+0x245d`)
that I take to be the read drawable's (inferred). `GLCOFORCE5550` clears the alpha bits of a 5-bit format at `0x69044b2e`. Established.

**Where a pixel format with 4 red bits can come from.**

- **Plain list (what `SetPixelFormat` and `DescribePixelFormat` see).** The display driver's `DrvOpenGLBpp` (NT 4.0 `0x2f8c4`) builds an empty first entry, then
  exactly one colour kind by the desktop depth: 8 gives kind 1 (colour index), 15 gives kind 5 (5:5:5), 32 gives kind 6 (8:8:8:8); any other depth gives none
  (`0x2f93c`..`0x2f972`). The miniport's own screen colour-format word `[dev+0xbd4]` is 0, `0x12000000` or `0x24000000`, from the depth
  (NT 4.0 `0x1a498`..`0x1a4bc`; Windows 2000 `0x19ce3`, `0x19cf5`): never type 3. The ICD gets its pixel format for a window context from this list
  (`DrvCreateLayerContext` `0x69015453`: `GetPixelFormat` then `DescribePixelFormat` on the window's DC, `0x690154ae`). Established.
- **Extended list.** `DrvOpenGLBppEXT` (NT 4.0 `0x2f98e`; Windows 2000 `0x30f05`..`0x30f4b`) always builds kinds 6, 5, **4** and 1, nine entries each, with
  the flag word `0x4000007`, which sets the list-flag bit 26: the entries carry `PFD_SUPPORT_OPENGL` (`0x20`) alone, without `PFD_DRAW_TO_WINDOW`
  ([formats](opengl-swap-points-formats-faces.md#the-display-drivers-pixel-format-list-escape-0x5d-and-the-accumulation-buffer)). Kind 4 is the 12-bit
  4:4:4:4 kind with 4 red bits. The ICD reaches the list through escape `0x5d` (`0x69016a87`, helper `0x69016a47`) from the `WGL_EXT_pixel_format` entry points (the attribute routine `0x69016b14`, with its `0x2000`-based switch) and
  their siblings, and the extension string advertises `WGL_EXT_pixel_format`, `WGL_EXT_pbuffer`, `WGL_EXT_make_current_read` and `WGL_EXT_swap_interval`.
- **Pbuffer.** `wglCreatePbufferEXT` (`0x69017547`..`0x69017724`) describes the chosen extended format with escape `0x5d`, **rejects a double-buffered one**
  (`test byte [pfd+4], 1`, `0x690175c8`, last error `0x7d0`), stores the descriptor and builds the mode block from it with `0x69014543` (`0x6901762d`), then sends escape `0x5a`
  with the descriptor (`0x69017673`). So a single-buffered 4:4:4:4 pbuffer can be created. How a context becomes current on it and first draws was not traced: inferred.
- **Users.** The strings `wglCreatePbufferEXT`, `wglChoosePixelFormatEXT` and `wglGetPixelFormatAttrib*` occur in the four OpenGL driver files (NT 4.0, Windows 2000, April 1999, Supplemental
  Software Kit 5.1) and in no other held file (a byte search of every held binary). Inferred that no SGI program uses them.

So the answer to "does any 3D draw ever store 4:4:4:4": **not into a window, and not from any shipped program**; an application that creates a
12-bit pbuffer can make `__glCoInitRGB` select type 3 and send mode bit 25 as `GL_DITHER` says. What the engine does when dither is on for that format
is the unknown of section 1; the published statement is that it dithers 4-bit components.

Other type-3 uses that are not colour-buffer draws: the descriptor of a 16-bit depth buffer for pixel transfers is "type 3 depth 1" too
([pixel transfers](opengl-pixel-transfers.md#draw-host-linear-image-to-the-colour-depth-or-stencil-buffer)). In the tile-to-tile path the destination
descriptor's format is set to type 2 when `gc+0x2db64` is 2 and to type 4 otherwise (`0x6903d273`..`0x6903d2bc`), never 3.

## 3. Polygon offset

**Packet.** Header `0x932ac040`, register `0x499` (window offset `0x184c8`), two payload words, stored by `__glCoPassPolygonOffset`
(NT 4.0 `0x69024398`, stores at `0x690243bb`..`0x690243e5`; Windows 2000 `0x69024a29`, `0x69024a4c`; April 1999 `0x69026f80`, `0x69026fa6`). Read in full in
all three builds; the packet words are:

| Word | Content | Source |
|---|---|---|
| 1 | `factor` as the 32-bit pattern of the single stored by `glPolygonOffset` | `gc+0x177c` (April 1999 `gc+0x15a4`) |
| 2 | single(`r` * `units`): `fld dword [gc+0x4244]`, `fmul dword [gc+0x1780]`, `fstp dword`, so the product of two singles is rounded once to a single | `gc+0x4244` is `depthBuffer.minResolution` (April 1999 `+0x5234`, units `+0x15a8`) |

**`r`.** `__glCoInitDepth` (NT 4.0 `0x6902cfbe`, Windows 2000 `0x6902d61e`..`0x6902d6ba`) loads `2.0` (`0x690026d8`; Windows 2000 `0x69003cc8`), converts `gc+0x2498` (the depth
bit count) to a float, calls the C library's `pow`, and stores `1.0 / pow(2.0, bits)` (`1.0` at `0x690026a8`; Windows 2000 `0x69003c88`) as a single in the
depth record `+0x40`, which is `gc+0x4244` (the record is at `gc+0x4204`, passed at `0x6901ac70`). The descriptor fields are set only for 16 bits (depth type 1) and
24 bits (type 6), the only depth sizes the formats list. So `r` = `2^-16` or `2^-24`, as a single, one value per depth buffer, not per pixel. It is computed only when the
context has a hardware depth buffer (`gc+0x245d` and `gc+0x2d579`, `0x6901ac5e`..`0x6901ac78`); without one nothing uses it. Established.

**Entry points.** `glPolygonOffset` (`0x6902a8a2`; Windows 2000 stores at `0x6902af29`) stores both arguments unchanged (no clamp) in `gc+0x177c` and `gc+0x1780`, sets the phase
word to 2, sets `0x4` in `gc+0x2fe4` and sends the packet at once. `glPolygonOffsetEXT` (`0x6902a8fa`; Windows 2000 `0x6902af8a`) stores `bias` in `gc+0x1780` as
`bias / r` (`fdiv dword [gc+0x4244]`) and sends the packet, so word 2 is `bias` up to rounding. Both are rejected inside `glBegin` with `0x502`. The packet is also sent by
the hardware-state update at make-current, by attribute restore, and so appears in every run. Established.

**When the engine is asked to use it (mode word bit 28).** Unchanged from [the section](../../devices/cobalt-graphics/draw-and-buffers.md#polygon-offset); re-read for this page:
`__glCoPickPhase1Procs` (`0x6903572a`) sets the three offset flags in the triangle-state word only if depth test is on (enable bit 4), the context has a hardware depth buffer (`gc+0x245d`) and the
matching enable bit (18 point, 19 line, 20 fill, `0x6903595f`..`0x690359e5`) is set with a factor or a units value not equal to 0.0 (`0x69002690` is 0.0). `__glCoPickTriangleProcs` clears bit 28
(`and byte [gc+0x2db9f], 0xef`, `0x6903517b`) and sets it (`or eax, 0x10000000`, `0x6903519d`) when any flag is set and the polygon-mode condition holds; otherwise the host generic triangle path applies
the offset itself. Established for the first routine's enable test; inferred for the set and clear in `__glCoPickTriangleProcs`, which were read only at the cited instructions.

**What the engine must do for each word.** Reading, inferred from the driver pre-multiplying `r` and passing the factor raw, which is OpenGL's `o = m * factor + r * units`:
with bit 28 set, add `m * word1 + word2` to each fragment's window depth (in `0..1` before any depth encode), `m` the triangle's larger depth slope, then clamp. Unknown: the
slope measure, the number format, the clamp, the sign with a mirrored depth range.

## Findings

| Finding | Rating |
|---|---|
| `GL_DITHER` is mode word bit 25, sent through `0x98804000` + `0x80003020` + word, on from the first make-current validation, at all colour depths | established |
| The setter does the same in NT 4.0, Windows 2000, the April 1999 build (`0x69030c90`) and SSK 5.1 (bit set at `0x6902cee0`) | established |
| Texture-destination transfers draw with mode word `0xc0000`, plus `0x100000` with the colour matrix on: no dither | established |
| No dither matrix, seed or channel rule is in any driver | established (absence) |
| The engine's dither matrix, channels, alpha rule, position in the pipe | unknown |
| The engine dithers 4- and 5-bit components | established as the published statement only |
| A window context never has 4 red bits; only an extended-list pbuffer can | established (lists, `0x69015453`); inferred that its first draw selects type 3 |
| `__glCoInitRGB` and the read-word writer are the colour-buffer writers of type 3 | established (every immediate `0x1a000000` in the ICD, display driver and miniport read) |
| Polygon offset words: `factor`, and `units * 2^-bits` as a single | established |
| The engine's use of word 1, word 2 and bit 28 | unknown (inferred reading above) |

## What the engine must do to match

1. Accept `0x80003020` with bit 25 set or clear at every colour depth; treat it as a dither request for components under 8 bits (the published statement).
   Any ordered pattern that depends on pixel x and y and moves a component by at most one step is consistent with every shipped use; label it an approximation.
   Do not dither 32-bit colour on the strength of the driver (it sends the bit there), and do not dither transfers into texture memory (the mode word has bit 25 clear).
2. Support colour types 2, 3 and 4 in the draw-buffer descriptor (`0x12000000`, `0x1a000000`, `0x24000000`); type 3 is only exercised by an
   extended-format pbuffer and by texture levels.
3. Polygon offset: take the two words as single-precision floats, apply them only for primitives with mode bit 28 set, depth only, and otherwise pass the packet without effect.
   Round-to-nearest single arithmetic matches how the driver forms word 2.

## Still unknown, and what would settle it

- **The engine's dither matrix, bit widths, alpha rule and position relative to blend and the logic operation.** Route: a published screenshot or read-back of a gradient in a
  12- or 15-bit buffer from a 320 or 540; none found. Nothing shipped depends on it.
- **Whether the engine dithers 32-bit colour or 8-bit indices.** Route: the same.
- **Whether a pbuffer context's first draw reaches `__glCoInitRGB` with 4 red bits.** Route: read `wglGetPbufferDCEXT`, the drawable lookup `0x690143a2` and `DrvSetContext`'s format
  comparison for a pbuffer; the pbuffer record is built, the make-current binding was not read.
- **What `gc+0x24b8` and the block at `gc+0x24ac` are.** Route: read the generic context creator that fills them.
- **Whether the copy-into-texture routine's mode word also has bit 25 clear.** Route: read `__glCoTileToTileXfer` past `0x6903d33f`.
- **The engine's slope measure, number format, rounding, clamp and sign for polygon offset.** Route: a published depth read-back or coplanar-decal screenshot; none found.
- **What `0x2d579` and the phase word `0x2448` are called.** Used above by their effects only.
