# The NT 4.0 display driver at 8 bits per pixel: which routine draws what, and what the engine must do

Icons, check boxes and radio buttons at 8 bits per pixel: the routines that draw them, the packets and fields each sends, how the
driver treats the palette and colour indices, and what an engine has to do with them. Companion to
[the 2D page](../../devices/cobalt-graphics/2d-blit-video.md) (the packets in general) and to
[the palette section](nt-display-driver-video.md#the-8-bits-per-pixel-palette-colour-translation-and-the-cpu-drawn-paths) of the
display-driver page. Reuses their settled facts (cobalt `2b8ed85`, `4f2ff15`).

Sources: `sgcodd.dll` of the 5.2.4 NT 4.0 pack (addresses are image virtual addresses, base `0x10000`; routine names are the
vendor's, from the earlier readings of its symbol file) and, where it differs, of the April 1999 OEM NT 4.0 disc; the Windows
2000 5.2.4 build for the one place it matters. Grades as in [AGENTS.md](../../AGENTS.md): **established** is a routine read in
full or an immediate checked in the disassembly; **inferred** is a reasoned reading; **unknown** is what nothing shipped decides.

**Correction to earlier pages.** [The 2D page](../../devices/cobalt-graphics/2d-blit-video.md#2-surfaces-formats-and-the-descriptor-ids)
gives `bInitializeModeFields` as `0x24c70` to `0x25359` of the 5.2.4 build. Those addresses belong to the April 1999 build. In
the 5.2.4 NT 4.0 pack the routine runs from `0x20ea2` to `0x2155f` (it loads `0x24000000` at `0x212c5` and `0x12000000` at
`0x213c7`). Both builds set the same fields; every ppdev offset in this page is the 5.2.4 offset unless the April build is named.

## 1. Which routine draws what at 8 bits per pixel

| Thing drawn | Routine, 5.2.4 | What it sends | Grade |
|---|---|---|---|
| Solid fill, rectangle | `vFillSolid@0x11cc6`, `vClearSolid@0x1199a` | clear packets `0x99ce00a0` with the index replicated to four bytes; or quads under `0x18e84020` with the index in the low byte | established ([2D page](../../devices/cobalt-graphics/2d-blit-video.md#rectangle-clear)) |
| Mask half of an icon or a masked bitmap: a 1 bit per pixel source with `SRCAND` (ROP3 `0x88`) | `DrvBitBlt@0x10726` selects `vXfer1bpp@0x15322` at `0x10a9d` (or `vXfer1bppInv@0x16274` for ROP3 `0xb8`, `0x10a94`); that `SRCAND` reaches `0x10a9d` through the branch at `0x10aab`, and the solid-brush condition on `0x10a94`, are inferred, since the guards on that route were not traced | [section 3.1](#31-the-mono-source-pass-vxfer1bpp) | established for the routing; inferred that GDI sends a 1 bit mask this way |
| Image half of a masked bitmap when the source is a host bitmap in the screen's own format with a trivial translation | `DrvBitBlt` selects the pointer at device `+0x658` (`0x10ab7`), `vXferNative8bpp@0x13c94`, which calls `vXferDMA_BS@0x13722` (`0x13da0`) for any ROP other than the plain copy | [section 3.2](#32-the-host-bitmap-pass-vxferdma_bs) | established |
| The same blit when the source is a 4 or 1 bit bitmap (non-matching format), the translation is not trivial, a mask is present, or the ROP needs the pattern and is not `0xb8` or `0xe2` | `DrvBitBlt` jumps to `0x10c86`; GDI draws it: `bPuntBlt@0x103d0` | [section 3.3](#33-the-punt-path) | established for the branch conditions (`0x10767` to `0x10780`, `0x10a2d` to `0x10ac0`); the entry conditions of the prelude (`0x10821` to `0x108f7`) were read, not followed through every arm |
| Host-to-screen copy (`SRCCOPY`) through `DrvCopyBits@0x10d88` (the earlier pages' `0x10f40` is a point inside it, and their April-build addresses are labelled as such) | a source of the screen's format with a trivial translation: `vXferNative8bpp` through the pointer at `+0x658` with ROP `0xcccc` (`0x10f69`, `0x112ba` to `0x112fb`, `0x11366`): CPU rows through the window, or `vXferDMA_BS` when the window is not available. Same format with a non-trivial table translation: the translating DMA copy of 16 and 32 bits per pixel is the pointer at `+0x65c`, which is **zero at 8 bits per pixel** (`0x211be`; April build `+0x654`, `0x24faa`, tested at `0x11007`), so the test at `0x10e2b` fails and the copy is GDI's `EngCopyBits` onto the screen through the CPU window (`0x10f1b` to `0x10f58`, after a fence) or is left to GDI when the window flag at `+0x630` is zero. Any other source format: GDI | established |
| Text, cached glyphs | `DrvTextOut@0x2dfbe`: draw buffer **type 6** (`0x30100000`, `0x2e511`) and the colour shifted left eight bits (`0x2e518`) | [2D page](../../devices/cobalt-graphics/2d-blit-video.md#text) | established |
| Text, fixed-pitch | `vTextOutFW_P2C..P5C@0x2b372`, `0x2bbea`, `0x2c516`, `0x2ce58` | the screen's normal format word `0x91aa0020` (sites `0x2b3a7`, `0x2bc1f`, `0x2c54b`, `0x2ce8d`); **no** type 6 store in these four routines (the only `0x30100000` in the image is at `0x2e511`) | established |
| 8 by 8 monochrome brush fills | `vFillStip@0x12282`, `DrvFillPath@0x23612` | [rectangle spans](../../devices/cobalt-graphics/rectangle-spans.md) | established |
| 8 by 8 colour brushes, dither | `DrvDitherColor@0x1a160`, `vDitherColor@0x19f30`, `vPatRealize@0x176a2`, `vTexRealize@0x1718c`, `vFillPat@0x12846` | [2D page](../../devices/cobalt-graphics/2d-blit-video.md#4-operations) | established for the sequence |
| Hardware palette | `bInitializePalette@0x27b78`, the initial load `0x27ca0`, `DrvSetPalette@0x27dda` | [section 2](#2-palette-and-colour-indices) | established |

**The April 1999 build (the one on the NT 4.0 media).** The decision points above exist at these addresses: `DrvBitBlt@0x10860`
(the `0xb8` and `0xe2` test at `0x10b17` to `0x10b1f`, the white-pixel check against `[ppdev+0x7c]` at `0x10b4d`, `vXfer1bpp` `0x168f0`
and `vXfer1bppInv` `0x17bf0` chosen at `0x10b6d` to `0x10b7f`, the host-copy pointer `[ppdev+0x650]` read at `0x10ba9`),
`bPuntBlt@0x10370` with its read-back call `vXferDMA_SB@0x15d10` (`0x10adb`), `vXferNative8bpp@0x14e10`, `vXferDMA_BS@0x14670`, and
the pointers set for 8 bits per pixel at `0x24f7c` to `0x24faa` (`+0x650` the host copy, `+0x654` the translating copy, **zero**, tested
at `0x11007`). The routing has the same shape; the page does not follow every arm of the April `DrvBitBlt`. Established for the
points named, inferred for the rest.

**Which of these an icon takes.** The driver does not decide. A drawn icon is, in GDI, an AND mask (1 bit per pixel) and a
colour image, painted as one `SRCAND` and one `SRCINVERT`, or as one blit with a mask. The routing above says what the driver does
with each form: the mask pass is `vXfer1bpp`; the image pass is `vXferDMA_BS` when GDI has a device-format bitmap with a trivial
translation and `bPuntBlt` when it has a 4 bit per pixel or translated bitmap (the stock icon resources are 4 bit). Which form
GDI produces at 8 bits per pixel is in `win32k.sys`, which is not held. Inferred.

## 2. Palette and colour indices

All of this is the driver, not the engine: **no packet of the display driver carries a palette, a colour table or a lookup**, and
the engine never converts an index to a colour in 2D (the header list of [packet-set.md](../../devices/cobalt-graphics/packet-set.md) has none). The only palette hardware is the display back end's colour map at `+0x50000`
([display-engine.md](../../devices/cobalt-graphics/display-engine.md#colour-map-gamma-cursor-video-capture)). Established.

**What the driver tells GDI (`DrvEnablePDEV`, `bInitializeModeFields@0x20ea2`).** At 8 bits per pixel the mode block holds
`[ppdev+0x20] = 3` (`BMF_8BPP`, `0x2113d`), `[ppdev+0x190] = 0x100` palette entries (`0x21144`), white pixel `[+0x7c] = 0xff`
(`0x211d5`), the translation test pair `[+0x80] = [+0x84] = 0` (`0x21162`, `0x211da`), a pixel mask `[+0x734] = 0xff`, the
linear host format `[+0x700] = 0x80580000` (zero or-ed with `0x80580000` at `0x2149b`: linear, type 0, descriptor 11), the screen
format word `[+0x6bc] = 0x00100000` (type 0, descriptor 2; `format | 0x100000` stored at `0x2152f`), the tile geometry `[+0x784]` =
`(width + 0x1ff) >> 9` columns of 512 bytes, `[+0x788]` = `(height + 0x7f) >> 7` rows of 128 lines, the host-copy routine
`[+0x658] = 0x13c94`, fill `[+0x650] = 0x11cc6` and pattern `[+0x654] = 0x12846`, and **`[+0x65c] = 0`**. At 16 and 32 bits per
pixel `[+0x65c]` is `0x1401c` and `0x14352` unless the mode flag at `[+0x610]` is set (from bit `0x40` of the mode flags, `0x20eef`). The default capability word is
`0x28552c` with palette management on at 8 bits per pixel ([display-driver page](nt-display-driver-video.md)). Established.

**The default palette (`bInitializePalette@0x27b78`).** It allocates `0x400` bytes, fills entry `i` as a 3-3-2 ramp (red the top
three index bits, green the next three, blue the low two, each widened by bit replication, flags byte zero), overwrites entries 0
to 9 from the table at `0x3410c` and entries 246 to 255 from `0x34134`, saves the table in `[ppdev+0x68]` and creates the
engine palette `EngCreatePalette(PAL_INDEXED, 256, table)` (`0x27c59`). The twenty static colours are the usual set, `(R, G, B)`:

| Index | Colour | Index | Colour |
|---|---|---|---|
| 0 | 0, 0, 0 | 246 | 255, 251, 240 |
| 1 | 128, 0, 0 | 247 | 160, 160, 164 |
| 2 | 0, 128, 0 | 248 | 128, 128, 128 |
| 3 | 128, 128, 0 | 249 | 255, 0, 0 |
| 4 | 0, 0, 128 | 250 | 0, 255, 0 |
| 5 | 128, 0, 128 | 251 | 255, 255, 0 |
| 6 | 0, 128, 128 | 252 | 0, 0, 255 |
| 7 | 192, 192, 192 | 253 | 255, 0, 255 |
| 8 | 192, 220, 192 | 254 | 0, 255, 255 |
| 9 | 166, 202, 240 | 255 | 255, 255, 255 |

Black is 0, dark cyan 6, light grey 7, dark grey 248, white 255. Established (tables read from the file).

**The initial hardware load (`0x27ca0` to `0x27dd3`, read in full).** It polls the colour-map FIFO status at `+0x58000`
(proceeds when `status & 0x3f` is zero or the whole status is at least `0x30`; re-polled every 32 entries), writes the overlay
colour map (entries `0x1101` to `0x11ff`, a second 3-3-2 ramp, entry `0x1120` zero), then, only when `[ppdev+0x20] == 3`, writes
the 256 saved entries **from 255 down to 0** to `+0x50000 + 4 * i` as the word `0xRRGGBB00` (red in the top byte). Established.

**`DrvSetPalette@0x27dda` (read in full).** Arguments `(dhpdev, ppalo, flags, iStart, cColors)`. It calls
`PALOBJ_cGetColors(ppalo, iStart, cColors, buffer)` and fails (returns 0) if GDI returns a different count (`0x27e1a`). It polls the
same status, then for `n = cColors` down to 1 copies colour `n - 1` of the **buffer** into the saved table at `[ppdev+0x68] + 4 * (n - 1)`
and writes `0xRRGGBB00` to `+0x50000 + 4 * (n - 1)`, re-polling every 32 entries. **The start index is used only to fetch the
colours; the destination index is `0 .. cColors - 1` whatever `iStart` is.** A call with a start index other than 0 writes the
colours GDI names into the wrong hardware entries and into the saved table, and leaves entries from `cColors` up unchanged.
Established. It reads no hardware, and it never reaches `bInitializePalette`'s engine palette, so the palette GDI sees and the palette the hardware holds can
differ after such a call. Whether GDI ever calls with a start index other than 0 is in `win32k.sys` (not held): unknown.

**Colour indices on the engine.** At 8 bits per pixel the engine sees indices only: the draw buffer is type 0 (format word
`0x00100000` plus bit 18 `0x40000` for span-mode transfers), solid colours are in bits 7:0 of `0x18e84020`, `bFillSetup` and
`vXfer1bpp` pass the translation entries and the brush colours through unchanged for `[ppdev+0x20] == 3` (`0x22b9a`, `0x15385`;
only 16 bits per pixel is spread to 31:27, 23:19, 15:11), and the clear packet replicates the byte. The type 6 text format is the only
place an index moves to bits 15:8. Established.

## 3. The packets of each path

### 3.1 The mono source pass (`vXfer1bpp`)

`vXfer1bpp@0x15322` (the packets and loop were read earlier, [2D page](../../devices/cobalt-graphics/2d-blit-video.md#mono-colour-expansion);
the 8 bits per pixel conditions re-read here). For ROP3 `0x88` the logic-operation index is `(0x88 & 0xf) + 1 = 9`, `_lHWLogicOp[9]` =
`0x10000000` (AND). Order: flush marker; draw buffer `0x91aa0020` `0x00100000` if it changed; flush marker, `0x92ca9020`
`0x10000000`; mode `0x80003020` = `0x1000000 | 0xa000` (logic operation, opaque stipple, line stipple); background `0x91ca1020` =
`pulXlate[0]` (the colour of a clear bit); foreground `0x18e84020` = `pulXlate[1]`; `0x18002020` `0x20008000`; window parameters
(mask 0); origin `0x9845b020`; then per source row the pattern `0x04841020`, the repeat `0x04640020` (`0x1f00 | x & 7`) and two
vertices `(x0, y)`, `(x1, y)` (`0x15443` to `0x154b7` and the loop after). The colours go as the 32-bit translation values (indices
below 256 at this depth).

What the pass does: each destination pixel `D` of the row becomes `D & c`, where `c` is `pulXlate[1]` for a set source bit and
`pulXlate[0]` for a clear one. For a mask that keeps the background where it is white and blacks the silhouette, GDI must
translate 1 to `0xff` and 0 to `0x00`. The driver checks this only on the `0xb8` and `0xe2` forms (`0x10a6c` to `0x10a76`: entry 0
must be zero and entry 1 must contain every bit of the white pixel `[+0x7c] = 0xff`); on the `SRCAND` form it sends whatever
translation GDI supplied. Established (the checks and packets); the reading of a mask pass is inferred.

### 3.2 The host bitmap pass (`vXferDMA_BS`)

`vXferDMA_BS@0x13722` (read for its packets; the loop bodies not re-read), called by `vXferNative8bpp@0x13c94` for every ROP but
`0xcccc`, and for `0xcccc` too when the CPU window is not available (device `+0x640` zero, `0x13cb5`). Per pass:

| # | Packet | Value at 8 bits per pixel |
|---|---|---|
| 1 | draw buffer `0x91aa0020` | `0x00140000`: the screen format `0x00100000` with span mode (bit 18) |
| 2 | flush marker, `0x92ca9020` | `_lHWLogicOp[(rop & 0xf) + 1]`: `0x10000000` for `SRCAND`, `0x60000000` for `SRCINVERT` |
| 3 | `0x80003020` | `0x10c0000`: logic operation, pixel transfer, texture |
| 4 | texture parameters `0x93cc0080` | word 1 `0x80580000` (linear, **type 0**, descriptor 11), three zero words |
| 5 | texture environment `0x91ea2040` | `0x62000000`, `0` |
| 6 | bias `0x04230040` | `0.5`, `0.5` (`0x3f000000` twice) |
| 7 | window parameters, origin, `0x18002020` `0x20008000` | one two-vertex line per source row, `0x18a33068` with `s`, `t` of the flat buffer; end vertex one past the last pixel |

Each pass maps the pages of its own bitmap into engine address space (`CoGrmMapLinearBuffer`) and rows sit 2048 bytes apart
([pitch](nt-display-driver-video.md)). Established for the packets. **Type 0 is a texture here and nowhere in the OpenGL driver**
([type codes](../../devices/cobalt-graphics/textures.md#type-codes): "never a texture"): the same holds for the screen read as a
texture by `vCopyBlt` (`ulGdiColorFormat`) and `vXferDMA_SB`, and for the pattern texture of `vFillPat`. Established for the writers.

### 3.3 The punt path

`bPuntBlt@0x103d0` is GDI's drawing under the driver's control (`0x10c86` from `DrvBitBlt`; direct `EngBitBlt` at `0x10cb9` on a
CPU-visible screen surface after a fence). When the operation reads the destination it first reads the screen back into a host
bitmap with `vXferDMA_SB@0x148d0` (`0x1050b`), lets GDI draw into that bitmap with `EngBitBlt` (`0x10543`, `0x1065c`), and writes the
result back through the pointer at `+0x658`, `vXferNative8bpp`, with ROP `0xcccc` (`0x1067e`): the CPU window rows when device
`+0x640` is set, `vXferDMA_BS` otherwise. Every pixel value a punted icon or button gets is therefore GDI's: its translation vector
and its software ROP. Established for the call sequence.

## 4. What the engine has to do at 8 bits per pixel

Inferred throughout (the drivers are the only witness); the packets above are established.

1. A type 0 colour buffer is one byte per pixel; the engine does no colour-to-index conversion and no palette lookup. The index
   is the low byte of `0x18e84020`, or of the clear value; 2D never sets the dither bit (bit 25 of the mode word is zero in every
   display-driver word).
2. A type 0 **texture** (screen, linear host buffer, pattern area) returns the byte as the fragment's index, unchanged, to a type 0
   destination. The two-pass masked blit relies on it: the `AND` pass must read the mask byte and the `XOR` pass the image byte
   exactly, with every other pixel path (environment function, colour matrix, alpha) a pass-through; a path that expands type 0 to
   luminance or colour and converts back loses the byte.
3. The logic operation (mode bit 24, packet `0x92ca9020`) combines the new byte with the destination byte in the draw buffer for
   every primitive of the pass, including the lines of `vXfer1bpp` and `vXferDMA_BS`: `AND` and `XOR` are the two the buttons use.
4. A line stipple (`0x04841020`, `0x04640020`, mode bits 15 and 13) selects the foreground or background colour per pixel along a
   row; a transparent mono blit (mode `0x2000` only) leaves the background pixels alone.
5. A type 6 draw buffer on descriptor 2 (text) writes the byte in bits 15:8 of the colour to the same screen bytes; the next
   operation re-sends its own format word, so the format changes between operations without a data conversion.
6. Draws into the screen buffer and reads of it share the descriptor and tile layout; a read of the screen
   (`vXferDMA_SB`) must return what draws wrote, byte for byte.

## Where the black comes from, as far as the driver decides it

The driver contributes no colour of its own to an icon or a radio button: the bytes come from GDI's bitmaps, GDI's translation of the
mask and image colours to device indices, and, on the punt path, GDI's software ROP over a screen read-back. So two things in
this record can turn an icon black without the engine drawing wrongly:

- GDI's translation of white or of a bright colour maps to index 0 or to something other than `0xff` (a 4 bit icon image through the
  static palette: bright colours are 249 to 255 and `0xf8` to `0xff` is what a copy of the Start button by the engine carries);
- the read-back or the type 0 texture read returns zero bytes, so a masked blit combines against zero.

The mask pass blacks every pixel whose translated mask bit is 0 and the image pass adds the image value; a black disc inside the
mask means the image bytes were 0 where the radio button is white. **The record cannot say which**: the image bitmap's contents are
not in the driver. Unknown.

## Still unknown, and what would settle it

- **What index GDI gives white and the other bright colours at 8 bits per pixel** (the `XLATEOBJ` of the icon and button blits).
  Route: `win32k.sys` from an NT 4.0 install tree (not held), or a log of `pxlo->pulXlate` at `DrvBitBlt` entry on a run of the
  guest (that run shows its own behaviour only: inferred).
- **Whether GDI calls `DrvSetPalette` with a start index other than 0 at 8 bits per pixel**, which `DrvSetPalette` would then
  apply at index 0 ([section 2](#2-palette-and-colour-indices)). Route: the same log.
- **What the engine does with a type 0 texture in the pixel-transfer path** (the byte passes unchanged: inferred from the driver's
  use only). Route: a published description of the engine.
- **The April 1999 build's `DrvBitBlt` routing at 8 bits per pixel** was compared by the device pointers (`+0x650`, `+0x654`)
  and the `DrvCopyBits` test, not read arm by arm. Route: the same read at the April addresses.
- **Whether `vFillRectSpans` and the fixed-pitch text routines are exercised by an 8 bit icon draw**: no. Neither is on an
  icon path; they are listed because the 8 bits per pixel symptoms are often attributed to them.
