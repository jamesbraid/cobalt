# Cobalt graphics: what SGI's white paper and a real machine's registry settle

Two sources that carry facts the driver binaries do not: a vendor white paper and a real machine's registry. Back to the [overview](README.md).

- **The white paper**: "The Silicon Graphics 320 and Silicon Graphics 540 Visual Workstation Graphics Subsystem",
  Silicon Graphics, form J10043 (2351 6/99), five pages, published copy at
  <https://sgi320.wordpress.com/wp-content/uploads/2013/01/320_gfx_subsystem.pdf>. Facts it states are **established** for the document.
  It is a marketing white paper: features and peak numbers, no registers, packets or formats.
- **A registry export of `HKEY_LOCAL_MACHINE\HARDWARE`** from a running install on a 320, published at <https://pastebin.com/raw/dnE1xn5q> and linked from the ReactOS wiki page "SGI 320/540" (the machine is
  not identified; the 5.00 export format and a PnP resource map mean Windows 2000 or later). What it lists is **established** as published output from a real machine: it is what
  that machine's registry held. What it implies about the hardware is **inferred**, because a registry reports what the
  firmware and the drivers told Windows, not what the chips do.

Neither source is copied here; the facts are in my words, with the page or key.

## The white paper

Page numbers are the printed ones.

