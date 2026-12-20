# Cobalt graphics against the other SGI graphics families

Whether the Visual Workstation's rendering engine (Cobalt) and display back end (Arsenic) share a design with SGI's other
graphics families, and what a model of those families can be reused for. Back to the [overview](README.md).

Every row cites a page of this repository and a page of the other family's repository. Grades are this repository's three
([AGENTS.md](../../AGENTS.md)). The comparison is between two sets of readings. When both sides' drivers write the same
value, the table says "driver-written value matches": that is what was read on each side, not a claim about the hardware.
What the hardware does with the value is **inferred** on Cobalt (no document describes the engine), and several of the
CRIME counterparts are themselves graded inferred, so a match does not raise either grade. That the two come from one design
is at best **inferred**. Anything argued from a name, a layout that looks alike or the shape of a driver is **inferred**;
where only one side is known it is **unknown**.

## Short answer

| Question | Answer | Grade |
|---|---|---|
| Is Arsenic a display chip of another family? | Its registers match the O2's GBE offset for offset wherever both are known, and it carries the same identity word. Whether it is a particular GBE revision is not settled: the evidence is consistent with revision 2 and does not show it (section 3). | register match established (offsets and fields); same design inferred |
| Does the engine share a design with another family? | Partly with CRIME, the O2's engine: the same state-word codes, a largely overlapping mode word, five clip rectangles and a clip-ID word, the same 512-byte by 128-line tile for the display layout, the same naming of the driver's per-board back end. Not the transport, not the translation table (the engine's tiles are per buffer, 4 KB to 1 MB), not the context-switch method. The state codes are also shared with IMPACT's pixel processor, so they look like a general SGI convention and are weak evidence of a CRIME-specific design. | driver-written values match; shared design inferred |
| Any relation to IMPACT, VPro, InfiniteReality or the ATI parts? | IMPACT's pixel processor shares the state codes (below). VPro uses different equation and factor codes. InfiniteReality was not compared at code level. Otherwise only ideas in common (a table of page frames, a context save into host memory, a chained command list). | inferred (weak) |
| Could one scan-out model serve both? | Yes for the GBE-shaped block, with the Cobalt-only items of section 3 added. | inferred |
| Could one engine model serve both? | No. A CRIME engine model can supply the pixel pipeline's codes and arithmetic, but Cobalt needs its own front end (packet queue, translation table, geometry stage, context switch). | inferred |
| Do SGI's patents of the period describe Cobalt? | None names it. One unified-memory patent describes the O2's architecture, which Cobalt matches on four points and departs from on three; one packet-interface patent matches the queue protocol on five points and departs on the stop at an interrupt flag (section 7). The cache patents say nothing about Cobalt. No row moves. | inferred for the queue protocol and the architecture family; no fact supplied |

## What was read

The Cobalt pages of this repository, and for the others the pages (and the generated register tables and annotated headers)
of [crime](https://github.com/jamesbraid/crime) (O2 CRIME, GBE and MTE), [gr4](https://github.com/jamesbraid/gr4) on its
`origami-re` branch (IMPACT and MGRAS), [odsy](https://github.com/jamesbraid/odsy) (VPro),
[gr2](https://github.com/jamesbraid/gr2) on its `origami-re` branch (Express and Elan graphics of the Indigo), [kona](https://github.com/jamesbraid/kona) (InfiniteReality), [voyager](https://github.com/jamesbraid/voyager) (the ATI R300
parts of the Onyx4), [psitech](https://github.com/jamesbraid/psitech) (the RAD4 board) and
[chips](https://github.com/jamesbraid/chips) (the Cobalt memory controller and HAL pages). Only pages and register tables
were used; the vendor-derived listings that some of those repositories also carry were not.

Section 7 is separate: it reads seven SGI patent documents of 1996 to 1998, not these repositories. Section 8 compares GR2 from its quick answers, survey and host-contract pages. The document library holds no published GR2 material beyond what the gr2 pages cite, so no other source was added.

Not compared:

- **PsiTech RAD4.** A frame buffer card with a PLX bus bridge and an IBM RAMDAC and no draw engine
  ([README](https://github.com/jamesbraid/psitech/blob/main/README.md)). It has nothing in common with the Cobalt engine and
  its RAMDAC is a PC part, not a GBE.
- **Voyager (ATI R300 and R350).** A PC design whose OpenGL layer is the vendor's own
  ([README](https://github.com/jamesbraid/voyager/blob/main/README.md)). It shares no format with Cobalt (below); it appears
  only as a contrast.

## 1. Packet and command formats

The shapes side by side:

| | Cobalt | CRIME (O2) | IMPACT (Octane, Indigo2) | VPro (Octane2) | InfiniteReality (Onyx2) | ATI R300 (Onyx4) |
|---|---|---|---|---|---|---|
| How work reaches the engine | packets in main memory, fetched by DMA; the host never writes engine registers except to start and kick ([graphics-engine.md](graphics-engine.md)) | host stores register address and data pairs into a mapped interface buffer; a store with the start-alias bit commits a primitive ([registers](https://github.com/jamesbraid/crime/blob/main/devices/re/registers.md), [opengl.md](https://github.com/jamesbraid/crime/blob/main/software/opengl/opengl.md)) | 32-bit stores to a command port; display lists are DMA from host memory ([gl-commands.md](https://github.com/jamesbraid/gr4/blob/origami-re/software/opengl/gl-commands.md), [HQ3.h](https://github.com/jamesbraid/gr4/blob/origami-re/devices/hq3/HQ3.h)) | 32-bit command words to a FIFO, DMA by descriptor ([words.md](https://github.com/jamesbraid/odsy/blob/main/devices/buzz/words.md), [dma](https://github.com/jamesbraid/odsy/blob/main/devices/dma/README.md)) | command tokens, DMA by kick command ([tokens](https://github.com/jamesbraid/kona/blob/main/formats/token/format.md), [hip](https://github.com/jamesbraid/kona/blob/main/devices/hip/README.md)) | ring buffer with write and read pointers ([r300-kernel-dma.md](https://github.com/jamesbraid/voyager/blob/main/software/kernel/r300-kernel-dma.md)) |
| Header word | class in 31:30, window address in 31:21, engine register index in 20:12, dword count in 11:5, instance in 4:0 | none: the register offset is the address | class in 31:16 or an inline-block bit, opcode in 15:8, payload bytes in 7:0 | slot, operand count and opcode packed in the word | token number plus operands | type and count fields of the public PM4 format (not decoded in the voyager pages) |
| Completion | ownership bit in each link word, engine clears it; two interrupt causes | status word bits (idle, FIFO pointers), FIFO-level interrupts | status and flag words, polled | polled and interrupt | completion event | read-pointer write-back |

Findings:

- **Same register-file idea, different carrier.** Cobalt's header addresses a register file by index and carries a count, so a
  packet is a block write into engine registers. CRIME writes the same kind of register file one register at a time through
  its interface buffer. The register contents are alike (next bullet); the framing is not, and nothing in the Cobalt header
  repeats a CRIME offset or a bit field. Grade: framing differs, established as a comparison of two layouts; no shared opcode
  numbering found.
- **A largely overlapping mode word.** Cobalt's pixel-pipe mode word ([packet-set.md](packet-set.md#pixel-pipe-mode-word-0x80003020))
  and CRIME's `DrawMode` are the same kind of register. Both carry enables for texture, fog, alpha test, blend, logic
  operation, dither, smooth shading, polygon, line and opaque stipple, colour mask, depth test, depth mask, stencil and a
  pixel-transfer enable. Cobalt has no bits for scissor, coverage, anti-aliased lines, a GL-mode bit or the per-byte write mask
  that CRIME has; Cobalt alone has depth offset, separate specular sum, a colour matrix enable and a "partial colour mask"
  bit. The order and bit positions differ (Cobalt counts down from bit 31 with stencil first; only smooth shading sits at bit
  16 in both), and both have an opaque-stipple enable (Cobalt's vendor field is `enOpaqStipple`; CRIME's is bit 17). Grade:
  inferred shared lineage; no bit-for-bit match beyond one bit. Source: [CRIME_RE.h](https://github.com/jamesbraid/crime/blob/main/devices/re/CRIME_RE.h), `DM_*` constants.
- **Per-primitive registers.** Both have a primitive word with a primitive type field and an edge or width field, a stipple
  register set (line repeat and pattern, polygon pattern), a scissor and a window origin. CRIME's primitive type values are
  point 0, line 1, triangle 2, rectangle 3; Cobalt's go in 31:29 as 0 points (display driver), 1 lines, 2 line strips, 3 triangles, 4 strips, 5 fans and 6 rectangle spans (display driver only)
  ([draw-and-buffers.md](draw-and-buffers.md#primitive-mode-word), [rectangle-spans.md](rectangle-spans.md)). Different. Grade: established difference.
- **Five clip rectangles and a clip-ID plane.** Cobalt's window-parameter packet is a thermometer-coded valid mask
  (vendor name `scrMaskMode`), five corner pairs (`scrMask`) and a clip-ID word (`cidMode`)
  ([packet-set.md](packet-set.md#window-parameter-packets)). CRIME has five screen-mask rectangles, a clip-mode word with
  per-mask enable and inside-select bits, and clip-ID test and map bits backed, probably, by the four-register table at `+0x16e0` that the public driver header calls clip-ID (CRIME's own page calls it the colour-index table, CID; which name is right is unverified)
  ([registers.toml](https://github.com/jamesbraid/crime/blob/main/devices/re/registers.toml), `scrmask` and `clipmode`;
  [memory.md](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md)). The count, the names and the idea agree; the encodings differ
  (Cobalt takes y in 31:16 and a reduced maximum, CRIME's mask words are 64 bits). Grade: inferred shared design.
- **Chaining.** Cobalt's link word (length 11:3, next position 31:12, interrupt and sync flags 2:1, owner bit 0) chains
  packet buffers; no return or call is seen. IMPACT chains display-list segments with jump, push and return commands and a table of
  32-bit page frame numbers ([HQ3.h](https://github.com/jamesbraid/gr4/blob/origami-re/devices/hq3/HQ3.h), display lists).
  Nothing to reuse; the only similarity is that both walk memory the host described by page frames. Grade: inferred,
  by analogy only.
- **Doorbell and ownership.** Cobalt's start write (`0x10000`, position in 31:12) and doorbell (`0x10008`) have no equivalent
  elsewhere. The nearest are CRIME's start alias (commit by writing a register at an offset) and the R300's write-pointer
  update. No ownership bit cleared by the engine appears in the other families' pages that were read. Grade: unknown whether any
  other SGI design used one; a 1997 patent describes such a bit and a polling engine ([section 7](#7-sgi-patents-of-the-period)).
- **Geometry in the engine.** Cobalt's engine can transform, light (up to four lights) and take vertex attributes on two
  vertex ports; the host does only what the driver's rules leave ([draw-and-buffers.md](draw-and-buffers.md#who-does-what)).
  CRIME has no geometry stage: the host transforms, lights and clips and sends window coordinates
  ([opengl.md](https://github.com/jamesbraid/crime/blob/main/software/opengl/opengl.md), first section). IMPACT, VPro and InfiniteReality all
  have geometry engines but take GL-level commands (vertex, normal, colour words), a model Cobalt's vertex-attribute packets
  resemble in outline only. Grade: established difference from CRIME.

## 2. Pixel and texture formats, ids, tiles, state codes

State codes are where the strongest match is. The values below were read from the same kind of place (the driver's setter, the
whole routine) on both sides.

| Item | Cobalt | CRIME | Verdict |
|---|---|---|---|
| Comparison function (alpha, depth, stencil) | GL enum less `0x200`: 0 never to 7 always | the same; depth func in 27:25, alpha in 11:8 | **value match**, field positions differ. Driver-written values match; CRIME grades the stencil function codes inferred |
| Blend equation | add 0, min 1, max 2, subtract 3, reverse subtract 4 | the same, bits 11:8 | **bit-for-bit match** of the codes. Driver-written values match |
| Blend factors | zero 0, one 1, the other operand's colour 2 and 3, source alpha 4 and 5, destination alpha 6 and 7, constant colour 8 and 9, constant alpha 10 and 11, alpha saturate 12 (source only) | the same table, including the saturate code 12 and the swap of destination colour and source colour between source and destination fields | **bit-for-bit match.** Driver-written values match. IMPACT's pixel processor header lists the same codes 0 to 7 and then diverges (saturate is 8, constants 9 to 12), so only the lower half is common to all three. Both Cobalt's and CRIME's drivers also replace destination-alpha factors when the buffer has no alpha (destination alpha to one, one-minus-destination-alpha to zero), which is a stronger link than the table alone. Cobalt packs destination 31:28, source 27:24, equation 23:20; CRIME packs equation 11:8, source 7:4, destination 3:0 |
| Logic operation | GL enum less `0x1500`, 16 codes | the same, bits 3:0 | **value match.** Driver-written values match; CRIME grades its logic-operation codes inferred (its specification table has no codes), and IMPACT's pixel processor header has the same 16 |
| Stencil operations | keep 0, zero 1, replace 2, incr 3, decr 4, invert 5 | the same enumeration | **value match**; the fields run in opposite order (Cobalt: pass, depth fail, stencil fail from bit 31 down, then function, read mask, reference; CRIME: reference, read mask, function, then stencil fail, depth fail, pass), so the whole word is mirrored. Driver-written values match; CRIME grades the stencil fields inferred, and IMPACT's pixel processor header has the same six operation codes |
| Alpha reference | float times 255 plus 0.5, truncated | truncated, no half added | differ in rounding. Established |
| Minification filter | none 0, linear 1, nearest and linear mipmap 2 to 5 | same six codes, 9:7 | **value match.** Driver-written values match |
| Magnification filter | one bit | one bit, bit 6 | match. Driver-written values match |
| Texture environment | modulate 0, decal 1, blend 2, replace 3; add 4 added | modulate 0, decal 1, blend 2, replace 3 | **value match** for 0 to 3. Driver-written values match |
| Wrap | repeat 0, clamp 1, clamp to edge 2 | clamp 0, repeat 1, clamp to edge 2 | repeat and clamp **swapped**; edge matches. CRIME's driver also sends its repeat code (1) for border clamping, which its page marks unexplained. Driver-written values compared |
| Texel type and depth | 4-bit type, 2-bit depth (0 8-bit, 1 16-bit, 2 32-bit) | 4-bit type, 2-bit depth (16 and 32 only, depth is log2 of bytes) | depth codes match for 16 and 32 bits. The type values do not: Cobalt 2 is RGB5A1, 3 is RGBA4, 4 is RGBA8, 6 luminance, 7 luminance-alpha, 8 alpha or intensity; CRIME 1 RGB, 2 RGBA, 4 RGBA4, 5 alpha, 6 intensity, 7 luminance, 8 luminance-alpha. Looks alike, **differs**. Driver-written values compared |
| Level of detail | max level 31:28, min level 27:24, three-bit fraction size | `maxLevel` 13:10, `mapLevel` 17:14 (a table slot), no fraction field | similar idea, different words. Inferred |
| Depth and stencil word | 16 or 24 bit depth; with 24-bit depth the stencil is in the top byte of the same 32-bit word (the driver's clears and transfers, [opengl-depth-stencil-fog.md](../../software/windows/opengl-depth-stencil-fog.md)); 16-bit depth with stencil is open | 24-bit depth in bits 23:0 and 8-bit stencil in 31:24 of one word, 25.12 stepper | the 24 plus 8 layout matches CRIME's and IMPACT's pixel processor header. Driver-written layout for Cobalt (what the engine does with it is inferred); unknown for 16-bit depth with stencil (section 6) |
| Colour pixel layouts | 8-bit index, 5551 with red in the top bits, 8888 red first | 8-bit index, 5551, 8888 (RGBA, red in 31:24 of a flat colour) | partly agree. Cobalt puts the spare bit at bit 0 (red 15:11); CRIME's specification draws alpha at bit 15 (A1_RGB5) while a public NetBSD driver agrees with Cobalt, and the CRIME page leaves it unresolved ([registers.toml](https://github.com/jamesbraid/crime/blob/main/devices/re/registers.toml), `PIXEL_A1_RGB5`). Inferred on both sides; unresolved |
| Texture sizes and tiles | 128-byte or 512-byte tile rows; tile of 1, 4, 16, 64 or 256 pages set by the descriptor ([textures.md](textures.md#tile-geometry-of-a-level)) | one fixed tile: 64 KiB, 512 bytes by 128 rows, for frame buffers and textures; a fixed start table and a shared tile for levels of 64 texels or less ([memory.md](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md), texture level layout) | the 512 by 128 tile is shared as the display's layout (and for frame-buffer surfaces); the engine's tiles are per buffer, 4 KB to 1 MB, and the variable tile and the 128-byte row are Cobalt's own. Both hold small levels in a shared tile (Cobalt: up to 16 by 16 in one 4 KB page; CRIME: 64 or fewer in one 64 KiB tile). Established as layouts; the engine's reading of either is inferred |
| Descriptor ids | six-bit descriptor id in 24:19 (colour, texture) and 28:23 (depth), indexing 64 descriptors | buffer mode words select a TLB group; texture slots are a fixed table | no match. Established |
| Translation table | 2048 entries of 8 bytes, each the 4 KB frame of a tile's first page, plus 64 descriptors | 64-bit registers holding four 16-bit entries (64 KiB tile numbers, bit 15 valid): three groups of 256 for the two colour buffers and the depth buffer, 28 registers (112 entries) for textures, and linear tables of 32-bit page frames | different structure and entry width. Driver-written layouts compared. The CRIME page does not assign the three groups to colour and depth with certainty, so neither does this one |
| Vertex coordinates | 1/64 pixel (the driver's `subpixelBits` is 6), floats | 19-bit fixed point, six sub-pixel bits, biased floats | same sub-pixel precision. Inferred (both are a driver constant) |

The other families, in these tables:

- **IMPACT's pixel processor** ([PP1.h](https://github.com/jamesbraid/gr4/blob/origami-re/devices/pp1/PP1.h)) has the same 16
  logic-operation codes, comparison codes 0 to 7, stencil operations 0 to 5, blend factors 0 to 7 (then saturate at 8 and the
  constants at 9 to 12, so it diverges from Cobalt and CRIME from code 8 up), and a 24-bit depth plus 8-bit stencil word
  (depth in 23:0, stencil in 31:24). Its field positions are its own. Header values; the grade of each was not checked.
- **VPro** uses a six-bit factor code table (zero 0x00, one 0x08, source alpha 0x18 and so on) and equation codes where
  subtract is 6 and reverse subtract 7 ([BUZZ.h](https://github.com/jamesbraid/odsy/blob/main/devices/buzz/BUZZ.h), blend
  word), and a six-bit texture format index with 50 defined values
  ([texture-formats.md](https://github.com/jamesbraid/odsy/blob/main/devices/texture/texture-formats.md)). No value agrees
  with Cobalt's.
- **InfiniteReality** keeps its blend and logic state in a word with a four-bit logic operation, four-bit blend factors and
  three-bit stencil outcomes ([RM.h](https://github.com/jamesbraid/kona/blob/main/devices/rm/RM.h)). The field widths are
  compatible with the same codes; the code tables themselves were not compared. Unknown.
- IMPACT's attribute headers carry component count and source type in the header word
  ([gl-commands.md](https://github.com/jamesbraid/gr4/blob/origami-re/software/opengl/gl-commands.md)); Cobalt's vertex packets carry an attribute mask in the
  instance bits. Same idea, no common value.
- The R300's macro tiles are 2048 bytes of 32-byte micro blocks with a swizzle
  ([tiled-scanout.md](https://github.com/jamesbraid/voyager/blob/main/devices/display/tiled-scanout.md)). Nothing like the 512 by 128 tile.
- No other family's pages describe a 128-byte tile row. Unknown whether any does.

Reading across the table: Cobalt, CRIME and IMPACT's pixel processor agree wherever the code is a GL enumeration with a fixed
ordering (comparison functions, blend equations and the low blend factors, logic operations, stencil operations). That looks
like a general SGI convention, and the GL enumerants' order would give any designer a cheap decode, so the matches are weak
evidence that Cobalt and CRIME share a design. The stronger CRIME-specific links are the mode word, the five clip rectangles
with a clip-ID word, the no-destination-alpha substitutions, the filter and environment codes (which IMPACT's pages were
not compared on), and the driver naming (section 5); even those are **inferred**.

## 3. Display back end

**Arsenic's registers match the GBE's; which GBE revision it is stays open.** The pieces:

- Same register offsets for the registers both drivers use, and the fields they write: control and status `0x000`, dot clock
  `0x004`, monitor and panel I2C `0x008` and `0x010`, identity `0x014`, the timing block at `0x10000` (including the hblank
  constants), overlay, frame and DID control at `0x20000`, `0x30000` and `0x40000`, window mode table `0x48000`, colour map
  `0x50000`, colour-map FIFO `0x58000`, gamma `0x60000`, cursor `0x70000`, capture `0x80000`. Compare
  [display-engine.md](display-engine.md) with [registers.toml](https://github.com/jamesbraid/crime/blob/main/devices/gbe/registers.toml)
  (`OFF_*`). Established for the offsets and the fields both drivers write. Registers the O2 pages do not list, `config`
  at `0x018` and `bist` at `0x01c`, are Cobalt-only as far as these pages go.
- Same identity word `0x666` at `+0x14`, accepted by both the O2's kernel probe and the NT miniport. That is a match of a
  value, and the strongest single sign of one design.
- **Revision: consistent with revision 2, not evidence for it.** The GBE 1.1 specification's part reads 1 in the low nibble of
  `+0x000`; IRIX tests for 2 or more to pick the second-generation window tables (an `ar` prefix there), the 6144-entry colour map
  and a colour-map FIFO rule ([GBE.h](https://github.com/jamesbraid/crime/blob/main/devices/gbe/GBE.h),
  [gbe.md](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md)). On the Cobalt side three things look like
  revision 2 and none is evidence. The registry's "Display Engine: 002" is linked to the nibble at `+0x000` only by assumption
  ([board-data.md](board-data.md) says the relation is not known). The 6144-entry map is a header declaration that Linux
  gives for every revision. The FIFO status `0x3f` is the value a model returns to satisfy the four readers, not an
  observation, and the readers fit the revision 1 rule better: NT exits its wait on zero or on 0x30 and above, the PROM accepts
  zero, and the O2's revision 2 rule never accepts zero ([display-engine.md](display-engine.md#colour-map-gamma-cursor-video-capture)).
  Grade: **unknown** which GBE revision Arsenic corresponds to, if any. The `ar` prefix against the NT driver's `as` prefix is
  a hint, not evidence.
- Same tile geometry: 512-byte rows by 128 lines, 64 KiB tiles, 16-bit tile-list entries that are the physical address shifted
  right by 16, a frame size word with whole tile columns in `[12:5]`, a 32-byte-unit remainder in `[4:0]`, depth in `[14:13]`
  and a FIFO-reset pulse, a shadow control word copied to a live twin at vertical blank, DMA enable in bit 0 polled by
  software. [crime frame registers](https://github.com/jamesbraid/crime/blob/main/devices/gbe/registers.toml) against [display-engine.md](display-engine.md#overlay-normal-plane-did).
  Established for the layout on both sides.
- Same cursor block (position, control, three colours at `0x70008`, a 64-dword glyph at `0x78000`, a 32 by 32 pixel image
  of two bits per pixel), same colour packing `R<<24 | G<<16 | B<<8`, same timing-window registers and the same
  scanline-interrupt pairs (`vt_intr01`, `vt_intr23`) that both drivers park at `0xfff`. Established for offsets and packing;
  the cursor's behaviour on Cobalt is inferred from the GBE because only the NT display driver writes it.
- Same I2C convention: bit 0 SDA, bit 1 SCL, a written 1 pulls the line low, a read of 1 means the line is low (both
  buses). The crime page grades the O2 convention inferred because the specification does not say; the Cobalt NT routines
  establish it for Cobalt. A model of one can take the other's rule.
- Same DID table: 32 window entries with buffer mode in `[1:0]` and pixel type in `[4:2]`. Cobalt lists types 0 to 7. The
  crime page lists 0 to 7 as well: type 3 (RGB4) comes from the GBE 1.1 specification and 6 (RGBA5) and 7 (RGB10) are named
  only by the Linux header.
- **A conflict in the power bits.** In the GBE specification (crime's `VT_6` word) bit 1 of `vt_flags` forces vsync low and
  bit 3 forces hsync low. Cobalt's DPMS reading takes bit 1 as horizontal and bit 3 as vertical, from the order of the VESA
  states ([display-engine.md](display-engine.md#video-timing-block-0x10000)). The two disagree; if Arsenic follows the GBE,
  Cobalt's reading is reversed. Unresolved, inferred on both sides.

What differs or is Cobalt-only, so one scan-out model needs these:

| Item | Cobalt (Arsenic) | O2 (GBE) | Grade |
|---|---|---|---|
| Linear frame buffer | `frm_control` bit 1, pointer in `[31:9]` is the buffer's address shifted right 9 (set by Linux and both Windows 2000 drivers, not by the 5.2.4 NT miniport); the line pitch follows the width register's remainder field: whole 512-byte tile columns when the remainder is set, the visible width in bytes when it is clear ([display-engine.md](display-engine.md#overlay-normal-plane-did)) | not in the published 1.1 pages; the GBE's pointer field is given as `[31:5]` | unknown for GBE; inferred for Arsenic |
| 10-bit gamma map | 1024 dwords at `0x68000`, written by the NT miniport | not in the GBE pages (256-entry gamma only) | meaning inferred; extension unknown for GBE |
| Colour map | 6144 entries (a header declaration, the vendor's declaration of the register block) | 4608 (revision 1.1) or 6144 (revision 2, inferred) | not evidence of a revision |
| `config` (`0x018`) and `bist` (`0x01c`) | config bits `0x01` DAC, `0x02` sync on green, `0x04` blank, `0x08` flat panel, `0x20` little-endian, `0x40` tile history, `0x80` extended addressing; `bist` self-test polled by the PROM | not listed in the O2 pages | Cobalt-only as far as these pages go; unknown for GBE |
| Interrupt delivery | vertical retrace is a status bit in a separate 32-bit register at `0xca000000`, not in the block; the engine and retrace are two lines of Cobalt's own interrupt controller | GBE interrupts are inputs of the CRIME interrupt controller | the register is outside the GBE-shaped block, so which chip decodes it is unknown ([open-questions.md](../../questions/open-questions.md)) |
| Panel and EDID | flat-panel I2C at `0x010` with panel id on device `0x71` | the same register exists | the panel protocol on the O2 is not read; unknown |
| Pixel clock | PLL fields `M-1`, `N-1`, `P`, run bit 20, `P` in 15:14; the model that reproduces the mode table uses a 27 MHz reference (fitted, inferred) | the same register at `+0x04`: run bit 20 and `P` in 15:14, the O2's video format files carry `DacPll_M`, `_N`, `_P`; the reference is taken to be 20 MHz (inferred); the GBE adds out-of-lock (bit 23) and out-of-range (bit 22) status bits | fields match, inferred; the reference clock differs (27 against 20 MHz, both inferred); the status bits are not read by any Cobalt driver |

**Other display chips.** IMPACT's VC3 has a 64 by 64 two-bit cursor engine, a timing generator and DID composition
([VC3.h](https://github.com/jamesbraid/gr4/blob/origami-re/devices/vc3/VC3.h)), VPro's PB&J sits behind a display FIFO with
its own address space ([README](https://github.com/jamesbraid/odsy/blob/main/devices/pbj/README.md)), InfiniteReality uses a
VOC with XMAP and DAC chips, and the R300 has CRTCs. None has Arsenic's memory-mapped layout. The one thing shared with VPro
is a name: its kernel calls the display side "DBE", the name Linux gives Cobalt's block. Grade: inferred, name only, no
register match.

**Could one scan-out model serve both?** Yes, for the shared block: the tiled fetch (tile list, depth, remainder, shadow copy,
FIFO reset), the timing window, DID table, colour map and FIFO, gamma, cursor, I2C pair, identity word and capture block exist
on both sides. A model parameterised by revision would add what is Cobalt-only or unknown for the GBE: the linear mode, the
10-bit gamma window, `config` and `bist` ([prom-init.md](prom-init.md): the PROM writes 0 to `bist` and polls bit 31), a way
to take a retrace line that is not CRIME's, the different PLL reference, and a choice for the power bits. All inferred from the
drivers; the block's reset values are unknown on both sides, and the O2 values are not to be copied across.

## 4. Unified memory

Both put the frame buffer, depth buffer, textures and command data in main memory that the processors also use, and both
reach it through a table the host fills.

| | Cobalt | CRIME |
|---|---|---|
| Translation | engine window table of 2048 entries; entry `i` at `0x8000 + 8i`, the 24-bit 4 KB frame of a tile's first page; tile size (1 to 256 pages) comes from a descriptor ([graphics-engine.md](graphics-engine.md)) | TLB groups in the engine: 16-bit tile numbers (64 KiB tiles, bit 15 as the valid bit), 256 entries per frame buffer group, 112 texture entries, linear tables of 32-bit page frames ([memory.md](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md)) |
| Unused entries | filled with the first tile of the packet pool by the driver; no valid bit is used | zero, bit 15 clear; a request through an invalid entry is flagged and the memory access is suppressed (specification, as quoted in the same page) |
| Command fetch | by DMA from a pool of 16 tiles of 256 pages through the same table; a packet position is a pool position, not an address | none: host stores into the interface buffer; DMA only for transfers |
| Display fetch | by Arsenic through a tile list in memory (section 3) | by GBE through a tile list in memory |
| Memory controller | in the Cobalt system chip: ECC enable bit 0 of the first register; error status, address and syndrome at `+0x18`, `+0x28`, `+0x30`; 256-bit-wide memory with ECC (the width is inferred from users' posts; [chips cobalt page](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md), [HAL](https://github.com/jamesbraid/chips/blob/main/software/visws/nt-hal.md)) | in CRIME: ECC enable, error status `0x250`, address `0x258`, syndrome `0x260`, 256-bit memory word with 8 check bits per 64 data bits ([CRIME.h](https://github.com/jamesbraid/crime/blob/main/devices/crime/CRIME.h)) |
| Error classes | the HAL reports invalid address on read or write, hard ECC, soft ECC, multiple errors; the status bit meanings are inferred from those messages | invalid address (read, write, read-modify-write), ECC (read, read-modify-write), multiple, hard, soft, plus which client made the access (CPU, VICE, GBE, rendering engine, MACE) |
| Interrupts | engine on line 25 and retrace on 24 of the system chip's controller; memory errors on two further entries | all in one controller: rendering FIFO levels, GBE lines, CPU and memory error inputs |

Grades:

- The memory controllers share a register order (control, then status, address, syndrome), the same word width and the same
  error categories. The status bit positions do not match (CRIME puts soft at bit 20 and hard at bit 21; the HAL treats bits
  16 and 17 as the non-fatal pair), and the spacing is different. Grade: inferred shared design of the controller; no
  register match.
- The two translation schemes are **not** the same. CRIME fixes the tile at 64 KiB and the entry at 16 bits; Cobalt lets each
  buffer choose its tile size and stores a page frame. A design that serves both would hold the table as page frames plus a
  per-buffer tile size and derive CRIME's entries from it. Established as a difference; the equivalence is inferred.
- Cobalt never leaves an entry invalid, so whether its table has a valid bit, and what a stray access does, is
  **unknown** (the driver avoids the case); do not copy CRIME's invalid-entry behaviour onto it.
- Error reporting for the engine's own faults (a bad table entry, a bad packet) has no reading on Cobalt. The CRIME model's
  invalid-entry rule is a candidate (section 6), grade inferred.

## 5. Driver structure

| Piece | Cobalt (Windows NT 4.0) | O2 (IRIX) | IMPACT and VPro (IRIX) |
|---|---|---|---|
| Where the application's commands are written | the OpenGL driver writes packets into memory the kernel mapped for it and calls an escape per submission ([graphics-engine.md](graphics-engine.md#how-the-opengl-driver-builds-and-submits-packets-sgcoicddll-524)) | libGLcore writes engine registers directly through a mapping the kernel gave it; ioctls load TLBs ([context.md](https://github.com/jamesbraid/crime/blob/main/software/kernel/context.md)) | libGLcore stores to a mapped command FIFO; the FIFO page is unmapped when the pipe changes owner ([HQ3.h](https://github.com/jamesbraid/gr4/blob/origami-re/devices/hq3/HQ3.h), context management) |
| Who runs the engine | the miniport: a scheduler of per-context queues ("drops"), start by one register write | the kernel only loads and replays state | the kernel's generic resource layer plus a board hook |
| Context switch | build restore packets in the node's page, tell the engine where to dump the outgoing context (`0x18800`), wait on the stop cause, start the next | no hardware context: the kernel reloads a per-client shadow of the registers | IMPACT: the board holds a context, swapped by a kernel call on a fault; VPro: the board saves its context to a physical address the kernel provides and a request port starts it ([board-registers.md](https://github.com/jamesbraid/odsy/blob/main/devices/board/board-registers.md)) |
| Back end naming | `__glCoPass*` setters, `___glcoim_*` immediate entry points | `__glCrmPass*` setters (`PassBlendFunc`, `PassDepthFunc`, `PassStencilMode`, `PassLogicOp`, `PassAlphaFunc`, `PassColorMask`, `PassFog`) | MGRAS `__glMgrPass*`; VPro `__glOdyim_*` immediate and `__glOdylc_*` list-compile entry points |

Findings:

- **One source tree, many boards (inferred).** Three of the four drivers keep a per-board back end with setter routines named
  `Pass<state>` that turn a state change into the board's register word, and VPro and Cobalt use the same `im` and `lc`
  suffixes for the immediate and list-compile entry points. Cobalt's OpenGL driver carries the generic vendor machinery
  (`___glim_*`, `___gllc_*`, evaluators, clipping, lighting maths) around a Cobalt back end of 572 routines
  ([nt-opengl-icd.md](../../software/windows/nt-opengl-icd.md)). A model that wants to execute the Cobalt back end's decisions
  can lean on the CRIME pages for the codes each setter emits, because the setters are parallel (section 2). Grade: inferred.
- **The scheduler is Cobalt's own.** The multi-context scheduler with timers, chunks and swap-at-retrace is Windows driver
  code, not the engine. Its structure is a host-side state machine a guest runs, not hardware; the other families' kernels
  have a resource manager of the same job (swap, retrace, clip) but their pages say nothing about a per-context drop queue.
  Nothing to reuse; model the engine, not the scheduler.
- **Context save by the engine into host memory.** Cobalt's dump offset register and VPro's save-buffer address plus request
  port are the same idea, and CRIME and IMPACT do it differently (software shadow, board context RAM). What Cobalt's engine
  writes at the dump offset is unknown. Grade: inferred, by analogy to VPro; the contents unknown.
- **Escape per submission.** Cobalt is the only family in which the user-mode driver never touches the hardware; that is a
  consequence of the engine fetching packets by DMA and so is not a design choice that other families share. Established.

## 6. What can be reused, what is new, what the other families can settle

### Reuse

| Cobalt need | Existing model or page | What carries over | Grade |
|---|---|---|---|
| Scan-out, tiled fetch, DID table, colour map and FIFO, gamma, cursor, I2C, timing | an O2 GBE model (where one exists) and the GBE pages | the tiled fetch and the register block; add the Cobalt-only items of section 3 | inferred (design), established (offsets) |
| Blend, logic operation, alpha test, depth and stencil comparison, filter and environment decoders | a CRIME pixel-pipeline model | the codes and, where the model implements the arithmetic from the published specification, the arithmetic; field positions differ, so decode the Cobalt words and map to the model's inputs. Wrap codes 0 and 1 swap | established (codes); inferred (arithmetic) |
| Frame, depth and texture tile addressing at 512 bytes by 128 lines | CRIME tile addressing | address arithmetic inside a 64 KiB tile; Cobalt adds the descriptor-driven tile sizes and the 128-byte row | established (layout), inferred (texel order) |
| Texture filtering, level selection and fixed-point steppers | CRIME's pixel-arithmetic page and model | the 4-bit weights, coordinate scales and the stepper widths are a better starting point than anything written from scratch, but only for what Cobalt's drivers also show (below) | inferred |
| Vertex transform, lighting and four lights | a shared GL-math layer (matrix, normal and light vector maths) from the engines that have a geometry stage | the maths; the vertex port and attribute presence mask are Cobalt's | inferred |
| A batch recorder, tile store and soft-float for CPU and GPU raster back ends | the shared GPU layer of the engines that already use it | the infrastructure; Cobalt's raster rules are unknown (section 6, unknowns), so the first model defines a reference | inferred |

### Needs a new model

- The packet queue: link-word walk, ownership bit, chain registers, start and doorbell writes, the stop interrupt causes and
  the stop-time sequence-number registers. No other family has it.
- The translation table and descriptor table with variable tile sizes, and the packet pool read through it.
- The context-switch sequence with the engine-side dump.
- The engine's geometry front end on its two vertex ports, with the host/engine split of
  [draw-and-buffers.md](draw-and-buffers.md#who-does-what).
- The retrace register and Cobalt's own interrupt lines, and the Cobalt memory controller (the CRIME one is an analogy, not a
  clone).
- The 2D paths of the NT display driver, which go through the rendering engine as rectangles ([2d-blit-video.md](2d-blit-video.md)); CRIME's
  separate memory-transfer engine ([mte.md](https://github.com/jamesbraid/crime/blob/main/devices/mte/mte.md)) is not the model for them.

### Cobalt unknowns another family can settle by analogy (all graded inferred)

| Cobalt unknown ([open-questions.md](../../questions/open-questions.md)) | Where the other family answers | Reading |
|---|---|---|
| What the 16-bit depth format does with stencil (with 24-bit depth the driver puts stencil in the top byte of the same word) | CRIME: depth bits 23:0, stencil 31:24 ([pixel-arithmetic.md](https://github.com/jamesbraid/crime/blob/main/devices/re/pixel-arithmetic.md), Stencil and depth buffer sections); IMPACT: the same 24 plus 8 word ([PP1.h](https://github.com/jamesbraid/gr4/blob/origami-re/devices/pp1/PP1.h)) | nothing in either family's pages covers a 16-bit depth with stencil; no setting from analogy |
| Order of depth, stencil and masking in the pixel pipe | CRIME: depth stepping, depth test, stencil test, then stencil and depth masking, as the published specification draws it (same page, Stencil section) | the same order |
| Texel order inside a tile and the order of tiles | CRIME: unsubtiled textures are written row by row, 128 rows per 64 KiB tile, tile after tile ([CRIME_RE.h](https://github.com/jamesbraid/crime/blob/main/devices/re/CRIME_RE.h), texture format comment; [memory.md](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md), texture level layout) | row-major within a tile, tiles in raster order |
| What the logic-operation and blend codes compute | CRIME: the 16 operations and the blend formula from the published specification ([pixel-arithmetic.md](https://github.com/jamesbraid/crime/blob/main/devices/re/pixel-arithmetic.md), Blending and Logic ops) | the formulas, with 8-bit components; CRIME grades the logic-operation codes inferred |
| Blend rounding, how filter weights are formed | CRIME: also open (same page, Blending and Texel filtering) | no settlement; both unknown, a model defines a reference |
| What the engine does with the clip rectangles' valid mask, and the clip-ID word | CRIME has five screen masks, a clip-mode word and clip-ID bits ([registers.toml](https://github.com/jamesbraid/crime/blob/main/devices/re/registers.toml), `clipmode`), and its page leaves the bit order unresolved | no settlement of what Cobalt's bits 26, 5 and 4 or the clip-ID word do |
| What the second interrupt register at `0xca000000` does when the retrace handler writes back the complement of what it read | The handler's own behaviour, and the Cobalt timer status bit, which is also cleared by writing the value read with its pending bit cleared and ignores a written 1 ([chips registers](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/registers.md), `cpu_stat`) | write-zero-to-clear: a write of 1 to clear would leave the set bits and clear the clear ones, which is nonsense (unless writes are ignored). CRIME's edge status is also cleared by writing zero ([memory.md](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md), interrupt section) |
| Whether the dot clock reports lock (the NT driver reads no lock bit and waits a fixed time) | GBE: out-of-lock bit 23 and out-of-range bit 22 of the same register ([registers.toml](https://github.com/jamesbraid/crime/blob/main/devices/gbe/registers.toml), `DOTCLOCK`) | the same two status bits, not yet read by any Cobalt software |
| What the cursor and capture words do | GBE 1.1 pages ([gbe.md](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md)) | the cursor and capture words behave as the GBE's; the 10-bit gamma map has no counterpart |
| Reset values of the display registers | none: the GBE 1.1 values belong to that part, and this repository's rule is not to fill a gap from another board ([AGENTS.md](../../AGENTS.md), evidence order) | unknown; a model chooses and documents a value |
| Whether an invalid translation entry is a fault | CRIME: the request is flagged and the access suppressed ([memory.md](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md), Validity and misses) | unproven for Cobalt (its driver never leaves an entry invalid) |

Not settled by any family: the packet semantics, the fill rule and rasterisation, the packet pool's internal fetch order,
what the doorbell does, and everything that is about the Cobalt engine's own chain registers. The biggest open item is the
engine's behaviour: no family compared here has a packet-fed design (one patent describes the queue protocol, [section 7](#7-sgi-patents-of-the-period)), so the packet queue, the chain registers, the two stop causes and the
dump offset can be settled only by the Cobalt software itself or by hardware documentation.

## 7. SGI patents of the period

Seven published SGI patent documents ([references](../../references/documents/INDEX.md#patents)) were read for the passages cited below. None names
Cobalt, the Visual Workstation or any product, and they were filed between 1996 and 1998, so they are family context, graded at most inferred: they may confirm or contradict a reading, never supply a fact. The rule
applied: several independent matches with facts already read from the drivers or the white paper support **inferred** for the
matching point only; one generic description is context and changes no grade. Nothing here is **established**, and no row below
moves. Column and line cites follow the printed line numbers and are good to about two lines.

| Document | What it describes | Does it plausibly describe Cobalt? |
|---|---|---|
| US 6,104,417 (and the same description in US 2001/0019331 A1 and EP 0 829 820 A2) | A unified-memory system whose signal tables name CRIME, the O2's memory-controller chip (col. 8, ll. 15-19; col. 9, ll. 27-30; the O2 link is inferred): memory controller and rendering engine on one chip, tiled pixel buffers behind translation tables | An architectural ancestor, not Cobalt: four matches and three differences (below) |
| US 6,075,546 | A packet interface to a graphics engine in that same environment (col. 3, l. 65 to col. 4, l. 9; col. 4, ll. 45-55) | Plausibly the interface family Cobalt's engine uses: five matches and three differences (below). It is the only packet-fed design among the families compared here |
| US 6,513,099 | A cache in an AGP memory bridge for graphics data the CPU stores (col. 3, ll. 12-61) | No. The white paper and the trade press put Cobalt's graphics in the core logic, not behind an AGP bridge. One generic mechanism |
| US 6,233,647 | Address hashing of a texture cache with 16 by 16 texel tiles (col. 5, ll. 19-33) | Unknown. No page here says Cobalt has a texture cache; a cache organisation does not change results |
| US 6,104,415 | Strided sampling of minified non-mipmapped textures in a single-chip engine behind a crossbar interface with its own SDRAM, Hilbert-curve rasterisation and a 16-bank texture cache (col. 8, l. 50 to col. 10, l. 28; col. 12, ll. 6-8) | No. It is a different machine; it contributes only a name clash (its "dithering" is of the level-of-detail fraction) |

**Unified memory (US 6,104,417, EP 0 829 820 A2).** Matches with facts read for Cobalt, each independent of the others:

- Rendering engine and memory controller on one chip (col. 2, ll. 22-28; col. 4, ll. 14-21; EP p. 4, ll. 5-8). Cobalt: the white paper's Cobalt chip holds the rendering pipelines and the memory controller ([board-data.md](board-data.md)).
- Separate display back-end and I/O chips on their own buses; display fetch from memory and capture back to memory in 32-byte bursts; the display and I/O interrupts reach the CPU through the memory-controller chip (col. 4, l. 37 to col. 5, l. 15; EP p. 4, ll. 17-40). Cobalt: Arsenic fetches through a tile list and has capture words, and the retrace and engine lines are on Cobalt's own interrupt controller ([README](README.md#physical-map-graphics-related-windows-only)).
- A 288-line SDRAM bus, 256 data lines and 32 ECC (col. 4, ll. 22-33; col. 7, ll. 52-65; US 2001/0019331 A1 [0028], [0041]). Cobalt: the white paper's 288-bit bus with 32 ECC bits. The clock and rate differ (66 MHz and 2.1 GB/s against 3.2 GB/s).
- Frame, depth and texture buffers allocated on demand from the shared memory in tiles, named to the engine through a table the CPU loads (col. 6, ll. 1-10 and 36-48; [0034]-[0038]; EP p. 5, ll. 10-40). Cobalt: the white paper's dynamically allocated pool in tiled pages; the `0x8000` table and the descriptors.

Differences: the tile is fixed at 64 KB with 16-bit table entries and groups of 256 (frame) and 112 (texture) entries (col. 6, ll. 11-22 and 43-48; Fig. 3C), where Cobalt's tiles are per buffer, 4 KB to 1 MB, with 24-bit frame numbers; the engine is fed by register writes, not packets; and the memory transfer engine (col. 5, ll. 62-65) has no counterpart in the Cobalt drivers, whose 2D goes through the rendering engine. The patent also says a request through an invalid table entry is flagged and the memory operation suppressed (col. 13, ll. 33-39; EP p. 10, ll. 41-46): a published source for the O2 side of [the invalid-entry row above](#cobalt-unknowns-another-family-can-settle-by-analogy-all-graded-inferred), and no evidence for Cobalt.

**Packet interface (US 6,075,546).** Matches, each independent:

- A 32-bit descriptor of a ready bit, an interrupt bit, a size and a next pointer, linked into queues (col. 5, ll. 10-35). Cobalt: the link word has the owner bit (0), the interrupt flag (1), a length (11:3) and a next position (31:12) ([graphics-engine.md](graphics-engine.md#command-interface-in-main-memory)). The widths differ (15 and 15 bits against 9 and 20) and Cobalt adds a sync flag.
- The next pointer is added to a base register (col. 5, ll. 34-45). Cobalt: a position in 32-byte units from the pool base.
- The host writes into a packet only while its ready bit is false and sets the bit last; the engine clears it after executing the packet; the host waits or sleeps for it to clear (col. 6, ll. 36-49; col. 7, ll. 7-11; col. 8, ll. 46-52). Cobalt: the driver spins until bit 0 reads clear.
- An interrupt bit makes the engine interrupt the host once the packet is done, to wake a host that sleeps on the ready bit (col. 6, ll. 59-65; col. 8, ll. 53-59). Cobalt: interrupt-flagged nodes wake the miniport's waiters and the finish waits sleep on an event.
- A scheduler gives the engine the first packet of the next context through a control register; the engine saves its own state by writing commands into a save packet that is replayed first on the next activation, so save and restore use the packet interface itself (col. 7, l. 61 to col. 8, l. 11; col. 9, ll. 23-60). Cobalt: the start word takes the next node's position, and the dump offset names a saved-state node of replayable packets ([graphics-engine.md](graphics-engine.md#command-interface-in-main-memory)).

Differences: the patent's engine does not stop at an interrupt-flagged packet: it sends the interrupt, checks for a context switch and goes on to the next pointer (col. 8, l. 53 to col. 9, l. 8), where the Cobalt software expects a stop; there is no sync flag, second interrupt cause, chain packet, sequence number, doorbell or idle count; and the engine, not the driver, links the save packet in. The optional flow-control commands (branch, branch and link with a return stack, col. 10, ll. 13-57) have no counterpart among the Cobalt packets read.

**What this changes, row by row.** "None" means the seven documents were searched for the mechanism (`offset`, `slope`, `decal`, `depth`, `dither`, `stencil`, `border`, `mipmap`; a hit on `stencil` and on `dither` shows the search finds words) and say nothing about it.

| Open question | What the patents say | Effect |
|---|---|---|
| What the owner bit and the interrupt flag mean | Ready bit cleared by the engine when the packet is done, interrupt after that to wake sleepers (above) | Corroborates the existing **inferred** reading (five matches with the family). No model change |
| Which cause bit each flag raises; what the sync flag does | One interrupt kind, no sync flag, and no stop at the flagged packet | **Unknown**, unchanged. The stop-after-interrupt reading rests on the miniport alone ([graphics-engine.md](graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)); the patent's engine would go on to the next packet and wait there if its ready bit were clear; all four witnesses there fit an engine that goes on and waits at a node that is not ready; they separate the two readings only where a ready node already follows the flagged one, which the miniport would then restart under a running engine. Model keeps its documented choice |
| Idle count, how often a waiting engine looks at its node, the doorbell | The engine polls the ready bit of its packet until it is true (col. 8, ll. 27-33); no period, count, doorbell or give-up rule | Polling corroborated (**inferred**); the count, period and doorbell **unknown**. No model change |
| What a chain packet does besides loading the chain registers; what the engine does with each packet | Commands are opaque (col. 8, ll. 34-45); a branch command exists in the optional flow control (col. 10, ll. 13-24) | None for the packets; a chain packet reading as a branch is one generic description, context only. **Unknown** |
| What the engine writes at the dump offset, and how far it reaches | The engine writes commands describing its internal state into a packet in memory (col. 9, ll. 39-60) and may save an offset into the packet buffer (col. 10, ll. 6-12) | The role (replayable packets) is corroborated, **inferred**. The coverage of the 208 dwords and whether it follows the link word or the chain position stay **unknown**; the patent has the engine do the linking, which Cobalt's driver does |
| Polygon offset (slope, number format, clamp, reversed range) | None | **Unknown**, unchanged |
| Depth: encode rounding, 16-bit depth with stencil, the equal range, bit 30 | Only that the O2 design keeps a stencil-depth buffer beside the colour buffer with its own table group (col. 6, ll. 36-48) | Context only. Cobalt's 24-bit depth and stencil in one word is already read from the drivers. **Unknown** |
| Dither: matrix, channels, order | None for colour. The only "dithering" is of the level-of-detail fraction (US 6,104,415, col. 15, ll. 62-66; col. 17, ll. 33-41; claims 9, 17 and 22) | Not evidence. Separately, SGI's datasheet lists dithering for 4- and 5-bit components ([draw-and-buffers.md](draw-and-buffers.md#dither)) |
| How the engine finds mip level k, and levels past the lod range | A cache tag table with one entry per mipmap level, each with its own address (US 6,104,415, col. 16, ll. 49-54); a level-of-detail index in a cache address (US 6,233,647, col. 7, ll. 6-14) | One generic description from other engines; no shared small-level tile, nothing past the range. Context only; **inferred** reading unchanged |
| Texel order inside a tile, and tile order | A 64 KB tile is 128 rows of 128 four-byte pixels, or 256 or 512 pixels at 16 or 8 bits, for frame buffers and textures alike (US 6,104,417, col. 2, ll. 40-44; col. 6, ll. 11-22) | Row-major rows inside a tile for the O2, which is also Cobalt's display tile (512-byte rows by 128 lines, established for Arsenic in section 3). Cobalt's texture tiles are per buffer with 128- or 512-byte rows, so this is a document about the O2: context only. Model keeps row-major as an approximation |
| Sampling arithmetic, `lodFracSize`, borders, perspective correction | The diagonal level-of-detail rule and a 4 by 4 footprint of another engine (US 6,104,415, col. 14, l. 61 to col. 15, l. 22); no precision or rounding anywhere | None for Cobalt. **Unknown** |
| Which block decodes the CPU windows, and whether the two windows differ beyond caching | No CPU window. The one CPU-side mechanism is a bridge that catches graphics stores by a reserved area or by write-combining (US 6,513,099, col. 3, ll. 21-34); its read-once cache holds a copy of what memory also gets (col. 3, ll. 35-61), which would be invisible to software but for timing (inferred from the description) | Context only. **Unknown** |
| What the link to the display chip carries | Display data and capture data in bursts, plus the display interrupt, through the memory-controller chip (above) | Corroborates the existing reading (three matches), **inferred**. Which chip decodes `0xd0000000`, `0xca000000` and `0xc0000020` stays **unknown** |
| Linear surfaces (the 2048-byte rule) | Two linear tables of 32 entries of 32 bits (US 6,104,417, Fig. 3C, sheet 6); no address rule in the text | The O2 side of the family comparison only. **Unknown** for Cobalt |

## 8. GR2 (Express and Elan graphics of the Indigo)

Cobalt side from this repository's pages; GR2 side from the gr2 pages [quick answers](https://github.com/jamesbraid/gr2/blob/origami-re/platforms/express/quick-answers.md) and [survey](https://github.com/jamesbraid/gr2/blob/origami-re/platforms/express/README.md) (their grades as stated there). All rows are comparisons of two readings, so **inferred** at most; where one side is unknown the row says so.

| Question | Cobalt | GR2 | Result |
|---|---|---|---|
| How work reaches the engine | Packets in main memory, fetched by DMA; the host starts and kicks ([graphics-engine.md](graphics-engine.md)) | The host stores command tokens and data words into a FIFO inside the HQ2 on the GIO bus; address bits select the microcode entry (modifier bits inferred in gr2) | Different transport. No reuse |
| Completion | Owner bit in each link word, two interrupt causes, sync flag | Three finish flags set by microcode and cleared by a host store of 0, and a FIFO-level interrupt on GIO line 0 | Different. Only the idea of a host-cleared completion flag is shared |
| Context save | The engine saves state as packets into host memory at a position the miniport names | Tokens ask the microcode to dump or load the context; the memory controller's DMA moves the data (what the records hold is inferred or unknown in gr2) | Same idea (a context in host memory), different mechanism |
| Memory and translation | Unified memory with a per-buffer translation table | A dedicated 5-way interleaved framebuffer and separate Z buffer; host pixel DMA goes through the memory controller's page table | Not shared |
| Display | Arsenic, a GBE-shaped block | VC1, five XMAP5 chips and three Bt457 DACs | Not shared; GR2 offers nothing for Arsenic's registers |
| Geometry | Fixed packet formats; the geometry stage's arithmetic is unknown | GE7 floating-point engines under HQ2 microcode; arithmetic mostly unknown in gr2 too | No Cobalt unknown is settled by GR2 |

GR2 therefore settles none of the Cobalt unknowns in section 6, and neither family's model serves the other. Settling the engine's arithmetic needs the Cobalt engine specification, not a sibling.
