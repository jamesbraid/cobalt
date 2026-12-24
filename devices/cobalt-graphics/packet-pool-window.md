# The packet pool, its CPU windows and the ordering the drivers rely on

Where the packet pool lives, how the CPU reaches it through the `0x80000000` and `0xc0000000` windows, how often a window is
remapped, and which store orderings the OpenGL driver depends on. Back to the [overview](README.md). It extends the
[engine page](graphics-engine.md#cpu-aperture-windows-at-0x80000000) with the Windows 2000 builds, which are what the
5.2.4 pack for Windows 2000 runs. Grades as in [AGENTS.md](../../AGENTS.md).

Sources: `sgcomp.sys` and `sgcoicd.dll` of the 5.2.4 Windows 2000 pack, and the NT 4.0 5.2.4 pair where compared. Addresses
are Windows 2000 unless marked. The Windows 2000 files carry no symbols; routine names are the vendor's NT 4.0 names, matched
by instruction sequence ([address map](../../software/windows/w2k-icd-packet-wait.md#address-map)). The system side (loader
memory descriptors, the HAL's bank list, MTRRs) is in the [chips repository](https://github.com/jamesbraid/chips) at commit `945b2da6`.

## Short answers

- **Where the pool lives.** In ordinary RAM: bank 0 of the graphics memory that the firmware carves out of system RAM as
  type `0x16` loader descriptors. Established (firmware and HAL pages in chips; the miniport's use below).
- **What the CPU window is.** An aperture at physical `0x80000000` + the pool offset, indexed by the engine's translation
  table at 1 MiB per entry. A second window at `0xc0000000` + the same offset (the "flush view") must reach the same
  bytes. Inferred (the drivers are the only witness; no document describes the decode).
- **Remaps per frame.** None by the CPU-side drivers. The pool's table entries are written at start-up and, at most 16 times in
  all, when the pool grows; the screen buffer's entries are written once per mode set. Inferred (a whole-file scan for stores into the table and descriptor windows, listed below; not every helper's arguments were traced).
- **Plain RAM-backed window.** Sufficient for every ordering the driver depends on, if both views alias the same bytes and
  the owner-bit store is made visible after the stores before it. Inferred, with the conditions in
  [the last section](#what-a-plain-ram-backed-window-has-to-provide).
- **CPU window details: alias, cacheability, remap granularity, ordering, flush and read-back.** Alias: physical `0x80000000 + X`
  (node view) and `0xc0000000 + X` (flush view), both indexed by the engine's translation table at one entry per 1 MiB of pool.
  Inferred; which chip block decodes them is unknown. Cacheability: the Windows 2000 miniport maps the node view read-write with
  write-combining requested and the flush view plain read-write; the NT 4.0 build maps both plain. The memory type the
  kernel really gives them on a Pentium II is unknown: the PROM sets write-back ranges only below 2 GiB and the pack writes
  no MTRR. Remap granularity: 1 MiB; entries are written at start-up and when the pool grows, at most 16 times in all, never
  per frame. Ordering: no fence, locked instruction or cache flush in the packet path; the only ordering device is storing
  the link word last, through the flush view. Flush and read-back: the driver never reads back packet data it wrote, and the
  dword at `0xc0000020` that the miniport hands the display driver as `FlushKvAddr` is read by no routine. Established for
  what the drivers do, as marked in the sections below.
- **Is the owner or link dword store through the flush view a window separate from the node views? Which view does the poll at
  `0x6901c734` read?** Separate by address (a second `ZwMapViewOfSection` at a different physical range), the same bytes by
  inference. The poll reads the node pointer its caller passes, which is the node view; the flush view carries only the link
  word as dword 0, the last store of a node. Established for the code, inferred for the decode. Unknown: whether the two views
  differ in anything but caching; would be settled by the memory-controller specification.

## Where the pool lives

**The pool is bank 0 of the bank list, up to 16 MiB. Established** (`pCoInitializePacketPool`, `sgcomp.sys@0x14fd8`, read
in full). The miniport reads the bank list from the registry at attach ([nt-software.md](nt-software.md#memory-banks-the-uma-carve-out);
the HAL builds it from the loader's type `0x16` descriptors, which the PROM carves from RAM in 4 MiB-aligned pieces:
[boot path](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/boot-path.md#memory-controller-and-graphics-memory)).
The routine copies record 0 (device extension `+0x2a0`: base, high base, size in 4 KiB pages), caps the size at `0x1000` pages
(`@0x15008`..`0x15016`) and makes one pool tile per 256 pages (1 MiB), so a 4 MiB bank, the default first piece, gives four.
It then:

1. maps the bank's physical range with `MmMapIoSpace` cached (type 1), zeroes it and unmaps it (`@0x150d6`..`0x1510c`), so
   the CPU can reach the pool as plain RAM at its own physical address too;
2. fills a tile list: entry `i` is `(base >> 12) + 0x100 * i` for the tiles the bank has, the first frame for every other entry
   up to 16 (`@0x15160`..`0x1518f`);
3. writes the engine's 64 descriptor entries (`0xc000`..`0xc1f8`) with the pool's descriptor and all 2048 translation-table
   entries (`0x8000`..`0xbff8`) with the first tile's frame number (`@0x1518f`..`0x151c6`);
4. maps the four CPU windows (next section).

`CoInitHw` (`@0x16950`) then loads all 16 entries of the tile list into table entries 0 to 15 (the pool record's count is 16, set at
`@0x15121`; entries past the bank's own tiles repeat its first frame) and descriptor 0, and writes the idle start word `0xfffff040`. A pool tile is therefore a contiguous 1 MiB piece of the bank, and for a bank of 16 MiB or more
the pool is one contiguous RAM range. Established (the stores, read in full above).

**The pool grows by tiles. Established** (`@0x153f8`, read in full). While the tile count is below 16 it asks the tile
allocator (`@0x1ad52`) for one more 256-page tile, stores its frame number in the tile list and in table entry
`count` (`@0x15455`), and zeroes the tile through the window (`@0x1545c`..`0x1546d`). Tiles added this way come from the
allocator, not from bank 0, so a pool larger than its bank is **not** one RAM range; a reader of the pool has to follow the table
entries rather than assume `base + offset`. Which routines call it, and how often in a run, was not traced.

**The pool is a linear 256-page tile. Inferred.** The pool's buffer record has width 0, row length 1 and 256 pages per
tile, so its descriptor has `pageSize` 4 and `tilesPerRow` 1 ([packet-set.md](packet-set.md#texture-table-packets-class-11)).
Packet positions are counted in 32-byte units from the pool start and nodes are contiguous in the window, so within a tile
the window offset is the byte offset. The engine's reading of the descriptor is not documented.

## The CPU windows

**Four kernel mappings. Established** (`pCoInitializePacketPool`). `MmMapIoSpace` of `0x1000000` bytes at physical
`0x80000000`, `0x82000000`, `0x85000000` and `0x87000000` (calls `@0x151e1`, `0x15219`, `0x15251`, `0x15285`), each first with caching
type 2 and, if that returns null, type 0. Type 2 is `MmWriteCombined` and 0 is `MmNonCached` in the Windows DDK's
`MEMORY_CACHING_TYPE`, so the miniport asks for write-combined and accepts uncached. The window address is
`0x80000000 | id << 24` ([engine page](graphics-engine.md#cpu-aperture-windows-at-0x80000000)), so these are descriptor ids 0, 2, 5
and 7.

**The fourth window differs by build.** The April 1999 build maps `0x86000000` (id 6, that build's stereo right-eye front buffer, inferred;
`sgcomp.sys` `@0x15481`), which is what the [engine page](graphics-engine.md#cpu-aperture-windows-at-0x80000000) and the
[driver-floor page](framebuffer-driver-floor.md) list. Both 5.2.4 builds map `0x87000000`
(Windows 2000 `@0x15278`, NT 4.0 `@0x15a52`), the same buffer's id in the 5.2.4 display driver's table
([2d-blit-video.md](2d-blit-video.md)), and no 5.2.4 build maps id 6. Established (the immediates, three builds).

**How the pool window decodes. Inferred.** Offset `X` in the id 0 window selects table entry `X >> 20`, whose 24-bit value
is a 4 KiB frame number, and the low 20 bits index inside that tile. Nothing else in the stack describes the decode. The
other windows are tiled rasters (8192-byte lines, 64 KiB tiles) and are not plain RAM views.

**Granularity and remap rate. Inferred (whole-file store scan).** The only stores into the table window (`0x8000`..`0xbffc`) and descriptor
window (`0xc000`..`0xc1fc`) in `sgcomp.sys` are:

| Where | What |
|---|---|
| `@0x12596`..`0x1260a` (map-video-memory IOCTL) | descriptor 2 and the table entries of the screen buffer, once per mode set |
| `@0x1518f`..`0x151c6` | the start-up fill above |
| `@0x15455` | one entry per pool growth, at most 16 |
| `@0x16977`..`0x169ab` (`CoInitHw`) | the 16 pool entries and descriptor 0, once |

The OpenGL driver touches no engine register. Per-frame table and descriptor changes happen as **packets** the engine
executes (class 11: one bind per texture change, context-switch tables, the swap flip), not as CPU-side remaps of a
window. Which slots those packets name was not enumerated. The class 11 loads are in
[packet-set.md](packet-set.md#texture-table-packets-class-11) and [the swap flip](../../software/windows/nt-swap-tile-flip.md); the per-frame rate of
those depends on the application.

## The two views the OpenGL driver gets

**One ring of four nodes per context. Established** (first-context routine `sgcoicd.dll@0x69019761`, read in full). It
creates two events, then reads the environment: `GLCOSIMPKTCOUNT` (default 4) and `GLCOSIMPKTSIZE` (default `0x4000`,
rounded up to 32). It sends escape `0x41` with `packetSize` = count times size (`0x10000` by default), and the reply gives the
base pointer, the base position and the dword distance to the flush view. The ICD keeps ring count, node size in bytes, base
position and flush distance at `gc+0x2e288`, `0x2e28c`, `0x2e290` and `0x2e294` (`gc` is the context record). `InitCoPktBuffer`
(`@0x69019cf0`, read in full) cuts the block into that many nodes with a 40-byte record each: node base, data start at
`+0x20`, a write limit at node end minus `0x180`, next record, position (base position plus `k * size / 32`), a request-flag
word and an occlusion tag byte. Every node starts with the owner bit clear and a running serial in dword 3 from 0.

**Two mappings of the same pool pages. Established** (Windows 2000 miniport, mapping routine with the section name
`\Device\PhysicalMemory`: `ZwOpenSection@0x14a89`, then `ZwMapViewOfSection@0x14ab4` (protection 0x404) and `@0x14ae3` (protection 4); a node of the miniport's own, pool tag `RtnP`, `@0x13411`, `@0x1342f`).
`ZwMapViewOfSection` into the calling process, inherit disposition 2, from the section offsets `0x80000000 + X` (**node
view**) and `0xc0000000 + X` (**flush view**). The node view is read-write plus write-combine (protection `0x404`,
`PAGE_WRITECOMBINE` is `0x400`); the flush view is plain read-write (`4`). The NT 4.0 5.2.4 build has no `0x404` and
maps both with `4`. The reply carries the dword distance between the two views, which the ICD stores at `gc+0x2e294`. For
the display driver's own context (type `0x10`) the miniport reuses its permanent window mapping as the node view and takes
the flush view with `MmMapIoSpace` uncached (`@0x14a1b`..`0x14a46`).

**What the hardware makes of the protections is not known.** The PROM leaves write-back MTRRs over RAM below 2 GiB only
([boot path](https://github.com/jamesbraid/chips/blob/main/software/firmware/visws/boot-path.md#memory-controller-and-graphics-memory)),
so `0x80000000` and `0xc0000000` are outside every range it sets. Whether Windows 2000 turns the write-combine request into
a real write-combining type on a Pentium II, and with what ordering, is the kernel's and the processor's, not read here.
The pack's drivers write no MTRR or page-attribute register, and the HAL's only direct MSR write is to the time-stamp counter.
Unknown.

## What the driver does, in order, to hand a node over

`DispatchCurrentPkt` (`sgcoicd.dll@0x6901bb6f`) and the texture-bind dispatcher
([vertex stream](../../software/windows/w2k-icd-vertex-stream.md#why-a-texture-bind-closes-a-node)), both read in full, hand a
node over this way. Established for those two; the display-list compiler's closer was not read in the Windows 2000 build.

1. Before the close, the drawing code has stored the packet dwords through the node view at the write pointer
   `gc+0x2e29c`, which it keeps in memory and reloads for each store. The closer's own first store is step 2.
2. Optionally stores the flush marker `0x98804000` (`@0x6901bbc3`, request bit 3).
3. Stores the chain packet: header `0x97000040`, a dword with the next node's position and serial bits 19:12 plus `0x800`,
   a dword with this node's position and serial bits 11:0.
4. Pads with zero dwords to a 32-byte boundary.
5. Stores the link word (next position `<< 12`, 9-bit size, request bits 2:1, owner bit (bit 0) set) at node dword 2 through the node view,
   then the serial at dword 3.
6. Stores the same link word through the flush view at node dword 0. This is the last store to the node: the owner bit.
7. Only after that, if the previous node asked for an interrupt, calls the kick escape.

**No fence anywhere. Established for the packet path.** There is no `sfence`, `mfence`, `lfence`, locked instruction, `cpuid`,
`wbinvd` or non-temporal store in the routines above, and the ICD imports neither `FlushInstructionCache` nor a cache-control
call. The flush marker is a packet in the stream, not a CPU barrier. The only ordering device is the separate mapping for
the owner bit (step 6). Why SGI used a second view is not stated; the likely reason is that write-combined stores to
the node view have no ordering against each other or against a later access, and a store through a differently typed mapping
is the cheap way to publish them. Inferred.

**Reads. Inferred.** The ICD reads node dword 0 through the node view to test the owner bit (the waits, see
[the wait page](../../software/windows/w2k-icd-packet-wait.md)) and bit 31 of it when an occlusion tag is set
([engine-readbacks.md](../../software/windows/engine-readbacks.md#1-the-packet-nodes-first-dword)). It never reads
back packet data it wrote. The engine is expected to clear the owner bit only when it has finished reading the node,
because the ICD reuses a node as soon as it sees the bit clear.

## What a plain RAM-backed window has to provide

**Yes: a window backed by ordinary RAM with ordinary stores and no trap preserves every ordering the driver depends on.**
Inferred, because the engine side of the windows is undocumented; what the driver needs is established. The conditions:

1. The node view and the flush view reach the same bytes, and both are the bytes the engine fetches as pool positions. Established
   as the driver's need (every wait tests dword 0 through one view while only the other view sets the bit).
2. Stores from one processor become visible in program order, and the owner-bit store last. Ordinary RAM gives this on a
   host that keeps store order (x86 does; so does a translated guest that preserves it). Nothing else in the driver orders
   them.
3. The engine's stores (owner bit cleared, bit 31 for occlusion) become visible to the guest's loads without a trap.
   The guest reads the pool uncached or write-combined on real hardware, so it never holds a stale copy.
4. Registers stay trapped. Only the engine window at `0xc8000000` starts, stops and acknowledges the engine; no store to
   the pool window starts anything in any driver read.
5. Offsets map through table entries 0 to 15, not through `base + offset` once the pool has grown beyond its bank.
6. The engine, when it runs, must notice nodes the driver hands over after the start write by testing their owner bit.
   The driver chains ordinary nodes without kicking the engine, and relies on the running engine (the start word's idle count
   is 2, `pktIdleCount`) or a later kick to pick them up; an engine that stops at the first not-ready node and is never
   restarted would stall the ICD's wait. Inferred from the kick rules in [the engine page](graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine).

**`0xc0000020` lies inside the flush window. Inferred.** The miniport maps 4 bytes at physical `0xc0000020` after the display
back end's ID check and hands the address to the display driver as `FlushKvAddr` ([overview](README.md#physical-map-graphics-related-windows-only)).
Offset `0x20` of the `0xc0000000` window is pool position 1, and the name says flush. Whether the word is meant as a store-draining
read is **unknown**: no routine read uses the address, so the idea (a read of an uncached location after write-combined stores is
the usual way to push the stores out) rests on the name and the address alone. Route: the display driver's readers of `ulFlushAddr`
in the routines not yet read.

Which other waits depend on rendering having finished, and which only on the node, is in [the completion points](../../software/windows/icd-completion-points.md#the-flush-view-and-the-owner-bit), including why the node view carries all packet data and the flush view only the link word.

## Still unknown, and what would settle it

- **What decodes `0x80000000` and `0xc0000000`, and whether the flush view differs from the node view in anything but caching.**
  Unknown: no shipped software, document or patent read describes the decode, and none depends on it beyond the aliasing above. Routes
  tried: both miniports, the Windows 2000 HAL, the chips firmware and HAL pages, the seven patents ([family-comparison.md](family-comparison.md#7-sgi-patents-of-the-period)).
  Would be settled by the Cobalt memory-controller specification, which is not published. A model may alias both windows to the pool through the table.
- **The effective memory type of each view on the machine.** Needs the MTRRs the Windows 2000 kernel programs for the range and
  whether it uses the page attribute table on a Pentium II. Route: the kernel's `MmMapIoSpace` and physical cache-type code, not
  yet read.
- **Who calls the pool-growth routine and how often, and whether it can add a tile at all.** Start-up sets the pool record's count to 16 (`@0x15121`),
  while the routine adds a tile only while its count is below 16; which count field it tests was not traced. Route: callers of `@0x153f8` and the
  compare at its start in the miniport.
- **The target of the function pointer at device extension `+0x11d8`,** called after each zeroing of pool memory
  (`@0x15100`, `@0x1b1bf`). It may be a cache flush through the HAL. Route: the code that stores it.
- **Whether the engine reads packets only from the pool.** Positions are 20 bits of 32-byte units relative to the pool; the
  host-buffer and texture descriptors let it read other pages for pixels and textures. No packet that fetches vertices from
  elsewhere was found among the 52 headers ([packet-set.md](packet-set.md#coverage)). Would be settled by the Cobalt engine specification.
