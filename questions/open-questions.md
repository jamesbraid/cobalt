# Cobalt graphics (Visual Workstation 320 and 540): what the sources do not settle

Question. What are the packet formats and register meanings of the Cobalt rendering engine, and which blocks sit on
which of the chip set's ASICs?

Status: **unknown** for each open question above. Answered questions are below, each with a link to the page that holds the answer. What is established and what software expects is in
[the Cobalt graphics pages](../devices/cobalt-graphics/README.md).

- **Packet semantics.** The headers are catalogued ([packet-set.md](../devices/cobalt-graphics/packet-set.md)): 52
  constant values in the OpenGL driver plus one in the display driver, each with its emitting routine and payload layout,
  and the computed forms; the payload words carry the vendor's own field names from the drivers' program databases
  ([the register definitions](../devices/rendering-engine/registers.md)). Open: what the engine does with each (the
  arithmetic of set-up, interpolation, texturing, blending, depth and stencil formats and the tile layout), what
  `0x98804000` (the flush marker) does, what the `0x06c6d081` instance flag on the diffuse blocks does, whether
  `0x91ca1020` is the colour of the cleared pixels (inferred from the opaque-stipple bit) and which of the two cause bits
  the link word's interrupt and sync flags raise. The software's side of those flags is read
  ([link word flags](../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)): an
  interrupt flag stops the engine at the next node and the driver restarts it; the sync flag alone is only the occlusion closer.
  What the hardware does on the sync flag, and which cause bit each flag raises, is unknown: no shipped software depends on more.
  Emulator choice: stop on the interrupt flag only, raise cause `0x40000000` for it and `0x20000000` when the ring runs dry, and
  treat the sync flag as a drain of earlier writes that posts the occlusion bit without stopping. Routes tried: the OpenGL driver in all three builds (every constant
  header and its routine), the display driver and miniport, the program databases of the OpenGL driver and the miniport, SGI's graphics
  white paper (features only), a registry export (identity only), and the [SGI patents of the period](../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period) (read 2026-11-29; none names Cobalt): a 1997 packet-interface patent has the same
  ready and interrupt bits, a polling engine and a context save written as packets, which corroborates the queue protocol, but it has no sync flag, second cause, chain packet or flush marker, and its engine
  does not stop at an interrupt-flagged packet. Next: nothing in the shipped software or the patents decides these; a
  model chooses and documents a value.
