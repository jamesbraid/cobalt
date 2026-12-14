# arsenic: the Cobalt display back end

Arsenic is the display back end of the Visual Workstation's graphics subsystem (SGI 320 and 540, "Cobalt" chip set): frame-buffer scan-out from main memory, timing generator, dot-clock PLL, colour map, gamma, cursor, and two I2C buses (a CRT DDC bus and a flat-panel bus). Other names: Arsenic, the display back end, DBE (the Linux `sgivwfb` driver's name), the `as` routines of the NT miniport, the block at `0xd0000000`. It is not the O2's GBE, though the register naming is similar ([comparison](../cobalt-graphics/family-comparison.md#3-display-back-end)). The register definitions are [registers.toml](registers.toml) and the generated [registers.md](registers.md); everything the software does with them, and the mode table, is in [../cobalt-graphics/display-engine.md](../cobalt-graphics/display-engine.md). The subsystem overview is [../cobalt-graphics/README.md](../cobalt-graphics/README.md). The grades are the overview's [grades](../cobalt-graphics/README.md#grades).

## Behaviour not on the other pages

**Reset values.** Unknown for every register, including whether any bit is write-one-to-clear. Neither driver, the PROM nor Linux reads a register to learn its power-on state: the identity word and chip ID are fixed identifiers, and `ctrlstat` bit 25 and the I2C lines are read after the writer has driven the block, so only post-firmware state is ever seen. Would be settled by the Arsenic specification (not held), or by a register dump from a real machine taken before the PROM runs, which no one has. A model must not copy the O2 GBE's reset values across ([comparison](../cobalt-graphics/family-comparison.md#cobalt-unknowns-another-family-can-settle-by-analogy-all-graded-inferred)).

**Byte order.** Registers are 32-bit and accessed only with 32-bit uncached loads and stores; the host is little-endian x86. Pixel memory byte order is set by `config` bit 5 (little-endian pixel memory), which every writer sets; 16-bit pixels are little-endian words with red at the top, 32-bit pixels read red in the top byte of a little-endian word under NT and Windows 2000 and red in the low byte under Linux's declaration ([display-engine.md](../cobalt-graphics/display-engine.md#questions-answered-here), [framebuffer-driver-floor.md](../cobalt-graphics/framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated)). Software expectation for the drivers' expectation, inferred for the hardware.

**Error behaviour.** No error status register is read by any shipped software. Accesses to gaps in the block (between the registers) and the decoded extent past `+0x8001f` are not shown by any code: unknown, would be settled by the specification or a read of a gap on a real machine. The PROM's self-test reports failure when `bist` bits 27 to 24 are set after it writes 0 and polls bit 31 ([prom-init.md](../cobalt-graphics/prom-init.md#the-id-check-and-the-register-self-test)). NT refuses to attach when the identity word is not `0x666` ([display-engine.md](../cobalt-graphics/display-engine.md#general-block)). The I2C transfer routine retries a panel block three times before it reports an error ([display-engine.md](../cobalt-graphics/display-engine.md#the-transfer-routine)).

**Errata and workarounds.** None documented: no release note, patent or source names an erratum of this block. Linux's own source comments question one of its unexplained writes (`ctrlstat`, [display-engine.md](../cobalt-graphics/display-engine.md#general-block)). Unknown whether any driver step (the one-second PLL start sequence in NT) is a workaround; would be settled by the 5.2.4 pack's source comments, which carry none, or by the specification.

**Algorithms.** The dot clock is 27 MHz times M over N, divided by 2 to the P ([display-engine.md](../cobalt-graphics/display-engine.md#general-block)); the active width is `(OFF - ON) mod total + 2` ([display-engine.md](../cobalt-graphics/display-engine.md#questions-answered-here)). Nothing else is computed (no hash or checksum).

**Revision differences.** The revision is in the Cobalt CPU block at `0xc2000000` `+0x08` (high nibble `0xa`; NT refuses low nibbles 0 and 8), not in this block ([README of the subsystem](../cobalt-graphics/README.md#physical-map-graphics-related-windows-only)). The firmware releases 1.0006 and 1.1005 program the block the same way ([prom-init.md](../cobalt-graphics/prom-init.md#what-changed-between-the-two-releases)). Revision-dependent register behaviour: unknown, no software tests it.

## Panel identities on the flat-panel bus

The panel status device on the flat-panel I2C bus carries a panel id in bits 7 to 5 of its status byte. The PROM acts on 3 (1024 by 768), 4 (1280 by 1024) and 5 (1600 by 1024, the 1600SW), and treats any other id or no answer as no panel; the NT HAL and miniport treat any non-zero id as the 1600 by 1024 panel. With no panel the PROM falls back to 1024 by 768 at 75 Hz. The O2's 1600SW adapter shares the status device ([../cobalt-graphics/display-engine.md](../cobalt-graphics/display-engine.md#panel-ids)). The ids 1, 2, 6 and 7 are named by no source. Source: the same page and the firmware's panel probe, software expectation for each program's behaviour. The panel's EDID bytes and the brightness part's byte meanings are unknown; no real panel's bytes were read and no public EDID dump of an SGI panel was found.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers](registers.md#registers) and [the block, with evidence](../cobalt-graphics/display-engine.md#general-block) |
| reset values | Unknown: the reads software makes are the identity word and chip ID (fixed identifiers), `ctrlstat` bit 25 and the I2C lines, all after the block has been driven, so none shows a power-on value; would be settled by the Arsenic specification or a register dump from a real machine before the PROM runs |
| bring-up sequence | Software expectation (NT driver and PROM code, not a hardware source): [Register writes in order](../cobalt-graphics/prom-init.md#register-writes-in-order-graphics-console) and [the minimum a console needs](../cobalt-graphics/framebuffer-driver-floor.md#1-registers-a-frame-buffer-driver-needs) |
| interrupts | Inferred: four scanline interrupts programmed through `vt_intr01` and `vt_intr23`, whose field meanings the register page grades inferred ([Video timing block](../cobalt-graphics/display-engine.md#video-timing-block-0x10000), [registers](registers.md#register-vt_intr01)); vertical retrace reaches the CPU through the register at `0xca000000` on pin 24, inferred from driver behaviour ([Interrupts](../cobalt-graphics/graphics-engine.md#interrupts)) |
| DMA and descriptor formats | [Tile lists and linear fetch](../cobalt-graphics/display-engine.md#overlay-normal-plane-did) |
| byte order | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| error behaviour | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| timing and ordering | [Dot clock start sequence](../cobalt-graphics/display-engine.md#general-block) and [the clock writers](../cobalt-graphics/framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated) |
| revision differences | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| software expectations | [NT miniport, display driver and Linux](../cobalt-graphics/nt-software.md) and [the floor a driver needs](../cobalt-graphics/framebuffer-driver-floor.md) |
| pixel formats and arithmetic | [Pixel order and mode table](../cobalt-graphics/display-engine.md#mode-table) and [questions answered](../cobalt-graphics/display-engine.md#questions-answered-here) |
| algorithms | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| errata and driver workarounds | [Behaviour not on the other pages](#behaviour-not-on-the-other-pages) |
| board wiring | [Panel connector, I2C pins and panel ids](../cobalt-graphics/display-engine.md#i2c-and-the-flat-panel) and [Panel identities](#panel-identities-on-the-flat-panel-bus) |

Checklist: complete
