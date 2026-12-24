# Cobalt graphics: 2D, blit and video as the NT 4.0 display driver drives them

What an XP display driver or an emulated engine has to honour so that the 2D, copy and video paths of SGI's own drivers
produce the same pixels. Back to the [overview](README.md). The packets are listed in [packet-set.md](packet-set.md), the
queue and completion path in [graphics-engine.md](graphics-engine.md), the DirectDraw YUV blit in
[nt-display-driver-video.md](../../software/windows/nt-display-driver-video.md), the scan-out registers (including the
overlay plane) in [display-engine.md](display-engine.md).

Source: `sgcodd.dll` 5.2.4 (NT 4.0 pack, SHA-256 prefix `aa932e96561ec739`; addresses are image virtual addresses, base
`0x10000`), with its program database for names and types, and `sgcomp.sys` 5.2.4 for the drop routines. Every immediate
quoted below was checked in the disassembly of the routine named; the control flow was read in the typed decompile.
Grades are the repository's three. **established** means the routine was read in full and the claim is what it does;
**inferred** means the hardware's reading of the words (no document or public driver describes the engine) or a partial
read of the routine, said in the row; **unknown** means nothing shipped decides it.

## Questions answered here

**What does colour-format bit 18 (span mode) do on a pixel-transfer line?** It marks the draw buffer as a flat host buffer drawn
as one-row lines; exactly three display-driver routines and two OpenGL transfer routines set it
([the section below](#host-buffer-transfers-span-mode-and-the-and-and-xor-passes)). Established for the writers. **Unknown:**
what the engine does differently with it. No shipped software depends on it: no shipped path sends a textured pixel-transfer line
with the bit clear or a quad with it set, and no published document describes the engine. Emulator choice: ignore the bit and draw
every textured pixel-transfer line as a span.

**How does an AND then XOR copy from a flat host buffer produce the NT 4.0 radio-button interior?** Pass 1 (`SRCAND`) ANDs the screen
with the mask bitmap, which is all ones where the background shows and zero over the shape, so the shape is cleared. Pass 2
(`SRCINVERT`) XORs the image bitmap, which is zero outside the shape and the shape's own colours inside, so every shape pixel, the white
interior included, is the image bitmap's texel. The engine adds nothing the two bitmaps do not hold. Established for the packets;
the reading of the two bitmaps from the ROP pair is inferred. A black disc means the image bitmap's interior was zero in host
memory when the engine read it; the cause after a mode change from an 8 bpp boot is open (inferred: bitmaps built while the
screen was 8 bpp), see [the open questions](../../questions/open-questions.md).

**What does the engine do with fills and clears that run past the descriptor's tile columns (clamp, wrap or ignore)?**
**Unknown.** The driver never sends one except in the whole-buffer clears at a mode change, and nothing reads the memory
those touch outside the buffer, so all three readings fit
([the clip page, section 5](../../software/windows/engine-clip-degenerate-and-line-ends.md#5-do-fills-and-clears-ever-run-past-the-descriptors-tile-columns)).
No shipped software depends on which. Emulator choice: write the columns the descriptor has, drop the rest, log it.

**Does the window-parameter clip packet (`0x98250160`, valid mask and min/max pairs) cut writes to a flat host bitmap, for example during a
screen-to-host readback, and in which coordinates?** No driver asks it to. A readback sends the packet with valid mask 0, which the
drivers use to mean "no clip rectangle active"; OpenGL transfers send one rectangle spanning the whole addressable range
(minimum `0xf800f800`, maximum `0x07ff07ff`, x and y from -2048 to 2047 as signed 16-bit halves) and a scissor of 0 to 4095.
Established for what is sent. **Unknown:** whether the engine applies the clip to a flat destination and whether the rectangle
is in coordinates before or after the origin; no shipped software or published source depends on either
([clip page, section 1](../../software/windows/engine-clip-degenerate-and-line-ends.md#1-does-the-window-parameter-clip-cut-writes-to-a-flat-host-bitmap)).
Emulator choice (our emulator's decision, not observed hardware behaviour): apply the clip and scissor only to the colour and depth
buffers, treat mask 0 as unclipped.

**Does the hardware draw anything for a fan with collinear vertices, or a zero-width rectangle on the fan path?** The drivers do
not filter either: the OpenGL triangle path tests only the sign of the area for culling (a zero area counts as one face and is
sent unless that face is culled), and the display driver builds four-vertex fans from GDI rectangles with no emptiness test
(GDI does not hand it empty ones). Established. **Unknown:** what the engine draws for a zero-area fan; no shipped software or
published source depends on it. Emulator choice: draw nothing and log it
([clip page, section 3](../../software/windows/engine-clip-degenerate-and-line-ends.md#3-collinear-fans-and-zero-width-rectangles-does-the-driver-filter-them)).

## 1. There is no 2D engine

Every 2D operation of the NT display driver (fills, copies, mono expansion, patterns, lines, text, stretches, host
transfers, DirectDraw blits) is a packet sequence for the same rendering engine the OpenGL driver feeds, written into the
same packet queue ([graphics-engine.md](graphics-engine.md#how-the-opengl-driver-builds-and-submits-packets-sgcoicddll-524)).
No register of the display back end takes a blit, and no packet outside the header set of [packet-set.md](packet-set.md)
appears in the display driver (`0x91ca1020` is its only header the OpenGL driver lacks). So the frame-buffer floor
([framebuffer-driver-floor.md](framebuffer-driver-floor.md)) is enough for a driver that never touches `0xc8000000`
(`sgibvid.dll`, `sglfb.sys`, a replacement XP miniport), but SGI's `sgcodd.dll` needs the engine model for every accelerated operation (its host-copy and fallback paths, `vXferNative*` and
`bPuntBlt`, draw through the CPU window without it). Established.

**Engine primitives the 2D code uses** (all from [packet-set.md](packet-set.md)): rectangles are four port-A vertices
(`0x18a33060`, or `0x18a33068` with a texture coordinate) under primitive mode `0xa0000000` (type 5, a fan) or
`0x80000000` (type 4, a strip); line segments are two port-A vertices under `0x20008000` (type 1, width field 1), polylines
`0x40008000` (type 2), single points `0x8000` (type 0, one vertex per pixel; the brush cache fill) and `vFillRectSpans`
uses `0xc0008000` (type 6, [the rectangle-span primitive](rectangle-spans.md); `bFillSetup@0x22b32` also stores it, at `0x22d71`, when its first argument exceeds the value at `0x340b8`, besides `0xa0000000` and the type 1 word `0x28008000` with bit 27 set at `0x22bfb`). A rectangle's x and y are integers converted to float; no 2D routine sends z. Fixed point
GDI path coordinates (28.4) go through a table that divides by 16 exactly (`vInitFloatTable@0x1afd2`: entry `i` is the
float `i` with `0x2000000` subtracted from its bit pattern, which lowers the exponent by 4). Established.

## 2. Surfaces, formats and the descriptor ids

`bInitializeModeFields` (`sgcodd.dll` 5.2.4 NT 4.0 pack, `0x20ea2` to `0x2155f`; the April 1999 build's is `0x24c70` to `0x25359`, [correction](../../software/windows/display-driver-8bpp.md)) sets the words every packet below uses. Read in full. Established.

| Item | 8 bpp | 16 bpp | 32 bpp |
|---|---|---|---|
| colour format word (base of `0x91aa0020` payload and of texture word 1) | `0` | `0x12000000` (type 2, depth 1) | `0x24000000` (type 4, depth 2) |
| pixel layout GDI sees | index | red 15:11, green 10:6, blue 5:1, bit 0 unused (`ulWhitePixel` `0xfffe`, `0xf8f8f800` the mask of the engine-spread form, test pixel `0x886`) | red in the top byte, low byte unused (`ulWhitePixel` `0xffffff00`, test pixel `0x12345600`) |
| tile width in pixels / 512-byte tile | 512 | 256 | 128 |
| tile height | 128 lines | 128 lines | 128 lines |

So the 16-bit surface is RGBA5551 with red in the top bits and the spare bit at bit 0, and the 32-bit surface is red-first
(`0xRRGGBBxx`). That is the byte order the NT format table and the Windows 2000 drivers show, and the third independent
place that fixes it for the engine's own pixel format, though not for what the display back end scans out
([framebuffer-driver-floor.md](framebuffer-driver-floor.md)). Where the driver sends a colour to the engine as a 16-bit
value it first spreads it to the 32-bit form (`(((c & 0xf800) << 3 | c & 0x7c0) << 3 | c & 0x3e) << 10`, red 31:27, green
23:19, blue 15:11; `vFillSolid@0x11cc6`, `vFillStip`, `vXfer1bpp`, `vPatRealize`). 8-bit colours go to the colour port as
the index, replicated to all four bytes for the clear packet.

Descriptor ids (the six-bit field in 24:19 of every format word, the index of `0xc000 + 8 * id`): 2 front buffer and the
GDI draw target by default (`ulFbDescId`, `ulGdiDescId`, format `base | 0x100000`; the duplicate-render fields at `+0x6c4` and `+0x6c8` get id 7 in stereo and id 3 when GDI draws on the overlay-double-buffered back buffer), 3 back buffer (`| 0x180000`), 5 overlay plane
(`0x280000`, 8 bit) and 6 its back buffer (`0x300000`), 7 and 8 right-eye front and back (stereo only), 10 the clip-ID
plane (`ulCidDescId`, `0x500000`), 11 the linear host-memory buffer used by pixel transfers (`ulLnDescId`, format
`ulLnFormat | 0x80580000`: bit 31 "linear" set), 12 the texture used for pattern fills (`ulTexDescId`, `base | 0x600000`).
The word at `+0x614` is the stereo field: ids 7 and 8 are stored only when it is non-zero, and id 6 (the overlay's back buffer) always (`0x21433` to `0x214c1`). Id 0 is the packet pool. Ids 1, 4 and 9 are not set by this build's mode set-up. Established (`bInitializeModeFields`). The April 1999 build (the one on the NT 4.0 media, `bInitializeModeFields` at image `0x24c70`) differs: the linear host-memory id is **9** (`ulLnFormat | 0x80480000`, and `ulLnFormat8CI` `0x80480000`), the clip-ID plane is **8** (format `0x400000`, stored unconditionally; the slot, `+0x6ec`, is read at `0x1a276` and `0x1a31c` as 5.2.4 reads id 10 at `0x181e5` and `0x1826e`), id **10** (`base | 0x500000`, `+0x704`) is sent as a texture in the texture packet with an 8 by 8 map (`0x27607`, `0x285d1`), so it takes the place of id 12 for pattern fills (inferred), no id 12 format (`0x600000`) is stored, and front 2, back 3 and overlay 5 are as above. It has no overlay back buffer: ids 6 and 7 (formats `base | 0x300000` and `base | 0x380000`) are stored only when `+0x614` is non-zero (`0x25234` to `0x25284`; the word is set from bit `0x40` of a flag argument at `0x24cad`), and id 6 takes the duplicate-render field (`+0x6bc`, `+0x6c0`), the place 5.2.4 gives id 7. So this build's right-eye pair is 6 and 7, one lower than in 5.2.4, and the id 6 window its miniport maps is the right-eye front buffer. Established (the stores read); the eye each id serves is inferred from that parallel.

Texture type codes seen in 2D: 0 (8-bit index), 2 (16-bit), 4 (32-bit), 8 (8-bit glyph mask,
`DrvTextOut@0x2dfbe`, word `0x40100000`), 14 and 15 (YUY2 and UYVY, [nt-display-driver-video.md](../../software/windows/nt-display-driver-video.md)).
Inferred (the codes are what is written; the meaning of 8, 14 and 15 is read from the FOURCC and glyph uses). The
OpenGL driver's table of the other codes is in [textures.md](textures.md#type-codes).

The CPU can also reach the screen surface directly. When no stereo or overlay-GDI mode is on (`bLnAccess`) the driver's
host-to-screen routines (`vXferNative8bpp@0x13c94` and the 16 and 32 bit forms) write through the screen mapping at
`ulScreenBase` with a **fixed row pitch of `0x2000` bytes** (`(y + yOffset) * 0x2000 + x`), whatever the mode's width, after
a `DrvSynchronize`. So the miniport's mapping of video memory is not a tile-by-tile or `lDelta`-strided view, it
is a 8 KiB-row linear window. Established (routine read for 8 bpp, the others share the stride); how the miniport builds
that mapping is in the miniport's map-memory IOCTL (not re-read for this page).

## 3. Common set-up, completion and the fence

- **Device state cache.** The driver keeps the last draw-buffer descriptor sent (`pudev->ulColorFormat`) and resends
  `0x98804000 0x91aa0020 <format>` only when the format it needs differs. Every operation then writes the whole mode word
  `0x80003020` (the pixel-pipe word, [packet-set.md](packet-set.md#pixel-pipe-mode-word-0x80003020)) afresh, so the engine
  state between operations is not relied on, except the draw-buffer descriptor, the constant colour and the line-stipple pair
  (set per use). Established (`vFillSolid`, `vCopyBlt`, `vFillPat`, `vStretchCopyBlt`); inferred for `vFillStip` and `vXfer1bpp`, which were read in part.
- **Packets.** `pulGetPacket@0x27748` takes the next 4 KiB node of a ring (the data starts `0x2c` bytes in, after a pre-written chain
  packet `0x97000040` whose two words are the next node's and this node's positions in 32-byte units shifted left 12,
  OR-ed with serial bits), waiting until bit 0 of the node's first byte clears (calling the miniport's wait when the
  GDI queue flag says to). The callers zero-pad to 32 bytes (`vDispatchPacket@0x2786c` does not). It stores the link word
  `(next position << 9 | units) << 3 | flags` (units are the 32-byte units after the header unit, one fewer than the node's total) at dword 2 and again through the flush view at dword 0 (flags `1` ready; `3` ready and
  interrupt; `7` ready, interrupt and sync) and the running serial at dword 3. Read in full; the engine's side of the flags is inferred
  ([graphics-engine.md](graphics-engine.md#how-the-opengl-driver-builds-and-submits-packets-sgcoicddll-524)). The
  flags come from the last-packet argument `a` (0, 1 or 2) and the GDI queue flags at `+0xc0`. Without per-packet interrupts (bit 0
  clear): `7` when `a` is 2, or when `a` is 1 with flag `0x80` set and flag 4 clear; otherwise `1`. With them (bit 0 set): `3` when the
  counter at `+0x8c` is 0, otherwise `1` for `a` 0 and `7` for the rest. So a model must not assume that every operation raises the
  engine interrupt.
- **Fence.** Each dispatch sets `bMustSynchronize`. `DrvSynchronize@0x2b2ea` (and `DdLock`, and every CPU access in `vXferNative*`)
  clears it as follows: send a flush marker dispatched with argument 2 (sync form, `7`), ask the miniport to wait for the serial
  of the last packet if that serial is not already the one the miniport has seen (event kind 3), then spin until bit 0 of the
  first byte of the current node clears. Read in full. So a CPU read or write of the frame buffer is legal when the node's
  bit 0 is clear and the miniport's completed serial equals the last serial; a model that completes each node as soon as it is
  queued satisfies it, and a model that never clears bit 0 hangs the driver. Established as the driver's rule.
- **Window parameters.** Every drawing operation puts a `0x98250160` packet (valid mask in dword 0, a clip rectangle pair
  per set bit, then zero fill to 12 dwords) and `0x9845b020` (the window origin, `y << 16 | x`) before its primitives.
  For a window with an offset (DirectDraw and GDI window surfaces) the origin is `xOffset & 0xffff | yOffset << 16`, otherwise 0
  (`DrvBitBlt@0x10726`, `vFillSolid`). The vertices then carry window-relative coordinates; the copy and glyph routines
  instead add `xOffset` and `yOffset` themselves and send origin 0. Established.
- **Clipping.** With a rectangular clip (`DC_RECT`) the driver loads the valid mask `0x08000000` and one rectangle,
  minimum `y << 16 | x`, maximum `(bottom - 1) << 16 | (right - 1)` (inclusive), built from the destination
  rectangle, and draws the clip's bounds. With a complex clip (`DC_COMPLEX`) it loads the same one-rectangle mask from the
  destination rectangle and draws **one quad per clip rectangle** that `CLIPOBJ_bEnum` returns (70 rectangles per enumeration for fills, 80 for clears and copies; a copy packet holds 0x2c quads; a
  new packet and window parameters after that). The copy, stretch and pixel-transfer routines load a valid mask of 0 and
  rely entirely on drawing exactly the clipped rectangles. The hardware's clip rectangles are therefore never needed to cut a
  rectangle that is already clipped; a model that treats the valid mask as "no clip at all" still gives the right pixels
  for these routines. A window with more than five rectangles needs the clip-ID plane (`vGetCID@0x18190`, id 10,
  [packet-set.md](packet-set.md#window-parameter-packets)). Established for what is written; the engine's use inferred.

## 4. Operations

Packet order is as the routine writes it. "Mode" is the payload of `0x80003020`. `ROP2` means the 16-entry table of §5.

| Operation | Routine | Packets | Grade |
|---|---|---|---|
| Solid fill, rectangle, ROP2 `PATCOPY`, `BLACKNESS`, `WHITENESS`, no hardware clip needed | `vFillSolid@0x11cc6` reaches `vClearSolid@0x1199a` for a trivial clip or one that the rectangle covers (a complex clip can also reach it) | flush marker, then one `0x99ce00a0` per column group ([below](#rectangle-clear)) | established; engine inferred |
| Solid fill, any other ROP2 or a complex clip | `vFillSolid` | [draw buffer], flush marker + `0x92ca9020` (ROP2 unless copy), mode `0` or `0x1000000`, window params, `0x18002020` `0xa0000000`, `0x18e84020` colour, four port-A vertices | established |
| Fill spans | `vFillSpans@0x11384`, `vFillRectSpans@0x1153e` | window params, prim `0x20008000` (type 1, width 1) with two port-A vertices (left, right, same y) per span and the colour in `ulColor4I`; the rect form uses `0xc0008000` | established (both read in full); what type 6 draws: [rectangle-spans.md](rectangle-spans.md) (inferred) |
| Pattern fill (8 by 8 colour brush) | `vFillPat@0x12846`, `vTexRealize@0x1718c`, `vPatRealize@0x176a2` | brush drawn once into the brush cache as 64 points (colour to `0x18e84020`, vertex to `0x18a33060`, mode `0` and prim `0x8000`), then a copy of the pattern with the brush origin's `x & 7`, `y & 7` rotation into the texture area, then the fill as a textured quad per clip rect: mode `0x40000 (\| 0x1000000)`, `0x93cc0080` word 1 `ulTexFormat`, word 2 `0x330000` (map height 3 and width 3: 8 by 8 texels), `0x91ea2040` `0x62000000` 0, bias `0` `0`, prim `0x80000000`, port A with texture, texture coordinate `(2 * x + 1) / 16` | established |
| Stipple fill (mono brush, 8 by 8) | `vFillStip@0x12282` | `0x91ca1020` background colour, `0x04a42040` the 8 by 8 pattern as two words, mode `0xc000` (opaque stipple and polygon stipple) `\| 0x1000000` for a ROP2, `0x18e84020` foreground colour, quads | inferred (the first 190 lines of the routine and every immediate; the clip loop is the one of `vFillSolid`) |
| Screen to screen copy | `vCopyBlt@0x12e30` | see [below](#screen-to-screen-copy) | established |
| Host bitmap to screen, same format | `vXferNative8bpp`, `vXferNative16bpp`, `vXferNative32bpp@0x13c94..0x13ee2` | when the ROP is `SRCCOPY` (`0xcccc`) and `bLnAccess`: CPU copy through the `0x2000`-pitch window after `DrvSynchronize`; otherwise `vXferDMA_BS@0x13722`: textured quad from the linear buffer (descriptor 11, `ulLnFormat`) | established for the CPU copy; DMA inferred (partial) |
| Host bitmap to screen, 1 bit per pixel | `vXfer1bpp@0x15322`, `vXfer1bppInv@0x16274` | [colour expansion](#mono-colour-expansion) | inferred (partial read, immediates verified) |
| Screen to host memory | `vXferDMA_SB@0x148d0` | draw buffer is the linear descriptor, source texture is the screen (`ulGdiColorFormat`), rectangle prim; only for ROP `0xcccc` (`DrvBitBlt`) | inferred (partial) |
| Stretch | `vStretchCopyBlt@0x29ac2` | like a copy, but the vertices are the destination rectangle and the texture coordinates the source rectangle, bias `0 0`, prim `0x80000000`, texture mode word `0` (nearest filter, no wrap) | established for the sequence; filter reading inferred |
| Solid lines, polylines | `vHWSolidLines@0x25f3a`, `DrvLineTo@0x25188` | prim `0x40008000` (type 2 strip, width 1), colour to `0x18e84020`, up to 0x147 vertices per packet, vertices from the 28.4 path coordinates divided by 16 | inferred (partial) |
| Styled lines | `lHWStippleLines@0x26368`, `DrvStrokePath@0x26ee6` | mode bit 13 (`0x2000`), `0x04841020` pattern, `0x04640020` repeat word, then the same line prim | inferred (partial) |
| Text | `DrvTextOut@0x2dfbe`, `bPutGlyphInCache@0x2da2a`, `vTextOutFW_P*C` | [glyph cache](#text) | inferred (partial) |
| YUV to RGB blit | `CoYUVBlt_S2S@0x1e54a` | [nt-display-driver-video.md](../../software/windows/nt-display-driver-video.md#ddblt-and-the-yuv-blit) | established |
| Fill with colour (DirectDraw) | `CoRectFill@0x1f25a` | the rectangle clear below, with window parameters first | established |

Operations the driver does not accelerate fall back to GDI's own code through `bPuntBlt@0x103d0`, which draws through the
CPU window with `Eng*` calls: any ROP4 with a mask, any ROP3 that depends on both source and pattern, a copy of a
format the screen does not have, `DrvPaint` with a mask, `DrvStrokePath` with geometric or complex-style lines. The display
driver exports no alpha-blend, transparent-blit or gradient hook so those are software on
this driver (**established**, absence in the routine list of 344 functions). `DrvBitBlt` accepts hardware for: a destination
fill with any source-independent ROP3, a screen copy with any source-and-destination ROP3, a 1-bit source with ROP `0xe2`
(transparent mono: background not written) or `0xb8`, a same-format host source with any source-and-destination ROP3, a copy to
host memory with `0xcc`. Read in `DrvBitBlt@0x10726` in full.

### Rectangle clear

`vClearSolid@0x1199a`: a flush marker, then per clip rectangle (or the whole rectangle) up to three `0x99ce00a0` packets of
five words: the descriptor word (`ulGdiDescId`, the raw id with no shift: `2`), a byte mask, the value, minimum, maximum. The
coordinates are in units of 32-byte memory rows: `column = (x << log2(bytes per pixel)) >> 5`, minimum `y << 16 | column`, maximum
`(bottom - 1) << 16 | column`, with the end column taken from the last byte of the last pixel. A rectangle whose first
column is partial gets a left-edge packet (mask `-1 << (start byte & 31)`), whose last column is partial a right-edge packet
(mask `-1 >> (32 - end bytes)`), and the full columns in between one packet with mask `0xffffffff`; a rectangle inside one
column gets the intersection of the two masks. The value is the colour replicated to 32 bits (8 bpp: the byte four times; 16 bpp:
the half-word twice; 32 bpp: as is). A dispatch holds at most `0xa4` clear packets. Last packet carries a flush marker and is
dispatched as the last one. Established (routine read in full, immediates checked); the engine's mask and column reading is
inferred. This is the **only** 2D operation that uses a coordinate unit other than pixels, and the only one that ignores
the window origin and clip (`CoRectFill@0x1f25a` for DirectDraw sends window parameters first, but the clear packets carry no
origin field, and whether the engine applies the window parameters to a clear is unknown; no shipped software depends on it).

### Screen to screen copy

`vCopyBlt@0x12e30` (also the template of `vCopyBackToFront@0x12c4a`, `vMoveBits@0x1a3ae`, `vXferDMA_*`): the screen is
read **as a texture of its own format**. Packets: flush marker, draw-buffer descriptor if needed, ROP2 packet unless
`COPYPEN`, optionally the colour-key alpha test `0x924a5040` (mode bit 22, [below](#colour-key)) and the blend packet
`0x928a7040` (mode bit 23; `ulAlphaBlend`, set by no routine of this binary that was read), mode `0xc0000` (texture and pixel
transfer) plus those bits plus `0x1000000` for a ROP2, `0x93cc0080` with word 1 = the screen format word (`ulGdiColorFormat`)
and three zero words, `0x91ea2040` `0x62000000` 0, bias `0x04230040` `0.5` `0.5`, a 32-byte pad (dispatched as one
packet), then window parameters (mask 0, origin 0) and per rectangle one primitive: `0x18002020` with mode word, four
`0x18a33068` vertices `(x, y, s, t)` where `x, y` are destination (plus `xOffset`, `yOffset`) and `s, t` the source
position in texels, unnormalised, floats made by the integer table. Established.

- **Overlapping copies.** When the source rectangle overlaps the destination (the source's left and top are inside the
  destination's span on both axes: `param_5->x < param_6->right`, `param_5->y < param_6->bottom` and the two spans intersect) the
  primitive word is chosen by `dx = src.x - dst.left` and `dy = src.y - dst.top`: `dx >= 0, dy >= 0` gives `0x80000500`,
  `dx >= 0, dy < 0` `0x80000100`, `dx < 0, dy < 0` `0x80000300`, `dx < 0, dy >= 0` `0x80000700`; any other copy uses `0x80000000`. Bits 10:9 and 8 are the vendor's primitive direction and direction select
  fields ([packet-set.md](packet-set.md#the-vendors-register-word-types)). The triangle strip's vertex order is also
  rewritten (two orderings per case, chosen by comparing `width * dy` with `height * dx`) so the diagonal split falls on the side that
  reads before it writes. A model that copies through a temporary gets the same pixels; a model that streams texel reads and
  pixel writes in raster order must honour the direction bits or it will corrupt overlapped copies. Established (what is
  written); the direction bits' meaning is inferred from the field names and the case table. **The decode fits every case (inferred, by
  reproducing the safe scan order of an overlapping move):** with `dx = src.x - dst.left` and `dy = src.y - dst.top`, bit 8 is the direction
  select (set in all four overlap cases, clear for a non-overlapping copy), bit 9 is set exactly when `dx < 0` (the source lies left of the
  destination, so the scan must run right to left) and bit 10 exactly when `dy >= 0` (the source lies at or below the destination, so the
  scan runs top to bottom). The four words are then `0x500` (left to right, top to bottom), `0x100` (left to right, bottom to top), `0x300` (right
  to left, bottom to top) and `0x700` (right to left, top to bottom). A model that scans in these orders never reads a destination pixel it has already written.
  Bit 3 of the render node's flags and the colour matrix's clamp words stay unknown: no routine of the drivers read sets or uses them, so no shipped software depends on them.
- **Raster ops on a copy** are the 16 ROP2 codes of §5 applied between the source texel and the destination pixel, with the
  source on the GL "source" side. Whether the destination read in `D` is the pixel before this primitive or one the
  same primitive already wrote is what the direction bits above guard. Inferred.
- **Pixel centres.** Copy and pixel transfers use bias `0.5 0.5` (texel centre at integer vertex), stretch uses `0 0`. Established as sent; the engine's sampling is inferred.

### Host-buffer transfers: span mode and the AND and XOR passes

**Span mode (bit 18 of a colour-format word).** In the display driver exactly three routines put bit 18 in a draw-buffer
word: `vXferDMA_BS@0x13722` (host bitmap to screen: `ulGdiColorFormat | 0x40000`) and `vXferDMA_SB@0x148d0` and
`vXferDMA_SB_Buf@0x14442` (screen to host bitmap: `ulLnFormat | 0x40000`, the flat host buffer is the draw buffer). Every other
draw-buffer word the driver stores (fills, clears, copies, pattern and stipple fills, glyphs, YUV) is the plain format word.
The same three routines are the ones that send one-row lines (`0x20008000`, two port-A vertices each, end vertex one pixel past the
last, [the line-end page](../../software/windows/engine-clip-degenerate-and-line-ends.md#4-is-a-textured-line-in-pixel-transfer-mode-end-exclusive)) with a flat buffer on one side. The vendor's type `CoColorFormatReg` names the bit "span mode". The OpenGL
driver sets it in `__glCoLinearToTileXfer@0x6903b471` (`uVar | 0x40000`) and `__glCoTileToLinearXfer@0x6903c561` (the word is
rebuilt as `... | 0x80040000`, the linear flag and the span bit, at two sites); `__glCoTileToTileXfer@0x6903ce87` rebuilds the word
with `& 0x7e03ffff | 0x100000` in its first branch, which clears bit 18, and with `& 0xfe07ffff` in the others, which keeps whatever
the last transfer left. The April 1999 build of the display driver has the same stores in its `vXferDMA_BS` (image `0x14670`).
Established for the writers; that the bit marks "this transfer has a flat buffer and is drawn as lines", read from where it is set
and clear, is inferred. **What the engine does differently with it is unknown**: no shipped path sends a textured pixel-transfer
line with the bit clear or the bit set on a quad, so nothing shipped depends on a difference. Emulator choice: ignore the bit and
draw every textured pixel-transfer line as a span, `x0` to `x1 - 1`, texel step one per pixel.

**The two passes that draw a masked bitmap.** A bitmap drawn with a mask (the NT 4.0 check boxes and radio buttons) reaches the
display driver as two source-and-destination blits with a host source of the screen's pixel format, one with ROP3 `0x88` (`SRCAND`)
and one with `0x66` (`SRCINVERT`). `vXferDMA_BS` takes the ROP3's low nibble plus one as the index into `_lHWLogicOp` (§5): `0x88`
gives 9 and word `0x10000000`, `0x66` gives 7 and word `0x60000000`, that is the GL codes 1 (AND) and 6 (XOR) in bits 31:28.
Each pass sends: the draw buffer `ulGdiColorFormat | 0x40000` (`0x24140000` at 32 bpp: type 4, depth 2, descriptor 2, span bit),
the logic-operation word, mode `0x10c0000` (bits 24, 19 and 18: logic operation, pixel transfer, texture), the texture packet with
word 1 `ulLnFormat` and three zero words (nearest, no wrap), the environment `0x62000000` 0 (as a screen copy, so the constant colour is
not read), the bias `0.5 0.5`, window parameters with mask 0, and one two-vertex line per source row with `s` the texel column and `t` the
row of the flat buffer (offset divided by 2048 bytes). `ulLnFormat` is `0xa4480000` in the April 1999 build, which the NT 4.0 media
carry (linear, type 4, depth 2, descriptor 9: its `bInitializeModeFields` stores `0x80480000` and id 9), and `0xa4580000`, id 11, in
5.2.4 (§2). Per pixel of the destination rectangle:

| Pass | Source `S` (texel of the flat buffer) | Destination `D` | Written |
|---|---|---|---|
| 1, `0x10000000` | the mask bitmap, in the device pixel format: all ones where the background shows, zero over the shape | the screen pixel | `D & S` |
| 2, `0x60000000` | the image bitmap: zero outside the shape, the shape's own colours inside | the result of pass 1 | `D ^ S` |

No pattern and no constant colour is read. Outside the shape pass 1 keeps `D` and pass 2 adds zero; inside, pass 1 leaves zero and
pass 2 leaves `S`. So **every shape pixel, the white interior included, is the image bitmap's texel**; the engine contributes nothing
the two bitmaps do not hold, and a disc that comes out black means the image bitmap's interior was zero in host memory when the
engine read it. Each pass maps the pages of its own bitmap (`CoGrmMapLinearBuffer`, start rounded down to the page, the in-page offset
carried in `s` and `t`), so mask and image are separate flat buffers. Established for the packets and the table; the reading of mask
and image from the ROP pair is inferred. In model runs the same packets give a correct radio button (grey ring, white interior, dark
dot when selected) after a cold boot at 1024 by 768 and 32 bits per pixel, and black discs after a boot at 640 by 480 and 8 bits per
pixel followed by a mode change; the next step is in [the open questions](../../questions/open-questions.md).

### Mono colour expansion

`vXfer1bpp@0x15322`: for each source scanline, one horizontal line of two port-A vertices (prim `0x20008000`, line width 1, from
`x0` to `x1` at row `y`), preceded by the pair `0x04841020` (pattern) and `0x04640020` (repeat word). The pattern word is up to
32 bits of the source row **bit-reversed per byte** (the table `_ajRev`: GDI's most significant bit is leftmost, the engine's
first pixel is the least significant bit), up to four bytes for a row of at most 32 pixels after alignment to the byte, rows
wider than that are split in 32-pixel pieces; the repeat word is `0x1f00 \| (x & 7)`, a pattern length of 32 in bits
15:8 (value 31) and the starting bit in 7:0. The foreground colour goes to `0x18e84020`; with the mode word `0xa000` (opaque
stipple, line stipple) the background goes to `0x91ca1020`; for `0xe2` ("transparent") the mode is `0x2000` alone and the
background is not written; `vXfer1bppInv` swaps. A new packet starts after 0x62 lines. The colours come from the
translation (`pulXlate[1]` the colour of a set bit, `pulXlate[0]` of a clear bit). The same repeat word `0x1f00` and 16 or 32 bit pattern
are used by `bPutGlyphInCache` and `vTextOutFW_P2C..P5C` for glyph rows. Immediates and the loop structure read;
inferred as a whole (partial read). `DrvStrokePath` (styled lines) writes the repeat word differently: `(length - 1) << 8 \|
0x2000000` with the start phase in bits 7:0 and `phase mod 3` in bits 17:16 (the line is drawn at three times the pixel
density: `xyDensity` 3); the alternate-style case uses `0x100` and pattern 1. Inferred.

**Which colour a pattern bit takes.** Three paths agree: a set bit selects the colour sent to `0x18e84020` and a clear bit
the colour of `0x91ca1020` when mode bit 15 is set. (1) `DrvRealizeBrush@0x17970` stores the colour of translation entry 1 in the
brush's second colour and entry 0 in the first, and `vFillStip` sends the first to `0x91ca1020` and the second to
`0x18e84020`. (2) `vXfer1bpp` sends `pulXlate[1]` to the colour port. (3) The glyph cache fills a glyph's set pixels with colour
0 (colour port) and the rest with `0xff` (`0x91ca1020`, `bPutGlyphInCache@0x2da2a`), and the later alpha test discards `0xff`
(below). This agrees with the reading in [packet-set.md](packet-set.md#engine-register-file-class-10). Inferred; the drivers are the only witness.

### Colour key

DirectDraw's source colour key (`DDBLT_KEYSRCOVERRIDE`, flag `0x10000` of `DdBlt@0x1f6ce`) is the alpha-test packet on the source
texel: `0x924a5040`, word 1 `(7 or 8) << 28 \| 0xa000000`, word 2 the key. `0xa000000` is function 5 in bits 27:25, which
`__glCoPassAlphaFunc` produces for GL_NOTEQUAL (the GL function minus `0x200`): the pixel is written when the source differs from the key.
The value in 31:28 is 8 for an 8-bit surface and 7 for 16 and 32 bit ones. The key is passed as the colour with its
channels expanded to eight bits by bit replication for 16 bpp
(`k5 << 3 \| k5 >> 2`, the code replicates the top three bits into the low three), as is for 32 bpp and 8 bpp.
Mode word bit 22 enables it. Established (`DdBlt` first 200 lines, `vCopyBlt`, `vStretchCopyBlt`, `vXferDMA_*`); the field readings are inferred:
31:28 reads as which channels take part (3 colour channels, or the index), and a 16-bit texel is compared after expansion
to eight bits per channel by replication, since the key is built that way. The `DDCKEYCAPS` the driver reports (`0x200`) is
the source-blit key only, with no destination key and no overlay key.

### Text

`DrvTextOut@0x2dfbe` caches each glyph bitmap in an 8-bit offscreen area, then draws the string as textured quads from
that area: mode `0x4c0000` (alpha test, texture, pixel transfer), alpha test `0x924a5040` with word 1 `0x8a000000` and
reference `0xff` (not equal to `0xff`), `0x93cc0080` word 1 `0x40100000` (type 8, depth 0, descriptor 2, the glyph area is
inside the screen buffer's own tiles), `0x91ea2040` `0x66000000` (environment function 3, type 3; the copy and the pattern
fill use type 1, `0x62000000`) and the colour for the text in `0x18e84020`. Box fills for opaque backgrounds are plain quads
under mode word `0`. The glyph cache is filled by `bPutGlyphInCache`: draw buffer `ulGdiColorFormat`, mode `0xa000`, prim
`0x20008000`, colour port 0, constant colour `0xff`, one two-vertex line per glyph row with the stipple pair above. The fixed-pitch
fast paths `vTextOutFW_P2C..P5C` write the bitmaps straight as stippled rows. Inferred (partial reading of
`DrvTextOut`, the cache routines read in the typed decompile).

**Text at 8 bits per pixel changes the draw buffer's type.** In the cached-glyph route (`DrvTextOut`, `cjHwPel == 1`) the driver does not
use the screen's format word `0` for the draw buffer: it sends `0x91aa0020` with **`0x30100000`** (colour type 6, the 8-bit luminance
type of [textures.md](textures.md#type-codes), depth 0, descriptor 2: the same screen buffer) and the text colour as
**`iSolidColor << 8`**, the palette index in bits 15:8 of the constant colour (`0x18e84020`). Every other 8 bpp draw sends the index
unshifted in bits 7:0 (the brush-cache points of `vPatRealize` send the pattern byte as is; the solid fills use the clear value or the
index as is). At 16 bpp the screen's own format and the 5551-spread colour are used, at 32 bpp the colour as is. The April 1999 build
stores the same pair (`movl $0x30100000` at image `0x35f8e` followed by `shl $8`). So a text pixel at 8 bpp is index
`(colour >> 8) & 0xff`, white text (index 255) is `0x0000ff00` and black text is 0. Established for both builds (the cached-glyph
route read in full in 5.2.4, the store pair in the April build's disassembly); that the engine writes bits 15:8 for a type 6 draw is
inferred, from the shift alone. An engine that takes bits 7:0 for every 8-bit draw writes 0 for every non-zero index: white
text black, black text unchanged. The fixed-pitch routines `vTextOutFW_P2C..P5C` store no type 6 word: the only `0x30100000` in the 5.2.4 image is `DrvTextOut`'s, and each of the four sends the screen's normal format word `0x91aa0020` ([8 bits per pixel page](../../software/windows/display-driver-8bpp.md)).

### Polygon, path, glyph and host-transfer routines read for the remaining 2D unknowns

The readings below are from the decompile of the NT 4.0 5.2.4 display driver, with the
Windows 2000 build compared by routine name ([the comparison](../../software/windows/w2k-opengl-driver-comparison.md)).

- **`vSolidTrapezoid@0x221e4`, `vStipTrapezoid@0x2268e`, `vPatTrapezoid@0x21be6`.** Each draws a convex polygon one scan line at a time from an edge walker
  (a Bresenham-style pair of edges with a numerator and a denominator, stepping the left and right x). Per scan line the solid routine sends two `0x18a33060`
  vertices, the left x and the right x minus one (inclusive span ends, the y word from the driver's table of per-line y words), and after `0xa4` scan lines it
  dispatches the node and starts a new one with the window-parameter packet `0x98250160`, the window origin `0x9845b020`, the mode word `0x18002020` and the colour register `0x18e84020`. A fast path
  runs when both edge slopes' remainders are zero (vertical edges, a plain rectangle). The stipple routine is the same with the right end exclusive
  (it uses the table entry at the end index rather than end minus one). The pattern routine sends `0x18a33068` vertices instead, which carry texture
  coordinates, and takes them from a second table (`s, t` per pixel column, with a sign-handling for negative columns), so the brush is an 8 by 8 texture
  sampled per span. Established for the solid routine (read in full); the stipple and pattern routines were compared against it line by line and differ only as stated: inferred.
- **`bFillSetup@0x22b32`, `bFastFill@0x231be`.** `bFastFill` removes a repeated closing vertex, requires at least three vertices, and tests with 28.4 fixed-point
  cross products that the outline is convex and monotone in y, returning failure otherwise (GDI's `EngFillPath` then draws it). It then calls `bFillSetup`,
  which sends (after a flush marker) the logic-operation packet `0x92ca9020` from `_lHWLogicOp` unless the ROP is the plain copy, the stipple or
  colour words (`0x91ca1020`, `0x91ea2040` and the pattern descriptor), and chooses the span routine: a polygon with more edges than a driver
  limit gets `vStipTrapezoid` with the primitive mode word `0xc0008000` (monochrome brush; `vSolidTrapezoid` with `0x28008000` for a solid one, `vPatTrapezoid` with `0x20008000` for a colour pattern), a smaller one `vTriFanPoly` (or `vTriFanPatPoly` for a brush pattern) with `0xa0000000`. The limits are the data words `0x148` (solid and monochrome) and `0xc5` (colour pattern) at `0x340b8` and `0x340bc`, read from the file ([rectangle-spans.md](rectangle-spans.md#32-vstiptrapezoid)).
  The 16-bit colour is first spread to 32 bits (red 31:27, green 23:19, blue 15:11) for the colour register. Established for the call and
  packet structure and the numeric limits; the convexity test read in part: inferred.
- **`DrvFillPath@0x23612`.** A path is first tried with `bFastFill` (convex, one subpath, a solid or realised-pattern brush); otherwise it
  scan-converts itself: `PATHOBJ_vEnumStart`/`bEnum`, `ConstructGET` (global edge table), `MoveNewEdges`, `XSortAETEdges` and `AdvanceAETEdges` (active edge table), one
  span run per scan line, clipped through `CLIPOBJ_cEnumStart`/`bEnum`, and falls to `EngFillPath` (two sites) when the brush needs the
  engine or the path is too complex. Packets sent: flush `0x98804000`, `0x91aa0020`, `0x91ca1020`, `0x91ea2040`, `0x92ca9020`, `0x93cc0080`. Inferred (call structure read).
- **`vTextOutFW_P2C`, `P3C`, `P4C`, `P5C` (`@0x2b372`, `0x2bbea`, `0x2c516`, `0x2ce58`).** The four fixed-pitch glyph-run routines have the same shape: `STROBJ_vEnumStart`/`bEnum` for
  the glyphs, `CLIPOBJ_cEnumStart`/`bEnum` for the clip, five packet-dispatch sites each. They differ in the cell width they handle (the suffix is read as the
  glyph cell width in bytes of the cached bitmap, inferred from the name and the shifts of the size field). Each glyph row goes to the engine as a stippled
  span from the glyph cache ([text](#text)). Inferred (call structure and loop shape).
- **`vXferDMA_BS@0x13722`, `vXferDMA_SB@0x148d0`, `vXferDMA_SB_Buf@0x14442`.** All three map the pinned host bitmap into the engine's linear
  space (`CoGrmMapLinearBuffer`), set up the pixel DMA once (`vSetupPixelDma@0x135ac`), send the textured-quad packet group of
  [the host-buffer transfers](#host-buffer-transfers-span-mode-and-the-and-and-xor-passes), call `DrvSynchronize` for the fence and unbind and free the buffer
  (`CoGrmUnbindBufferFromDescid`, `CoGrmFreeBuffer`). When the ppdev alpha-blend word is set they add the blend packet `0x928a7040` (see the alpha-blend note below). Established for the call sequence.
  The tail 2D questions that depend on what the engine does with these packets stay in
  [the open questions](../../questions/open-questions.md).

### Alpha blend in 2D: only the Windows 2000 display driver turns it on

The NT 4.0 display driver's four copy routines (`vCopyBlt`, `vXferDMA_BS`, `vXferDMA_SB`, `vXferDMA_SB_Buf`) send the blend packet `0x928a7040` when a ppdev word
(offset `0x7e0`) is non-zero, with the two payload words at `0x7e8` and `0x7e4`. **No instruction of the NT 4.0 binary stores to those three fields** (every operand with
displacement `0x7e0`, `0x7e4` or `0x7e8` in all 313 named routines was listed: 12 reads, no write), so the packet is not sent on NT 4.0 unless
the record is written through a pointer or a block copy that names no such displacement (none found). Established for the absence of a direct store; inferred for the packet never being sent. The Windows 2000 display driver (fields moved to `0x7e4`, `0x7e8` and `0x7ec`)
has a new `DrvAlphaBlend` hook (`@0x31918`) that, when the two rectangles are the same size, one surface is a device surface and a device field is above 1,
calls `vAlphaBlend@0x319ac` (otherwise `EngAlphaBlend`, which is also taken for a per-pixel alpha source, `AlphaFormat` equal to 1). `vAlphaBlend` stores the flag 1, the
`SourceConstantAlpha` byte of the blend function and the constant `0xba000000` into the three fields (the constant is stored at `0x31d05` and again at `0x31e5a`, one store on each of the routine's two paths, both `mov dword [ebx+0x7ec], 0xba000000` in the 5.2.4 Windows 2000 `sgcodd.dll`; no other store of it exists in the routine), then calls the host-bitmap-to-screen routine (`vXferDMA_BS`)
or the copy routine with the ROP `0xcccc`, and clears the flag. `0xba000000` is destination factor `0xb` (`GL_ONE_MINUS_CONSTANT_ALPHA`), source factor `0xa` (`GL_CONSTANT_ALPHA`), equation 0 (add)
([blend codes](draw-and-buffers.md)); the second word is the constant, whose low byte is the alpha. **So in 2D the engine's blend is on, with constant alpha, for a Windows 2000 host-bitmap-to-screen or screen-to-screen alpha blend, and (on the reading above) not on NT 4.0.** Established for the Windows 2000 routines (both read in full). A model must therefore honour the blend packet in the 2D packet stream of the Windows 2000 display driver.

## 5. The ROP2 table and the ROP3 reduction

The logic-operation word `0x92ca9020` has the hardware operation in bits 31:28. `sgcodd.dll` indexes a 17-dword table
`_lHWLogicOp@0x30b20` by the Windows `R2_*` number 1 to 16 (entry 0 is not used). Read from the file:

| `R2_` | 1 `BLACK` | 2 `NOTMERGEPEN` | 3 `MASKNOTPEN` | 4 `NOTCOPYPEN` | 5 `MASKPENNOT` | 6 `NOT` | 7 `XORPEN` | 8 `NOTMASKPEN` |
|---|---|---|---|---|---|---|---|---|
| word | `0x00000000` | `0x80000000` | `0x40000000` | `0xc0000000` | `0x20000000` | `0xa0000000` | `0x60000000` | `0xe0000000` |

| `R2_` | 9 `MASKPEN` | 10 `NOTXORPEN` | 11 `NOP` | 12 `MERGENOTPEN` | 13 `COPYPEN` | 14 `MERGEPENNOT` | 15 `MERGEPEN` | 16 `WHITE` |
|---|---|---|---|---|---|---|---|
| word | `0x10000000` | `0x90000000` | `0x50000000` | `0xd0000000` | `0x30000000` | `0xb0000000` | `0x70000000` | `0xf0000000` |

The value in bits 31:28 is the GL logic-operation code (GL enum minus `0x1500`: clear 0, and 1, and-reverse 2, copy 3,
and-inverted 4, no-op 5, xor 6, or 7, nor 8, equiv 9, invert 0xa, or-reverse 0xb, copy-inverted 0xc, or-inverted 0xd, nand 0xe,
set 0xf) with the pen or source as the GL source: every entry above is the GL code that computes the named R2 function.
Established for the table (read from the file, the mapping to GL names checked entry by entry); that the engine implements GL semantics is inferred.

The drivers reduce a ROP3 `r` to an R2 index by `((r >> 2) & 0xc) + 1 + (r & 3)` for fills (the operation does not
depend on the source) and `(r & 0xf) + 1` for copies (which do not depend on the pattern); `PATCOPY` (`0xf0`) gives 13,
`BLACKNESS` 1, `WHITENESS` 16, `DSTINVERT` (`0x55`) 6, `NOP` (`0xaa`) 11; `vFillSolid` returns without a packet for it, while `vCopyBlt`, `vFillPat` and `vFillStip` send `0x50000000`. The ROP2
packet is skipped for index 13 and the mode word's bit 24 (logic operation) is set otherwise. Established for `vFillSolid@0x11cc6`,
`vCopyBlt@0x12e30`, `vFillPat@0x12846` and `DrvBitBlt@0x10726`; inferred for `vFillStip@0x12282`, read in part.

## 6. DirectDraw, overlay and video

- **Capabilities** (`DrvGetDirectDrawInfo@0x1f4c9`, read in full): `dwCaps` `0x044a0240`, `dwCKeyCaps` `0x200`, `dwFXCaps` `0x15400` (stretch and shrink in x and y only),
  `ddsCaps` `0x250`; plus `0x100` in `dwCaps` and two FOURCC codes (`YUY2`, `UYVY`) when the mode is not 8 bit and the engine
  floating-point save and restore entry points exist (`EngSaveFloatingPointState`, `EngRestoreFloatingPointState`). Decoded
  against the public DirectDraw header: block transfer, stretched block transfer, colour fill by blit, source colour key, read scan
  line, and a "vertical blank" item; FOURCC block transfers; surfaces: primary, off-screen, flippable. The routine returns 0 (no DirectDraw) when bit `0x10` of the debug word at `0x34244` is set or the stereo field at `+0x614` is non-zero; FOURCC and YUV also need the field at `+0x7cc` above `0x20002` and a non-8-bit mode (`0x1f4cc`..`0x1f56e`), a field not identified.
  **No overlay (`DDCAPS_OVERLAY`), no destination key, no alpha capability, no video port bit.** The `0x4000` bit
  `DdBlt` tests on a surface is `DDSCAPS_VIDEOMEMORY`; the driver supports a YUV surface only as the source of a blit, in video
  memory, at x offset 0 (`DdCreateSurface@0x1ff28`). Established for the raw values and the routine's rules; the decode of the FX and key bits against the public header is inferred (not checked beyond the raw values).
- **Video on the engine**: video playback to the NT desktop is "blit with colour space conversion" through
  `CoYUVBlt_S2S`: a YUY2 or UYVY surface (type 14 or 15, 16 bits per pixel, as a texture with the colour matrix on) rendered into the
  screen, by way of a scratch rectangle and a second pass or a direct strip. The **matrix** is the table `CoMatrixYUV2RGB@0x33d24`: twenty floats
  `1.164383, 1.596027, 0, 0, -0.870788, 1.164383, -0.812969, -0.391762, 0, 0.529591, 1.164383, 0, 2.017231, 0, -1.081389, 0, 0, 0, 1, 0`
  then two words `0` and `0xffffffff` (the 22 words of `0x944c42c0`). The coefficients are the studio-swing BT.601 conversion
  (255/219 = 1.164383, 1.596027, 0.391762, 0.812968, 2.017232). Read as four rows of five: row 0 is red (`1.164383`, `1.596027`
  on the Cr slot, then `0, 0`, offset `-0.870788`), row 1 green (`1.164383`, `-0.812969` on Cr, `-0.391762` on Cb, `0`, offset
  `0.529591`), row 2 blue (`1.164383`, `0`, `2.017231` on Cb, `0`, offset `-1.081389`), row 3 an alpha pass-through (`0, 0, 0, 1, 0`).
  The red and blue offsets are `-(16 * 1.164383 + 128 * k) / 256` with `k` the Cr or Cb gain; the green offset is
  `(128 * (0.391762 + 0.812969) - 16 * 1.164383) / 256`. Established (table read); the BT.601 reading and the row-major
  application are inferred; how the engine orders the YUY2 samples into Y, Cb, Cr is unknown: the driver only sends type 14 for `YUY2` and 15 for `UYVY`
  ([nt-display-driver-video.md](../../software/windows/nt-display-driver-video.md#ddblt-and-the-yuv-blit)), and no shipped software depends on more.
  Scaling is the texture filter: nearest (word 2 of `0x93cc0080` is 0 in the 2D routines), so a stretched YUV blit
  does not interpolate (inferred).
- **Overlay plane.** The 8-bit overlay of the display back end (`ovr_control`, `0x20008`) is not a DirectDraw feature. The display driver
  uses it for an OpenGL layer plane (descriptor 5, `bHasOverlay` from mode flag `0x10`, double-buffered with descriptor 6 when
  flag `0x2000`) and for the software pointer (`vSetOvrFetch@0x1af5a` starts the fetch with bit 0 only when the
  cursor state or an OpenGL window needs it and stops it by writing the pointer without the bit). Established
  ([display-engine.md](display-engine.md#overlay-normal-plane-did)). Scaling, colour keys and YUV in the overlay are not used by any shipped software.
- **Flip.** `DdFlip@0x1fc54` is the miniport IOCTL `0x232080` (12 bytes in, 4 out); the 4-byte answer is the frame control word the next
  retrace should load. `ddrvalUpdateFlipStatus@0x1e514` compares it with the live copy at `+0x30008`; the driver answers
  `DDERR_WASSTILLDRAWING` until they agree. Established.
- **Video input and output.** The graphics blocks have none of it in the display back end. The Livid driver `sgilivid.sys` (disk 2 of the SGI
  digital media pack 5.2.2 for NT 4.0, 17,648 bytes, build 2001-10-29) maps four windows of `0x80` bytes each, at
  physical `0xf8000000`, `0xf9000000`, `0xfa000000` and `0xfb000000`, each with a second 8-byte mapping (that channel's time-stamp and counter pair: `0xff001340` for `0xfa000000`, `0xff001348` for `0xfb000000`, `0xff001350` for `0xf8000000`, `0xff001358` for `0xf9000000`) and a third 8-byte mapping at `0xff001200`
  (mapped again for each channel, read only), interrupt vectors `0x12`, `0x13`, `0x10` and `0x11` in that order, and a fifth device, `\Device\sgiliglobal`, that maps `0x90` bytes at `0xf8000000`. It creates four devices named `sgilivideoin1`, `sgilivideoin2`, `sgilivideoout1`, `sgilivideoout2` in the order
  `0xfa000000`, `0xfb000000` (flag 0) then `0xf8000000`, `0xf9000000` (flag 1). It locks user pages with an MDL and reads their
  physical addresses (`MmProbeAndLockPages`, `MmGetPhysicalAddress`), so the ports DMA to host memory by physical address.
  Established for the addresses, sizes and calls (the driver's init at `0x10d68`, image base `0x10000`); that the flag is
  direction and that the interrupts are Cobalt pins 16 to 19 are inferred. The pair and the `0xff001200` block are not video registers: they lie in the Lithium audio engine's
  page (`0xff001000`, the pair array from `+0x300` and the 64-bit system time counter at `+0x200`), which the video driver reads to time-stamp frames; the Lithium pages
  in the chips repository own them. **The `0xd0080000` capture words of the display back end are not this
  hardware's registers**: neither this driver nor the NT or Windows 2000 display drivers touch them. The register layout of the four ports is not decoded here; the chips repository's video input and output page reads the same driver's registers, DMA and interrupts
  ([questions](../../questions/open-questions.md)).

## 7. What a guest can see exactly, and what may be approximated

**Bit-exact (a model must give these results).** Grades: what the driver writes is established for every item; the engine's side is inferred unless stated.

1. Every ROP2 of §5 applied to 8, 16 and 32 bit pixels in a fill, a copy and a host transfer, including `XOR`, `INVERT`,
   `NOP` (no write) and the copy of overlapped regions equal to a `memmove`. Table: established; engine reading inferred.
2. Rectangle coverage of quads: pixels `[left, right) x [top, bottom)`. Inferred (the vertices are established).
3. The rectangle clear: 32-byte rows, left, middle, right edge masks, value replication. Packet established; engine reading inferred.
4. Mono expansion: bit order (bit 0 leftmost), start phase `x & 7`, foreground, background, transparent mode `0xe2`. Inferred (partial read).
5. Pattern and stipple alignment to the brush origin (`x & 7`, `y & 7`) and the 8 by 8 wrap; texture coordinate `(2x + 1) / 16`.
   Pattern fill established; stipple inferred.
6. Colour key: source texel not equal to key, after the 5 to 8 bit replication for 16 bpp. Packet established; field readings inferred.
7. 16-bit and 32-bit pixel layouts of §2, and the 16-bit colour spread of `vFillSolid`. Established for what the engine receives.
8. The YUV to RGB matrix of §6 and the `YUY2` / `UYVY` channel order, to the rounding the engine uses. Matrix established;
   channel order and rounding unknown.
9. The fence: bit 0 of the node's first byte clears when the engine is done, the serial the miniport sees reaches the last one
   sent, and a flush-marker packet with sync flags completes. Established as the driver's rule.
10. The `0x2000`-byte pitch of the CPU window onto the screen after a `DrvSynchronize`. Established for 8 bpp.

**May be approximated** (nothing shipped reads the difference): line rasterisation rules for sub-pixel coordinates (GDI path
vertices carry 1/16 pixel; the OpenGL driver's sub-pixel precision is in [family-comparison.md](family-comparison.md#2-pixel-and-texture-formats-ids-tiles-state-codes)); stretch sampling (nearest at texel centre with bias 0 is what the driver asks for, but GDI stretch
tolerance is loose); the order in which an engine writes pixels within a quad other than the copy direction; whether the
engine clips to the one-rectangle screen mask (never needed by the routines read); any use of the interrupt flag of a
packet beyond completing it; timing.