- **CPU aperture windows.** The NT 4.0 miniport maps physical `0x80000000 + (id << 24)` for ids 0, 2, 5 and 6 (the 5.2.4 builds, 0, 2, 5 and 7) and returns the id 2 window as the
  frame buffer ([format](../devices/cobalt-graphics/graphics-engine.md#cpu-aperture-windows-at-0x80000000)). Open: which block decodes the
  range (no register of the memory controller or the CPU block is touched for it), whether the descriptor's tile geometry or 8 KiB steps
  index the table, what a line beyond the buffer's row length reads, and what a read does. Routes tried: the miniport, display driver and
  both NT 4.0 HALs, the Windows 2000 HAL and the PROM (no other user of the range), and the [SGI patents of the period](../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period) (no CPU window in any). Next: nothing in the shipped software decides
  these; a model chooses and documents a value, and the first text-mode screen shows whether the layout is right.
- **Packet pool windows, engine pick-up and the vertex stream (Windows 2000 5.2.4).** The drivers' side is read
  ([pool and windows](../devices/cobalt-graphics/packet-pool-window.md), [waits](../software/windows/w2k-icd-packet-wait.md),
  [vertex stream](../software/windows/w2k-icd-vertex-stream.md)). Open: the effective memory type of the `0x80000000` write-combine view
  and the `0xc0000000` view on the machine (the MTRRs the Windows 2000 kernel sets for the range); whether the flush view does anything but
  alias the pool (`0xc0000020` lies inside it); how the engine notices nodes handed over after its start write (re-poll with idle count 2,
  a flush-view store, or a kick; the restart path, idle counters, tick and doorbell are decoded in [the restart page](../software/windows/miniport-restart-and-idle.md)); the callers of the pool-growth routine are answered in [the completion points](../software/windows/icd-completion-points.md#3-pool-growth-and-table-rewrites-in-flight); the shape of the generated vertex routines (not in the image: the
  back end that turns the 20-byte intermediate records into x86 is unread); what the engine does with the sync flag when the
  table node is re-armed by escape `0x59`. Routes tried: both builds of the miniport and OpenGL driver, the PROM and HAL pages in chips for the
  carve-out. Next: no shipped software or document decides the hardware items; a model chooses (both views alias the pool through the
  table, the engine walks until it finds a clear owner bit and polls again). The software items are listed at the end of each of the three pages and of [the completion points](../software/windows/icd-completion-points.md#still-unknown-and-what-would-settle-it) (the engine's reading of the flush marker, the sync flag and an unowned link; `glDrawPixels` host-buffer timing; the guard word `0x690f2868`).
- **Host setup versus engine setup.** Partly answered, for the driver's side
  ([draw-and-buffers.md](../devices/cobalt-graphics/draw-and-buffers.md#who-does-what)): transform is the engine's only
  when the clip-volume hint is `GL_FASTEST`, the user enables it or a variable forces it, and the primitive is not drawn by
  a host fill routine; lighting is the engine's for up to four lights unless a light, colour material or the soft-lighting
  switch puts it on the host; texture coordinates are always the host's. Open: whether the engine clips when it transforms
  (the transform word has a clip-check bit that no routine sets).
- **Engine register window.** The `0x08000` entries (the first 4 KB page frame number of a tile, the tile size coming from the buffer's descriptor) and `0x0c000` entries (buffer descriptors),
  the `0x10000` start word (idle count, bit 11, node position), `0x10008`, the two interrupt causes, `0x185d0` and
  `0x18800` are decoded as the drivers use them ([graphics-engine.md](../devices/cobalt-graphics/graphics-engine.md)).
  The driver's expectation of `0x18800` is read (a save of the outgoing context into the saved-state node, then a wait on bit 31
  of `0x10018`). Open: which registers the engine writes at the dump offset and how much of the 208-dword image it covers; whether
  the engine follows the link word, the chain packet's position or both; whether the two address windows that reach the packet pages
  (`+0x80000000`, `+0xc0000000`) differ in anything but caching (the miniport's mappings are read: NT 4.0 maps both views read-write and cached, Windows 2000 maps the `0x80000000` view write-combined and the `0xc0000000` view cached, so the chip's own difference, if any, is not visible in software); what separates the two causes in
  hardware; the idle count's effect; contents of `0x00000` to `0x07fff` and `0x0c200` to `0x17fff`. The packet-interface patent in the [SGI patents of the period](../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period) says a waiting engine polls its packet's ready bit and
  that the engine writes its state as commands into a save packet (both corroborate, inferred); it gives no poll period, idle count, doorbell, dump size or give-up rule, so those stay unknown.
- **Second interrupt register.** The 32-bit register at `0xca000000` that the retrace handler reads and complements (the
  miniport names the pointer `CAI_InterruptReg`), and the register at `0xc0000020` (inside the `0xc0000000` flush window, [pool page](../devices/cobalt-graphics/packet-pool-window.md#the-two-views-the-opengl-driver-gets)). Route: the Linux Cobalt interrupt code (`visws_quirks.c` and the Lithium and PIIX4
  paths) and the HAL image for the PROM's use.
- **Which ASIC.** The kernel's notes name Cobalt, Lithium and Arsenic; the rendering engine is in Cobalt and the display
  back end is inferred to be Arsenic (NT's `as` routine prefix and `ArsenicPixelFormats`). Unconfirmed: which chip
  decodes `0xd0000000`, `0xca000000` and `0xc0000020`, and what the link between Cobalt and Arsenic carries. Route:
  a board photograph with chip markings, the PROM's device tables, or a boot log naming the resources. The unified-memory patent in the [SGI patents of the period](../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period) has the display chip fed by the memory-controller chip with
  display data, capture data and its interrupt (three matches, inferred); it names no register range.
- **Reset values.** For every register. Neither driver reads one before writing, and the PROM reads only
  the revision nibble of `+0x000`, the ID and `bist` before it writes ([prom-init.md](../devices/cobalt-graphics/prom-init.md)). Routes tried 2026-11-29 and exhausted: the NT 4.0 and Windows 2000 HALs, the Windows 2000 boot video and frame buffer drivers (they test `id` low 16 bits, or the two panel registers, then write everything),
  Linux 2.2.5, 2.4.37.11 and 2.6, the OEM disc programs. The firmware's stop routine acts on a running display only if `ctrlstat` bits 29:28 read 3 after its own write of 2, which says nothing about a power-on value. Settles it: the Arsenic specification, or a read-only sample from the PROM monitor after power-on before any program has run (a read-only plan that skips the self-test register `+0x1c` and the FIFO registers).
- **Cursor, gamma and video capture.** The NT miniport writes the `0x60000` and `0x68000` gamma maps and the NT display
  driver programs the `0x70000` cursor block (position, control, three colours, a 32 by 32 two-bit glyph; see
  [display-engine.md](../devices/cobalt-graphics/display-engine.md#colour-map-gamma-cursor-video-capture)). Open: the hardware's
  reading of the cursor words (inferred from the O2's GBE layout), what the 10-bit gamma map's entries mean, and the
  `0x80000` capture words, which Linux names and neither NT driver touches (the PROM writes an identity gamma, leaves a
  cursor glyph disabled and read-back tests the capture words; see [prom-init.md](../devices/cobalt-graphics/prom-init.md)).
  Routes tried, all exhausted: the Windows 2000 display driver's cursor code (the same park value, controls and packing as NT's), the Windows 2000 frame buffer driver (writes only two cursor colours),
  every program on the OEM discs (none carries the capture block's address; the ColorLock application and the control panel reach the gamma maps through the same two miniport requests),
  the ColorLock User's Guide (the gamma is a correction curve loaded on the controller), and a search of the held kernels. Emulator choice: store the words, honour cursor control bit 0 and a signed 12-bit position, draw the 2-bit glyph per the O2's layout,
  treat the 10-bit map as 1024 independent correction words, and make the capture words plain storage. Settles it: the Arsenic specification, or the O2 chip's field tables confirmed on this chip by a capture of a cursor on a real machine.
- **PLL and clock.** Partly answered, as far as software goes: [`ctrlstat`, `dotclock` and `sysclk` across every writer](../devices/cobalt-graphics/display-engine.md#general-block). `sysclk` (`+0x0c`) is touched by no shipped writer. The one-second PLL restart in NT's mode set
  is read in full and has no stated purpose. `ctrlstat` bit 25 is read only by the firmware and Linux, as a gate for selecting the internal clock (a "PLL ready" reading fits and is inferred); bit 26 is set only by the firmware with a flat panel
  and cleared by every Windows writer. Unknown: the PLL's lock behaviour and what each of those bits does to the hardware. Settles it: the Arsenic specification, or a first read of `ctrlstat` and `dotclock` on a real machine from the PROM monitor before and after a mode set (read-only).
- **Pixel order and the scan-out expansion.** Whether 32-bit pixels are red-first in memory (Linux's declaration: red 7:0) or red in
  the top byte of the word (NT's `ArsenicPixelFormats`, Windows 2000's `sglfb.sys`), and what the config bit `LENDIAN` does; and how
  a 15-bit pixel is widened to eight bits per component on the way out. Routes tried: every shipped writer's window-table word and
  colour-map, gamma and config set-up at each depth, the miniport's pixel-format table, the Linux driver and header, and the public
  report of X11 on the real machine (it works at depth 15, 32 bits was broken for another reason); the 16-bit layout agrees everywhere,
  the 32-bit one does not, and the config bit is the same in every writer. Written up in
  [framebuffer-driver-floor.md](../devices/cobalt-graphics/framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated).
  Narrowed on 2026-11-29 (inferred, not settled): the Linux driver is a copy of the O2 display chip's driver with only its 32-bit offsets reversed, the 16-bit layout
  is a little-endian word with red at the top in all three programmers (so one memory rule gives red in 31:24 at 32 bits), and the GBE 1.1 specification states
  bit replication for the 5-bit expansion ([the floor page](../devices/cobalt-graphics/framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated)).
  Narrowed again 2026-11-29 (inferred, not settled): the Windows 2000 frame buffer driver draws the 32-bit screen with GDI's own software renderer into the frame buffer under masks red `0xff000000`, green `0x00ff0000`,
  blue `0x0000ff00`, so a shipped product expected red in the top byte with no engine between the CPU and the scan-out ([the floor page](../devices/cobalt-graphics/framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated)). `LENDIAN` is set by every writer and cleared by none.
  No shipped routine, table or document states the 15-bit widening. Emulator choice: red in the top byte of the word at 32 bits, replication of the top bits for the expansion. Settles it: the Arsenic specification,
  or a screenshot of the Windows 2000 desktop at 32 bits under the frame buffer driver on a real machine (the colours alone tell the order), or a shipped routine that reads the screen back and uses the bytes.
- **Frame-buffer floor: what the hardware does that the five boot-time writers cannot show.** The writers (the NT 4.0 miniport and
  HAL, the Windows 2000 boot video driver and frame buffer miniport, the firmware) accept different orders and waits, so the
  contract is written ([framebuffer-driver-floor.md](../devices/cobalt-graphics/framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated)).
  Open, each with the route tried (every shipped writer read from the disassembly) and what would settle it:
  - What `ctrlstat` bit 25 is and when it reads set. Only the firmware and Linux read it; the three Windows writers never do ([display-engine.md](../devices/cobalt-graphics/display-engine.md#general-block)). A "PLL ready" reading fits every writer (inferred). Settles it: a chip description, or a first read on a real machine.
  - What clearing `dotclock` `RUN` does, and whether the new value written with `RUN` set needs a wait. Every writer clears it before changing `M`, `N` and `P`; the firmware, Linux, both Windows 2000 drivers and the NT 4.0 HAL (which waits not at all) then write the value with `RUN` set in one store and wait 0 to 20 ms, and only the NT 4.0 miniport writes it without `RUN`, waits 40 ms,
    sets `RUN` and waits 200 ms. So the shipped drivers expect a single store and an 11 ms wait to be enough (inferred: no report says they worked on a real machine), and what the clear does to the output is not read by any code. Settles it: a chip description, or a shipped routine that depends on the blanking.
  - The live-copy delay and why the firmware waits for the live bits to read set when it stops the display. Answered for the wait: Linux has the same loop under a comment about the O2's chip, the loop ends early only if the stop failed, and the firmware's exit test is therefore a delay of 100 ms or more; NT's wait for the
    bits to clear is the real sense (inferred; [prom-init.md](../devices/cobalt-graphics/prom-init.md), step 2). The delay itself is bounded above by NT's 200 ms and has no lower bound in any code; the vertical-blank rule is the O2's. Settles the delay: a chip description.
  - What a stop does to scan-out. No code observes it: the loops read the three live bits and nothing on the screen; the firmware then freezes or reprograms the timing. Settles it: a chip description.
  - Why the linear form's line pitch follows the width register's remainder. Whole columns apart when the register has a
    remainder (the firmware, `sglfb.sys` and `sglfb.dll`) and the visible width apart when it has none (`sgibvid.dll`, whose row
    step is the mode width, and Linux) fits every shipped writer
    ([display-engine.md](../devices/cobalt-graphics/display-engine.md#frame-width-line-pitch-and-the-visible-rectangle));
    what is not known is the mechanism, where the hardware takes the visible width from when there is no remainder (the
    `vt_hpixen` window is the only per-mode width in the block), and whether the shipped Windows 2000 boot video and the Linux
    console displayed correctly on the machine (no report says so for `sgibvid.dll`). New 2026-11-29: the Windows 2000 frame buffer driver is a GDI bitmap written by the CPU at the exact-form pitch, which rules out "always the visible width" (the other direction, "always whole columns", is ruled out only by `sgibvid.dll` and Linux being right). Routes tried: every shipped writer (NT
    miniport, `sglfb.sys` and `sglfb.dll`, `sgibvid.dll`, firmware 1.1005), the Linux 2.2.5, 2.4.37.11 and 2.6 drivers, the public mailing
    list report of Linux X11 modes (ambiguous about the mode). The firmware's one odd path (`1.1005@0x1140542`, the region copy in the console table) indexes destination rows by the visible width
    and mixes the two layouts (source rows by the stride). Traced 2026-11-29: the entry is slot 8 of a table at `0x11ddf70` that the routine at `0x1127929` hands out through a registration list in the second data module (`0x119c36c`), the only `[reg+0x1c]` call in the main module
    is a three-argument call that cannot be this seven-argument entry, and the odd branch is the one taken when the rows are copied from the last row backwards and the horizontal shift is zero or negative, which includes a pure vertical move in one of its two directions (which of up or down was not worked out); the caller is not statically visible. Settles it: a runtime trace of the PROM console scrolling (an emulator run labelled model behaviour) for whether `0x1140492` is called, or a report of `sgibvid.dll`'s
    boot screens on the machine, or a chip description. Emulator choice: take the pitch from the remainder as above and show the width given by the
    `vt_hpixen` window and the height by `vt_vpixen`.
  - The write semantics of the register at `0xca000000` (write-0-to-clear is inferred from the complement write) and what its other
    bits are. Settles it: the Cobalt interrupt code in the Windows 2000 HAL for pin 24, or a chip description.

## 2D, blit and video: what the shipped software does not settle

Routes tried for all of these: the NT 4.0 5.2.4 display driver and miniport read in the typed decompile with every immediate
checked in the disassembly, the Windows 2000 5.2.4 display driver by header immediates, the digital media pack's video
driver. Written up in [2d-blit-video.md](../devices/cobalt-graphics/2d-blit-video.md).

- **Engine side of every 2D word.** What the engine does with the descriptor, byte mask and columns of the rectangle clear when
  the window origin is non-zero; with primitive type 6 (`vFillRectSpans`, now read: [rectangle-spans.md](../devices/cobalt-graphics/rectangle-spans.md), engine side inferred); with the direction bits of a copy; with the
  third-of-pixel field of the styled-line repeat word; with mode-word bits 26, 5 and 4 of the pixel-transfer window packet. Settles it: a model
  that chooses and documents a value, or a published description of the engine. Also open: the engine's side of the 32-bit gradient packets of the Windows 2000 display driver (`bGradientRect_H_32bpp` and `_V_32bpp`, [the comparison](../software/windows/w2k-opengl-driver-comparison.md#routine-by-routine-by-the-vendors-own-names-established-2026-11-29)).
- **What the engine does with span mode, a luminance draw buffer, and draws past a descriptor's tile columns.** Span mode (bit 18 of
  a colour-format word) is set only on the host-buffer row transfers; no shipped path shows a difference. Emulator choice: draw every
  textured pixel-transfer line as an end-exclusive span either way. A draw buffer of colour type 6 (text at 8 bpp) takes its index from bits
  15:8 of the colour in the driver's use; whether the engine converts a full colour to luminance for any other use is unknown. Emulator choice: take
  bits 15:8 for a type 6 draw buffer. A fill or clear past the descriptor's tile columns (the driver sends one only
  when a descriptor still describes the previous mode, in its whole-buffer clears at a mode change) may clamp, wrap into the next tile
  row or be ignored. Emulator choice: write the columns the descriptor has and drop the rest. Written up in
  [2d-blit-video.md](../devices/cobalt-graphics/2d-blit-video.md#host-buffer-transfers-span-mode-and-the-and-and-xor-passes) and
  [the clip page](../software/windows/engine-clip-degenerate-and-line-ends.md#5-do-fills-and-clears-ever-run-past-the-descriptors-tile-columns).
  Settles it: a published description of the engine.
- **Why NT 4.0 radio buttons draw as black discs after a mode change from an 8 bpp boot.** Each button is two host-buffer passes,
  AND with a mask bitmap and XOR with an image bitmap ([2d-blit-video.md](../devices/cobalt-graphics/2d-blit-video.md#host-buffer-transfers-span-mode-and-the-and-and-xor-passes)),
  so a black disc means the image bitmap held zero in its interior. In model runs a cold boot at 1024 by 768 and 32 bits draws correct buttons with the
  same packets, and a boot at 640 by 480 and 8 bits followed by a mode change draws black ones at every depth. Inferred: the bitmaps were
  built while the screen was 8 bpp (the 4 bpp to 8 bpp translation of the open question above) and the window system keeps them across the
  mode change. Next: boot at 8 bpp and at 16 bpp cold and compare the button, and look at the image bitmap's interior at the second pass.
  Settles it: either of the two cold boots named above, run in a model and compared (model behaviour, inferred), or a screenshot of the NT 4.0 Start menu's radio buttons after a mode change from an 8 bpp boot on a real machine. The 2026-11-29 reading of `DrvSetPalette` (above) adds one candidate cause for a stale 8 bpp translation, not a settled one.
- **Which way a model should treat mask bit 27 clipping.** The copy, stretch and transfer routines send a valid mask of 0 and
  draw exact rectangles, so clipping by the valid mask is exercised only by the solid and stipple fills, and then
  redundantly. Settles it: nothing in the shipped drivers depends on it.
- **The map of the CPU window.** Partly answered 2026-11-29, for the driver's side: the miniport does not lay tiles into rows. The map-video-memory request (`0x230458`, `CobaltStartIO`) writes one buffer descriptor (`+0xc010`) and the tile table from slot 32 (one first-page-frame number per 64 KiB tile, later slots padded with the pool's first tile), then maps physical `0x82000000` for `height * stride` bytes
  ([graphics-engine.md](../devices/cobalt-graphics/graphics-engine.md#cpu-aperture-windows-at-0x80000000)); the 8 KiB row pitch is the window's fixed address format. Unknown: the engine's own translation of a window address to a tile byte (inferred as tile column, tile row, 512-byte rows of 128 lines). Settles it: the Cobalt engine or memory-controller specification, or a read-back of a screen pixel at a known window address on a real machine.
- **Video input and output.** Four windows (`0xf8000000` to `0xfb000000`, `0x80` bytes mapped each, plus an 8-byte pair each and
  the 8-byte system time counter at `0xff001200`, both in the Lithium audio page) are driven by `sgilivid.sys` (digital media pack 5.2.2, NT 4.0 and Windows 2000 builds). The register
  layout, the DMA descriptor format, the 10-bit field table at `.data` `0x135e0`, the interrupt pins and the video formats were not
  decoded here; `viddiag.exe` and `sgivcp.cpl` reach the hardware through `sgidmedia.dll` or `sgival.dll`, not directly. The sibling chips repository has since read
  the driver's registers, DMA and interrupts (its `software/visws/video-io.md`) and records the 540's SD1100 serial digital card and the DA1100 audio card (its
  `software/visws/option-cards.md`); those pages own the video input and output facts, so this item stays only for what the graphics engine side adds.
- **Trapezoid and path fills, glyph fast paths.** Read 2026-11-29 ([2d-blit-video.md](../devices/cobalt-graphics/2d-blit-video.md#polygon-path-glyph-and-host-transfer-routines-read-for-the-remaining-2d-unknowns)):
  the trapezoid routines (solid read in full), the fill set-up and fast-fill structure, the path fill's call structure, the glyph-run routines' shape and the host-transfer routines' call sequence.
  Left, each with the route: the numeric edge-count limit of `bFillSetup` (the data word at 0x340b8 in the display driver), the convexity test's last lines, the glyph routines' per-width row
  arithmetic, and `DrvFillPath`'s complex-path loop were read in part only. Next: finish those four reads from the decompile in the same way.
- **Alpha blend in 2D.** Partly answered 2026-11-29: no routine of the NT 4.0 display driver writes the alpha-blend fields (every operand with the three displacements listed), and the Windows 2000
  display driver's `vAlphaBlend` turns it on with constant alpha for same-size blends that have a device surface ([2d-blit-video.md](../devices/cobalt-graphics/2d-blit-video.md#alpha-blend-in-2d-only-the-windows-2000-display-driver-turns-it-on)).
  Left: whether DirectDraw or GDI on NT 4.0 reaches it by another route (none found in the binary), and the engine's blend rounding.

## Texture and pixel pipeline: what the shipped software does not settle

Routes tried for all of these: the NT 4.0 5.2.4 OpenGL driver read in disassembly (texture, blend, depth, stencil, viewport,
context-creation and transfer routines), its program-database types, the Windows 2000 5.2.4 OpenGL driver by string and
table search, the display driver's YUV and fill paths, the white paper (features only). Written up in
[textures.md](../devices/cobalt-graphics/textures.md), [draw-and-buffers.md](../devices/cobalt-graphics/draw-and-buffers.md)
and [opengl-expectations.md](../software/windows/opengl-expectations.md). A model chooses a value for each and documents it.

- **Texel order inside a tile, and the order of tiles.** Unknown: no shipped software depends on it. Every texel reaches texture
  memory through an engine transfer, no routine of the OpenGL driver forms an address inside a tile (the texture store,
  transfer, small-tile and read-back routines were all read), and the CPU aperture window is the only CPU-visible view
  ([opengl-texture-levels.md](../software/windows/opengl-texture-levels.md#question-5-texel-order-inside-a-tile-and-tile-order-in-a-level)).
  A model chooses row-major tiles and row-major rows inside a tile and documents it. The unified-memory patent describes the O2's tile as rows of pixels ([section 7](../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period)), which agrees but is a document about the O2, not about Cobalt's texture tiles.
- **How the engine finds mip level k.** Inferred, not read: descriptor `id + min(k, kc)` and the small-level rows of the shared
  tile, from the driver's consecutive descriptors and its offset table
  ([opengl-texture-levels.md](../software/windows/opengl-texture-levels.md#question-4-how-the-engine-finds-level-k)). Open: level
  numbers beyond the lod word's range, and a texture with a missing level (bordered levels: see the next entry). A model chooses. The patents read describe other engines' caches and add nothing.
- **The unused transfer type codes 1 and 11 to 13**, and what type 5's decoder does with the packed 16-bit types. The channel order
  of types 4 and 5 is answered in [opengl-pixel-transfers.md](../software/windows/opengl-pixel-transfers.md#channel-order-of-types-4-and-5).
- **Linear surfaces.** The driver addresses a pinned host buffer as a surface 2048 bytes wide through `(s, t)` and gives the
  engine a page list; the descriptor holds only the slot and bit 19, which is a flat marker, not a row length
  ([decode](../software/windows/nt-display-driver-video.md#flat-host-buffers-row-pitch-and-the-staging-area)). The engine's own
  address rule is inferred only. A model chooses `t * 2048 + s * bytesPerTexel` through the page list.
- **The colour matrix's clamp words** (`GLCOPIXPOSTCMCLAMPMIN`, `GLCOPIXPOSTCMCLAMPMAX`, default 0 and `0xffffffff`): their
  meaning is from the names; no driver path sets them.
- **Primitive-mode bits 8 and 10:9** (set only by an overlapping copy) and **bit 3 of the render node's flags** (set by the
  screen-to-screen escape's argument `0x18`, never read in the window packet builder). Read as a scan direction and an
  unknown; a model may ignore the first when source and destination do not overlap.
- **Texture borders.** The driver side is read ([borders](../software/windows/opengl-texture-borders.md)): sizes, tiles and the
  map size fields use the interior (`size - 2 * border`), `GL_CLAMP` alone sends the border colour, and no border width or border
  texel is described to the engine. Unknown: where the extra texels of a bordered upload land and whether the engine clips them,
  and the filter blend at a border. Routes tried: both builds' level-size, parameter, upload and small-tile routines, the
  extension string, the published SGIS clamp extension text. Next: the generic span conversion after the upload set-up. A
  model samples the border colour under `GL_CLAMP` and ignores border texels.
- **Sampling arithmetic.** Filter precision, the rounding of level selection, the effect of `lodFracSize`, how a border is
  filtered (colour blend at the edge, above), and perspective correction. No shipped routine depends on them, and the patents read add nothing.
- **Rasterisation rules.** Coverage, fill convention, rounding of the 1/64 pixel position, attribute interpolation precision,
  line and point rules. The 0.492 and 0.508 viewport constants hint at a tie-break but do not state it.
- **Blend and write-mask arithmetic.** Rounding of the blend products, behaviour of the 4-bit colour formats under blend. Nothing
  in the driver depends on them beyond the codes.
- **Dither.** The driver side is read ([draw-and-buffers.md](../devices/cobalt-graphics/draw-and-buffers.md#dither)): bit 25 is
  `GL_DITHER` alone, sent at every colour depth, independent of blend and alpha, kept by pixel transfers. Unknown: the matrix size
  and values, the bits of each channel it touches, whether it changes a 32-bit buffer, whether it covers alpha, and its place against blend and the logic operation. The only published statements are the feature lists: the white paper's "dithering for
  5-bit RGB components" and the datasheet's "Dithering for 4-, 5-bit RGB components" and the product guide's "Dithering for 4- and 5-bit RGB components" (so the 12-bit format is dithered too; established as their words). Routes tried: all packet and mode-word writers in the three drivers, the register sets, the white paper,
  the datasheet, the product guide, and the [SGI patents of the period](../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period) (no colour dither; their only "dithering" is of the level-of-detail fraction); next route: a published screenshot of a gradient in a 15-bit buffer from a 320 or 540, none found so
  far. An emulator may leave 32-bit buffers undithered and apply an ordered pattern to the 15-bit format. Reachability of the 12-bit format and the
  texture-upload case are in [the dither, 4:4:4:4 and polygon offset page](../software/windows/opengl-dither-4444-polygon-offset.md).
- **Polygon offset in the engine.** The driver side is read ([draw-and-buffers.md](../devices/cobalt-graphics/draw-and-buffers.md#polygon-offset)):
  the packet is the factor and the units times 2^-16 or 2^-24, bit 28 follows the pick. Unknown: the slope measure the engine
  uses, the number format and rounding of the sum, the clamp, and the sign when the depth range is reversed. Routes tried: the NT 4.0
  OpenGL driver (the packet emitter, dither setter and bit 28 clear matched in the Windows 2000 build), the display driver
  (never sets bit 28), the miniport, OpenGL 1.2.1 for the meaning; next route: a published depth read-back or screenshot of
  coplanar decals from a 320 or 540, none found so far; the patents read say nothing about depth offset. An emulator may add `max(|dz/dx|, |dz/dy|) * factor + units` (the packet's word 2) to window depth before the encode.
- **Depth.** Partly answered, for the driver's side in [opengl-depth-stencil-fog.md](../software/windows/opengl-depth-stencil-fog.md): the
  16-bit word is a three-bit-exponent code the driver decodes with a table, the 24-bit depth is fixed point in the low three bytes
  with stencil in the top byte, and the clears write raw values. Open: the engine's encode rounding, the 16-bit depth with stencil,
  and the `equal_range` field of the depth word, never set; the patents read add only that the O2 design keeps depth and stencil in one buffer. A model encodes on the depth path only and stores raw words as sent.
- **Fog arithmetic.** The driver sends `trunc(255 * f)` per vertex with OpenGL's `f` (1 is no fog); the engine's interpolation,
  rounding and treatment of alpha are unknown. A model blends `(F * C + (255 - F) * C_fog) / 255` per colour channel.
- **The occlusion bit's writer and exact meaning.** The driver side is read whole ([instruments page](../software/windows/opengl-occlusion-instruments.md),
  [read-backs](../software/windows/engine-readbacks.md#1-the-packet-nodes-first-dword)):
  one bit, bit 31 of the retired sync-flagged node's first dword, read when the ring returns to the node and read as a running
  latch (cleared by bit 28, set by a passing fragment while bit 27 is on; inferred from the single initialise in Start). Unknown: no shipped software depends on more, and the engine's rule for setting it (any pixel, any sample after
  early rejection, count of at most one) is not stated anywhere. Routes tried: the ICD and miniport (the miniport never writes
  the word), the type declarations (`CoPktRespType`). An emulator author chooses: a constant 0 satisfies every caller. No fragment count exists in the software's view: nothing in any driver reads a counter, a status word or a register for one ([read-backs](../software/windows/engine-readbacks.md#summary)), so an emulator may expose only this bit, and any count it adds is its own.
- **Which mode-word bit the opaque stipple and styled-line fields read in 3D.** Unchanged from the 2D list.
- **Clip coordinates and mask 0 against flat buffers; degenerate fans; line ends.** The software's side is read
  ([page](../software/windows/engine-clip-degenerate-and-line-ends.md)). Unknown, no shipped software depends on more: which
  coordinates (before or after the origin) the window clip rectangles use; whether the engine draws a zero-area fan; whether the
  end vertex of a line that is not horizontal is exclusive. Routes tried: every transfer, fill and triangle routine of the OpenGL
  and display drivers and the miniport's window packet builders. Emulator choices: no window clip on flat destinations and mask 0
  unclipped; draw nothing for a degenerate fan and log it; a horizontal line with integer ends covers `x0` to `x1 - 1`.
- **Windows 2000 builds, routine by routine.** Partly answered 2026-11-29: the routine names of all three binaries, by vendor name from the Windows 2000 program databases (PDB 2.00 procedure records read with an own
  reader): [the comparison](../software/windows/w2k-opengl-driver-comparison.md#routine-by-routine-by-the-vendors-own-names-established-2026-11-29). Left: the operands of the 85 OpenGL and 38 display-driver pairs that differ,
  and a comparison that keeps three- and four-digit immediates.
- **How NT 4.0's `opengl32.dll` reads the driver registration.** The NT 4.0 and Windows 2000 patches both write one `OpenGLDrivers` value (`SGI` = `sgcoicd.dll`); only the Windows 2000
  `opengl32.dll` is read here, so what NT 4.0's does with that layout (and whether it has any `Flags` notion) is inferred
  ([registration](../software/windows/nt-opengl-icd.md#registration-and-the-version-handshake)). The Windows 2000 command-memory mapping is answered
  ([pool mapping](../software/windows/nt-opengl-icd.md#command-dma-in-one-place)): same allocator, node view write-combined. Left: an NT 4.0 `opengl32.dll` or a setup log from an NT 4.0 machine
  (none held; the NT 4.0 Server image held here is not a readable ISO 9660 volume to the tools tried).
- **Escapes `0xcace`, `0xcaca` and the `0x11` group of the display driver.** Bodies read in full 2026-11-29 ([escapes](../software/windows/opengl-escapes.md)); no caller exists in any SGI executable of the NT 4.0,
  Windows 2000, digital media or Supplemental Software Kit packs (the control-panel applet, the flat-panel library and the screen saver send only miniport request codes). Left: the third-party program that calls them.
- **Whether Windows XP's graphics stack accepts the Windows 2000 pack.** Narrowed 2026-11-29 ([the XP page](../software/windows/w2k-xp-compatibility.md#windows-xp-sp1-win32k-and-video-port-read-for-the-loader-tests-2026-11-29)):
  XP SP1's `win32k` loader accepts display drivers reporting `0x20000` to `0x30101`, which includes ours. Left: the hooks past the version test, the video port's rejections and resource arbitration. An emulator author assumes it loads and observes. HAL side, 2026-11-29: the build 2223 pre-release XP HAL for this machine exports what the pack imports and keeps the graphics-memory hand-over ([the XP page](../software/windows/w2k-xp-compatibility.md#the-windows-xp-build-2223-hal-pre-release-2026-11-29)); its `win32k.sys` and `videoprt.sys` were not read, so the win32k and video port questions stay open.
- **Why the NT 4.0 display driver at 8 bits per pixel can draw only black, teal and grey for colour icons.** The 8 bits per pixel routing, packets, palette tables (black is 0, dark cyan 6, light grey 7) and the `DrvSetPalette` start-index rule are in [display-driver-8bpp.md](../software/windows/display-driver-8bpp.md); the open part is GDI's translation and the engine's type 0 texture reads. A model run of the
  installed April 1999 driver at 640 by 480 shows every opaque icon pixel, the Display Properties monitor picture and the Internet
  Explorer start page background written through CPU aperture window 2 with the values 0, 6 and 7 only, while a Start button
  bitmap copied by the engine from off-screen memory carries `0xf8` to `0xff`. The driver reads no palette hardware and builds
  its translation tables without device input ([nt-display-driver-video.md](../software/windows/nt-display-driver-video.md#the-8-bits-per-pixel-palette-colour-translation-and-the-cpu-drawn-paths)).
  Next: check whether the engine pixel DMA of `vXferDMA_SB` returns screen contents and honours the logic operation word that
  `vXferDMA_BS` sends, and where GDI's 4 bpp to 8 bpp translation vector first becomes zero (the `XLATEOBJ` handed to `DrvCopyBits` and
  `bPuntBlt`).
  A second 8 bpp symptom is explained by the engine's side: white text drawn black (selected list and combo items, the white
  labels of the display applet's test bitmap) is the cached-glyph route's type 6 draw buffer with the index in bits 15:8 of the colour
  ([2d-blit-video.md](../devices/cobalt-graphics/2d-blit-video.md#text)); an engine that takes bits 7:0 writes 0. What is left is the
  test bitmap's gradient bars, which draw black while its flat colour bars are right. A flat colour GDI cannot
  map to a static entry is a dithered brush (`DrvDitherColor`, sixteen static indices), drawn by the pattern route: `vPatRealize`
  (64 point draws of the pattern byte into the brush cache), `vTexRealize` (a screen-as-texture copy into the pattern texture) and
  `vFillPat` (a textured fill with the 8 by 8 map). At 16 and 32 bits the same bars are solid fills, so this route is exercised
  only at 8 bpp. Next: check each of the three stages at 8 bpp (the cache points land with the index, the texture copy keeps it, the fill
  reads it), and read the colour map after the test bitmap's palette is realised. `DrvSetPalette@0x27dda` reads the colours from GDI at the start index GDI passes and writes them into the colour map from entry 0, so any call with a start index other than 0
  (an application palette realised at entries 10 to 245, if GDI issues one) lands shifted against GDI's own translation vectors ([display-engine.md](../devices/cobalt-graphics/display-engine.md#colour-map-gamma-cursor-video-capture)).
  Established as code; whether it explains the 0, 6 and 7 is not shown: those are the static black, dark cyan and light grey of the 20 reserved colours, which fits a translation vector built against a device palette that holds
  few distinct colours (inferred). Settles it: a model run that logs the arguments of each `DrvSetPalette` call and the `XLATEOBJ` of the first icon blit, or the NT 4.0 GDI source of the translation vector (`win32k.sys`, not held).

## Rendering engine arithmetic and vertex semantics

What [the triangle-path reading](../software/windows/opengl-triangle-path.md) leaves for an emulator author to choose.
No shipped routine or published document decides these; routes tried: the OpenGL driver's vertex, viewport, matrix,
lighting and colour-material routines, the display driver and miniport (draw flags, viewport and default context image).
Next: the Windows 2000 build of the OpenGL driver, by header constants, only repeats the driver side.

- **Missing z and w on a vertex.** Port A has no z; under the object-coordinate mode neither z nor w is sent. The model
  must supply z = 0 and w = 1 (inferred from matching the host path); what the engine does under the other two modes
  with the missing z is unknown (depth is off there).
- **Clip, w at or below zero.** Whether the engine clips, rejects or flags; the clip-check bit is never set.
- **Order and rounding of viewport offset, window origin and the 1/64-pixel conversion.** The sum is inferred; where it
  rounds is unknown. The bias pair is inferred to be a texture-coordinate offset; its interplay with the miniport's
  switch-in patch for a 3D context is unknown.
- **Host colour with lit vertices.** Added before or after the engine's clamp; whether ambient is scaled by the light
  scalar; the lighting-word specular-only bit (never set by the driver).
- **Diffuse block instance 1.** The generator's selector is traced (two-sided lighting off and a front or back colour-material face; [triangle path](../software/windows/opengl-triangle-path.md)); what the
  engine does with instance 1 stays inferred (also sets the ambient colour of that side). Settles it: the engine description.

## Cross-repo items and blocked rows (2026-12-09)

Found while answering peer questions on the HAL, the clock and the escapes. The facts below live in the sibling chips repository or in no checked source, so they stay open here.

- **XP on the SGI HAL: import counts and queued-lock offsets.** The counts (13 imports added, 8 dropped), the queued-lock offsets 0x3bc and 0x418, and the note that the SGI HAL leaves its dispatch table entry at +0x2c null are on no page of this repo. Chips `devices/cobalt/README.md` documents the same HAL ("As the NT HAL drives it") but gives no import counts or queued-lock offsets. The peer's chips commits are not in the chips tip checked here (6ec0502, shallow clone), so they were not checked. Next route: those commits, once they land, checked against the HAL they name, then linked from [framebuffer-driver-floor.md](../devices/cobalt-graphics/framebuffer-driver-floor.md).
- **Clock tick and the application processors' start-up.** The tick source (CPU timer entry 28, vector 0xd1, acknowledge by writing 0xfffffffd with a read-back) is written up in chips `devices/cobalt/README.md` ("Where the reload comes from" and "Who clears the pending bit") and should be linked from [guest-observable-gaps.md](../software/windows/guest-observable-gaps.md) item 1. Not checked on main: the 10 ms default, and the SIPI sequence and the 0x1e00 table write by each application processor. Next route: the default increment in `HalpInitializeClock` in halborg, and the start-up in chips `software/visws/boot-path.md` (a different board's notes, so only as a lead).
- **KVM hot paths: 8259 and timer access counts.** The per-interrupt cost of 4 to 7 port exits on the 8259 path and the three accesses per Cobalt timer tick are not on any cobalt page. The LAPIC TPR and EOI costs are on [hal-irql-apic-writes.md](../software/windows/hal-irql-apic-writes.md). Next route: count the accesses in the handler code, then write them there.
- **Escape 0x62 (WAIT_FOR_HARDWARE).** [opengl-escapes.md](../software/windows/opengl-escapes.md) says the escape asks the miniport whether to sleep and gives the conditions for answer 0. The "waits for the next node load" reading is not on that page. Unknown whether it matches the miniport's wake condition; next route: the miniport routine that the page names.
- **Blocked: V-2, V-10 and V-14.** The question text the peer sent names no content, and no page in this repo answers these ids. Needs the question wording before it can be checked.

## Answered

Moved here from the open list above, one line each with the page that holds the answer. Items still partly open stay above.

- **Texture type codes.** [textures.md](../devices/cobalt-graphics/textures.md) has the full table of GL formats to type codes, the filter, wrap and level-of-detail codes and the environment word. The unused codes 1 and 11 to 13 stay open above.
- **Windows 2000 display driver 2D routines.** The extra routines are the gradient-fill and replicate routines, and the alpha-blend hook reaches the engine through the existing copy routines: [the Windows 2000 comparison](../software/windows/w2k-opengl-driver-comparison.md#routine-by-routine-by-the-vendors-own-names-established-2026-11-29) and [alpha blend in 2D](../devices/cobalt-graphics/2d-blit-video.md#alpha-blend-in-2d-only-the-windows-2000-display-driver-turns-it-on).
- **Guest-visible items, ranked.** [The gaps page](../software/windows/guest-observable-gaps.md) lists every item an NT 4.0 or Windows 2000 guest can observe that is still unknown, ranked by how directly a shipped driver reaches it.
