# rendering-engine: the Cobalt rendering engine

The Cobalt chip set's 3D and 2D drawing unit in the Visual Workstation 320 and 540 (SGI "Cobalt" core logic). Other names: the Cobalt 3D engine, the packet engine, the RE (the interrupt pin 25 name in the miniport), the engine window at `0xc8000000`, `sgcomp.sys` and `sgcoicd.dll` as its drivers. The driver builds chains of packet nodes in a pool of main memory; the engine walks them and draws, and stops with an interrupt at nodes flagged for it. The register definitions are [registers.toml](registers.toml) and the generated [registers.md](registers.md); the register window, the command interface, interrupts and what the software expects are in [../cobalt-graphics/graphics-engine.md](../cobalt-graphics/graphics-engine.md); the packet words in [../cobalt-graphics/packet-set.md](../cobalt-graphics/packet-set.md); drawing in [../cobalt-graphics/draw-and-buffers.md](../cobalt-graphics/draw-and-buffers.md) and [../cobalt-graphics/2d-blit-video.md](../cobalt-graphics/2d-blit-video.md); textures in [../cobalt-graphics/textures.md](../cobalt-graphics/textures.md). The subsystem overview and grades are [../cobalt-graphics/README.md](../cobalt-graphics/README.md). The engine's arithmetic (set-up, interpolation, blending, depth formats, tile layout) is unknown: no source describes it, and no code other than SGI's own drivers drives it.

## Behaviour not on the other pages

**Reset values.** Unknown for every register of the window. The reads shipped software makes (cause, bit 31 poll, position) come after the driver has written the window, so none shows a power-on value. Would be settled by the Cobalt engine specification, not held, or a register dump from a real machine. The model's choice is documented in the QEMU manual page for the engine.

**Byte order.** The host is little-endian x86. Nodes and their link words are 32-bit little-endian dwords written by the CPU into the pool; the pool is reached through CPU windows at `0x80000000 + (id << 24)` and a second view at `0xc0000000`, with the store order the OpenGL driver relies on described in [packet-pool-window.md](../cobalt-graphics/packet-pool-window.md). Colour order in memory: red in the top byte at 32 bits ([textures.md type codes](../cobalt-graphics/textures.md#type-codes) for the two orders of texel data). Software expectation for what the drivers store; the engine's own byte-lane handling is unknown.

**Error behaviour.** The software reads two cause bits, `0x40000000` and `0x20000000`, from `+0x10018`; which events set each is unknown beyond the link-word flags ([Interrupts](../cobalt-graphics/graphics-engine.md#interrupts), [link word flags](../cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)). What the engine does on a draw into unmapped tiles, an unowned link or a malformed packet: not described by any shipped software beyond the cases named in [graphics-engine.md](../cobalt-graphics/graphics-engine.md#questions-answered-here); would be settled by the engine specification. Drivers detect a hung engine only by timeouts in their wait routines ([waits](../../software/windows/w2k-icd-packet-wait.md)).

**Errata and workarounds.** None documented. The driver's per-build differences (April 1999 build against the 5.2.4 builds, NT 4.0 against Windows 2000) are listed in [graphics-engine.md](../cobalt-graphics/graphics-engine.md) and [the Windows pages](../../software/windows/). Whether any driver step works around an engine bug: unknown; would be settled by the specification or SGI's release notes for the Cobalt graphics driver, none held.

**Revision differences.** The chip revision is read from the Cobalt CPU block `+0x08` (high nibble `0xa`, low nibble A0 to AF; NT refuses the part when the low nibble is 0 or 8) ([README](../cobalt-graphics/README.md#physical-map-graphics-related-windows-only)). Engine behaviour by revision: unknown, no software tests it. The April 1999 driver build uses window id 6 for the overlay back buffer where both 5.2.4 builds use id 7 for the stereo right-eye front buffer ([graphics-engine.md](../cobalt-graphics/graphics-engine.md#cpu-aperture-windows-at-0x80000000)).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers](registers.md#registers) and [the register window](../cobalt-graphics/graphics-engine.md#register-window-at-0xc8000000-0x19000-bytes) |
| reset values | Unknown: the software's reads of the window (the interrupt cause at `+0x10018`, its bit 31 poll and the position at `+0x10000`) come after the driver has written the window, so none shows a power-on value; would be settled by the Cobalt engine specification or a register dump from a real machine |
| bring-up sequence | Software expectation (NT driver and PROM code, not a hardware source): [Startup and platform dependencies](../cobalt-graphics/nt-software.md#startup-and-platform-dependencies) and [the emulator checklist](../cobalt-graphics/nt-software.md#emulator-checklist) |
| interrupts | Inferred (driver behaviour): [Interrupts](../cobalt-graphics/graphics-engine.md#interrupts) |
| DMA and descriptor formats | [Command interface in main memory](../cobalt-graphics/graphics-engine.md#command-interface-in-main-memory) and [pool and windows](../cobalt-graphics/packet-pool-window.md#where-the-pool-lives) |
| byte order | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| error behaviour | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| timing and ordering | [Link word flags](../cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine) and [handing a node over](../cobalt-graphics/packet-pool-window.md#what-the-driver-does-in-order-to-hand-a-node-over) |
| revision differences | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| software expectations | [How the OpenGL driver builds and submits packets](../cobalt-graphics/graphics-engine.md#how-the-opengl-driver-builds-and-submits-packets-sgcoicddll-524) and [NT software](../cobalt-graphics/nt-software.md) |
| pixel formats and arithmetic | [Colour, depth and stencil buffers](../cobalt-graphics/draw-and-buffers.md#colour-depth-and-stencil-buffers), [texture formats](../cobalt-graphics/textures.md#gl-formats-to-storage) and [what must be exact](../cobalt-graphics/draw-and-buffers.md#what-must-be-exact-and-what-may-be-approximated) |
| algorithms | [Polygon offset](../cobalt-graphics/draw-and-buffers.md#polygon-offset), [dither](../cobalt-graphics/draw-and-buffers.md#dither) and [the ROP table](../cobalt-graphics/2d-blit-video.md#5-the-rop2-table-and-the-rop3-reduction) |
| errata and driver workarounds | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| board wiring | Inferred (driver behaviour): [physical map](../cobalt-graphics/README.md#physical-map-graphics-related-windows-only) and [interrupt pins 24 and 25](../cobalt-graphics/graphics-engine.md#interrupts) |

Checklist: complete
