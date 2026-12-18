# Cobalt display back end (DBE): registers, scan-out and modes

The display half of the Cobalt graphics subsystem is a register block at physical `0xd0000000` that matches, offset for
offset, the display back end of the O2 (see [GBE](https://github.com/jamesbraid/chips/blob/main/devices/gbe/README.md)): same timing generator, same tiled frame buffer
fetch, same colour map, gamma, cursor and video-capture blocks. That the offsets and fields agree is established as a
comparison for every one both drivers touch ([family comparison](family-comparison.md#3-display-back-end)); that the chip is the
same design is inferred. For the cursor and 10-bit gamma words (written, but their effect is never read back) the agreement of layout is all there is, so what they mean is inferred; for the capture words, which nothing touches, it is unknown. The GBE page's field tables are the best available
description of them, untested on Cobalt. Linux calls
the block DBE and the NT miniport prefixes its routines with `as`. Back to the [overview](README.md). The registers below are also defined, with offsets, widths, fields and grades, in [the Arsenic register definitions](../arsenic/registers.md), from which the generated C, Rust and Python outputs are built. A scan of the NT miniport's and display driver's disassembly for displacements into the block found no access outside the registers on this page.

Every store is a 32-bit store, and the block is mapped uncached (Linux `sgivwfb.h`: "all loads and stores must be 32 bits"). **Loads are not all 32 bits wide:** four
live-copy bits are tested with byte loads in shipped code, one byte at the register's own address or the byte that holds the bit: bit 0 of `frm_inhwctrl` (`+0x30008`),
bit 0 of `ovr_inhwctrl` (`+0x20004`), bit 0 of the byte at `+0x40002` (bit 16 of `did_inhwctrl`) and bit 7 of the byte at `+0x10003` (`FREEZE`, bit 31 of `vt_xy`). They are in the NT miniport
(`asStopNormal@0x1bafa`, `asStopOverlay@0x1bb34` and `asStopDID@0x1bb6e`, loads at `0x1bb14`, `0x1bb4e` and `0x1bb8b`), PROM 1.1005 (`0x1131678`, `0x11316d3`, `0x11316dc`, `0x11316e5`, `0x1131ccf`) and the NT 4.0 HAL (`halborg.dll@0x80014f17`). Established.
A block that answers a byte load by returning the byte of the 32-bit register at that address (little-endian) satisfies all of them; whether it also answers halfword loads, or byte stores,
is not shown by any code and unknown (would be settled by the Arsenic specification). Offsets below are from `0xd0000000`.

Evidence per row: **L** = Linux `sgivwfb.c` and `sgivw.h` (public); **N** = the routine in NT `sgcomp.sys` v5.2.4 that
writes it (read in full); both agree where both are named. Grades are the overview's. "Software expectation" in a row
or paragraph names what a shipped routine writes or waits for; the grade of what the hardware does with it is inferred,
as in [the register definitions](../arsenic/registers.md). No reset value is established for
any register: neither driver reads one to learn it (the identity word is a fixed identifier), and both only ever see a post-firmware state.

## Questions answered here

**What is the minimum Arsenic behaviour a guest needs to show a console: linear scan-out only, VGA text, or more?** Linear
scan-out only. No shipped Cobalt console, firmware or driver drives a VGA text mode on this block: the PROM's text console, the
Windows 2000 boot video driver and the Linux console all draw pixels with the CPU into a frame buffer; the PROM's "Enable VGA Mode"
string is a boot-menu entry that touches none of the block's registers, and the second video device a Windows registry export lists
(`mnmdd`, not SGI's, claiming only legacy VGA ranges: [board data](board-data.md#the-registry-export)) does not show that this chip has a VGA text mode. The floor is the identity word `0x666` at `+0x14`, the
live-copy words following the shadow words, a linear (`frm_control` bit 1) or tile-list fetch with `frm_size_tile` and
`frm_size_pixel`, the timing windows, and for 8 bits per pixel a colour map whose FIFO word reports free entries
([README](README.md#what-an-emulator-needs-for-a-console-and-for-the-nt-or-linux-display),
[the floor page](framebuffer-driver-floor.md#1-registers-a-frame-buffer-driver-needs)). Software expectation for what the drivers need; the
hardware's reading is inferred.

**What is the 16 and 32 bpp byte order, and how is a 15-bit pixel widened to eight bits at scan-out?** 16 bit: a little-endian word
with red at the top, agreed by every writer. 32 bit: NT's pixel-format table and the Windows 2000 frame buffer driver (GDI
composing under masks red `0xff000000`, green `0x00ff0000`, blue `0x0000ff00`) put red in the top byte; Linux's declaration puts
it in the low byte. Software expectation for the drivers' expectation, inferred for the hardware (red in the top byte). No shipped
routine, table or document states the 15-bit widening. Inferred by analogy with the O2 display chip, whose specification ("GBE ASIC spec for REV1.1", 18 July 1996, no document number printed; page 17 and its diagram 1 on page 18) states bit
replication before the colour map: replicate the top bits (white `0xfffe` shows `0xffffff`). Would be settled by the Arsenic
specification, or a published screenshot of the Windows 2000 desktop at 32 bits
([floor page, section 5](framebuffer-driver-floor.md#5-status-what-must-be-bit-exact-and-what-may-be-approximated)).

**When the visible width is narrower than the tiled frame width, what does the display back end do? Is 640 or 800 visible over a
1024-byte tiled pitch the expected case, and what sets the visible rectangle?** Yes, it is the expected case: at 8 bits per pixel
640 and 800 pixels are both two 512-byte tile columns (1024 bytes) apart per line, and the PROM's 640 by 480 mode writes 640
active pixels against a 1024-byte stride. The visible rectangle is set by the pixel-enable windows `vt_hpixen` and `vt_vpixen`
(active width is `(OFF - ON) mod total + 2`), not by the tile registers; the frame starts at its first byte at the first active
pixel and there is no pan or offset register ([below](#overlay-normal-plane-did), the paragraph on frame width). Software expectation for
what each writer programs; inferred that fetch pitch and shown width are independent.

**Does sgibvid boot-video drawing step rows by the mode width (a 640-byte pitch at 640 by 480 by 8) or by the 1024-byte stride, and which
reading is right?** `sgibvid.dll` steps every row by the mode width, 640 bytes at 640 by 480 by 8 and 1600 at the flat panel's
1600 by 1024 (the two row-indexing instructions are at `0x80010d78` and `0x80010e09`); it allocates the frame rounded up to whole
columns (1024 bytes a row at 640) but does not use that as its pitch. It writes the width register with remainder 0.
Software expectation for the driver. That the hardware's pitch with remainder 0 is the visible width is inferred from the rule below; no
document states it.

**Is the width-register rounding rule "whole tile columns apart when the register has a remainder, the visible width when it has none"?**
It is the one rule that fits every shipped writer (the firmware, `sglfb.sys` and `sglfb.dll` write a remainder and lay lines out
whole columns apart; `sgibvid.dll` and Linux write none and lay lines out the visible width apart). Software expectation for each writer;
inferred as the hardware's rule. **Unknown:** the mechanism, that is where the hardware takes the visible width from when the
remainder is 0 (the only per-mode width in the block is the `vt_hpixen` window), and whether the shipped Windows 2000 boot video
and Linux console displayed correctly on a real machine. Would be settled by the Arsenic specification, or a report of
`sgibvid.dll`'s boot screens on a real machine.

**What is the flat-panel EDID layout, and what do the `0x50` device, the gamma and the colour sensor do?** The miniport uses only
the version, the checksum and the size bytes of the EDID (bytes `0x15` and `0x16` in version 1); nothing in the Windows software
depends on the rest ([EDID](#the-panels-four-devices)). The `0x50` device is two 6-bit digital potentiometer channels
whose command bytes match the X9221 family exactly (inferred identity); the library calls them brightness, the ColorLock guide
says they set the backlight intensity, and which lamp bank each dims is unknown. Gamma is not on that bus: it is the two gamma maps
in the display block (`0x60000`, `0x68000`), loaded through the miniport's gamma request. The ColorLock sensor is at `0x30`
and `0x31`: one command byte (0 in the presence test, `0x0a` to measure), then four bytes back; the chip, the command's
meaning and the unit are unknown. Would be settled by the panel's design description or a read from a real panel.

**What is the DDC behaviour on the CRT bus, and what are the mode timings and pixel clocks?** The CRT's bus is the `i2c` register
(`+0x08`: bit 0 SDA, bit 1 SCL, a 1 pulls the line low). The miniport reads the EDID from device `0xa2` (256 bytes), then `0xa6`
(256), then `0xa0` (128), writing the start offset first and reading after a repeated start, three tries each, and re-reads it
when the `EnableDDCSupport` registry value changes; the mode table is not filtered by what the monitor reports. Software expectation. The
mode table (27 rows, clocks, totals and PLL values) is [below](#mode-table); the dot clock is inferred to be 27 MHz times
`M/N` divided by `2^P`, which fits 26 of the 27 rows to 1.4 percent. **Unknown:** PLL lock time and what the `RUN` bit does to
scan-out; would be settled by the Arsenic specification or a published register dump from a running machine.

**Which SGI flat-panel EDID dumps exist (1600SW and other panels), with IDs and detailed timings; does the 1600SW report 1600 by 1024
at 60 Hz?** No dump read from a panel's own EDID store is held for any SGI flat panel. One public dump exists for the 1600SW read
through the Multi-Link Adapter, which has its own microcontroller and was probably in analog mode, so it describes the adapter
and not the panel (observed, as published; [source](../../references/documents/INDEX.md#panel-and-owner-documentation)): manufacturer
`SGI` (bytes 8 and 9 `0x4c 0xe9`), product `0x1600`, EDID version 1.3, analog input, 16 by 10 cm, a first detailed timing of
1600 by 1024 at 60 Hz with a 108 MHz clock (1704 by 1056 total, active 1600 by 1024, horizontal front porch 16 and sync 48,
vertical front porch 1 and sync 3, both syncs negative), a second of 1280 by 1024 at 74 Hz, and the monitor name "SGI Multilink". So yes, the
adapter reports 1600 by 1024 at 60 Hz, but the NT miniport's own flat-panel row is 106,913 kHz with totals 1670 by 1080 (a
digital timing with no front porch), which that dump does not reproduce. No dump of a 1024 by 768 or 1280 by 1024 SGI panel was
found. Would be settled by an EDID read from a panel's store over the panel connector.

## General block

| Offset | Name (Linux) | What | Evidence | Grade |
|---|---|---|---|---|
| `0x000` | ctrlstat | chip revision in `[3:0]` (the firmware reads it before it writes anything; Linux declares it as a constant field; that the registry's "Display Engine: 002" is this nibble is an assumption, [board data](board-data.md#the-registry-export)), `SENSE_N` `[4]`, `PCLKSEL` `[29:28]`. NT writes `0x30000000` as the last step of every mode set; Linux writes `0x20000000` before programming and `0x30000000` afterwards if bit 25 reads set. Linux treats `PCLKSEL` below 2 as "not scanning out from the internal dot clock". Meaning of bit 25 unknown | L, N | inferred |
| `0x004` | dotclock | PLL: `M` `[7:0]`, `N` `[13:8]`, `P` `[15:14]`, `RUN` `[20]`. Both drivers write `M-1` and `N-1`. Output is 27 MHz times `M` over `N`, divided by 2 to the `P`; reproduces the clock column of 26 of the 27 NT table rows to within 1.4 percent (see below) | L, N | inferred (fields), inferred (formula) |
| `0x008` | i2c | CRT I2C lines (DDC). NT's `CoDDC_GetEDID` reads an EDID over it, or over `i2cfp` when a flat panel answered the probe. Bit 0 SDA, bit 1 SCL, 1 pulls the line low (see below) | L, N | inferred (the NT routines are software expectation) |
| `0x00c` | sysclk | system clock PLL. Neither driver touches it | L (name only) | unknown |
| `0x010` | i2cfp | flat-panel I2C lines, bit-banged. See below | L, N | inferred (the NT routines are software expectation) |
| `0x014` | id | NT refuses to attach unless it reads `0x666` | N | inferred |
| `0x018` | config | see below | L, N | inferred |
| `0x01c` | bist | internal self-test. Neither driver reads it; the PROM's self-test writes 0 and polls bit 31 for completion, then reports a failure when bits 27:24 are set ([prom-init.md](prom-init.md#the-id-check-and-the-register-self-test)) | L (name only), PROM | inferred |

**Dot clock start sequence (NT `asSetConfigAndTiming`).** Clear everything above bit 15, wait 40 ms, write `0x4101`
(`M=2, N=2, P=1`), wait 40 ms, write `0x104101` (adds `RUN`), wait one second, write `0x4101`, wait 100 ms. Then, after
the timing registers below, write the real value without `RUN`, wait 40 ms, set `RUN`, wait 200 ms. No lock bit is
read. What the driver does; the purpose of the one-second dance is unknown. Linux writes the real value
with `RUN` and waits 11 ms.

**`ctrlstat`, `dotclock` and `sysclk` across every writer (software expectation as writes, the readings are inferred).**

- `ctrlstat` is written whole, never by read-modify-write. PROM 1.1005 writes `0x20000000` first (`1.1005@0x1131547`); then, after the whole mode set, writes `0x30000000` only if bit 25 reads set
  and no panel was found (`@0x1131d0a` to `0x1131d40`), and with a panel sets bit 26 (`|= 0x04000000`, `@0x1131d2f`) and leaves bits 29:28 at 2. Linux writes `0x20000000` first and `0x30000000` last only if bit 25 reads set (`sgivwfb.c`, `activate_par`,
  Linux 2.4.37.11 lines 255 and 481 to 486; the comment on the last block is "What's this section for??", so its author did not know either). The NT 4.0 miniport (`asSetConfigAndTiming@0x1bbcc`) and the Windows 2000 frame buffer miniport (`sglfb.sys@0x10de6`) write `0x30000000` unconditionally as their last step, with or without a panel, which drops bit 26;
  the Windows 2000 boot video driver (`sgibvid.dll@0x800109b6`) writes it unconditionally as its first step, before it touches the PLL, and never again. **Only the firmware and Linux ever read bit 25, and both
  use it as a gate for selecting the internal clock; the three Windows writers never read it.** So no shipped software shows what the bit reports; the one reading that fits all five writers is a "dot clock PLL ready" flag that the PROM and Linux wait for
  and the Windows drivers cover with fixed delays. Inferred, not shown; would be settled by the Arsenic specification.
- The PROM's and Linux's stop routine tests `(ctrlstat & 0x30000000) == 0x30000000` (PROM, `1.1005@0x1131669` to `0x1131672`) or `PCLKSEL >= 2` (Linux, `dbe_TurnOffDma`) after the same code wrote `0x20000000`. If bits 29:28 read back as written the PROM's test can never pass
  and its stop code is dead; the PROM and Linux run it only when it passes, so either the bits are not plain read-write latches (the PLL select could read back as the clock actually in use) or that code is unreachable. Inferred; no software tells which, and the Arsenic specification would.
- A sibling note on the O2's display chip (the crime repository, `devices/gbe/gbe.md` at `357380d`; it names the O2's registers from the GBE 1.1 specification) lays out its `ctrlstat` as a sense bit at 4, ten I/O pin pairs in bits 25:6, half-phase at 26, composite-sync polarity at 27 and the clock select at 29:28. That
  cannot be this chip's bit 25: the firmware tests bit 25 straight after writing `0x20000000`, which would have cleared a pin-pair bit, and every Windows writer sets bits 29:28 without it. The same note reports that an O2 diagnostic's console message says it changed the half-phase bit for the 1600SW panel, which agrees with the Cobalt PROM setting bit 26 only with a panel;
  it is a note, not evidence here, and bit 26's function stays unknown, with that note named as the lead.
- `dotclock`: every writer clears `RUN` (and everything above bit 15) before it changes `M`, `N` and `P`: the PROM (`1.1005@0x1131956`, step 1 of the timing routine in [prom-init.md](prom-init.md)), Linux (`dotclock & 0xffff`, line 357), NT (`asSetConfigAndTiming`) and both Windows 2000 drivers. They then set the new value in one of two ways. PROM and Linux write the value with `RUN` set in one store and wait 11 milliseconds; `sglfb.sys` writes it with `RUN` set once early (20 ms wait, `0x10de6`) and again after the frame set-up (11 ms, as the PROM does); `sgibvid.dll` writes it once with `RUN` set and waits 20 ms. The NT 4.0 HAL (`halborg.dll@0x80015158` clears, `@0x800153a3` writes) also writes it with `RUN` set in one store and returns with no wait at all. Only the NT 4.0 miniport writes it without `RUN`, waits 40 ms, sets `RUN` and waits 200 ms.
  Five shipped programs use the single store with a short wait or none, so they expect the hardware not to need `RUN` written separately or a 200 ms wait (inferred: no report says they ran correctly on a real machine); nothing says what `RUN` clear does to the output (stops it, parks it low, or only holds the PLL at a known setting) and nothing in the software reads the
  output while it is clear. The sibling note names `dotclock` bits 22 ("out of range") and 23 ("out of lock") as read-only status in the O2 chip; no Cobalt software reads those bits, so whether this chip has them is unknown (the Arsenic specification would settle it).
- `sysclk` (`+0x0c`): no shipped writer or reader touches it, in the NT 4.0 miniport and HAL, the Windows 2000 pair, the firmware or Linux (named only in `sgivwfb.h`). With nothing to read, its reset behaviour is whatever the board needs, and a model need not implement it.
- The NT mode set's first step (clear everything above bit 15, wait 40 ms, write `0x4101`, wait 40 ms, add `RUN`, wait a full second, write `0x4101` again, wait 100 ms) runs the PLL through
  `M = 2`, `N = 2`, `P = 1` (a 13.5 MHz output from a 27 MHz base by the formula above) with `RUN` set for one second before the real value is programmed. Neither the firmware nor Linux does it. Nothing in the 5.2.4 pack's code or symbols explains it (no status read, no named purpose), so the purpose is unknown; the two readings that fit are "start the PLL from a locked, known setting so the next change never starts from an unknown state" and "give a monitor's mode detector a stable known signal first". Only the second would matter to a guest. Would be settled by the Arsenic specification.

**Config register (`0x018`).** Bits from Linux names: `0x01` video DAC enable, `0x02` sync on green, `0x04` pixel
blank, `0x08` flat-panel enable, `0x20` little-endian pixel memory, `0x40` tile history, `0x80` extended addressing.
NT writes `0xe5` (all of `0x80`, `0x40`, `0x20`, `0x04`, `0x01`), adds `0x02` when the mode asks for sync on green or a
boot option says so, always adds `0x08`, and clears `0x01` when a flat panel answered the probe unless the mode carries
the "magic key" flag (`0x2000`). Linux defines a frame-buffer value of `0xa7` (`0x80`, `0x20`, `0x04`, `0x02`, `0x01`) but its mode-set code never
writes the register; the PROM writes that value ([prom-init.md](prom-init.md)). Inferred (driver behaviour); a model should accept any value. Windows 2000's `sglfb.sys` writes `0xa5` (`0xad` with a flat panel, adding bit 3 and keeping the DAC on) and its boot video driver `0xad` with a CRT and `0xac` with a panel, so a third and fourth value are seen; neither Windows 2000 driver writes bit 6 (tile history) or bit 1.

**What the two Windows 2000 drivers add (`sgibvid.dll`, `sglfb.sys`; software expectation as their code, inferred as hardware).** Both are described in
[NT drivers](../../software/windows/w2k-display-drivers.md). They write the same timing, tile and PLL registers as the SGI
5.2.4 miniport above, in a similar but not the same order (`sgibvid.dll` writes `ctrlstat` first, and both write `dotclock` with `RUN` set in one store, see [the clock writers](#general-block)), and both (and the earlier Linux driver) set the linear bit. Both find a flat panel by reading back what the firmware left in the panel drive registers:
`fp_hdrv` low 12 bits `0x640` and `fp_vdrv` low 12 bits `0x401` (1600 columns, 1025 rows). That the PROM's mode set writes `0x640` and `0x1401` for panel id 5 is established ([prom-init.md](prom-init.md#flat-panel-registers)), so the two registers hold what these drivers test for unless something between the firmware and the OS rewrites them (no shipped code does; the hardware's behaviour is inferred). The SGI miniport writes the row end as `H + 1`, 1025, and so leaves the same `0x401` in the low 12 bits (the disassembly of `asSetConfigAndTiming` increments the row count before the mask). Both require `id` (`+0x14`) to read `0x666`. The boot video driver's own table has two timing records, 640 by 480 (800 by 525 total) and the 1600 by 1024 panel (1670 by 1080
total), in the same record layout as `cobaltVTimings`; it is the only place a Windows driver programs the display with no SGI pack present, so a model that satisfies it
satisfies the Windows 2000 setup display path.

## Video timing block (`0x10000`)

Every window register is `ON` in bits `[23:12]` and `OFF` in bits `[11:0]`. The right-hand column gives what NT
writes from its mode record (width `W`, height `H`, totals `Ht` and `Vt`, blank, sync and PLL fields; the record is the
same layout as Linux's `dbe_timing_info`). Linux differs only where noted. All entries: inferred.

| Offset | Name | NT writes |
|---|---|---|
| `0x10000` | vt_xy | live `x` `[11:0]`, live `y` `[23:12]`, `FREEZE` `[31]`. NT writes 0 first if frozen; its `asGetScanline` returns `[23:12]`. Linux treats `FREEZE` as "counter stopped" |
| `0x10004` | vt_xymax | `Ht` in `[11:0]`, `Vt` in `[23:12]` (zero while programming) |
| `0x10008` | vt_vsync | vsync start and end |
| `0x1000c` | vt_hsync | hsync start and end |
| `0x10010` | vt_vblank | vblank start and end |
| `0x10014` | vt_hblank | `ON = (hblank_start - 5) mod Ht`, `OFF = hblank_end - 3`. Linux writes `ON = hblank_start` |
| `0x10018` | vt_flags | `[2]` invert hsync drive when the mode flag `0x10` is set, `[0]` invert vsync when `0x20`. NT's `asSetPowerState` also drives `[1]` and `[3]` (below). NT writes `0x40` then `0` during programming, and its retrace handler sets bit 6 in stereo modes |
| `0x1001c` | vt_f2rf_lock | frame-to-field and frame-lock Y: `(vblank_start << 12) \| 0xfff` (mono), `(vblank_start << 12) \| vblank_start` (stereo). Linux does not write it |
| `0x10020` | vt_intr01 | scanline interrupts 1 (`[11:0]`) and 0 (`[23:12]`). NT parks both at `0xfff` (`0xffffff` written) |
| `0x10024` | vt_intr23 | the same for interrupts 3 and 2 |
| `0x10028` | fp_hdrv | flat-panel horizontal drive; NT sets `OFF = W` when a panel is present |
| `0x1002c` | fp_vdrv | `ON = 1`, `OFF = H + 1` (NT writes `0x1000 \| ((H + 1) & 0xfff)`, that is `0x1401` for the 1024-row panel; with no panel `OFF` is 0). The disassembly increments the row count before the mask |
| `0x10030` | fp_de | flat-panel data enable; NT writes `0xffffff` |
| `0x10034` | vt_hpixen | `ON = hblank_end - 19` (wrapped by `Ht`), `OFF = (ON + W - 2) mod Ht`. Same in Linux |
| `0x10038` | vt_vpixen | `ON = vblank_end`, `OFF = vblank_start`. Same in Linux |
| `0x1003c` | vt_hcmap | colour-map write window, horizontal: `hblank_start`, `hblank_end` (Linux: `hblank_end - 3`) |
| `0x10040` | vt_vcmap | vertical: `vblank_start`, `vblank_end` |
| `0x10044` | did_start_xy | `Y = vblank_start - vblank_end - 1` (a small negative number), `X = hblank_end - 20` (wrapped) |
| `0x10048` | crs_start_xy | `Y` one more than the DID `Y`, `X = hblank_end - 54` (wrapped) (Linux calls 54 `DBE_CRS_MAGIC`) |
| `0x1004c` | vc_start_xy | same `Y` as DID, `X = hblank_end - 4` |

The NT code writes `vt_hpixen`, `vt_vpixen` first as `0xffffff` (off), starts the PLL, then writes the real values
last. The scanline-interrupt registers are written only through `asSetInterrupt(n, y)`, which accepts `n` below 4 and
`y` below 4096. Inferred (driver behaviour).

**Blanking and power (DPMS).** NT's `asSetPowerState` takes states 1 to 6 and edits bits `[3]` and `[1]` of `vt_flags`:
state 1 (on) clears both, 2 (standby) sets `[1]`, 3 (suspend) sets `[3]`, 4 to 6 set both. Which signal each bit
gates is inferred (bit `[1]` horizontal, bit `[3]` vertical, from the VESA states). With a flat panel present NT
instead clears bit 2 of the panel's status byte over I2C for states 2 to 6 and sets it for state 1 ([the status byte](#the-panels-four-devices)).

## Overlay, normal plane, DID

| Offset | Name | What | Grade |
|---|---|---|---|
| `0x20000` | ovr_width_tile | overlay plane width: whole 512-byte tile columns in `[12:5]`, remainder in 32-byte units in `[4:0]`, `FIFO_RESET` `[13]` pulsed set then clear (NT and Linux). Overlay is always 8 bits per pixel | N, L: inferred |
| `0x20004` | ovr_inhwctrl | live copy; bit 0 is the DMA-enable that NT polls until it reads clear | inferred |
| `0x20008` | ovr_control | shadow; bit 0 DMA enable, rest the overlay's tile-list pointer. The miniport's `asStartFrm` loads the list pointer without bit 0; the display driver's `vSetOvrFetch` writes the pointer with bit 0 set to start the fetch and the pointer alone to stop it | inferred |
| `0x30000` | frm_size_tile | normal plane. `[12:5]` whole tile columns, `[4:0]` remainder in 32-byte units, `[14:13]` depth (0 = 8 bpp, 1 = 16, 2 = 32), `[15]` `FIFO_RESET` pulsed. A tile is 512 bytes by 128 lines, so a 32-bit mode has 128 pixels per tile column and a 16-bit mode 256. NT computes exactly this and writes the register twice around the reset pulse | inferred (Linux and NT agree, GBE page agrees) |
| `0x30004` | frm_size_pixel | height in `[31:16]` | inferred (what the writers program is software expectation) |
| `0x30008` | frm_inhwctrl | live copy; bit 0 live DMA enable, polled by NT | inferred |
| `0x3000c` | frm_control | shadow. Bit 0 DMA enable, bit 1 "linear" (Linux and both Windows 2000 drivers set it, the SGI 5.2.4 miniport does not), `[31:9]` pointer: Linux gives the frame buffer's physical address shifted right 9, NT gives its tile list. Both stop DMA by clearing bit 0 and wait for the live copy to follow (the waits differ: [below](#overlay-normal-plane-did)) | inferred |
| `0x40000` | did_inhwctrl | live copy; NT tests bit 16 (byte at `+0x40002`, bit 0) | inferred |
| `0x40004` | did_control | shadow. NT writes 0 at mode set and clears bit 16 to stop (the NT 4.0 stop routine, `sgcomp.sys@0x1bb6e`, clears bit 16 here and polls bit 16 of the live word up to 20 000 times; the mode-set write is at `@0x1bfac`), so bit 16 is the fetch enable. Linux names bit 0 and writes 0, which does not discriminate | inferred; Linux's bit looks wrong, NT and the O2's GBE use bit 16 |
| `0x48000` | mode_regs[32] | per-DID window table: buffer mode `[1:0]` (3 = both), type `[4:2]` (0 = 8-bit index, 1 = 12-bit index, 2 = RG3B2, 3 = RGB4, 4 = ARGB5, 5 = RGB8, 6 = RGBA5, 7 = RGB10). Linux fills all 32 identically (8 bpp = index, 16 bpp = RGBA5, 32 bpp = RGB8). The SGI 5.2.4 miniport's mode-set code does not write this table. Windows 2000's boot video driver writes `3` into all 32 words, and its `sglfb.sys` writes only the first word: `3` for 8 bits per pixel and `0x17` for 32 (buffer mode 3, type 5 = RGB8) | L, W2K: inferred; SGI miniport: not touched in the routines read |

**The cursor, as the NT display driver drives it.** `sgcodd.dll` (not `sgcomp.sys`) writes the cursor block through its `gberegs`
pointer: `vMovePointer` and `DrvSetPointerShape` set `crs_pos` to `((y - hotY) & 0xfff) << 16 | ((x - hotX) & 0xfff)` and `crs_ctl` to 1
to show it, and to `0x0fe00fe0` and 0 to hide it (`ulCursorState` bit 0 means the hardware cursor holds the pointer, bit 1 that it is shown, bit 2 that
a software pointer is in use); The two position fields are 12-bit two's complement numbers: the code subtracts the hot spot and masks with `0xfff` (`vMovePointer@0x283b3` to `0x283d8`, `DrvSetPointerShape@0x28f4c` to `0x28f6b`), and the park value `0x0fe00fe0` (`vMovePointer@0x282ce`) is `0xfe0` in each field, minus 32, which moves the cursor off screen when read as a signed number. Hardware sign extension from bit 11 is inferred from that park value. PROM 1.1005 only writes position 0 (`1.1005@0x11318cb`, a partial read, so inferred); `sglfb.sys` writes only the control word (`0x10f33`); neither does any hot-spot arithmetic. `bEnablePointer` sets `crs_cmap[1]` to 0 and
`crs_cmap[2]` to `0xffffff00` (`sgcodd.dll@0x28b4d`, `0x28b57`); `bCopyColorPointerIntoHardware` rewrites all 64 glyph dwords and the 3 colour dwords for a pointer of at most 32 by 32
pixels and three colours (the routine tests both limits at its top; the bodies of those tests are empty in the decompile and are read as a return
to the software path), packing each pixel into 2 bits from the top of the dword, two dwords per row (0 for a transparent pixel, 1 to 3 for the
colour list's entry), and writing the colours as `R<<24 | G<<16 | B<<8`. Any other pointer is drawn in software: the driver keeps three 32 by 32
bitmaps (the pointer and two save-unders) and blits them into the 8-bit overlay plane. Software expectation (`vMovePointer`, `DrvSetPointerShape`,
`bEnablePointer` and `bCopyColorPointerIntoHardware` read in the typed decompile; the colour-list index that the 2-bit value selects, and what the
hardware does with the hot-spot-adjusted position, are inferred from the GBE's cursor). The display driver also starts and stops the overlay plane
itself: `vSetOvrFetch` writes `ovr_control` with the overlay's tile list and bit 0 to start the fetch (for a software pointer or an OpenGL window)
and with the tile list alone to stop it.

**Frame buffer memory.** Both the live and the shadow word are read by software; the engine takes the shadow at the
start of vertical blank. This is how NT page-flips (`asFlipTiles`, `asFlipFrontBack`): it rewrites the tile list or the
list pointer, writes `frm_control`, and relies on the copy. Inferred (driver behaviour).

**How long the live copy may lag the shadow word (the bounds the shipped code tolerates).** Enabling: Linux polls `frm_inhwctrl` bit 0 up to 100,000 times a microsecond apart (100 ms) and
prints a timeout message if it never sets (`sgivwfb.c`, `activate_par`); the firmware polls the same bit with no limit (`1.1005@0x1131ccf`, step 23 of [the start-up](prom-init.md)); the NT 4.0 miniport's flip waits on nothing. Stopping: NT waits
up to 20,000 times 10 microseconds (200 ms) per plane for the live bit to clear (`asStopNormal@0x1bafa`, `asStopOverlay@0x1bb34`, `asStopDID@0x1bb6e`) and carries on if it does not; the firmware and Linux wait 100 ms or more
([prom-init.md](prom-init.md), step 2). So a live copy that follows the shadow word within one frame (at most 20 ms at 50 Hz, the slowest shipped mode) satisfies every writer, and so would a
copy that took up to 100 ms; none of them needs a shorter or a longer delay, and none depends on the copy being taken at a particular line. That the copy is taken at the start of vertical blank is the O2's rule and is
inferred here. The line rate is not a register: it follows from the dot clock and the horizontal total, and nothing reads it back except through the vertical counter. Unknown: the real delay, and whether
a write to the shadow word during blanking is taken at once. Nothing shipped depends on either.

**Frame width, line pitch and the visible rectangle.** Three separate things, and the shipped writers set them in different
ways.

- *The width register* (`frm_size_tile`, `+0x30000`) is whole 512-byte tile columns in `[12:5]`, a remainder in 32-byte units in
  `[4:0]`, the depth in `[14:13]` and the FIFO reset in bit 15. The value `0x40` is two whole columns, no remainder, 8 bits per
  pixel: 1024 bytes a line. `frm_size_pixel` (`+0x30004`) `0x01e00000` is a height of `0x1e0` = 480. `frm_control` (`+0x3000c`)
  `0x07800003` is linear (bit 1) and enabled (bit 0) at physical `0x07800000` (`0x07800000 >> 9` in `[31:9]`). The NT miniport
  (`sgcomp.sys@0x1be99` to `0x1bf1c`), the firmware (step 13 of [the PROM's display start-up](prom-init.md)) and `sglfb.sys`
  write the exact line length: whole columns plus `(bytes mod 512) / 32`. Linux (`sgivwfb_set_par`) and the Windows 2000 boot
  video driver (`sgibvid.dll`) write the length rounded up to whole columns with remainder 0. Software expectation for what each writes.
- *The line pitch* in the linear form. The shipped writers lay their frames out in two ways, and which one goes with a writer
  follows the remainder field of the width register it writes.
  - With a remainder (the exact form), lines are whole tile columns apart. The firmware's console code stores
    `ceil(W / 512) * 512` as its stride (kept at `0x116dbb0`) and its fill, pixel, text and forward-copy routines step rows by
    it (1024 bytes at 640 pixels, with register `0x24`; the stride is computed at `1.1005@0x113154e` and first used at
    `1.1005@0x1140295`). The register is built at `1.1005@0x11317f6` from the whole columns and the remainder floored to
    32-byte units. One copy path breaks the pattern (see the counter-witness below). `sglfb.sys` reports the same
    number as each mode's screen stride (`ceil(W / 512) * 512` at 8 bits and `ceil(W / 128) * 512` at 32: 1024 at 640 and 800,
    1536 at 1280, 2048 at 1600), and `sglfb.dll` hands that stride unchanged to GDI (not the rendering engine) as the line delta of the bitmap that GDI's own software drawing writes into the frame buffer (`sglfb.dll@0x67e20876`). Software expectation
    for both (the stride computation, the mode record and the bitmap creation read in full).
  - With no remainder (the rounded form), lines are the visible width in bytes apart. `sgibvid.dll` steps every row by the mode
    width, 640 at 640 by 480 and 1600 at the flat panel's 1600 by 1024. The two instructions that index a row in memory are
    the pixel read at `sgibvid.dll@0x80010d78` and the pixel write at `0x80010e09`; the fills, the text drawing, the
    scroll-region move and the screen save and restore all go through them. The move also computes a start and a per-row step
    from the same variable (`0x80011349`, `0x80011385`) but never dereferences them. All four multiply or add the one variable that
    the mode width is stored in (`0x80011fdc`, set at `0x80010707`; its six reads are those four, the allocation size and
    the centring offsets). Only the allocation is rounded up to whole 512-byte
    columns (1024 bytes a row at 640, 2048 at 1600), at `0x800107c9` to `0x800107da`. Linux lays its lines out at `xres_virtual * bytes per pixel`
    (`get_line_length`) and writes a register of whole columns, rounded up from the selected timing's width, with remainder 0.
    Software expectation for both.
  - The two layouts are the same whenever the visible width in bytes is a multiple of 512, so only `sgibvid.dll` (at 640 and
    1600) and Linux (at 640, 800 and 1280 pixels at 8 bits) tell them apart. Every writer's frame fits the rule "remainder set: lines
    are whole columns apart; remainder clear: lines are the visible width apart": a single
    pitch of whole columns for every register value would turn `sgibvid.dll`'s and Linux's frames into noise, and a pitch
    read from the exact register as bytes (`0x24` is 640 bytes) would do the same to the firmware's and `sglfb`'s.
    One firmware code path does not fit. The region-copy entry of the console table (`1.1005@0x1140492`, listed in the
    second data module at `0x11ddf8c`) indexes the source rows by the stride but, in the branch whose row loop counts
    down from the last row and whose horizontal shift is not positive, the destination rows by the visible width (`1.1005@0x1140542` to `0x1140577`: width times row, against
    stride times row in the other three paths). At 640 pixels that copy would shear against every other firmware path, so it
    reads as a firmware defect, not as the hardware pitch (inferred). Traced further in the unpacked main module: the entry is slot 8 (`0x11ddf8c`) of the table at `0x11ddf70`, which `1.1005@0x1127929` returns to its caller
    through a pointer argument; that routine's address is stored once, in a list of module entry points in the second data module (`0x119c36c`); the code holds no direct call or jump to the entry, and its one `call [reg+0x1c]` (`0x113f8cd`) pushes three arguments where this entry reads six, so it is a different table.
    Which branch a scroll takes and whether the console reaches it are therefore not decided by static reading.
    Inferred: it assumes the shipped Windows 2000 boot video and the Linux console displayed correctly on the machine, and no
    document or register states the rule. **What the Windows 2000 frame buffer driver adds:** its screen is a CPU-written GDI bitmap, so the pitch it reports is the pitch that
    must reach the glass, and it is the exact form (`ceil(W / 128) * 512` at 32 bits, so 3584 bytes at 800 by 600 with the register `0x40c4`), which excludes the reading
    "the chip ignores the remainder and always steps the visible width" for that writer. The converse reading "the chip always steps whole columns" (the remainder is only a width trim)
    is not excluded by any exact-form writer, and is contradicted only by `sgibvid.dll` and Linux, whose pitch is the visible width at 640 and 800 pixels; it stands or falls with whether their frames were ever seen correct. A 2005 posting on the public mailing lists reports Linux X11 working at 15 bits on
    the 1600 SW panel, where the two layouts differ (3200 bytes against 3584), but does not say which mode it meant. Not
    settled: the mechanism, and where the hardware takes the visible width from on the no-remainder branch (the only
    per-mode width in the block is the `vt_hpixen` window, which equals the mode width for every writer above). Linux also
    differs from that window when the requested width is below the selected timing's: its line is the requested width, its
    window the timing's. No shipped software depends on that case.
- *The visible rectangle* is not in the tile registers. Every writer programs the internal pixel-enable windows: `vt_hpixen` ON
  is the horizontal blank end less 19 (wrapped by the total) and OFF is ON plus the active width less 2 (wrapped), so the active
  width is `(OFF - ON) mod total + 2`; `vt_vpixen` runs from the vertical blank end to the vertical blank start, the active
  height. NT (`sgcomp.sys@0x1bfb2` to `0x1bfec`), Linux and the firmware write the same two formulas. There is no horizontal
  or vertical start-offset register in the block: Linux forces `xoffset` and `yoffset` to 0 and no other writer pans. The frame
  starts at its first byte at the first active pixel. Inferred that the fetch pitch and the shown width are independent (a
  1024-byte fetch under a 640-pixel window shows the first 640 pixels of each line), because the PROM's mode 0 writes 640
  active pixels against a 1024-byte stride.

Per mode, as each writer sets the width register (value with depth bits; columns is the rounded-up count; the exact-register
pitch is whole columns, and the rounded-register pitch is the visible width, as the rule above has it):

| Mode | Depth | Exact register (NT, firmware, `sglfb`) | Rounded register (Linux, `sgibvid`) | Columns | Pitch with the exact register | Pitch with the rounded register | `vt_hpixen` window |
|---|---|---|---|---|---|---|---|
| 640 x 480 | 8 | `0x24` (1 + 4/32) | `0x40` | 2 | 1024 | 640 | 638 |
| 800 x 600 | 8 | `0x29` (1 + 9/32) | `0x40` | 2 | 1024 | 800 | 798 |
| 1024 x 768 | 8 | `0x40` | `0x40` | 2 | 1024 | 1024 | 1022 |
| 1280 x 1024 | 8 | `0x48` (2 + 8/32) | `0x60` | 3 | 1536 | 1280 | 1278 |
| 640 x 480 | 32 | `0x40a0` | `0x40a0` | 5 | 2560 | 2560 | 638 |
| 800 x 600 | 32 | `0x40c4` (6 + 4/32) | `0x40e0` | 7 | 3584 | 3200 | 798 |
| 1024 x 768 | 32 | `0x4100` | `0x4100` | 8 | 4096 | 4096 | 1022 |
| 1280 x 1024 | 32 | `0x4140` | `0x4140` | 10 | 5120 | 5120 | 1278 |

Only the 8 bits per pixel rows are written by the firmware and `sgibvid.dll`; NT and `sglfb` offer 8 and 32; Linux 8, 16 and 32.
The 32-bit exact values use the NT miniport's per-depth arithmetic (128 pixels per column at 32 bits). All four modes are in the
Linux timing table, the firmware table and the NT table with these active sizes. The two pitch columns are the software expectation layouts
of the writers that use each register form (only 8 bits per pixel is written by `sgibvid.dll`; the rest follow the writers'
formulas); that the hardware reads each as the table says is inferred. The other columns are computed from the formulas the writers use. A run of the SGI Linux kernels under an emulator (model behaviour, not hardware
evidence) agrees with the arithmetic: at 640 by 480 the three registers read `0x40`, `0x01e00000` and `0x07800003`. The 2.2.10
kernel's 800 by 600 console showed the same height of 480 in that run. The kernel code below does not explain it.
**The 2.2.10 kernel does not program 480 for an 800 by 600 mode.** The Linux Visual Workstation project's 2.2.10 kernel (ELF i386, not stripped, banner "Linux version 2.2.10 ... #2 Wed Jul 28 09:13:09 PDT 1999",
SHA-256 `2084e3a5c4a6c52e...`) was read in full for the frame buffer path: `sgivwfb_set_var@0xc01b21f4`, `activate_par@0xc01b1934`, `dbe_TurnOffDma@0xc01b186c`, `sgivwfb_init@0xc02095bc` and
`sgivwfb_setup@0xc0209550`. It matches the project's own `visws.2210.28jul99` patch of `drivers/video/sgivwfb.c` (the same morning, 17 minutes apart) and differs from the 2.2.5 source of SGI's Linux Environment 1.0
(`kernel-2.2.5-15SGI_3.src.rpm`, SHA-256 `afe7ac937f80...`, member `linux/drivers/video/sgivwfb.c` inside `linux-2.2.5.tar.bz2`, SHA-256 `5372ab83ed1e...`) in how the timing is chosen:

- 2.2.5 starts at 640 by 480 and picks a record from a built-in timing table, the first whose width and height are both at least the request, then takes `xpmax` and `ypmax` from that record (`activate_par`).
  2.2.10 has no table. Its default mode (`par_current@0xc01fd680`) is 800 by 600 at 8 bits with a 25,000 ps pixel clock, margins 88, 40, 23, 1 and sync lengths 128 and 4, both syncs high, and `sgivwfb_set_var` builds the timing record from
  whatever variable screen information it is given: record height = `yres` (load at `0xc01b23b0`, store at `0xc01b23bb`), vertical blank start = `yres`, vertical total = the margins plus `yres`.
  With a 1600SW found (status byte id 5) it overwrites the request with the fixed 1600 by 1024 record at `0xc01fd760` first.
- `activate_par` reads the record's width and height (`movsx` at `0xc01b195f` and `0xc01b1963`) and writes the height, shifted left 16, to `frm_size_pixel`. That store (`0xc01b1da7`) is the only write of the register anywhere in the kernel
  (it is the only instruction in the image with that displacement). `vt_vpixen` takes its window from the same record (end of window = vertical blank start, `0xc01b1f2c` to `0xc01b1f44`), so the register and the window cannot disagree. At the default
  mode they get 600 (`0x02580000`) and a window of 600 lines, and the width register gets `0x40` (two whole columns, remainder 0), the same rounded form as in the table above.
- `sgivwfb_setup` accepts only a `font:` option, so no mode string on the command line selects a size.

So at an 800 by 600 variable the kernel writes 600, and a frame height below the pixel-enable window is a state this kernel never creates. A height of 480 reaches the register only if a variable with `yres` 480 reaches `sgivwfb_set_var`,
or if the value read was the firmware's own (its 640 by 480 mode leaves `0x01e00000`, which a read before `activate_par` or after a write that did not take would show). The code does not say which happened in the run, and nothing in the image or the
source separates them. Software expectation for what the kernel writes; the cause of the 480 in that run is unknown, and so is what the hardware shows when the frame height is below the window (nothing shipped does it).

**Tile lists.** NT keeps its lists in main memory as arrays of 16-bit entries, one per 64 KB tile, built by copying a
list of dwords from the memory manager shifted right 4. If those dwords are 4 KB page-frame numbers, the entry is the
64 KB tile number, which is the GBE's 16-bit tile pointer. Inferred. How the hardware turns an entry into an address
for a tile that is not contiguous is unknown but follows the GBE's.

## Colour map, gamma, cursor, video capture

| Offset | What | Evidence | Grade |
|---|---|---|---|
| `0x50000` | colour map, 6144 dwords in Linux's declaration (the GBE specification says 4608), one dword per entry, written as `R<<24 \| G<<16 \| B<<8` (both drivers). NT's `asSetColorRegisters` takes a count, a first index and four-byte entries whose first three bytes go to bits `[31:24]`, `[23:16]` and `[15:8]` | L, N | inferred |
| `0x58000` | colour-map FIFO status. Linux waits until it reads non-zero, then writes that many entries. NT before every 32nd entry spins until the low six bits read zero or the value reaches `0x30`. The firmware waits only while the low six bits are non-zero and at most `0x10`, and the Windows 2000 boot video driver needs the low six bits above `0x30`, so a model that returns `0x3f` satisfies all four readers and `0x40` fails the boot video driver. Meaning inferred as a free-entry count | L, N | inferred |
| `0x60000` | gamma map, 256 dwords. Linux writes identity (`i<<24 \| i<<16 \| i<<8`). NT's miniport copies dwords straight into it, from the registry value `GammaData` (`GammaDataCallback`, 0x400 bytes, skipped when `BaseVideo` is set) and from the private video IOCTL `0x23208c` (input and output 0x1008 bytes: direction 0 reads the table back, 1 writes it; size selector 8 picks this table, 10 the next). Windows 2000's boot video driver writes the identity ramp (`i * 0x01010100`, 256 words) here | L, N, W2K boot video | established (NT miniport writes), inferred (what the hardware does with the words) |
| `0x68000` | 10-bit gamma map, 1024 dwords. The same two NT paths write it when the selector is 10 or the registry value is 0x1000 bytes long | L (name), N | established (NT miniport writes), inferred (meaning) |
| `0x70000` to `0x78100` | hardware cursor: position (`crs_pos`), control (`crs_ctl`), 3 colours at `0x70008`, 64-dword glyph at `0x78000`; same offsets as the GBE's cursor. Programmed by the NT display driver, not the miniport (below) | L (names), N (display driver) | established (display driver writes), inferred (meaning, from the GBE layout) |
| `0x80000` to `0x80023` | video capture control words (9 dwords, `vc_0` to `vc_8`, as in the GBE). Neither driver touches them. The video in and out ports raise Cobalt interrupt pins 16 to 19 | L (names), Linux `cobalt.h` | unknown |

The NT miniport also claims exactly `0xd0000000` to `0xd008001f`, which ends one dword short of the ninth capture word (`vc_8`, `+0x80020`;
the capture block has nine words and the declared structure below is `0x80024` bytes, so that word lies outside the claim and the mapping). The other two
shipped mappers take whole pages: PROM 1.1005 puts the block in its table of mapped ranges with a length of `0x81` pages, `0x81000` bytes (`1.1005@0x1103878` and `0x11038ac`; the mapping routine is `0x11031b0`, which takes a physical address and a page count), the NT 4.0 HAL maps `0xa0` pages, `0xa0000` bytes, uncached
(`halborg.dll@0x8002d38d`, `0x80019080`), and the Windows 2000 frame buffer miniport hands its display driver `0x80100` bytes (public access range, request `0x230460`, [Windows 2000 drivers](../../software/windows/w2k-display-drivers.md)). Every access the shipped software makes lies in `+0x000` to `+0x8001f` except the firmware's self-test of `vc_8` (`+0x80020`, within its `0x81`-page mapping). The three sizes are minimums of what each mapper wanted,
not the decoded extent: how far the chip decodes past `+0x8001f`, and what a load from the gaps inside the block returns (`+0x20` to `+0xffff` between the registers, `+0x1004c` to `+0x1ffff`, and so on), are not shown by any
shipped code. The firmware's register self-test (prom-init.md) reads and writes only the registers it lists. Inferred (driver behaviour); the decode extent is unknown and would be settled by the Arsenic specification. The miniport's program database declares the whole block as `gberegs`
(`0x80024` bytes): a 6144-dword colour map, a 256-dword gamma map and a 1024-dword 10-bit gamma map, the cursor position,
control and three colour words with a 64-dword glyph, and nine capture words `vc_0` to `vc_8`, under the Linux names. That fixes
the array sizes (declared by the vendor); what the registers do stays as above. Established (declaration), the rest as before.

**Cursor, gamma and capture in the rest of the shipped software.** No new hardware fact:

- The Windows 2000 display driver of the 5.2.4 pack (`sgcodd.dll`, no usable symbols) has the same cursor code as the NT 4.0 one: the park value `0x0fe00fe0` into `+0x70000` with control 0 (three sites, `@0x29528`, `@0x298d2`, `@0x2a296`), control 1 to show, and the same
  2-bit-per-pixel glyph packing. The Windows 2000 frame buffer driver (`sglfb.dll@0x67e21736`) writes only the second and third cursor colour words, `0` and `0xffffff00`, the two words NT's `bEnablePointer` writes. So the colour
  word layout `R << 24 | G << 16 | B << 8` has three writers (the NT display driver, the Windows 2000 frame buffer driver and the firmware) and the park value two (both display drivers); none reads a cursor register back.
- The 10-bit gamma map: `sgiFP_GetDeviceGammaRamp` and `sgiFP_SetDeviceGammaRamp` (`sgiFP.dll@0x60001540`, `@0x600015dc`) take a bit count of 8 or 10 and move `1 << count` dwords through the miniport request `0x23208c` (256 or 1024 dwords, selector 8 for `+0x60000` and 10 for `+0x68000`), the ColorLock application
  and `sgcotab.cpl` are their callers, and the ColorLock User's Guide (007-3939-001, Chapter 1, "Setting the Gamma", printed page 14) says the gamma is changed by "loading the appropriate correction function on your system's graphics controller board". So the maps are
  per-channel correction curves. The words' bit layout in the 10-bit map (which 10 of 32 bits) is stated by no shipped table or data; the one 8-bit layout seen is `i << 24 | i << 16 | i << 8` (Linux, the firmware) in all three channels.
- The capture words at `+0x80000`: the video programs on the OEM discs (`viddiag.exe`, `vidcap32.exe`, `sgival.dll`, `sgilivid.sys`, `sgivcp.exe`) carry no use of `0xd0080000` or any address in the block; they drive the Lithium video windows. Only the firmware's self-test
  touches the block (it reads and writes the words under the masks in [prom-init.md](prom-init.md#the-id-check-and-the-register-self-test)). Unknown, with no software dependency.
- `DrvSetPalette@0x27dda` (NT 4.0): reads the run of colours from GDI starting at the start index GDI gives, and then writes that many colour-map entries starting at entry 0, whatever the start index was (the index is spent on the read and never on the write). Established.
  GDI hands this call a start index of 0 and a count of 256 on a palette realisation, so the difference does not show in normal use (inferred, not traced).

## I2C and the flat panel

Two bit-banged buses, one per register: `i2c` (`+0x08`) is the CRT's DDC bus and `i2cfp` (`+0x10`) is the flat-panel
connector's. Bit 0 is SDA and bit 1 is SCL on both; writing a bit as 1 pulls its line low and writing 0 lets it float high,
and a read returns 1 while the line is low (open drain, inverted sense). The same register is both the write and the read-back
location. Software expectation (`sgcomp.sys` 5.2.4: `i2cHWSetSCL@0x1cae6`, `i2cHWSetSDA@0x1cb1e`, `i2cHWGetSCL@0x1cb56`,
`i2cHWGetSDA@0x1cb7a`, and the two context builders `mli2cFlatPanelStatus@0x1cff0` and `CoDDC_GetEDID@0x1d182`, read in full).
The panel's 36-pin connector carries the bus: pin 23 is the clock, pin 25 the data, pin 24 the bus supply and pin 26 its
ground (540 Owner's Guide, Table B-14, PDF page 187, printed page 171; the 320 Owner's Guide Table B-14 has the same names with
the digit one misprinted as a letter, PDF page 130). Reset values stay unknown.

### The transfer routine

Every transaction in the miniport goes through one routine, `i2cTransfer@0x1cf50` (arguments: bus context, device address
byte, count, buffer, stop flag, flags, optional sub-address). It first clears a stuck bus (up to ten stop conditions while a line
reads low), sends a start condition, the device address byte exactly as given (the caller supplies the read bit),
the sub-address byte if it is not minus one, then the data bytes, then a stop condition only if the stop flag is set. A transaction with the stop
flag clear leaves the bus open, so the next call's start is a repeated start. The flags: bit 0 forces a read, bit 1 forces a write
(both set does nothing and succeeds), bit 2 acknowledges every byte read including the last (otherwise the last byte is not
acknowledged). A read happens when bit 1 is clear and either bit 0 or the address's low bit is set. Each line change is a full
dword store to the register, every step waits 40 microseconds, and a line that does not rise in 10,000 polls is a timeout.
The result is an OR of one bit per failure: 1 clock never rose, 2 a byte was not acknowledged, 4 the data line was low at the
start. Software expectation (`i2cTransfer`, `i2cSendStart@0x1cd9c`, `i2cSendByte@0x1ccfc`, `i2cReadByte@0x1cc4c`, `i2cReadBlock@0x1ced2`,
`i2cSendBlock@0x1cf24`, `i2cSyncClock@0x1ce08`, `i2cErrorRecovery@0x1ce9e`, `i2cSendStop@0x1ce4e`, all read in full).
A model that implements an I2C slave on each bus needs exactly this bus behaviour and nothing finer: no routine measures a
bit time or tests a lower bound.

User programs reach the routine through the private video request `0x232088` (`CobaltStartIO@0x13546` is its call into the transfer routine; the display driver's escape passes it straight through, [escapes](../../software/windows/opengl-escapes.md#what-an-emulator-author-can-leave-out)).
The request and the reply are both `0x11c` bytes: dword 0 is the reply's status (the OR above, 0 for success; the reply starts
as minus one); dword 1 the bus (0 the CRT register, 1 the panel register, anything else rejected); dword 2 the device address
byte; dword 3 the byte count (at most `0x100`); dword 4 the stop flag; dword 5 the flags above; dword 6 the sub-address (minus
one for none); the data starts at byte `0x1c` in both directions. The request is also refused when the device is `0x70` and the
count is two or more, so the status device only ever takes one byte. Software expectation (the handler, the library's builders of
the request, `sgiFP.dll@0x600010e8` and the other routines below, read in full in all three builds).

### The panel's four devices

Four devices answer on the panel bus: the status byte (`0x70` write, `0x71` read), the brightness device (`0x50`), the EDID store (one device, read at `0xa2`, `0xa6` or `0xa0`) and the colour sensor (`0x30`, `0x31`). `sgiFP.dll` (7,440 bytes in the 5.2.4 pack; the 11,536-byte April 1999 build and the Supplemental Software Kit's build have the
same thirteen exports and the same device codes) is a thin library over that request. It talks only to bus 1, the panel,
except that `edidAPI_GetEDID` takes the bus as an argument (0 or 1) and `edidAPI_SetEDID` accepts only 1. The programs that load it are
the control panel's ColorLock application (`ColorLock.exe`), its detector (`CLDetect.exe`) and the flat-panel power-saver
screen saver (`PwrSave.exe` with `PwrSave.sgi`); `sgcotab.cpl` names the EDID-information call and the two gamma calls, and `PwrSave.exe` and `PwrSave.sgi` name the power-save call (all
looked up by name). Software expectation for `sgiFP.dll`, `ColorLock.exe`, `CLDetect.exe` and `sgcotab.cpl` (import tables and strings; the first three read at their call sites); unverified for `PwrSave.exe` and `PwrSave.sgi`, which are not held (listed in [windows-files.md](../../references/windows-files.md#panel-programs-and-the-linux-kernels)).

| 8-bit address | What | Evidence | Grade |
|---|---|---|---|
| `0x70` write, `0x71` read | the status byte (below) | `mli2cFlatPanelStatus`, `mli2cFlatPanelSetStatus@0x1d062`, `sgiFP.dll@0x600010e8`, `@0x60001178`; PROM 1.1005 `0x113175c`; NT 4.0 HAL `halborg.dll@0x80016060` | software expectation |
| `0x50` | two adjustable 6-bit levels, called brightness by the library and "the intensity of the backlight" by the ColorLock User's Guide (007-3939-001, Chapter 1, "Setting the Brightness"); two channels, 1 and 0 | `sgiFP.dll@0x600011f4` (`getPot`), `@0x60001288` (`setPot`), `@0x60001384`, `@0x60001416`, `@0x60001490` | established for what is sent; the protocol is an X9221-family part's (inferred identity, below); what each channel dims unknown |
| `0xa2`, `0xa6`, `0xa0` | the panel's or monitor's EDID store; the miniport tries them in that order | `pCoDDC_GetEDID@0x1d0ea`, `CoDDC_GetEDID@0x1d182`; `sgiFP.dll@0x60001758`, `@0x600018c8`, `@0x60001a72` | software expectation for the reads, inferred for the write path |
| `0x30` write, `0x31` read | the ColorLock colour sensor | `ColorLock.exe@0x416470` (measurement), `@0x4080e3` (presence test) | software expectation for the exchange (call sites read); the device unknown |

**Brightness device (`0x50`).** To read a channel `c` (1 or 0), the library writes the device address, then the command byte
`(c | 0x24) << 2` (so `0x94` or `0x90`) as the sub-address, and then clocks one byte back without a repeated start, with the
byte acknowledged (flags 5). To set a channel it writes address, command `(c | 0x28) << 2` (`0xa4` or `0xa0`) and the data byte, which
is 0 to `0x3f`; then it writes a second, one-byte transaction containing `(c | 0xf8) << 2` truncated to a byte (`0xe4` or `0xe0`;
`(c | 0x38) << 2` in the April 1999 build, the same byte). The library's brightness is `0x3f` minus the byte, so a higher
brightness is a lower device value, and it retries each channel three times with a 10 millisecond sleep after a success.
`sgiFP_AddBrightness` adds signed steps to both and, when asked to, refuses a result outside 0 to `0x3f`. Software expectation for all of that.
The second write's meaning follows from the device's identity, below.

**What the device is.** The three command bytes are those of a Xicor X9221 family part, a dual 64-position digitally controlled potentiometer (X9221A datasheet, FN8163 rev 2.00: slave address `0101 A3 A2 A1 A0`, instruction byte `I3 I2 I1 I0 0 P0 R1 R0`, 6-bit wiper counter). The library's `0x90` and `0x94` are Read WCR (`1001`) of
pot 0 and pot 1, `0xa0` and `0xa4` are Write WCR (`1010`), and the trailing `0xe0` and `0xe4` are XFR WCR to Data Register (`1110`, register 0), which copies the wiper into the part's nonvolatile register; device address `0x50` is the type nibble with the address pins low, and the 0 to `0x3f` data byte is the 6-bit counter.
The match is exact for all six bytes, so the command bytes are established (three shipped sgiFP.dll builds against the datasheet); their meaning is inferred from the X9221 match, and so is the store reading of the second write. That the chip is an X9221 or a pin-compatible part is inferred: no board marking or parts list is held, and the sibling note that names an X9221 is not independent of this match.
The shipped O2 kernel for the same panel (IRIX 6.3 patch SG0003443, `usr/cpu/sysgen/IP32boot/crime.a`, member `crime_i2c.o`, `i2cfp_DMI2_BkltFuncs` at `0x2bf8`) talks to device `0x50` too, with the command bytes `0x90`, `0xa0`, `0xb0` (Read Data Register) and `0xc0` (Write Data Register) and the same
inversion (`0x3f` minus the level), which agrees with the part and with this page (read in part). What the two potentiometers dim is unknown. The 1600SW Owner's Guide (007-3869-001, Table 3-1) gives a dimming range of 35 to 100 percent and the monitor has an upper and a lower lamp set on a separate inverter board (the lamp replacement guide of a third-party repairer,
pages 3 to 5), so two lamp banks is a possible reading of the two channels (inferred, not shown by any code); a coarse and a fine control is the other. The repairer's guide shows the module's glue-logic and timing-controller boards in a drawing and a small photograph (page 4) at a size where no chip marking can be read, so the photographs do not name the part at `0x50` (unknown which board carries it).

**Status device (`0x70` and `0x71`).** One byte. Read-modify-write by every caller. Bits as the software uses them:

| Bits | Use | Grade |
|---|---|---|
| 7:5 | the panel id, read by `mli2cFlatPanelID@0x1d03a`, the PROM (`1.1005@0x113175c`), the NT 4.0 HAL and the Windows 2000 pair (which test fixed register contents instead) | software expectation |
| 2 | **set means normal operation, clear means power save.** `mli2cFlatPanelPowerSave@0x1d0a8` sets it when its flag argument is 0, and `asSetPowerState@0x1ca7e` passes 0 for the normal state and 2, 8 or 10 for standby, suspend and off; `sgiFP_PowerSave@0x6000165c` also sets it for an argument of 0 (and `PwrSave.sgi` is reported to call it with 1 at `0x100165d` and with 0 at `0x1001667`; unverified: `PwrSave.exe` and `PwrSave.sgi` are not held, only the symbol file of `PwrSave.exe` and the Supplemental Software Kit's `sssgipwr.scr`, so those two call sites and which message each serves were not re-read). The code reads it as set for normal operation, not as a bit NT sets when the panel is to sleep. The PROM sets it for panel id 5 at start-up (prom-init.md), which fits "on". The shipped O2 kernel agrees from the other side: for the 1600SW its panel-on routine sets this bit and its panel-off routine clears it (`crime_i2c.o` in IRIX 6.3 patch SG0003443, `i2cfp_PanelOn@0x324c`, `i2cfp_PanelOff@0x34e8`, read in part), and the Owner's Guide (Table 3-2) lists a sleep mode of 2.5 watts with the backlight and LCD off against 30 watts normal. What the panel does with the clear state (backlight off, lamps dimmed, signal blanking) is unknown beyond that | established (code), inferred (meaning) |
| 0 | cleared by `sgiFP_SetEDID` before the first EDID byte is written and forced to 1 after the last, restoring nothing else (`sgiFP.dll@0x600018c8`, April 1999 build `0x60001b40`): the panel's EDID store is writable only while it is clear | software expectation (code), inferred (meaning) |
| 3 | the ColorLock application clears it for the whole of a calibration run and writes the saved byte back when it finishes (`ColorLock.exe@0x407c0c` to `0x407cb7`, restore `0x407de5`); the O2 kernel's backlight routine clears it and sets it again around timed waits in the same way (`i2cfp_DMI2_BkltFuncs`, stores near `0x30a4` and `0x310c`, read in part); what it gates is unknown | software expectation (code), unknown (meaning) |
| 4 and 1 | no shipped code changes them, so they pass through each read-modify-write unchanged | unknown |

Which bits a panel latches, the byte's reset value and whether bit 2 survives a panel reset are not visible to any code. The
PROM does read the byte before anything has written it, but it uses only bits 7:5 and then sets bit 2, and every other caller
reads and writes the whole byte back. What would settle them: the 1600SW's own firmware or design description, or a first read from a real panel (a
read-only transaction).

**EDID.** The miniport reads it for the physical size of the screen and for nothing else: `CobaltStartIO@0x12877` keeps a 256-byte copy at device-extension `+0x1058` and fills each mode's width and height in millimetres from it, using
the base-block size fields (version 1: bytes `0x15` and `0x16` in centimetres times ten; version 2: the 16-bit fields at `0x72` and
`0x74`), and falls back to 320 by 240 millimetres when a value is 100 or less. No refresh, resolution or timing is taken from it, so
the mode table is not filtered by the monitor. The read is the repeated-start pair from the transfer routine above: write the device
address with one data byte holding the starting offset and no stop, then read `count` bytes with the read address and a stop; up to
three tries; address `0xa2` for 256 bytes, then `0xa6` for 256, then `0xa0` for 128. The bus is the panel's when a panel id is
non-zero, otherwise the CRT's, and the registry value `EnableDDCSupport` (under the Silicon Graphics display key) is re-read at each mode query: a change
discards the stored copy, the read is made again (three attempts) whatever the value, and the value is echoed to the display driver in the reply. The version is the major and minor of the first byte of a version 2 block, or bytes `0x12` and `0x13` after the
fixed 8-byte header of a version 1 block, and counts only if the 128 or 256 bytes sum to zero modulo 256
(`CoDDC_EDIDGetVersion@0x1d20e`, `CoDDC_EDIDChecksum@0x1d2a4`). The information request `0x23209c` returns the panel-present flag, the id, the
device address that answered, the version, the width, height, gamma (the byte plus 100) and, from the feature byte (`0x18` in version 1,
`0x51` in version 2), the power-management bits, followed by the raw bytes at offset `0x20` of the `0x120`-byte reply
(`CobaltStartIO@0x13858`). ColorLock reads the second 128 bytes of the panel's store with `edidAPI_GetEDID(type, address, buffer, 0x80, 0x80)`, the type and address being the information request's panel-present flag and answering device
and tries three times for a block whose checksum byte is right before it reports an error (`ColorLock.exe@0x407df9`). Software expectation for all of the above. **The panel's actual EDID bytes are
in no file held here**: the layout beyond the version, checksum and size fields (manufacturer, product, timing descriptors, whether the second block is an extension) is unknown for the 1600SW and for any other panel, and so is whether a DDC monitor on bus 0
on a machine without the panel sits at `0xa0`; nothing in the Windows software depends on it. Routes tried: the fixed eight-byte EDID header was searched for in the extracted payload files of patches SG0003106, SG0003239 and SG0003443 on the IRIX 6.3 1600SW patch disc (the O2 PROM image, two X servers and the display driver, the kernel graphics objects, `setmon`, `gfxinit` and the OpenGL cores); its five matches are tables and fill patterns, not
EDID blocks. The public EDID collections searched (a community EDID archive at its January 2026 state, and a web EDID gallery) hold no entry from this vendor. Two leads, neither a dump of the panel's own store. A public forum thread (3 March 2014) posts a full 128-byte EDID read through the 1600SW's Multi-Link Adapter, probably in analog mode; an adapter with its own microcontroller is the source of those bytes, not the panel's store, so it is observed output for the adapter and unknown for the panel (its fields are in the answer at the top of this page).
Cross-checks from the O2 side, which show what to expect and are not evidence for this panel: the O2 kernel's EDID helpers accept the manufacturer words `0x4ce9` ("SGI") and `0x4cf8` ("SGX") at bytes 8 and 9 (`crime_i2c.o`, helper at `0x830`), and the X server's per-panel size table gives 370 by 237 for the 1600SW (below), which is what 1600 pixels at 0.231 millimetre and 1024 rows give. If the panel's own store agrees, bytes `0x15` and `0x16` would read 37 and 24 (inferred); the miniport uses only those.

**Colour sensor (`0x30`, `0x31`).** One byte written to `0x30` (a command: 0 in the presence test, `0x0a` in a measurement), a
wait set by the application (150 milliseconds in the presence test), then four bytes read from `0x31`; each half is retried up to 400
times with 10 millisecond sleeps. `sgiFP_TxSensor` and `sgiFP_RxSensor` pass the address, buffer and count (at most 128 bytes) straight through
with a forced write or a forced read. The reading is a number that `ColorLock.exe@0x416470` divides into an application constant;
the chip, the command's meaning and the unit are unknown. The sensor clips onto the monitor and plugs into a port on the monitor's back
(ColorLock User's Guide, Chapter 1, "Running the Calibration Process"), and `SipCal32d.dll`, the third-party calibration
library `ColorLock.exe` also loads, exports a USB open call, so the bus is not the only route to a sensor. Software expectation for the exchange.

### Panel ids

The id is bits 7:5 of the status byte. Three programs read it and they do not agree on what to do with it:

- The PROM (prom-init.md, [panel probe](prom-init.md#the-panel-probe)) knows 3 (1024 by 768), 4 (1280 by 1024) and 5 (1600 by 1024). Any other id, or no answer, means no panel.
- The NT 4.0 miniport treats **zero as no panel and any non-zero id as the same panel**: `CobaltInitialize@0x11828` reads the id (three tries; a failed read counts as 0) into the device extension `+0x1050`, and every later use tests it for non-zero only (`EnumModes@0x1af6c`,
  `asSetPowerState@0x1ca7e`, `asSetConfigAndTiming@0x1bbcc`, the `0x23209c` request). With a panel, only records flagged `0x1000` and not `0x2000` (the 1600 by 1024 60 Hz row) are offered; without one the rows flagged `0x1000` or `0x2000` are hidden.
- The NT 4.0 HAL does the same (`halborg.dll@0x8002d3b7` to `0x8002d3cc`: any non-zero id selects the 1600 by 1024 record at `0x800209b8`, zero or no answer the 1024 by 768 at 75 Hz record at `0x800207d8`; its two records have the PROM's layout and the PROM's rows 16 and 6).
  The Windows 2000 HALs contain no code that reads the panel or the display back end (no store or load of `0xd0000000`).
  Windows 2000's boot video and frame buffer drivers do not use the id either; they test the two drive registers for the 1600 by 1024 contents (`sgibvid.dll@0x80010cfe`, `sglfb.sys@0x11240`).

**What the ids name, from the O2 side.** The 1600SW option for the O2 shares the status device: the O2 PROM (IRIX 6.3 patch SG0003106, `ip32prom.image`, 429,312 bytes; the probe is at file offset `0x18e24`) reads device `0x70`, takes bits 7:5 as the id, and for 2 or 3, 4 and 5 prints one of three found-panel messages that each name the maker as Mitsubishi and a project name (so a flat-panel supplier for all three; the project names are not repeated here), returning 0x82, 0x83 and 0x84; any other id prints "unknown panel id"
(strings at file offsets `0x53a94`, `0x53abc`, `0x53ae4`, `0x53b08`; the selection at `0x18ec8` to `0x18f94`). The kernel's panel-on routine then uses 0x82 for a 1024 by 768 record and 0x83 for a 1280 by 1024 one (`i2cfp_PanelOn@0x324c`, read in part), the same sizes the Cobalt PROM gives ids 3 and 4. The patch's release note adds 1600 by 1024 at 50 Hz for the 1600SW (the O2's own timing, not a Cobalt fact). The O2 X server's per-panel tables (patch SG0003239, `usr/lib/X11/dyDDX/crm.so`, `crmFlatPanelSizeTable` and `crmFlatPanelNameTable`, both five entries, `.data` `0x5cf3f004` and `0x5cf3f018`) list in order "Sharp Flatpanel", "NEC Flatpanel", "SGI Presenter", "SGI Presenter1280" and "SGI Flatpanel 1600SW" with sizes 246 by 184, 246 by 184, 246 by 184, 260 by 206 and 370 by 237 (inferred to be millimetres: 246 by 184 is a 12.1-inch XGA panel and 370 by 237 is the 1600SW's active area).
Id 5 selects the 1600 by 1024 timing in both PROMs (software expectation for each); that the O2 PROM's third name is the 1600SW follows from that timing and the patch's release note (inferred). If the X server indexes by id minus one, ids 3 and 4 are the SGI Presenter (1024 by 768) and Presenter 1280 (1280 by 1024) panels, which is the PROM's own mapping of ids 3 and 4 to those sizes (inferred; the indexing was not read; it would be settled by reading the X server's lookup into that table in `crm.so`).
Ids 1 and 2 would then be the two earlier suppliers' panels; the O2 PROM treats id 2 like id 3. No id above 5 is named by any source.

So ids 3 and 4 are acted on by the PROM alone and would put the 1600 by 1024 timing onto a smaller panel under NT's HAL and miniport; ids 1, 2, 6 and 7 are
invisible to the PROM and look like the 1600SW to NT. No Cobalt board, guide or program names a panel with any id other than 5 (the guides and the
ColorLock guide know only the 1600SW); the O2 files above name 3 and 4 (inferred to be the same ids here), so the 1024 by 768 and 1280 by 1024 panels were most likely the SGI Presenter pair, and nothing names ids 1, 2, 6 and 7 for Cobalt. Established for the three programs' behaviour; inferred for the consequence above.

## Mode table

NT's table `cobaltVTimings` (27 rows of `0x30` bytes at `sgcomp.sys` data offset `0xd4a0`) holds one record per
resolution and refresh, in the same layout as Linux's `dbe_timing_info` (Linux's header calls it the O2's video timing
structure). Inferred (driver behaviour) for the contents; the 27 rows cover everything in the datasheet's mode list. Clock is
in kHz, `Ht`/`Vt` are totals, `M N P` are the PLL values before the `-1`.

| Mode | Hz | Clock | Ht x Vt | M N P | Note |
|---|---:|---:|---|---|---|
| 640 x 480 | 59.94 | 25 175 | 800 x 525 | 14 15 0 | neg hsync, neg vsync (flags `0x30`). Linux uses `15 2 3` for the same clock |
| 800 x 600 | 60.3 | 40 000 | 1056 x 628 | 3 1 1 | |
| 800 x 600 | 75 | 49 500 | 1056 x 625 | 11 3 1 | |
| 800 x 600 | 119.9 | 81 000 | 1056 x 640 | 3 1 0 | |
| 1024 x 768 | 50 | 54 163 | 1344 x 806 | 4 1 1 | |
| 1024 x 768 | 60 | 65 000 | 1344 x 806 | 12 5 0 | negative syncs |
| 1024 x 768 | 75 | 78 750 | 1312 x 800 | 35 6 1 | |
| 1024 x 768 | 85 | 94 500 | 1376 x 808 | 7 2 0 | |
| 1024 x 768 | 119.8 | 135 000 | 1392 x 809 | 5 1 0 | |
| 1280 x 1024 | 50 | 89 460 | 1680 x 1065 | 10 3 0 | |
| 1280 x 1024 | 60 | 108 000 | 1688 x 1066 | 4 1 0 | |
| 1280 x 1024 | 75 | 135 000 | 1688 x 1066 | 5 1 0 | |
| 1280 x 1024 | 85 | 157 500 | 1728 x 1072 | 35 6 0 | |
| 1376 x 768 | 59.94 | 162 000 | 1560 x 805 | 11 2 1 | clock column is wrong for this row: the PLL values give 74.25 MHz and the totals at the table's own 59.94 Hz give 75.3 MHz |
| 1600 x 1000 | 75 | 171 000 | 2160 x 1050 | 19 3 0 | |
| 1600 x 1000 | 85 | 193 500 | 2160 x 1050 | 36 5 0 | |
| 1600 x 1024 | 53 | 107 447 | 1900 x 1067 | 4 1 0 | flat panel, magic key (flags `0x3000`) |
| 1600 x 1024 | 60 | 106 913 | 1670 x 1080 | 4 1 0 | flat panel (flags `0x1000`); 1600SW |
| 1600 x 1200 | 50 | 130 500 | 2088 x 1250 | 29 6 0 | |
| 1600 x 1200 | 59.94 | 162 000 | 2160 x 1250 | 6 1 0 | |
| 1600 x 1200 | 75 | 202 500 | 2160 x 1250 | 15 2 0 | |
| 1920 x 1080 | 50 | 133 200 | 2368 x 1125 | 5 1 0 | |
| 1920 x 1080 | 59.94 | 159 840 | 2368 x 1125 | 6 1 0 | |
| 1920 x 1080 | 72 | 216 023 | 2560 x 1172 | 8 1 0 | |
| 1920 x 1200 | 50 | 161 500 | 2584 x 1250 | 6 1 0 | |
| 1920 x 1200 | 59.94 | 193 606 | 2584 x 1250 | 36 5 0 | |
| 1920 x 1200 | 66 | 213 180 | 2584 x 1250 | 8 1 0 | datasheet's maximum |

The datasheet's own list (640 x 480 at 60 up to 1920 x 1200 at 66) is a subset of these rows. NT picks a record by
exact width and height and a refresh rounded to whole hertz (`asMapModeToVTP`). Mode flags in the record: bit 3
(`0x8`) sync on green, bit 4 (`0x10`) invert hsync, bit 5 (`0x20`) invert vsync, `0x1000` flat-panel timing, `0x2000` a
key that keeps the DAC on with a panel attached. The user can also supply timings under a registry key
(`...\Silicon Graphics\Control Panel\Display\Timings`, and a "Video Format Creator" key whose records carry a CRC);
`VTableValidateMode` checks them. Inferred (driver behaviour).