| Fact | Page | Notes |
|---|---|---|
| The Cobalt chip holds the rendering and geometry pipelines, the memory controller, and the interfaces to the P6 bus, the memory, the I/O subsystem and the display subsystem | 3 | The display back end is a separate part of the system ("display subsystem"); fits the three-ASIC reading in the overview |
| Package: 1521-ball flip-chip, five layers, 0.25 micron, 13.6 mm square die, 10 million transistors | 3 | |
| The engine takes primitives described by window-space vertex coordinates and attributes (normal, colour, texture coordinates, fog, z); it also takes connected line and triangle meshes | 3 | Matches the vertex packets and the strip and fan types ([draw-and-buffers.md](draw-and-buffers.md)) |
| Vertex-attribute interface for point, line, line strip, triangle, triangle strip and rectangle primitives | 3 | The OpenGL driver's mode word has types for lines, line strips and loops, triangles, strips and fans, and no rectangle type (its pixel transfers send a rectangle as two triangles, [opengl-pixel-transfers.md](../../software/windows/opengl-pixel-transfers.md)). The 2D display driver alone sends a span primitive (type 6), for monochrome-brush path fills ([rectangle-spans.md](rectangle-spans.md)) |
| Engine does vertex transform object to window, view-frustum clip check, normal transform and normalisation, rasteriser and interpolation set-up, anti-aliased line set-up, front and back face culling, per-vertex lighting for up to four lights plus a host-supplied contribution | 3 | The ICD sends matrices, light and material blocks and a cull field ([packet-set.md](packet-set.md)), and also keeps host paths for transform, clipping and lighting. Which the driver uses when is not settled |
| Rasterisation: Gouraud shading; depth buffering with 16-bit floating point and 24-bit fixed point formats; 8-bit stencil; nearest, bilinear and trilinear mip-mapped textures; anti-aliased points and lines; fog; scissor; line and polygon stipple; alpha and chroma test; alpha blend; logical operations; colour plane mask; dithering for 5-bit RGB components | 3 | Every one has a packet in the ICD except chroma test, which was not found |
| Window clipping through screen masks and window clip IDs; linear framebuffer addressing; occlusion testing; post-texture specular highlights | 3 | The ICD has occlusion handling (`__glCoProcessOcclusion`); window parameters are built by the miniport |
| Colour formats 8, 16 and 32 bits, and 16/16 and 32/32 double-buffer formats; pixel transfers through the pipeline with format conversion; subsampled YUV; a 4 by 4 colour matrix for colour-space conversion, scale and bias and component swizzle; clears at full memory bandwidth; framebuffers and textures up to 4k by 4k; memory-management hardware that allocates graphics buffers in system memory | 3 | Agreement: three colour sizes in the draw-buffer descriptor, the colour-matrix packet, the 4096 scissor limit, the rectangle clear |
| Memory: one pool, up to 1 GB on the 320 and 2 GB on the 540, with up to about 900 MB and 1.9 GB for textures; 32-bit double-buffered colour, 24-bit z, 8-bit overlay, 8-bit stencil | 3 | The overlay is the 8-bit layer plane the ICD describes through `DESCRIBELAYERPLANE` |
| Memory is allocated in tiled pages, and to avoid fragmentation and reduce DRAM page crossings "the pages are organized linearly (without tiles)" | 3 | Read literally the sentence contradicts itself. Unknown; the miniport's tile lists and `0x8000` table are the software side ([graphics-engine.md](graphics-engine.md)). Would be settled by the memory controller's specification, or by how the engine indexes the `0x8000` table (not shown by any driver) |
| Largest mode 1920 by 1200 at 66 Hz in 32-bit RGBA | 3 | Already in the overview |
| Main memory: 288-bit bus (32 bits of it ECC), up to 3.2 GB/s, SDRAM; graphics to memory 3.2 GB/s, CPU to memory 800 MB/s peak | 2, 3 | 288 minus 32 is 256 data bits, one 32-byte memory row; the clear packet works in 32-byte rows ([draw-and-buffers.md](draw-and-buffers.md#clears)) |
| Sustained rates (32-bit colour, 24-bit z, 500 MHz Pentium III): 180 M smooth-shaded z-buffered pixels/s; 150 M bilinear and 120 M trilinear textured; 7 M 10-pixel vectors/s (3.5 M anti-aliased); 3.5 M 25-pixel smooth triangles/s; 1.5 M textured; clear 2.7 GB/s | 2 | Performance claims; the clear figure is 84 percent of the stated peak bandwidth |
| Software: OpenGL 1.2, Direct3D, DirectDraw; library tuning for Windows NT applications | 4 | |

**What it does not settle:** every register, packet format and address; which functions run on the host; the unit that
decodes `0xc8000000`; the engine's use of any header. Nothing in it contradicts a page already here.

## Published performance figures

**Short answer.** The only throughput figures for a real 320 or 540 are SGI's own sustained rates and the SPEC ViewPerf result in the
table below (180 M smooth-shaded z-buffered pixels/s, 3.5 M 25-pixel smooth triangles/s, a DX-05 composite of 36.21 on a 320 with a 550 MHz
Pentium III). **Unknown:** a measured triangle or pixel rate and a Quake II demo1 frame rate on a real 320 or 540; none was found
in the sources listed under "Not found" below. Would be settled by a published timedemo or benchmark run on a real machine.

Every figure here is a published number with its conditions. None was measured in this workspace, and no Quake II
result was found.

| Figure | Value | Source | Test conditions | Grade |
|---|---|---|---|---|
| Fill: smooth-shaded, z-buffered pixels/s | 180 M | white paper, Table 1-2, page 2 | 32-bit colour, 24-bit z, 500 MHz PIII | established as stated; a vendor claim |
| Texture fill: bilinear mip-mapped, z-buffered pixels/s | 150 M | same | same | same |
| Texture fill: trilinear mip-mapped, z-buffered pixels/s | 120 M | same | same | same |
| Pixel transfer, pixels/s | 180 M | same | same | same |
| Triangles: 25-pixel, smooth-shaded, z-buffered | 3.5 M/s | same | same | same |
| Triangles: 25-pixel, trilinear textured, z-buffered | 1.5 M/s | same | same | same |
| Triangles: 1-pixel, lit, smooth-shaded, trilinear, two buffers | 7.4 M/s | same; the row reads "1-pixel lit, smooth-s shaded, 2 buf trils" with no noun after the unit | same | established as printed; "triangles" for "trils" is **inferred** |
| Vectors: 10-pixel, not anti-aliased / anti-aliased | 7 M/s and 3.5 M/s | same | same | same |
| Clear rate | 2.7 GB/s | same | same | same |
| SPECopc ViewPerf 6.1.1, DX-05 composite (DX weighted geometric mean) | 36.21 | [SPEC OPC result, July 1999 issue](https://spec.org/gwpg/pastissues/Jul99/opc.data/SGI/320_550/dx/viewperf.html), test date 6/99 | SGI 320; 550 MHz Pentium III, one CPU; 256 MB RAM; Cobalt with 32 MB graphics memory; Windows NT 4.0 SP4 build 1381; OpenGL 1.1.4.4 SGI; driver 4.1.4; 1024 by 768 for DX-05 (the page's note; its header lists 1280 by 1024); RGBA 8/8/8/8, 16-bit z | established as stated by the SPEC result |

The ten DX-05 tests run between 29.8 and 53.4 frames/s, weighted 2 to 40 percent.

**Not found in the sources checked.**

- Quake II (demo1 or a timedemo) on a 320 or 540: none.
- The trade-press article "SGI Chip Set Powers NT Workstations" (Microprocessor Report, 15 February 1999) is listed in
  [the public-source index](../../references/documents/INDEX.md) but its text was not read, so any figure attributed to it is unverified. The white
  paper's fill rate is 180 M pixels/s. Would be settled by reading the article.
- Usenet: the news archive service was unreachable when searched, so comp.sys.sgi.admin was not searched.
- Web: the Nekonomicon forum thread on the 320 returned HTTP 404 when fetched. A search snippet from it gave GLQuake and
  Quake III frame rates on a 320; those are not Quake II figures and were not verified. The SGI Depot Quake II page
  (sgidepot.co.uk) failed on an expired certificate; sgistuff.net failed on a certificate name mismatch.
- No copy of the white paper is kept in this repository. It is identified by title, form number and address in [the public-source index](../../references/documents/INDEX.md), and its text was read from a download of that address and decoded locally to text; the page numbers in the table above are the printed ones of that PDF.

## The registry export

Keys are given relative to `HKEY_LOCAL_MACHINE\HARDWARE`. The text is Windows registry 5.00 export; binary values were
decoded by hand and checked against the resource-list layout (a count, then per list the interface type, bus number,
version, revision and descriptor count, then 16-byte descriptors).

**Identity of the machine (established as listed).**

- `DESCRIPTION\System`: identifier `SGI-320_ARCx86_mp`; firmware ("SystemBiosVersion") `PROM Version 1.1005.SGI`,
  date `07/06/00`; "VideoBiosVersion" strings `Main BIOS*v1.0` and `005.SGI`, date `01/01/99`. One processor, x86 Family 6
  Model 5 Stepping 2, about 451 MHz (`~Mhz` = `0x1c3`).
- `DESCRIPTION\System\MultifunctionAdapter\4` ("SGI REV INFO") carries the revision text the firmware passes to
  Windows: `Motherboard: 320 fab 006 rev F (100MHz CPU Bus)`, `Cobalt:a4`, `Cobalt I/O: 005`, `PCI Bridge: 01`,
  `Serial I/O: 366c3dfb`, `1394: 00000001`, `Display Engine: 002`. Its children repeat the numbers as dwords:
  `SYS TYPE` 0, `BOARD REV` `0x11`, `COBALT` `0xa4`, `COBALT I/O` 5, `DISPLAY ENGINE` 2. Established as what this machine reported.

**Reconciliation with the existing pages.**

| Existing statement | Registry | Result |
|---|---|---|
| The Cobalt CPU block's revision register (`0xc2000008`) has high nibble `0xa`; NT names the part "Cobalt Graphics ChipSet A0" to "AF" ([README](README.md#physical-map-graphics-related-windows-only)) | `Cobalt:a4` | **A real machine carries Cobalt revision A4.** |
| The display back end (Arsenic) exposes an ID register that reads `0x666` and NT refuses to attach otherwise | `Display Engine: 002` | The firmware names the display back end a "Display Engine", revision 2. The only register that could carry it is the low nibble of `ctrlstat` (`+0x000`), which the firmware reads as a chip revision before writing anything; that the registry value comes from it is an assumption (inferred), and no driver tests the nibble. Would be settled by the PROM routine that builds the "SGI REV INFO" text showing where its display engine number comes from, or by the Arsenic specification. |
| The NT miniport claims `0xd0000000` to `0xd008001f` and maps `0x80020` bytes (inferred) | the resource list of the device the miniport owns: one memory range, start `0xd0000000`, length `0x80020`, interface type "processor internal", raw and translated alike (`RESOURCEMAP\PnP Manager\PnpManager`, the `\Device\Resource…` value) | **The claim is established for this install** (the export is not from NT 4.0; the NT 4.0 miniport's own claim was read in the binary, [display-engine.md](display-engine.md#colour-map-gamma-cursor-video-capture)). The engine window at `0xc8000000` is not in the list: the miniport maps it without claiming it. |
| The graphics is in the chip set, not on a PCI card | `DESCRIPTION\System\MultifunctionAdapter\1` is `Internal` with `DisplayController` "Cobalt Graphics" and a monitor peripheral `1024x 768`; the PCI adapters (`2`, `3`) list only the network controller; no PCI display device appears in the resource map | Established as listed; inferred as a statement about the wiring. The only graphics resource is the internal-bus one above. |
| One video device | `DEVICEMAP\VIDEO`: `\Device\Video0` is service `Sgcomp` (the SGI miniport) and `\Device\Video1` is service `mnmdd`; the second claims only the legacy VGA ranges (ports `0x3b0` to `0x3bb`, `0x3c0` to `0x3df`, `0x1ce`, `0x1cf`, `0x2e8` to `0x2ef`, memory `0xa0000` to `0xbffff`) | A second video device exists on this install and is not SGI's. It does not tell anything about the Cobalt hardware. |

**Physical memory as Windows saw it (established as listed).** `RESOURCEMAP\System Resources\Physical Memory` lists twelve ranges
of RAM, 455.1 MiB in all; `Reserved` lists nine more ranges of 4, 12, 12, 8, 4, 4, 4, 4 and 4 MiB, 56 MiB in all.
Together they make 511 MiB, so the install had 512 MiB less the legacy hole below 1 MiB and one 512 KiB gap above
`0x1100000`. RAM runs from 0 to `0x10000000` and again from `0x20000000` to `0x30000000`, with nothing in between.
The reserved ranges sit at the start of 32 MiB-aligned blocks: `0x2000000` (4), `0x4000000` (12), `0x6000000` (12),
`0x8000000` (8), `0xa000000`, `0xc000000`, `0xe000000` (4 each), `0x20000000` and `0x22000000` (4 each). Whether
they are the graphics memory the firmware sets aside is **inferred** only from the sizes being whole multiples of
4 MiB and nothing else in the export being in that place; the open question about the memory split
([open questions](../../questions/open-questions.md)) stays open. The memory banks are the platform's business
([chips](https://github.com/jamesbraid/chips/blob/main/devices/cobalt/README.md)).

**Other resources, for the platform pages.** The HAL's raw and translated lists show interrupts 0 to `0x2f`, `0x3d`,
`0x41`, `0xc1`, `0xe1`, `0xf1`, `0xf2`, `0xfd`, `0xfe` and 11 port ranges (`0x0`, `0x20`, `0x40`, `0x48`, `0x70`,
`0x80`, `0x92`, `0xa0`, `0xc0`, `0xf0`, `0xcf8`); the first PCI bus has ports `0x10` to `0x7fff` and a 64 MiB
memory window at `0x80000000` (translated `0xf4000000`), the second a port window `0x8000` to `0xffff` and a 64 MiB
memory window at the same raw address (translated `0xf0000000`); the network controller (Intel 82557) is on the
second bus with a 4 KiB register range, a 1 MiB range and 32 ports. None of it concerns the graphics.

**What the registry does not settle:** any register, the engine window, the packet set, the memory split, the
meaning of the `Display Engine` revision, which chip decodes `0xd0000000`.
