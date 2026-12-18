# Where the Windows drivers depend on rendering having finished

Every place the OpenGL driver (`sgcoicd.dll`), the miniport (`sgcomp.sys`) and the display driver (`sgcodd.dll`) of the 5.2.4
packs (Windows 2000 and NT 4.0) observe that rendering is complete, or rely on the engine being done with memory other than the
ring node: finish and stop paths, swap and clear, occlusion, read-back, CPU access to surfaces, texture and display-list memory,
pool growth, table rewrites, slow-engine paths and assumed speeds. It extends [the wait page](w2k-icd-packet-wait.md) (which holds
what the ring node itself needs) and [the pool page](../../devices/cobalt-graphics/packet-pool-window.md). Grades as in
[AGENTS.md](../../AGENTS.md). Addresses are Windows 2000 unless marked; the NT 4.0 file has the same routines at the addresses in
[the address map](w2k-icd-packet-wait.md#address-map) and, for the close-request sites, in [the table below](#the-close-request-sites).

## Short answers

- **What the software needs from the engine, in one sentence.** Clearing a node's owner bit means "I have read this node and will
  not read it again"; it does not mean "its pixels are drawn". Pixels are awaited only by the paths in the next list.
  Established for the ICD's own waits; inferred for the engine's side.
- **The paths that need drawn pixels, or a finished memory write, are all the same two mechanisms.** (1) A close whose link word
  carries the interrupt flag, after which the driver sleeps on an event that the stop interrupt sets (`glFinish`, context
  release, freeing texture storage, releasing a pinned host buffer, every read-back to host memory). (2) The display driver's
  `DrvSynchronize`, which sends a marker-only node with link `7`, waits for a retired serial and spins on the owner bit of that node.
  Established.
- **One path needs drawn pixels from an owner-bit clear alone: the occlusion verdict.** The ICD reads bit 31 of a tagged node's
  first dword as soon as the node's owner bit reads clear. Established.
- **Texture and display-list memory is protected by a finish before it is freed, and by packet order before it is rewritten.** The
  ICD has no fence between earlier draws that sample a texture and a later in-place rewrite of it. Established for the free path,
  inferred for the rewrite path (two finish guards are dead by default).
- **Nothing gives up.** Every wait in the three drivers either loops until the engine answers or retries after a message. There is
  no abort, reset or failure return on elapsed time. Inferred from a whole-file scan of the wait, timer and stall imports and of
  every short polling loop.
- **Verdict.** Consuming nodes at once and rendering later is legal for both NT 4.0 and Windows 2000 if the owner bit of a plain
  node (link `1`) is cleared when the engine has read the node and kept everything it needs from it, and if every node that
  carries the interrupt flag (`2`) or the sync flag (`4`) clears its owner bit, raises its stop interrupt and updates the
  chain registers only after all earlier rendering is in memory, in stream order. [The last section](#verdict) lists the
  conditions.

## How the software sees an engine finish

Two signals exist, and they mean different things. Established (each routine named below was read).

**The owner bit, bit 0 of node dword 0.** The ICD polls it through the node view and sets it through the flush view
([pool page](../../devices/cobalt-graphics/packet-pool-window.md#what-the-driver-does-in-order-to-hand-a-node-over)). The display
driver does the same for its nodes (`0x28f16`, link at `[node+8]`, serial at `[node+0xc]`, store through the flush view at
`[edi+0x84]` dwords). The miniport sets it for nodes it builds (`CoSetGrmPktHeader`, `0x16a82`, store at `0x16b19`).

**The stop interrupt.** Interrupt pin 25. The miniport's handler (`0x17414`) reads `0x10000` and `0x10018`, treats a zero cause as
not its own, keeps bits `0x60000000`, writes 0 to `0x10018` and spins until the cleared value has landed (`0x1745c`..`0x17464`),
queues an event and a deferred routine (`0x17b3e`). The deferred routine runs the engine-stop handler (`0x17752`), which reads
`0x10000` (position of the node the engine reached, with `0x185c0` as fallback), `0x185c0`, `0x185c8` and `0x185d0`, records the
stop position, decrements the node's chunk count (`0x178b0`..`0x178b9`) for a `0x40000000` stop, and only when `[edi+0xf4]` is 1
(`0x178a7`..`0x178ae`), and signals the node's events selected by its wait mask (`0x179cf`..`0x17a41`: six `KeSetEvent` calls).
The handler's tail (`0x17a4f`..`0x17a62`) only calls `0x18094` (pick the next node) and `0x15e36` (the context switch, which writes the start word), in a loop
([decoded here](miniport-restart-and-idle.md#1-the-stop-handlers-tail)). The start-word store is at `0x17965`, on the path
taken when the call at `0x177ca` returns zero; that path exits at `0x17a64` without a restart. The interrupt mask written at
start-up is `0x60000000` (`CoInitHw`, `0x169cb`), so both stop causes are enabled. Nothing else in the miniport signals a completion event. Established for the code; which stop cause an interrupt flag
raises, and what the cause bits mean to the engine, is inferred
([link word flags](../../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)).

So an owner-bit clear tells the ICD "the node is free", and a stop interrupt tells the miniport "the engine is parked at the
position in `0x10000`". Whether either also implies "earlier pixels are in memory" is not stated by any software; sections 1 to 3
list which consumer needs that.

## The close-request sites

`DispatchCurrentPkt` (`0x6901bb6f`) takes a request in `edx`: bits 2:1 become the link flags (2 interrupt, 4 sync), bit 0 asks for a
bare spin on the node just closed (never used: no site sends a request with low bits `01`), bit 3 prepends the flush marker. A
request whose low two bits are `3` (`3` and `0xb`) makes it call `__glCoIcdFinish` after the ring has advanced. Read in full
(`0x6901bb6f`..`0x6901be35`). Every call site that is not request 0 was read from the instructions before it; the NT 4.0 file has
the same 230 / 2 / 1 / 2 / 18 / 4 split by count (the 18 unresolved are the unread sites named in [the wait page](w2k-icd-packet-wait.md#still-unknown-and-what-would-settle-it)),
and its sites follow in the same order, so the second column pairs them by position. Established for the Windows 2000 sites, inferred for the NT 4.0
pairing.

| Windows 2000 site | NT 4.0 | Request | What it is | Waits |
|---|---|---|---|---|
| `0x6901b151` | `0x69019b96` | `0xb` | `glFinish` (`0x6901b14b`), and `glFlush` when `GLCOFLUSHASFINISH` is set (`gc+0x2e494` bit 0, `0x6901be36`), and context release unless `GLCONOSYNCCTX` is set (`0x6901b0f9`..`0x6901b104`) | finish event |
| `0x6901c9f8` | `0x6901b88a` | 3 | the bind-record reaper, once per call, when a record flagged for deletion has a jump node still owned | finish event |
| `0x6901d5f6` | `0x6901c6ec` | 3 | the free-buffers wrapper (`0x6901d5c3`), before escape `0x54`, the only site of that escape | finish event |
| `0x6902041c` | `0x6901fb41` | `0xb` | texture level creation when the level's texture is the bound one, after the texture-id reset packet `0x97400020`; guarded (below) | finish event |
| `0x69020513` | `0x6901fc38` | 3 | the same routine, second case; guarded the same way | finish event |
| `0x6902152a` | `0x69020c7b` | `0xb` | the pixel-store routine (`0x69021079`), when two local flags are set | finish event |
| `0x69021edf` | `0x69021631` | 3 | `glTexSubImage`-style store into the bound texture; guarded | finish event |
| `0x6903b009` | `0x6903ab17` | `0xb` | host-to-tile transfer, every chunk past `GLCOFORCEPIXSPAN` (default 0: never) | finish event |
| `0x6903b13e` | `0x6903ac7a` | `0xb` | releasing the previously pinned host buffer (`0x6903b050`), before escape `0x51` | finish event |
| `0x6903c523`, `0x6903c820`, `0x6903c877` | `0x6903c122`, `0x6903c445`, `0x6903c49c` | `0xb` | tile-to-host transfers, before the host reads the buffer | finish event |
| `0x69019b94`, `0x6901ce75`, `0x6901dfc7`, `0x6903b20a`, `0x690477e1` | `0x69018594`, `0x6901be05`, `0x6901d17c`, `0x6903ad46`, `0x6904764b` | 2 | swap, unbind, bind, pixel-DMA set-up, host-side clear | none |
| `0x690437c6`, `0x69043898`, `0x69043956` | `0x690435e1`, `0x690436b3`, `0x69043772` | 4 | stop, read and poll of the instrument extension (sync flag alone) | none |
| `0x69047895` (NT 4.0 `0x690476ff`, request OR `gc+0x2e2c8`) and 230 others | | 0 | node full, state changes, `glClear`'s close | none |

The request word `gc+0x2e2c8` is stored by no routine, so its flush-marker override never fires. The unread requests
(`0x69047bcd`, `0x69044380`, `0x6902084a`, `0x690208de`) are unchanged from the wait page.

## 1. Completion and readback

| Path | What the software waits for before it reads or proceeds | Where | Grade |
|---|---|---|---|
| `glFinish`, and the finish-class closes above | The stop interrupt for the node after the closed one. The ICD first waits for that next ring node's owner bit (ladder, then escape `0x62`), then sends escape `0x4c` with the node's position (`0x69019b2c`); if the reply is exactly 1 it sleeps on the finish event (`waitobj`) with no timeout (`push -1`, `0x69019b4f`..`0x69019b57`); any other reply, including a refusal, returns without waiting | `0x6901bd90`..`0x6901bd9d`, `0x69019b2c`..`0x69019b61` | established |
| Request `3` against `0xb` | Same wait; `0xb` also stores the flush marker first (`0x6901bbc3`) | `0x6901bbbe`..`0x6901bbc9` | established |
| Escape `0x4c` in the miniport | Sets bit 1 of the node's wait mask; the event is signalled when the engine stops at that position with the chunk count at zero | `0x17752`, escapes page | established for the signalling, inferred for the "drop complete" rule (the drop routine was read from the NT 4.0 pages, not re-read in Windows 2000) |
| Swap (`__glCoIcdSwapBuffers`, `0x69019b62`) | Nothing. Closes with request 2, queues escape `0x48` and returns. When the context has no back buffer (`gc+0x245a` zero) it calls `glFinish` instead (`0x69019bb0`). After more than `CO_GL_DROPLIMIT` queued swap, clear and unbind escapes the wrapper sets a flag and sends a finish (`0x690199e6`..`0x690199ff`, `0x69019a7b`..`0x69019a9e`) | `0x69019b62`..`0x69019c22`, `0x69019924` | established (the flag's name is inferred) |
| Swap, miniport side | The tile flip is a CPU action in the retrace deferred routine: it writes the display's alternate tile list and exchanges the miniport's tile records, and the engine's table is re-sent at the next node load ([tile flip](nt-swap-tile-flip.md)). It runs after the stop for the chunk held before the swap, so the picture shown after the next blank is the buffer the engine has stopped writing | NT 4.0 `0x17d12` | established for the order (page), inferred that the stop implies the frame is complete |
| Clear (`glClear`, `0x6904775c`) | Nothing: request 0 close (`0x69047895`), escape `0x4e` queued (`0x69047869`); the host-side clear variant closes with 2 (`0x690477e1`) | | established |
| Occlusion and instrument reads (bit 31) | The node's owner bit, nothing more. The ICD tags the node (`[record+0x20]`), and `DispatchCurrentPkt` calls the occlusion routine `0x690439c9` after its ring wait has seen the bit clear (`0x6901bda2`..`0x6901bdb0`) and only when the tag byte at `[record+0x20]` is non-zero (`0x6901bda8`..`0x6901bdae`). The routine reads bit 31 of the same dword. The three instrument routines close with request 4 and neither wait nor sleep | `0x6901bd0f`..`0x6901bdb0`, [read-backs](engine-readbacks.md#1-the-packet-nodes-first-dword) | established; this is the only reader of drawn state that waits on nothing but the owner bit |
| `glReadPixels`, accumulation reads, copy to host | A finish-class close, then the host converter. The three tile-to-host routines call the transfer (`0x6903c551`) and then close with `0xb` before reading: `0x6903c4ff` calls the converter pointer `gc+0x2db78` after it (`0x6903c529`); `0x6903c863` calls `0x6903e966` after it (`0x6903c87d`). The transfer's own per-chunk finish needs `GLCOFORCEPIXSPAN` (default 0, the word at `0x690f37c8` is read from that variable and clamped to 0, `0x69037ff4`..`0x6903801f`) | `0x6903c4ff`..`0x6903c8a6` | established for the three routines; that every span reader and accumulation read reaches them was taken from [the earlier page](opengl-swap-points-formats-faces.md#cpu-reads-of-colour-and-depth) and not re-read here |
| Copy to texture, `glCopyPixels` | Engine copy between buffers, no host read, no finish in the copy routine | page, `0x6903ce87` NT 4.0 | established (page), the Windows 2000 copy not re-read |
| CPU access to colour, depth or stencil by the OpenGL driver | None exists. The ICD receives a CPU address only from the pool replies (`0x41`, `0x63`); its imports contain no mapping, DirectDraw or video-memory call, and a screen destination is answered by the display driver with a position so the ICD writes engine packets that address it | imports, `0x69019761`, escape `0x4f` | inferred (absence in a whole import list and in the escape replies) |
| GDI and DirectDraw CPU access to the surfaces | `DrvSynchronize`: the DDI hook table entry 0x26 points at `0x2c794` (Windows 2000, table word at `0x3618c`) and `0x2b2ea` (NT 4.0, `0x340a4`). When work is outstanding (`[ppdev+0xc8]`) it stores the flush marker, pads to 32 bytes and dispatches with request 2, which writes link `7` (owner, interrupt, sync) and sets the outstanding-sync bit (`0x28f16`, `0x2904d`..`0x29099`); then asks the miniport to wait for the serial just below the next one (call through `[edx+0x38]` with 3, serial, 1: `0x2c7e8`..`0x2c7f9`); then spins with no limit on bit 0 of the last node dispatched (`0x2c801`..`0x2c807`) | `0x2c794`..`0x2c819` | established. W2K has 28 call sites, NT 4.0 has 27 (`0x2c854`... `0x31ca9`); `DdLock` calls it (NT 4.0 `0x1fd17`; the Windows 2000 call is `0x1fc01`, in a routine with the same neighbouring calls, inferred). That GDI calls the hook before drawing on the surface itself is the DDI's contract, not read here (inferred) |
| `FillRect` in the ICD | A GDI call on the window's device context (`0x690183bc`), so it goes through the display driver and its own queue | `0x6901838b`..`0x690183c8` | established for the call, its purpose unread |

Two things the table implies for a design that renders later:

1. Every path that lets the CPU read pixels in host memory goes through a link-`3`, link-`7` or sync node and its stop or its
   serial. None of them reads pixels after an owner-bit clear alone, except occlusion.
2. A swap does not wait. The only protection against the CPU flip running before the frame is drawn is that the flip happens
   after the engine stops at the node before the swap drop.

## 2. Texture memory and display lists

**Texel writes go through the engine.** No ICD routine forms an address inside a tile
([question 5](opengl-texture-levels.md#question-5-texel-order-inside-a-tile-and-tile-order-in-a-level)); texture storage is written
by host-to-tile transfer packets in the same stream as the draws. So a rewrite of texture memory is ordered against earlier draws
only by stream order, and by the flush markers that bracket each transfer's draw-mode changes. Established (page, plus the
transfer routine `0x6903a9db`: marker then `0x80003020` at `0x6903aa91`, again at `0x6903ac78`).

**Freeing texture storage always finishes first. Established.** The only caller of escape `0x54` is the wrapper at `0x6901d5c3`
(`0x6901d60c`), and it sends a request-3 close and returns from the sleep before the escape (`0x6901d5f1`..`0x6901d5f6`). The
display driver refuses `0x54` unless the node is drained ([escapes](opengl-escapes.md#the-table)). A level created over an old one
therefore waits for the engine to stop before the old pages go back to the pool.

**Rewriting a texture in place has no fence by default. Inferred.** Two finishes exist for it: after creating a level of the
bound texture (`0x6902041c`, preceded by the texture-id reset packet `0x97400020`) and after a sub-image store into the bound texture
(`0x69021edf`). Both are guarded by `cmp [0x690f2868], 0 / jne`, and that word starts as `0xffffffff` and is set to 1 at start-up
(`0x6901d16f`..`0x6901d177`; NT 4.0 `0x6901c1e6`..`0x6901c1ee` for `0x690f3868`) with no other store to it in the file, so
both are skipped. The ICD therefore issues no marker or finish between "an earlier node drew with texture T" and "a later node's
transfer overwrites T's memory", and no marker specifically after the upload; the markers in the sequence are the draw-mode ones above.
What keeps it correct on the real engine is order of execution. What the word means is unknown, so "skipped by default" is a reading
of two constants.

**Table nodes and jump nodes. Established.** The reaper (`0x6901c916`) re-arms a bind record (escape `0x59`, in batches of ten)
only when its jump node's owner bit reads clear; a record flagged for deletion whose jump node is still owned causes one request-3
close, after which the record goes to escape `0x58` in batches of ten without a second test (`0x6901c9f3`..`0x6901c9fe`,
`0x6901ca0b`..`0x6901ca22`). The bind dispatcher waits for the record's jump node before rewriting it (`0x6901e4d8`..`0x6901e4e1`).
So a table node is rewritten or freed only after the engine has read past it, by owner bit, and after a finish when freed.

**Pinned host buffers.** A host buffer mapped for engine transfers stays mapped across calls; when the next transfer needs a
different one the old mapping is released with a finish (`0x6903b13e`) and then escape `0x51`, which the display driver accepts
only when the engine stopped exactly at the position sent. A transfer from application memory returns without a wait unless the
store routine's two flags select its finish (`0x6902152a`); the flags' meaning, read from the control flow, is "the engine reads
the application's memory in place, no staging copy". Inferred. Whether `glDrawPixels` has an equivalent finish was not found
(the host-to-tile routine `0x6903acd8` has only the per-chunk one above) and stays unknown.

**Display lists (registry-enabled only, [off by default](w2k-icd-vertex-stream.md#indirection-the-engine-offers-and-what-the-driver-uses)).**
Established for the Windows 2000 reads, not for the compile path.

- Freeing a list waits for the last node of its buffer, then sends escape `0x64` (`0x690615c7` calls `0x69061604` then the free
  routine at `[gc+0xc]`; callers `0x690339f3`, `0x69033f4f`).
- Replaying a list re-chains every recorded node: for each node it waits for that node's owner bit (`0x69062893` calls
  `0x69061604`), rewrites the link and serial, and stores the link through the flush view (`0x69062893`..`0x690628bc`). So a
  recorded node is rewritten only after the engine has finished reading its previous incarnation, which for a design that keeps pointers
  into recorded nodes means the vertex data of a replayed list must have been copied before the owner bit cleared.

## 3. Pool growth and table rewrites in flight

**The ICD's ring never grows. Established.** Four nodes, cut once at context creation (`0x69019cf0`). Display-list pools are the
only ICD pools added later (escape `0x63`, `0x6906175d`), each freed after the wait above.

**The miniport grows its pool by one 1 MiB tile with no wait on the engine. Established** (`0x153f8`, read in full; callers of
the allocation loop `0x1533a`: `0x133ff`, `0x13575`, `0x14598`, `0x149d5`, `0x152c3`, `0x152e0`). It runs under the miniport's
pool spin lock (`+0x540`), asks the tile allocator for a tile, stores its frame number in table entry `count` of the engine window
(`0x15455`, one dword at `0x8000 + 8 * count`), zeroes the new megabyte through the CPU window and records it. The entry it
writes had been holding the first frame repeated (`CoInitHw` writes all 16); no node can name a pool offset in the new tile
before the allocation returns. Nothing stops, drains or fences the engine first. Inferred that this is safe on hardware that
reads the table when it decodes a position (an engine that cached table entries would need to tolerate a new entry appearing
under a tile no node uses yet).

**Class-11 table and descriptor loads are packets, so their ordering is stream order. Established for the stores, inferred for
the meaning.** The ICD splices a table node between two of its nodes ([bind splice](w2k-icd-vertex-stream.md#why-a-texture-bind-closes-a-node)):
its closing chain packet carries a flush marker as its last word (`0x6901e425`), the link into the table node is armed with the
sync flag by escape `0x59`, the jump node after it is owned only by the ICD. The only ordering the ICD relies on is the one the
links give: earlier nodes first, then the table load, then later nodes. The table rewrite must apply to draws after it, not to
earlier draws that are still to be rendered, which is exactly what the marker and the sync flag are for ([below](#the-flush-marker-and-the-sync-flag)).

**CPU stores into the table and descriptor windows (the mode-set map IOCTL, pool growth, `CoInitHw`) have no engine
synchronisation in the code. Established as a scan; what the engine is doing at those times is unknown.** The mode-set path is
the one that matters (`0x12596`..`0x1260a`): it is not preceded in the code read by any wait on the engine.

## 4. A slow engine

None of these gives up. Established unless marked.

- **ICD ladder.** 18 counted delays, then escape `0x62`, then `WaitForSingleObject` with no timeout (`push -1`,
  `0x6901bd6e`..`0x6901bd76`), then the ladder restarts. `GLCOBUSYWAITFORPACKET` (positive) makes it stay at the last count and
  poll forever (`gc+0x2e494` bit 1, `0x6901bd37`). `0x62` is only a wait for the scheduler to **load** the node onto the engine,
  never for completion ([escapes](opengl-escapes.md#what-wait_for_hardware-really-waits-for)); it answers "don't sleep" whenever the node is
  already running. A slow engine therefore costs the ICD time and CPU, never an error.
- **Finish.** `WaitForSingleObject` with no timeout (`0x69019b4f`).
- **Escape retry.** A zero return from `ExtEscape` is retried after `Sleep(1)` against a fresh screen DC until non-zero
  (`0x69019a2a`..`0x69019a58`).
- **Miniport waits.** `CoWaitForEvent` (`0x186d4`, string at `0x1869c`): `KeWaitForSingleObject` with a relative timeout of
  `0xfeced300` (minus 20,000,000 units of 100 ns, 2 s), on a non-zero return prints "abnormal status" and waits again, forever
  (`0x186f3`..`0x18724`). The context switch spins with no limit until bit 31 of `0x10018` is set, then writes `0x7fffffff` back
  (`0x16177`; NT 4.0 `0x16951`): the engine must finish and report its context dump. `CoSetGrmPktHeader` spins with no limit on the owner bit of the next node
  of the miniport's own ring when it builds a node with no interrupt flag (`0x16b3e`; NT 4.0 `0x17318`).
- **Timers.** A periodic 10 ms timer, due after 2 s at attach and re-armed at 10 ms (`0x1172f`, `0x18151`), queues an event for
  `CoIdleTimerDPC` (`0x17f1a`). The handler either starts the next node (`0x18094`, `0x15e36`) or writes the doorbell `0x10008`
  with `0x400` when the scheduler is in state 2 and the current node has no chunks outstanding (`0x17b09`..`0x17b22`). Two more
  scheduler timers, `CoRoundRobinTimerDPC` (`0x17cd6`) and `CoWocTimerDPC` (`0x17ded`, default due time 100 ms, the value at `0x1dce8`), clear a wait-for-completion mark on queued nodes so another
  context can run (`0x17a9b`..`0x17ad2`). None marks a node retired, completes a drop or fails one. Established for the code, inferred for the
  policy meaning.
- **Error paths.** `KeBugCheck` is called at `0x110e9` ("no preallocated memory") and `0x120fa` ("not enough preallocated memory"), both at start-up. The four
  `VideoPortLogError` sites (`0x12f4f`, `0x153b0`, `0x1b101`, `0x1b24c`) were not read. No routine resets the engine or fails a
  request because it took too long: inferred from the import scan (`KeSetTimer`, `KeSetTimerEx`, `KeWaitForSingleObject`,
  `VideoPortStallExecution`) and the short-loop scan of the miniport.
- **Display driver.** `DrvSynchronize` spins without limit (`0x2c801`); its serial wait goes through the miniport's
  `CoWaitForEvent`.

## 5. Assumed engine speed

| Place | What it assumes | Address | Grade |
|---|---|---|---|
| ICD ladder counts | None; each step polls first. A count is a back-off, and after the last one the kernel step runs | `0x6901c6b0`..`0x6901c73d` | established |
| Bare spin on the closed node | None, no back-off; unreachable by request values | `0x6901bccf` | established (code), inferred (unreachable) |
| `Sleep(1)` | Only for a failed `ExtEscape` | `0x69019a36` | established |
| Display-block stalls (`VideoPortStallExecution`, 10 and 40 microsecond steps, 20,000 and 10,000 iterations) | Wait for display-block status bits through `[dev+0xbe0]`, not the engine base `[dev+0xbdc]`: 200 ms bounded waits that leave the loop and go on | `0x1b350`, `0x1b38a`, `0x1b3c7`, `0x1c3e8`..`0x1c698` | inferred (base register, not names) |
| Context-dump spin | The engine reports the dump in bounded time; no bound in the code | `0x16177` | established |
| Miniport next-node spin | The engine retires a miniport node before the miniport's ring wraps | `0x16b3e` | established |
| 2 s miniport event timeout | Only a diagnostic; the wait repeats | `0x186f3` | established |
| 10 ms and 100 ms scheduler timers | A restart latency for an idle engine and a scheduling quantum, not a completion time | above | established (values), inferred (use) |

No fixed delay stands in for completion anywhere in the three drivers. Inferred (no `Sleep`, `KeDelayExecutionThread`
or stall in an engine wait path; whole-file import scan of the three W2K files, with the NT 4.0 miniport's timer and wait calls matching at
`0x11ed2`, `0x18927`, `0x18eb4`, `0x18f6c`).

## The flush marker and the sync flag

The marker is the one-dword packet `0x98804000` (header only, no payload). The sync flag is bit 2 of the link word.

**Where the ICD stores the marker. Established for the stores.** 86 immediate stores in each ICD build. By the first constant stored
after each:

| Followed by | Sites | Meaning of the surrounding code |
|---|---|---|
| `0x80003020` (the draw-flags and mode word) | 68 | a change of draw mode: pixel transfers set it before and restore it after (`0x6903aa91`, `0x6903ac78`), and the state-change routines |
| `0x91aa0020` (draw-buffer descriptor select) | 3 | `0x69019f52`, `0x6903bb4c`, `0x6903c59f` (the tile-to-host set-up) |
| `0x930ab020` | 1 | `0x6901a064` |
| `0x97000040` (the close's chain packet) | 1 | `DispatchCurrentPkt` with request bit 3 (`0x6901bbc3`) |
| something else or non-immediate | 13 | includes the bind dispatcher's closing chain packet, where the marker is the last word after the chain header and its two position words (`0x6901e425`) |

So in the ICD the marker precedes a change to state that earlier primitives still use, and ends the chain packet that leads into a
table load. It is not issued by itself after a texture upload, a texture rewrite, a swap or a clear. Established for the stores,
inferred for the reading.

**Where the miniport and display driver store it.** Every node the miniport builds starts with it: the context-switch node
(`0x162ba`), the copy and draw nodes (`0x16bef`), the buffer-descriptor nodes (`0x16ef8`, followed by `0x91aa0020`) and a marker-only
node (`0x171bf`), which is the fence node of a finish-style drop. Those are the four immediate sites in each build (NT 4.0
`0x16a94`, `0x173c9`, `0x176d2`, `0x17999`). The user-texture table node the miniport builds (`0x1726c`) does **not** contain one;
the earlier statement that its body starts with a marker is withdrawn and the marker in a bind sits at the end of the ICD's closing chain
packet. The display driver stores it 100 times (Windows 2000) and 89 times (NT 4.0): at the head of 2D packets, before descriptor changes,
at the end of host-transfer and blit packets, and as the whole body of the `DrvSynchronize` node. Established for the miniport and
`DrvSynchronize`, counted only for the rest.

**What the engine does with it. Unknown; inferred reading.** No document or shipped routine says. All uses are consistent with
"finish every earlier pixel write before going on": it precedes mode and descriptor changes that earlier draws are still using,
it opens every node that changes buffers or tables, and it is the whole body of the nodes whose purpose is to drain (the
`DrvSynchronize` node, linked `7`, and the miniport's fence node). No use is consistent with a cache flush that matters to the CPU:
no ICD routine rewrites memory the engine might have cached and then issues a marker as the only publication step.

**Is there evidence for a texture or pixel cache that needs flushing after a CPU rewrite? None found.** The OpenGL driver writes
texture and buffer memory only through the engine, so it has no CPU rewrite to flush after. The display driver does write tiled
memory by CPU (window copies for GDI fall-backs and the partial-line fix-up after a screen-to-host transfer, per
[the read-back page](engine-readbacks.md#3-pixels-and-surfaces-read-back)) after `DrvSynchronize`; this page did not read those routines,
so whether a marker follows those writes is unknown. The one cache operation in the packs is escape `0x50` (`CACHEOP`: flush or invalidate
the **CPU's** cache over a pinned host buffer, `0x6903b123`, used when the buffer is flagged cache-managed). Nothing says the engine has a
cache. Unknown; the software works with or without one provided draw-mode and table changes are bracketed as above.

**The sync flag.** Written by the ICD (request 4: the three instrument routines; and by escape `0x59` on the table node's link),
by the display driver (link `7` for host-transfer nodes and the `DrvSynchronize` node; `0x2904d`..`0x29096`) and not by the
miniport on its own nodes (link 3 or 1). Established. Its engine meaning is inferred from its users: with request 4 it is the
node that posts bit 31, so it means "all of this node's writes are done before you report"; on the table node's link it is armed only
after the nodes that must precede the table load are in place, so it means "drain, then run this node"; with the interrupt flag
(`7`) it is followed in every case by a wait for the stop. It never stops the engine without the interrupt flag (no ICD site waits
for or kicks after a link-5 node). Unknown in hardware.

## The flush view and the owner bit

**Is the flush view a separate physical window from the node views? Yes by address, unknown by decode.** The miniport maps the pool
twice for a context: physical `0x80000000 + X` (node view) and `0xc0000000 + X` (flush view), each a separate `ZwMapViewOfSection`
(`0x14ab4`, `0x14ae3`) of the physical-memory section with different protections ([pool page](../../devices/cobalt-graphics/packet-pool-window.md#the-two-views-the-opengl-driver-gets)). The
four permanent windows (`0x80000000`, `0x82000000`, `0x85000000`, `0x87000000`, `0x151e1`..`0x15285`) are ids 0, 2, 5 and 7 of the
`0x80000000` block; the flush view lies in the `0xc0000000` block, outside all four. Established for the two physical ranges. That
both decode to the same pool bytes is inferred from the drivers' need, as before.

**Which view do the polls read? The node view (inferred from the pointer's source and the polled addresses).** `CoWaitForPacket` (`0x6901c6c1`, `0x6901c734`, in the routine at `0x6901c6b0`)
reads the node pointer the caller passes in `edx` (callers `0x6901e4d5` and `0x6901e56f`), not one loaded from the ring record. The ladder loops in `DispatchCurrentPkt` and
`waitForPacket`, and the bare spin (`0x6901bccf`), load the node pointer from the ring record (`[record]`, the node-view address)
and test bit 0 of its first dword. For a ring placed at pool offset `0x2a000` the polls are at `0x8002a000`, `0x8002e000`, `0x80032000` and `0x80036000`: four nodes of `0x4000` bytes through the node view. The owner
stores are the flush-view ones (`0xc002a000` and so on). There is no conflict with the earlier statement: reads through one view,
the set through the other. Established for the code.

**Does any packet data go through the flush view? No; only the link word, as dword 0.** The stores through a flush pointer in the
ICD, by whole-file scan of the five users of `gc+0x2e294` and the bind record's flush offset, are: initialisation of each node's dword 0 to 0
(`0x69019db1`), `DispatchCurrentPkt` (`0x6901bcb8`), the bind dispatcher for the ring node and for the jump node
(`0x6901e499`, `0x6901e566`), and the display-list close (`0x6906283b`, `0x690628bc`); every one stores the link word, which the same routine
has already stored at node dword 2 through the node view. The stores at `0x6901bcb8`, `0x6901e499` and `0x6901e566` address
`[node + index*4]`. That they reach the flush view is inferred: the index's origin (the escape reply at `0x69019859` and bind
record `+0x1c`) was not traced. The display driver's `0x28f16` does the same (`[esi+eax*4]`, after zeroing dword 0
and storing dword 2 and the serial through the node view), and the miniport's `CoSetGrmPktHeader` stores the link at
`[flushbase + (node - base)]`, where `flushbase` is the flush-view base (`0x16b19`), its fence-node ender stores link `3` at the flush base (`0x17266`). Established for the other sites, inferred for the three above. The packet data, the chain
packet, the padding and the link copy at dword 2 are node-view stores. So the node view is the only path for data and the flush view
is the last, single-dword store of a node.

**Does the engine notice a chained node from the previous node's link alone? Unknown; the software tolerates both.** The ICD chains
ordinary nodes without a kick. The miniport gives three things that restart an idle engine: the start word (`0x10000`: position
`<< 12` | idle count `[dev+0xbd0]` | `0x800`; `CoInitHw` sets the idle count to 2 at `0x1695b` and writes the idle word `0xfffff040` at `0x169b3`),
the doorbell `0x10008 = 0x400` (`0x17b22`, `0x18642`, `0x1891c`) from the 10 ms idle tick and from the kick escape, and, after a stop, the calls at `0x17a4f`
(to `0x18094` and `0x15e36`: the first picks the next node, the second writes the start word at `0x161fc` (Windows 2000 build; `0x169d6` in the NT 4.0 build); [decoded](miniport-restart-and-idle.md#2-0x18094-pick-the-next-thing-for-the-engine)); the start-word store in the stop handler itself is only on
the path at `0x17965`. What the engine does at a link whose target's owner bit is not set (re-poll, how many times, timeout) is not
documented by anything read: the idle count is a field the miniport writes and never reads back, and no published document names
it ([the 1997 patent](../../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period) describes a polling engine that waits at the next packet, which agrees
and does not describe Cobalt). Inferred that either a bounded re-poll then idle, or an unbounded wait ended by the doorbell, fits the
software: the interrupt mask enables both stop causes, the stop handler's tail restarts the engine at once, the miniport restarts a node on an unowned link
up to `IdleOnOpenGL` (20) times in a row, and the 10 ms tick rings the doorbell and restarts an idle scheduler
([the restart page](miniport-restart-and-idle.md#short-answers)). So an engine that notices a new node at the flush-view store works, an engine that waits for the 10 ms
tick or a kick works (slowly), and an engine that never re-checks would hang the ICD's wait.

**Conclusion for a design that renders later.** The node views can be ordinary memory that holds all packet data and the link copy; the one thing
that must hold is that the flush-view store of the link word lands in dword 0 of the same node as the node view shows, after every
earlier store of that node, and that it publishes the node. Treating that store as the doorbell that wakes the engine is a legal
strengthening, because the software already has a slower restart path; it is not something the software is shown to need. The
engine's own writes (owner bit clear, bit 31 for a tagged node) must appear in dword 0 through the node view.

## Verdict

**Consuming nodes at once and rendering later is legal for NT 4.0 and Windows 2000 under these conditions.** Inferred from
established driver behaviour; the engine's side is not documented.

1. **Plain nodes (link `1`).** The owner bit may be cleared as soon as the engine has read the node and kept everything it still needs
   from it, including vertex data of the packets not yet drawn (the ICD overwrites the node's bytes immediately, and re-chains recorded
   display-list nodes after seeing the bit clear). Nothing that waits for this bit needs pixels. This covers the ring waits, the bind
   dispatcher's waits, the reaper's test and the display-list waits.
2. **Stream order.** Rendering must execute in the order of the stream, including the packets the miniport and the display driver
   insert (context-switch, table, clear, swap and blit nodes), and including transfers that write texture or buffer memory. The ICD
   issues no finish between an earlier draw that samples a texture and a later rewrite of it, nor between a draw and a transfer that
   reads its output.
3. **Nodes with the interrupt flag (`2`), including every finish-class close.** The stop interrupt, the stop position in
   `0x10000`, `0x185c0`, `0x185c8` and the chunk-count decrement must come only after all earlier rendering, including host
   transfers into pinned memory, is complete. These waits must block until the batch is rendered: `glFinish`, context release, freeing
   texture or buffer storage (`0x6901d5f6`), releasing a pinned host buffer (`0x6903b13e`), every tile-to-host read before the
   converter runs (`0x6903c523`, `0x6903c820`, `0x6903c877`), the reaper's deletion close (`0x6901c9f8`), and the swap's stop (the CPU tile
   flip follows it).
4. **Nodes with the sync flag (`4`), alone or with the interrupt flag.** The owner bit and bit 31 may be written only after earlier rendering is in
   memory: occlusion reads bit 31 on the owner-bit clear alone (`0x6901bda2`), and `DrvSynchronize` (`0x2c794`) spins on the owner bit of its
   link-`7` node (`0x2c801`) before GDI or DirectDraw touches the surface by CPU (`DdLock` and 27 further call sites). A constant bit 31 of
   0 is accepted by the ICD; an early owner-bit clear on a sync node is not.
5. **Context dump.** The miniport spins on bit 31 of `0x10018` with no limit (`0x16177`) before writing the incoming context; the dump must
   hold the state as of the stop position, and the engine may then render its backlog later only if the saved state does not depend on it.
6. **Registers.** Bit 31 of `0x10018` and the `0x7fffffff` write-back, the `0x60000000` interrupt mask, the doorbell `0x10008` and
   the start word keep their meaning regardless of when pixels are drawn.
7. **No engine timeout assumption.** A slow batch is safe for the ICD, the miniport and the display driver: every wait is unbounded or
   repeats. The only side effects are a 2 s debug message per repeat in the miniport and CPU use in the ICD ladder (which falls
   back to a kernel sleep).

Not required by anything read: immediate rendering of plain nodes, a texture or pixel cache flush after a CPU write, a fence
instruction on the CPU side, or a minimum or maximum engine latency.

## Corrections to earlier pages

- [engine-readbacks.md](engine-readbacks.md#1-the-packet-nodes-first-dword): the miniport does poll an owner bit. `CoSetGrmPktHeader`
  (`0x16a82`; NT 4.0 `0x179e6`) spins on the next node of its own ring when it builds a node with no interrupt flag (`0x16b3e`; NT 4.0 `0x17318`).
  The condition is the same ring-node condition as the ICD's.
- [w2k-icd-vertex-stream.md](w2k-icd-vertex-stream.md#why-a-texture-bind-closes-a-node): the table node built by the miniport does not start with
  a flush marker; the marker ends the ICD's closing chain packet.
- The 2D-only claim that "CPU reads of the tiled screen all follow `DrvSynchronize`" in [the swap page](opengl-swap-points-formats-faces.md#cpu-reads-of-colour-and-depth) is
  confirmed for `DdLock` (NT 4.0); the other 26 call sites were counted, not read.

## Still unknown, and what would settle it

- **What the engine does at a link whose next node is not yet owned, and whether it notices one without a kick.** Route: no shipped software
  depends on more; the idle count `[dev+0xbd0]` and the start word's low byte are stored once and only copied into the start word, and neither PROM
  maps the engine ([restart page](miniport-restart-and-idle.md#still-unknown-and-what-would-settle-it)). A document on the engine's packet
  fetch would settle it.
- **What the sync flag and the flush marker do in hardware, and whether either flushes a cache.** Route: the same; only the ordering
  they are used for is known.
- **Whether `glDrawPixels` and `glTexImage` from application memory wait for the engine to read the buffer.** The one finish in the store routine
  (`0x6902152a`) depends on two local flags read only from control flow; the host-to-tile routine (`0x6903acd8`) has none by default. Route:
  trace the flags through `0x69021079`, and read every caller of `0x6903acd8` and `0x6903b4fc`.
- **Whether every host span reader and accumulation read reaches the three tile-to-host routines in Windows 2000.** Route: the callers of
  `0x6903c4ff` (pointer at `0x6903cdcc`) and `0x6903c863` (pointers at `0x69022795`, `0x69039b39`).
- **What the guard word `0x690f2868` is (NT 4.0 `0x690f3868`).** It selects texture-store behaviour at 11 sites and keeps two finishes
  off. Route: read the other nine sites.
- **The four `VideoPortLogError` sites and the unread close requests** (`0x69047bcd`, `0x69044380`, `0x6902084a`, `0x690208de`). Route: read each.
- **What the engine and display back end do during the mode-set table stores and during pool growth.** Route: the mode-set IOCTL's callers
  and whether the engine is stopped by then.
- **Whether the Windows 2000 display driver's call sites other than `DdLock` are GDI fall-backs, and which DDI hooks win32k guards with
  `DrvSynchronize`.** Route: read the 28 sites; the guard flags are in the display driver's PDEV set-up.
- **The NT 4.0 debug symbols** were not in the local copy of the packs; routine names come from the earlier pages' address map, and the
  NT 4.0 addresses above are by instruction-shape or by position, not by name.
