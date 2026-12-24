# Cobalt graphics: the Visual Workstation 320 and 540 graphics subsystem

The Silicon Graphics 320 and 540 Visual Workstations (1999, Pentium II and Pentium II Xeon, Windows NT 4.0) have no
graphics card. Their display, 3D rasteriser and video ports are part of SGI's "Cobalt" core-logic chip set and use the
same 100 MHz main memory as the processors (a unified memory design, like the O2's). This page is the overview and the
emulator brief. The registers and the software that drives them are in companion pages:

- [display-engine.md](display-engine.md): the display back end (timing, frame buffer scan-out, palette, gamma, cursor,
  I2C) and the mode table.
- [graphics-engine.md](graphics-engine.md): the rendering engine's window, the packet queue in main memory, interrupts.
- [2d-blit-video.md](2d-blit-video.md): the 2D, copy, colour expansion, colour key, logic-operation table, DirectDraw and video paths of the NT 4.0 display driver, with what is bit-exact.
- [rectangle-spans.md](rectangle-spans.md): primitive type 6, the span primitive the display driver sends for monochrome-brush path fills: the words, the senders, and what an engine has to draw.
- [nt-software.md](nt-software.md): what the Windows NT miniport, display driver and OpenGL driver do, and the Linux
  frame buffer driver.
- [packet-set.md](packet-set.md): the header words the OpenGL driver puts in the packet stream, one row each, with the
  address-field reading and the engine-register class.
- [draw-and-buffers.md](draw-and-buffers.md): how those packets draw, clear, set buffers and bind textures.
- [packet-pool-window.md](packet-pool-window.md): where the packet pool lives, the CPU windows onto it, how often they are remapped, and the
  store ordering the OpenGL driver relies on. The waits and the vertex stream that use it:
  [wait page](../../software/windows/w2k-icd-packet-wait.md), [vertex stream](../../software/windows/w2k-icd-vertex-stream.md).
- [textures.md](textures.md): the texture packets decoded: the pixel-format type codes, filters, wraps, level of detail,
  environment, the GL-format-to-storage table, tile geometry and the upload routes.
- [../../software/windows/opengl-expectations.md](../../software/windows/opengl-expectations.md): what the OpenGL driver reports and
  expects of the engine: strings, extensions, limits, switches.
- [board-data.md](board-data.md): what SGI's graphics white paper and a real machine's registry export settle.
- [family-comparison.md](family-comparison.md): how the engine and Arsenic compare with the O2's CRIME and GBE and the other SGI graphics
  families, and what a model of those can be reused for.
- The OpenGL driver itself, its symbols and its run-time code generators: [nt-opengl-icd.md](../../software/windows/nt-opengl-icd.md).
- [framebuffer-driver-floor.md](framebuffer-driver-floor.md): the smallest set of registers and of HAL and driver-model facts a
  frame-buffer-only driver needs, how well each is known, and the drivers' hot paths.

The system side is covered by pages in the [chips repository](https://github.com/jamesbraid/chips): [the platform](https://github.com/jamesbraid/chips/blob/main/platforms/visws/README.md), [the Cobalt system ASIC](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md)
(processor interface, interrupt controller, timer) and [Lithium](https://github.com/jamesbraid/chips/blob/main/devices/lithium/README.md) (PCI bridges, audio). This one stops
at the graphics blocks and says where it leans on them.

Other names for the parts: the machines are the SGI 320 and 540 (PROM system types SG320 and SG540, "Visual Workstation", "VisWS");
"Cobalt" is the core-logic chip set, whose rendering engine is also called the Cobalt 3D engine or packet engine and whose
platform half (memory controller, interrupt controller, processor interface) is documented in the chips repository; "Arsenic" is the
display back end (the DBE of the Linux driver, the `as` routines of NT's miniport); "Lithium" is the pair of PCI bridges with the
audio and video ports; the Windows drivers are `sgcomp.sys`, `sgcodd.dll` and `sgcoicd.dll` (NT 4.0 and Windows 2000) and
`sglfb.sys`, `sglfb.dll` and `sgibvid.dll` (Windows 2000 frame buffer and boot video).

## Grades

Every fact carries one of the repository's three labels ([AGENTS.md](../../AGENTS.md)). Nothing is unlabelled.

- **established**: read in full from a shipped binary (the whole function, table or code path, cited as file and
  address), or stated in a published SGI document or a public driver; also what a published capture or dump from real
  hardware shows, for that machine only. For shipped software or a public driver, it says the code is established, not
  what the silicon does.
- **inferred**: a reasoned reading, with the reasoning given. What a driver does is established; what the hardware does
  in response is inferred, because the driver is the only witness. A reading from call lists, a name, trade press, a
  sibling chip or a partial read is inferred. So is anything another project's model says, and a simplification with its
  limit stated.
- **unknown**: nothing published or shipped decides it. The route that would settle it is given, and it is listed in
  [the open questions](../../questions/open-questions.md).

These pages were first written with five grades. The two extra ones marked what one shipped driver does and what trade
press, a public post or a registry export reports. Round 2 regraded them to the three above, which this page and the two
unit pages use: both became **inferred** unless the entry says otherwise, and a statement of what a named routine does
that cites a routine read in full is **established**. The regrade is by mapping, not a fresh reading of every row; a row
that was **established** before is as it was.

## Sources

| Source | Kind | Used for |
|---|---|---|
| SGI 320 Visual Workstation datasheet, Silicon Graphics 1999 | published specification | feature list, supported modes, driver list |
| SGI 320 Visual Workstation Product Guide, Silicon Graphics 1999 | published brochure | architecture overview, chip names |
| Microprocessor Report, 15 February 1999, "SGI Chip Set Powers NT Workstations" | trade press | bandwidth split, fill and triangle rates, UMA rationale |
| Design News, "SGI reinvents NT workstations" (1999) | trade press | three-ASIC structure, static memory split |
| SGI Cobalt Graphics Driver 5.2.4 for Windows NT 4.0 (patch SG0020054, 12 December 2001): `sgcomp.sys`, `sgcodd.dll`, `sgcoicd.dll`, `sgcotab.cpl`, with the matching `.dbg` symbol files | shipped binaries | everything read from the NT drivers |
| Same driver for Windows 2000 (also v5.2.4; different binaries) | shipped binaries | the display driver's OpenGL escape table, read and identical; the OpenGL driver, display driver and miniport header scans, identical sets ([packet-set.md](packet-set.md#coverage)) |
| Windows NT 4.0 OEM disc set, disc 1, and Silicon Graphics Recovery CD-1 v1.1: April 1999 `sgcodd.dll` and `sgcomp.sys` | shipped binaries | header scan only; same set as 5.2.4 |
| Windows 2000 RTM `sgibvid.dll`, `sglfb.sys`, `sglfb.dll` | shipped binaries (the Windows 2000 CD) | the display back end as the OS's own drivers program it; the "Arsenic" naming |
| Linux `drivers/video/sgivwfb.c`, `include/video/sgivw.h`, `arch/x86/kernel/visws_quirks.c`, `arch/x86/include/asm/visws/cobalt.h` (Linux history tree, 2.6.x era) | public driver | display back end registers, memory reservation |
| Usenet posts in comp.sys.sgi.admin (2003 to 2004) | public posts | history, absence of Linux 3D support |
| "The Silicon Graphics 320 and Silicon Graphics 540 Visual Workstation Graphics Subsystem", white paper J10043, 1999 | published document | features and peak rates of the engine, memory pool, formats ([board-data.md](board-data.md)) |
| `HKEY_LOCAL_MACHINE\HARDWARE` export of a running 320 | published output from a real machine | firmware and chip revisions, resource claims, memory ranges ([board-data.md](board-data.md)) |

The NT driver package is the file `SGICoGraphics524nt4.exe` (SHA-256 `5097ff4e…`; the Windows 2000 one is
`SGICoGraphics524w2k.exe`, `c09ea6c6…`; full hashes in [INDEX.md](../../references/documents/INDEX.md#software)). Each is a
self-extracting InstallShield archive; its `data1.cab` holds the files above (`7z x`, then `unshield x data1.hdr`). SGI
Support Folio, the original host, is gone. The driver symbols ship in the package, so function and many variable names in
`sgcomp.sys` are the vendor's own and are cited here by name.

## What the subsystem is

- **A graphics, memory and I/O chip set of three ASICs.** The Linux kernel's own Visual Workstation notes name them Cobalt,
  Lithium and Arsenic, with the 3D engine inside Cobalt (see [the Cobalt page](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md)). Design News counts
  the same three as a graphics engine, a display engine and an I/O engine, and the Product Guide names two custom parts, a
  "graphics and memory controller" and an "I/O coprocessor". Inferred (trade press). Mapping them: the rendering engine is in Cobalt
  (established by the kernel notes); the display back end at `0xd0000000` is named Arsenic by SGI's own software (the Windows 2000 boot video driver prints "Failed to find SGI Arsenic chip ID" when the
  `0x666` ID does not read; established as the vendor's name for the chip), and the NT driver agrees by prefixing every display-back-end routine `as` (`asStartFrm`, `asSetConfigAndTiming`, `asSetInterrupt`) and
  names its pixel-format table `ArsenicPixelFormats`; Lithium is the I/O chip. Nothing states where the register
  blocks physically are, so the mapping of blocks to chips is inferred.
- **Unified memory.** The memory array is 100 MHz, 256 bits wide and not interleaved, 3.2 GB/s in total. Per the trade
  press, up to 800 MB/s of that goes to the processors' front-side bus, up to 1.6 GB/s to the I/O side, and the rest,
  plus whatever the others leave unused, to graphics. Inferred (trade press). The datasheet states 256-bit, 3.2 GB/s, ECC SDRAM and up
  to about 80 percent of system memory for textures. Established (published datasheet).
- **Memory split is static.** Design News says the video share is fixed by a profile, not allocated on demand. The
  Linux driver agrees: it stops the RAM entry 8 MB below the top and marks that top 8 MB reserved for the frame buffer
  (`visws_memory_setup`), and the NT miniport takes its bank list from the loader (see
  [nt-software.md](nt-software.md)). Inferred (driver behaviour).
- **Pipeline stages the datasheet lists for the rendering engine.** Transform and lighting of vertices (up to four
  lights), culling, clipping to screen masks and clip IDs, setup of rasteriser and attribute interpolation, Gouraud
  shading, anti-aliased lines, point, line, triangle and rectangle rasterisation, stippling, scissor, texture mapping
  (nearest, bilinear, trilinear mip-mapped, up to 4096 by 4096), fog, alpha and chroma key, blending, dithering,
  logical operations, plane mask, stencil (8-bit), depth (16-bit float or 24-bit fixed), full-scene anti-aliasing at 4x,
  pixel transfer with format conversion and a 4x4 colour matrix (YCrCb to RGB and back), p-buffers, an overlay buffer,
  occlusion instruments, and frame-lock video sync. Established as a feature list (published datasheet); the order of
  the stages is **unknown**; what the OpenGL driver does on the host and what it leaves to the engine is in
  [draw-and-buffers.md](draw-and-buffers.md#who-does-what). The published rates, with their conditions, are in
  [board-data.md](board-data.md#published-performance-figures). The 7.4 M/s row there is in the white paper; the
  trade-press article was not read.
- **Frame buffer formats.** The datasheet lists 8-, 16- and 32-bit colour, 16/16 and 32/32 double buffering, and
  1920 by 1200 at 66 Hz in 32-bit RGBA as the largest mode. Established. The display back end exposes three pixel depths
  (8, 16, 32 bits) as a two-bit field; see [display-engine.md](display-engine.md).

## Physical map (graphics-related windows only)

| Physical range | What | Source | Grade |
|---|---|---|---|
| `0xc2000000` | Cobalt CPU block. Register `+0x08` is the revision (high nibble `0xa`). NT refuses the part if the low nibble is 0 or 8 and names it "Cobalt Graphics ChipSet A0" to "AF" from the low nibble. Also holds the timer (Linux). Described in [the Cobalt page](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md#cpu-block-revision-and-system-timer-established) | `sgcomp.sys` `CobaltFindAdapter`, Linux `cobalt.h` | inferred (revision and that a timer block exists) |
| `0xc4000000` | Cobalt interrupt controller ("APIC" in Linux). Graphics pins below; registers and line assignments in [the Cobalt page](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md#interrupt-controller-the-cobalt-apic) and [the interrupt routing page](https://github.com/jamesbraid/chips/blob/main/platforms/visws/interrupts.md) | Linux `cobalt.h` | inferred (the driver's use; the block's registers are on the Cobalt page) |
| `0xc8000000`, `0x19000` bytes | Rendering engine register window | `sgcomp.sys` `CobaltInitialize` maps exactly this length | inferred |
| `0x80000000 + (id << 24)`, 16 MB each, ids 0, 2, 5, 6 (5.2.4 builds: 0, 2, 5, 7; [pool and windows](packet-pool-window.md)) | CPU apertures onto buffers named by the engine's descriptors: packet pool, front buffer, overlay plane and the right-eye front buffer (ids 6 and 7 by build; role inferred). A line is 8192 bytes, the line number is address bits 23:13. Mapped by the NT 4.0 miniport and returned to the video port as the frame buffer; the screen windows are not RAM aliases (the id 0 pool window is a tile-indexed linear view of RAM), and nothing else in the stack uses them ([format](graphics-engine.md#cpu-aperture-windows-at-0x80000000)) | `sgcomp.sys` `pCoInitializePacketPool`, the map-video-memory handler | inferred (the driver's use, and what decodes them and how) |
| `0xc0000000 + X` | the second ("flush") view of the packet pool at the same offsets as the id 0 window: the OpenGL driver stores each node's link word and owner bit through it, and `0xc0000020` below lies inside it ([pool and windows](packet-pool-window.md#the-two-views-the-opengl-driver-gets)) | `sgcomp.sys` pool allocator and buffer mapping | inferred (the driver's use, and that it reaches the pool's bytes) |
| `0xca000000`, 4 bytes | Vertical-retrace interrupt register, read and then rewritten with its complement in the retrace handler. Mapped only if the display back end's ID register reads `0x666` | `sgcomp.sys` `CoVRetraceHandler` | inferred |
| `0xc0000020`, 4 bytes | Mapped on the same condition. The mapped kernel address (`FlushKvAddr`) is returned to the display driver in word 15 of the global-information reply of `CobaltStartIO`, and the display driver stores it as `ulFlushAddr` in its shared device record; no routine read by name uses it afterwards. Purpose unknown: the NT 4.0 miniport maps the word, stores it in its device record and copies it into that reply, and reads it nowhere else ([pool and windows](packet-pool-window.md#the-two-views-the-opengl-driver-gets)); would be settled by the Cobalt engine specification or a trace of a real machine's engine on a store to it | `sgcomp.sys`, `sgcodd.dll` | unknown |
| `0xd0000000`, 16 MB | Display back end (DBE). Linux reserves `0x01000000` bytes; the NT miniport claims `0xd0000000` to `0xd008001f` and maps `0x80020` bytes. Mapping extents per driver are listed [below](#dbe-mapping-extents) | `sgivwfb.h`, `sgcomp.sys`, a real machine's resource list ([board-data.md](board-data.md)) | inferred (base; the claim, as listed by a Windows 2000 or later install) |
| Top of RAM, 8 MB default | Linux frame buffer. NT takes its own bank list from the loader | `visws_quirks.c`, `sgcomp.sys` | inferred |

### DBE mapping extents

Inferred: what each driver maps and the largest offset it was seen to use, read from the disassembly. The offsets are uses found by scanning explicit displacements, not hardware limits; indexed accesses (for example `sgcomp.sys@0x1c401` writes `+0x50000 + index * 4` with a 16-bit index from the caller whose bound was not traced) can reach further, so `+0x68ffc` below is the largest constant offset, not a bound.

- NT 4.0 HAL `halborg.dll` (Recovery CD-1 v1.1 build): `0xa0` pages, call at `0x8002d39c`; largest use `+0x70004`.
- NT 4.0 miniport `sgcomp.sys`, April 1999 build (Recovery CD-1): `0x80020` bytes, `MmMapIoSpace` at `0x1175b`; largest constant offset `+0x68ffc` (the 0x1000-byte table copy at `+0x68000`).
- The same miniport in the 5.2.4 NT 4.0 pack (patch SG0020054): `0x80020` bytes, call at `0x11951`.
- The 5.2.4 Windows 2000 pack's `sgcomp.sys`: `0x80020` bytes, call at `0x111aa`.
- NT display driver `sgcodd.dll` maps nothing: it uses the miniport's kernel mapping, returned in the global-information reply (April 1999 `sgcomp.sys@0x13215`); largest use `+0x780fc` (cursor glyphs).
- Windows 2000 `sgibvid.dll`: `0x80020`, call at `0x800106a6`; largest use `+0x70004`.
- Windows 2000 `sglfb.sys`: `0x80020` for itself (`0x10561`) and `0x80100` in its public-access-ranges reply to the display driver (`0x109f1`, `0x109f8`); largest use `+0x70004`.
- PROM 1.1005 main module: `0x81` pages, call at `0x1103892`; largest use `+0x780fc`. The PROM's self-test module walks the register table in [prom-init.md](prom-init.md#the-id-check-and-the-register-self-test), whose last entry is `vc_8` at `+0x80020`, so the PROM's largest offset is `+0x80020`, inside the `0x81`-page mapping (`0x81000` bytes).
- Linux: `DBE_REG_SIZE` `0x01000000` (`include/video/sgivw.h`, used as `.mmio_len` in `drivers/video/sgivwfb.c`).

Interrupt pins on the Cobalt controller (numbering from Linux `cobalt.h`): 16 and 17 video out, 18 and 19 video in, 22
audio, 24 "AS", 25 "RE", 28 CPU timer and cache. The NT miniport asks the HAL for the vectors of pins 24 and 25 and
connects the engine's handler to pin 25 and the retrace handler to pin 24. So pin 25 carries the rendering engine's
interrupt and pin 24 the display's vertical retrace. Inferred (driver behaviour). That "RE" stands for rendering engine and
"AS" for Arsenic is inferred, not published: it agrees with the `as` prefix, the Arsenic pixel-format table above, the boot video driver's
own naming of the chip at `0xd0000000` and the kernel notes naming Arsenic as the video chip.

## What an emulator needs for a console and for the NT or Linux display

Enough to show text and a desktop:

1. **The DBE register window** at `0xd0000000`, 32-bit uncached accesses, except that four live-copy bits are tested with byte loads, which the block must answer with the matching byte ([arsenic](../arsenic/README.md#behaviour-not-on-the-other-pages)). Reads must return the ID `0x666` at
   `+0x14` (NT refuses to attach otherwise). Inferred (driver behaviour).
2. **A timing generator state machine** good enough that the status bits NT and Linux poll change: the live DMA-enable
   words (`+0x20004`, `+0x30008`, `+0x40000`) must follow the shadow words (`+0x20008`, `+0x3000c`, `+0x40004`)
   within 200 ms, and the colour map FIFO word (`+0x58000`) must report free entries. The NT and Linux drivers spin on these
   with a time limit and carry on regardless, so a fixed "ready" answer is enough for them; the PROM waits with no time limit for the normal plane's live word (`+0x30008`) to read set after it starts the plane, so that word must follow its shadow. Inferred (driver behaviour).
3. **Scan-out from main memory.** Either a linear frame buffer (Linux: tile pointer is the physical address shifted
   right by 9, linear bit set, 8 MB at the top of RAM) or a tile list (NT: 64 KB tiles named by a list in memory).
   Both are needed. The pixel formats are 8-bit indexed through the colour map, 16-bit and 32-bit RGB. Both drivers
   leave the DID (per-pixel window ID) fetch disabled by writing zero; the enable bit is bit 16 in NT and in the
   O2's GBE, and the Linux header defines the DID DMA enable as bit 0 (`DBE_DID_CONTROL_DID_DMA_ENABLE_MSB` and `_LSB` in `include/video/sgivw.h`, Linux 3.0). The NT stop routine clears bit 16 and waits for it, so bit 16 is the enable and Linux's bit 0 is taken for a slip: Linux writes the word as 0 only, which does not discriminate (inferred). See [display-engine.md](display-engine.md).
4. **A dot clock that reports stable.** NT and Linux program a PLL and wait fixed times (40 ms, 200 ms, and a one-second
   dance); they never poll a lock bit, so none is needed.
5. **Interrupt lines 24 and 25** on the Cobalt interrupt controller can stay idle for a Linux text console, which uses neither. The NT miniport connects
   both handlers at attach, so the lines must exist for NT. NT needs no engine interrupt to start the first draw (a plain write of the start word), but the first wait for a finish, swap or readback sleeps on an event only the line 25 handler sets, so an emulator that runs the rendering engine must raise it ([Interrupts](graphics-engine.md#interrupts), inferred from the miniport's code).

Enough to run the NT display driver's 2D and the OpenGL driver:

6. **The rendering engine window**, the packet chain in main memory and its ownership bit (bit 0 of a header word,
   set by software and cleared by the engine), and the context-switch and doorbell registers. See
   [graphics-engine.md](graphics-engine.md). The header words, their payload layouts and the way the OpenGL driver
   combines them are now catalogued ([packet-set.md](packet-set.md), [draw-and-buffers.md](draw-and-buffers.md)). What
   the engine does with them, to the level needed to rasterise (the arithmetic of set-up, interpolation, texturing,
   blending and the memory layout of the buffers) is **unknown**: no source describes it and no public code drives the
   engine other than SGI's own driver.

Not needed to show a console: video capture and video out, the cursor (the miniport does not program it; the NT display driver does,
[display-engine.md](display-engine.md#colour-map-gamma-cursor-video-capture)), I2C, flat-panel logic, DDC, the audio, 1394 and USB blocks.

## Where a specific question is answered

| Question | Page |
|---|---|
| PROM flash image layout, checksum, 1.0006 against 1.1005, reset mapping | [prom-init.md](prom-init.md#questions-answered-here) (detail in chips) |
| `0x80000000` and `0xc0000000` windows, the `0x1c00000` frame-buffer base, the link-word flags, node layout, `0x18800` dump, unowned links, flush marker, generated vertex code | [graphics-engine.md](graphics-engine.md#questions-answered-here) |
| Packet pool location, CPU window cacheability and ordering, flush view | [packet-pool-window.md](packet-pool-window.md#short-answers) |
| Span mode, AND then XOR copies, fills past tile columns, clip packet on flat buffers, degenerate fans | [2d-blit-video.md](2d-blit-video.md#questions-answered-here) |
| Dither, polygon offset, overlay planes, clip IDs, occlusion count | [draw-and-buffers.md](draw-and-buffers.md#questions-answered-here) |
| Console minimum (no VGA text), pixel order, 15-bit expansion, visible width against pitch, DDC and EDID, panel EDID dumps | [display-engine.md](display-engine.md#questions-answered-here) |
| Whether Cobalt packets match another SGI family | [family-comparison.md](family-comparison.md#short-answer) |
| Windows 2000 swap release and the ICD window lookup; draws into unmapped tiles | [w2k-swap-path.md](../../software/windows/w2k-swap-path.md#questions-answered-here), [nt-swap-tile-flip.md](../../software/windows/nt-swap-tile-flip.md#answers) |
| Throughput and Quake II figures | [board-data.md](board-data.md#published-performance-figures) |
| Windows 2000 `setupdd.sys` keyboard wait | [xp-setup-loader-block.md](../../software/windows/xp-setup-loader-block.md#the-windows-2000-setup-idle-wait-in-setupddsys-mailbox-writer-caller-chain) |

Questions that belong to the platform, not the graphics, and are answered in the [chips repository](https://github.com/jamesbraid/chips):
how the PROM wakes the other processors, its boot devices and loader hand-off, the V86 BIOS skip test, the P6 backside-cache test
registers, `hinv -v` on the 540 monitor, the second serial port and PS/2 controller, power-off after "safe to turn off"
([PROM pages](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/boot-path.md),
[legacy I/O, power and `hinv`](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/prom-super-io-power-l2-hinv.md)); the
HAL's interrupt-controller, timer and inter-processor paths
([HAL hot paths](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-hot-path.md)); the AD1843 audio codec and Lithium audio
([audio](https://github.com/jamesbraid/chips/blob/main/devices/lithium/audio.md)); video input and output formats
([video-io](https://github.com/jamesbraid/chips/blob/main/software/visws/video-io.md)); and the SD1100 serial digital option
([option cards](https://github.com/jamesbraid/chips/blob/main/software/visws/option-cards.md)).

## Open

The unknowns are in [the open questions](../../questions/open-questions.md): what the rendering engine does with the
packets and its unread register range, the cursor hardware's behaviour and the video-capture words, what the chip set's second interrupt
register at `0xca000000` carries, the reset values of every register, and which ASIC hosts the display
back end (Arsenic is inferred; a board photograph with chip markings, the PROM's device tables or a boot log naming the resources would settle it, per [which ASIC](../../questions/open-questions.md)).

## Behaviour checklist

The subsystem is two units: the display back end ([arsenic](../arsenic/README.md)) and the rendering engine ([rendering-engine](../rendering-engine/README.md)). Each has its own checklist with the sections the pages here do not answer; this table points at the pages that answer each question for the whole subsystem.

| Section | Answer |
|---|---|
| register map | [Physical map](#physical-map-graphics-related-windows-only), [display back end](display-engine.md#general-block) and [rendering engine window](graphics-engine.md#register-window-at-0xc8000000-0x19000-bytes) |
| reset values | Unknown: the reads software makes in either unit follow its own writes, apart from the fixed identity word, so none shows a power-on value; would be settled by the Cobalt and Arsenic specifications or a register dump from a real machine (see [arsenic](../arsenic/README.md#behaviour-not-on-the-other-pages), [rendering engine](../rendering-engine/README.md#behaviour-not-on-the-other-pages)) |
| bring-up sequence | Inferred (NT driver and PROM code, not a hardware source): [Register writes in order](prom-init.md#register-writes-in-order-graphics-console) and [what an emulator needs](#what-an-emulator-needs-for-a-console-and-for-the-nt-or-linux-display) |
| interrupts | Inferred (driver behaviour): [Interrupts](graphics-engine.md#interrupts) |
| DMA and descriptor formats | [Command interface in main memory](graphics-engine.md#command-interface-in-main-memory) and [tile lists](display-engine.md#overlay-normal-plane-did) |
| byte order | [Arsenic](../arsenic/README.md#behaviour-not-on-the-other-pages) and [rendering engine](../rendering-engine/README.md#behaviour-not-on-the-other-pages) |
| error behaviour | [Arsenic](../arsenic/README.md#behaviour-not-on-the-other-pages) and [rendering engine](../rendering-engine/README.md#behaviour-not-on-the-other-pages) |
| timing and ordering | [Link word flags](graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine) and [the dot clock start sequence](display-engine.md#general-block) |
| revision differences | [Physical map (revision nibble)](#physical-map-graphics-related-windows-only) and [what changed between the two firmware releases](prom-init.md#what-changed-between-the-two-releases) |
| software expectations | [NT and Linux software](nt-software.md) and [the frame-buffer floor](framebuffer-driver-floor.md) |
| pixel formats and arithmetic | [Draw and buffers](draw-and-buffers.md), [textures](textures.md) and [the mode table](display-engine.md#mode-table) |
| algorithms | [Polygon offset](draw-and-buffers.md#polygon-offset), [dither](draw-and-buffers.md#dither) and [the ROP table](2d-blit-video.md#5-the-rop2-table-and-the-rop3-reduction) |
| errata and driver workarounds | [Arsenic](../arsenic/README.md#behaviour-not-on-the-other-pages) and [rendering engine](../rendering-engine/README.md#behaviour-not-on-the-other-pages) |
| board wiring | [Physical map](#physical-map-graphics-related-windows-only) and [interrupt pins](graphics-engine.md#interrupts) |

Checklist: complete

## Cold read

Last read at 67fb8df1f35c on 2026-12-24: 12 gaps fixed, 11 hardware-only, 17 model approximations listed below.

- Display registers reset to 0 and the scan-line interrupt positions parked; reset values are unknown.
- The display block decodes `0x81000` bytes and answers 32-bit and a few byte reads only.
- Live words take their shadows' enable bit at once, not at vertical blank; the line counter and retrace run at the programmed mode, or 75 Hz.
- Fixed readings: chip revision 2, bit 25 of `0x000` set, colour-map FIFO `0x3f`, self-test done with no error.
- Retrace word bits 3:0 latch at the armed lines and each new bit re-raises line 24.
- Scan-out draws the normal plane and cursor only: no overlay or window ID plane, first mode word for every pixel.
- 16 and 32-bit pixels are read little-endian in the engine's channel order; the display's byte order is unknown.
- CPU windows are mapped for ids 0, 2, 5 and 6 only, not id 7 (`0x87000000`), which both 5.2.4 miniports map.
- Window bytes no buffer backs read 0; window CPU accesses do not wait for queued drawing.
- The two stop causes, unowned-link waiting (100 microseconds backing off to 3.2 ms) and doorbell behaviour are chosen.
- A context dump saves the 2D and geometry registers but not lighting, fog, blend, colour mask or stencil words.
- The scissor registers are not applied to 2D operations, and clip IDs are not applied.
- Rasterisation: integer sample points, 1/64 snap, top-left rule, no clipping, and screen-space colour and depth interpolation without perspective correction.
- Depth, polygon offset, dither, occlusion latch and blend rounding follow model-chosen arithmetic.
- 3D polygon stipple is not drawn.
- Texture sampling, filtering, borders and pixel-transfer conversion arithmetic are model choices.
- Type 6 spans are end-exclusive with the stipple anchored to pixel position.
