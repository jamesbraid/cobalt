# How the miniport restarts the engine, and what it expects at a link to an unowned node

The engine stops, the miniport's deferred routine runs, and the same routine immediately picks the next rendering node and starts the
engine again. This page decodes the two routines the stop handler's tail calls (`0x18094` and `0x15e36`), the timer and doorbell
that wake a quiet engine, the idle counters, and what the PROM contributes. It answers one question: what does the engine do at a
link whose target node is not yet owned, how often does it look again, and is there a timeout. Sources: `sgcomp.sys` of the 5.2.4
packs for Windows 2000 (addresses below unless marked) and NT 4.0, the April 1999 OEM build for one check, and PROM 1.0006 and 1.1005.
Grades as in [AGENTS.md](../../AGENTS.md). It extends [the completion points page](icd-completion-points.md#the-flush-view-and-the-owner-bit),
[the engine page](../../devices/cobalt-graphics/graphics-engine.md#register-window-at-0xc8000000-0x19000-bytes) and
[the escapes page](opengl-escapes.md).

Names: the vendor's field names (`pktIdleCount`, `inHwRNode`, `grmRN`, `currentQueue`, `chunkCount`, `savedPktOffset`, `idleCount`,
`serialOnRemove`, `nodeStatus`, `waitingEvents`) come from [the NT OpenGL ICD page](nt-opengl-icd.md); the other labels below
(`current node`, `idle flag`, `kick flag`) are mine and carry only what the code does with the field.

## Short answers

- **0x18094 picks what the engine runs next; 0x15e36 starts it.** `0x18094(dev)` returns a rendering node, or 0 for "nothing to run";
  `0x15e36(dev, node)` is the context switch (NT 4.0 `pCoContextSwitch`): it writes the dump request, the start word and the chain-register
  clear, and returns 0 if the node was withdrawn first. The stop handler's tail loops `0x18094` then `0x15e36` until a node starts or
  nothing is left (`0x17a4f`..`0x17a62`). Established (both routines read in full, Windows 2000; NT 4.0 `0x1886a` and `0x16610` match them).
- **The miniport also restarts the engine on a node whose next packet is not owned, a bounded number of times.** A stop that retired no
  node adds 1 to the node's `idleCount`; while it is below `IdleOnOpenGL` (default 20), `IdleOnGDI` (18, or `IdleOnGDIwithOGL`, 0, while
  an OpenGL context is active) or `IdleOnD3D` (20) the node is chosen again without testing its owner bit. Established for the code.
  What produces such a stop is the engine's side. The reading that needs the least from the hardware: the engine waits at the unowned link
  without limit (as the family's published patent engine does), the 10 ms tick's doorbell stops it, and the counters are
  then numbers of ticks, about 200 ms for OpenGL and 180 ms for GDI. Inferred.
- **How often does the engine look again, and is there a timeout? Unknown.** Nothing the miniport, the ICD or the PROM does depends on an
  interval, a count or a timeout of the engine's own. The idle count in the start word is the constant 2 in all three builds, stored
  once and only ever copied into the start word. Inferred contract every path tolerates: the engine does not advance past an unowned
  link, and it looks again at least when the start word is written and when the doorbell is written; whether it also looks
  continuously is unknown and not needed.
- **The doorbell `0x10008 = 0x400` asks the engine to stop and interrupt.** Every writer is guarded by "no interrupt-flagged node is
  outstanding" (`chunkCount` 0), the one situation in which nothing else would stop the engine, and the two that serve a queued drop or
  a suspended node depend on a stop interrupt arriving. Inferred. A 10 ms periodic tick writes it, so a context sitting on an unowned
  link yields within about 10 ms.
- **The PROM never touches the engine.** Neither image maps `0xc8000000`. Established as a scan ([section 7](#7-what-the-prom-shows)).
- **Flush marker and sync flag.** No new facts: only their ordering uses are known ([below](#the-flush-marker-and-the-sync-flag)).

## 1. The stop handler's tail

`0x17752` is the deferred routine for an engine stop. The routine at `0x17b3e` drains three event lists in this order and tags each item
with its list: kind 1 from `+0xccc` (retrace, handler `0x175d4`), kind 2 from `+0xcd8` (engine stop, `0x17752`), kind 3 from `+0xce4`
(timers, `0x17a6c`) (`0x17be8`..`0x17c8f`, dispatch `0x17b68`..`0x17b96`). After it has dealt with the node that was in hardware
(`inHwRNode`, `dev+0xe4`), it releases the lock and runs

```
17a4f  push dev ; call 0x18094        ; node = pick next
17a55  test eax, eax ; je exit        ; nothing to run: stop
17a59  push node ; push dev ; call 0x15e36
17a60  test al, al ; je 17a4f         ; load failed (node withdrawn): pick again
```

The timer event does the same (`0x17ae9`..`0x17afe`, loop exits when `0x15e36` returns non-zero). Two exits skip the loop: the handler
rewrites the start word with the same position and returns when the stop position lies inside the node's own context-switch pages
(`0x17951`..`0x17977`), and a stop with no node in hardware only runs the loop. Established.

## 2. `0x18094`: pick the next thing for the engine

Windows 2000 `0x18094`..`0x18357`, NT 4.0 `0x1886a`..`0x18b2d` (193 instructions each, text equal apart from one load that moved).
One caller-visible result: `eax` = the node to load, 0 for none. State kept in the adapter record:

| Field | Use here |
|---|---|
| `+0xdc` | spin lock, taken at the start and dropped before returning (`0x180aa`, `0x18160`) |
| `+0xc4` | queue 1: drops (work items for the resource-manager node), first in first out |
| `+0xcc` | queue 2: rendering nodes in round-robin order; links at node `+0x51c` |
| `+0xe0` | the node returned (current node) |
| `+0xe8` | last node chosen by the round-robin scan |
| `+0xf4` | `currentQueue`: 1 when a drop was chosen, 2 when a node was |
| `+0xfc` | idle flag: set when nothing could be chosen |
| `+0x100` | byte set to 1 by the serialised-queue routine `0x17534` (`0x175c6`) and cleared by the retrace handler `0x175d4` (`0x176cd`) after the tile flip (purpose inferred) |
| `+0x1179`, `+0x117c` | a byte set by the wait-on-completion timer's routine (`0x17ea9`) and the display driver's node (`gfxType` 2) that `+0x117c` was set to when that node was created (`0x14568`) |
| `+0x1190 + 4 * gfxType` | idle thresholds, from the registry ([section 5](#5-the-idle-counters)) |

Order of choice, as read:

1. **Held by a retrace job (`+0x100` is 1).** Clear the current and last-chosen nodes, set `currentQueue` 2 and the idle flag, return 0
   without arming the timer (`0x180b0` to `0x18352`).
2. **A drop is queued (`+0xc4` not empty).** Take the first entry. An entry with no request record is a plain node: free the entry
   (`0x18820`), the node becomes current, `currentQueue` 1. An entry with a request record goes to `0x18358`: a swap drop (type 4)
   whose flag bit 0 asks for retrace synchronisation is put on the serialised list (`+0xbc`) with node status bit 4 set and the scan
   goes on; any other request goes to the drop executor `0x1900b`, a jump table over request types 0 to 9 (`0x190bd`). Types 0 and 4
   return 1 ("needs the engine"), type 9 returns what its helper `0x18cf6` returns, and types 1, 2, 3, 5, 6, 7 and 8 run a helper on
   the CPU and return 0. On 1 the resource-manager node (`grmRN`, `+0xec`) takes the drop (`+0x5a0`), its `chunkCount` goes up, it
   becomes current and `currentQueue` is 1; on 0 the drop is completed at once (`0x190e6`) and the scan continues.
3. **No drop: scan queue 2.** Start at the kicked node if a kick named one whose flags bit 1 is clear and status bit 5 is clear,
   else after the last-chosen node. For each node whose status byte is 0 or `0x20`: if it has a drop pending, try `0x18024`/`0x18358`
   first; then, if its status is 0, look at the node at its `savedPktOffset` (`+0x108`): if that node's **owner bit is set**
   (`test byte [pool + position * 32], 1`, `0x18262`..`0x18270`), choose it, `currentQueue` 2.
4. **Second pass (`0x182b8`..`0x1830c`).** Scan the same ring from the last-chosen node for a node with status 0 whose
   `idleCount` (`+0x5ac`) is **below** the threshold for its `gfxType`; choose it **without testing the owner bit**.
5. **Nothing found (`0x18330`).** Clear current and last-chosen, `currentQueue` 2, idle flag 1, return 0, timer not re-armed.

When something was chosen (`0x1811e`): idle flag 0, node status bit 9 (`0x200`, "scheduled") set, and the idle timer re-armed with
`KeSetTimerEx` due 10 ms, period 10 ms (`0x18137`..`0x18151`: low part `0xfffe7960`, high part -1, which is -100,000 units of
100 ns; period argument `0xa`). Established.

So the **only** time the miniport starts a node whose next packet is not owned is step 4, and only while the node's `idleCount` is
under the threshold. Established for the code.

## 3. `0x15e36`: start the engine on a node

Windows 2000 `0x15e36`..`0x162a0`, NT 4.0 `0x16610` (339 instructions, identical text). Arguments `(dev, node)`; `edi` is the node
already in hardware. In order:

1. **Outgoing node.** If `inHwRNode` exists, is not of `gfxType` 4 and is not the incoming node, store its `cxswDumpOffset` (`+0x500`)
   to engine register `0x18800` (`0x15e8c`) and remember that a real switch is under way.
2. **Window packet.** Build the incoming node's window-parameter packet in its context-switch page (`0x16630` for an OpenGL node,
   `0x167a0` for a GDI node, `0x165c4` with no drawable). A restart of the node already in hardware, with the same window
   incarnation, skips this (`0x15eb7`..`0x15ec1`).
3. **Chain packet and links.** On a real switch, write the long chain packet `0x97000060` (`0x15fca`) with payload
   (resume position `<< 12`, 0, `currentTexId`), build the translation-table packets (`0x162a0`, whose first store is the flush marker `0x98804000`, `0x162ba`),
   and store the link words of the page (`(position << 9 | length) << 3 | 1`, `0x1611e`..`0x1615a`) so every miniport-built node is owned.
4. **Wait for the dump.** If a dump was requested: spin with no limit until bit 31 of `0x10018` reads 1, then write `0x7fffffff` there
   (`0x16172`..`0x1617b`).
5. **Under the lock** (`0x1618a`): call the withdrawal check `0x15d6e`. If node status bit 10 (`0x400`) is set, the check clears
   bits 10 and 9, clears `+0xe0`, wakes the waiters named by waiting bits `0x10`, `0x20` and `0x40` and returns 1; the
   routine then returns 0 and the tail loop picks again (`0x1619a`..`0x161aa`).
6. Otherwise: status bit 9 cleared and bit 8 (`0x100`, "in hardware") set; `inHwRNode` = node; current node = 0; if this is a restart
   (no switch) write 0 to `0x185c8` (`0x161e2`); **write the start word** `pktIdleCount | position << 12 | 0x800` to `0x10000`
   (`0x161fc` in the Windows 2000 build; `0x169d6` in the NT 4.0 build); store the poison `0xbabeface` in the node's `savedPktOffset` (`0x16202`); clear the adapter's pending byte
   (`+0x248`); clear node flag bit 2; if the node's waiting mask has bit 8, clear it and signal event `+0x584` (the wake of
   `WAIT_FOR_HARDWARE`).
7. After the lock: when the node is the resource-manager node, run the drop it carries (`0x18ac6` for type 0, which builds engine packets
   through `0x16b4a`; `0x18b82` for types 4 and 9, not read); if the helper returns 0 or the type is another, clear the word at `[node+0x11c]+0x20` and call `0x1720c`
   (not read). Return 1.

The April 1999 OEM build has the same recipe: `0x185c8` cleared at `0x165f3`, idle count from `+0x7ac`, `or 0x800`, store at `0x1660d`,
poison at `0x16613`. Established for those instructions, read in that build.

## 4. What each stop cause does in the handler

`0x17752` reads the cause from the event (`[event+0x10]`, the ISR's copy of `0x10018 & 0x60000000`, `0x17476`), the start word `0x10000`
(shifted right 12; `0x185c0` if that is 0), `0x185c0` and `0x185c8` (the retired node and serial), and, for an OpenGL node, `0x185d0`.

| Cause | Effects in the handler (Windows 2000 address) | Grade |
|---|---|---|
| any non-zero | wake the waiter named by waiting bit 4 (`0x178ee`..`0x178f3`, event `+0x56c`); when waiting bits `0x70` are set and `chunkCount` is 0, drop the node from `+0xe0`, set status bit 1, 2 or 3 and wake that waiter (`0x178fc`..`0x179a6`) | established |
| `0x40000000` | node status bit 5 (`0x20`) unless node flag bit 1; when `currentQueue` is 1, `chunkCount` minus 1 (`0x178a7`..`0x178b9`); wake waiting bit 8 (`0x179aa`..`0x179b4`) | established |
| `0x20000000` | nothing beyond the first row | established |
| stop while `grmRN` was in hardware | complete the drop (`0x190e6`), `chunkCount` minus 1, no waiter work (`0x1785f`..`0x1787f`) | established |

Chain registers: if `0x185c8 >> 12` (the retired node) is 0 the handler adds 1 to the node's `idleCount` and records no serial
(`0x17941`); otherwise it takes `serialOnRemove` from the 24-bit serial (bit 23 set: low 20 bits; else dword 3 of the retired node
in memory) and **zeroes** `idleCount` (`0x1784d`). The position test `0x15d10` returns 0 for a position inside the node's own
context-switch pages; the handler then rewrites the start word with the same position and leaves (`0x17951`..`0x17977`).

What this implies: **an interrupt-flagged node produces cause `0x40000000`** (the only cause that touches `chunkCount`, and the
display driver's queue mode counts one chunk per such node). **`0x20000000` is the other stop**, whose only visible effect is to wake
waiters; the code makes no difference between a doorbell stop and any other stop that is not the end of a flagged node. Which stop sets
which bit in hardware is not read from anything else. Inferred.

## 5. The idle counters

- `idleCount` (node `+0x5ac`): incremented by a stop that retired no node, zeroed by a stop that did, zeroed again by the drop completion
  (`0x1905d`..`0x19060`). A stop with no retired node is a stop **before the first user node finished since the miniport last
  cleared `0x185c8`**: after a switch-in the long chain packet leaves `0x185c8` at 0, and the miniport's own nodes carry only the
  short chain packet. The two events that can produce it are an engine that gives up at an unowned first link by itself, and a
  doorbell stop before any node has retired; the second needs nothing from the engine beyond the doorbell. Inferred.
- Thresholds: the adapter start-up registry read at `0x11389`..`0x1150e` (`RtlQueryRegistryValues`, direct values, no defaults supplied, so the
  initialised value stays): `IdleOnOpenGL` 20 into `+0x1194`, `IdleOnGDI` 18 into `+0x1198` and `+0x11a4`, `IdleOnGDIwithOGL` 0 into
  `+0x11a8`, `IdleOnD3D` 20 into `+0x119c`, `SchedulerMode` 0 into `+0x11b0`. Slot `+0x1198` (the GDI type's) takes `+0x11a8`
  while any OpenGL node is in queue 2 (`+0x11ac` counts them) and `+0x11a4` otherwise (`0x18457`..`0x1848a`). Established for the
  code; the default numbers are the initial values in the routine's frame (`0x11406`, `0x11441`, `0x1140f`, `0x11470`).
- The start word's low byte `pktIdleCount` is stored once, `2`, by `CoInitHw` (Windows 2000 `0x1695b`; NT 4.0 `0x17135`; April 1999
  `0x16eb0`, field `+0x7ac`). It is read at only one place per build, to form the start word (`0x161e8`, `0x17951`; NT 4.0
  `0x169c3`, `0x18129`), and written nowhere else, registry or not. The idle word `0xfffff040` that `CoInitHw` also writes to `0x10000`
  (`0x169b3`; April 1999 `0x16f06`) has position `0xfffff`, bit 6 set and bit 11 clear. Established for the stores; what 2
  counts, and what bit 6 of the idle word means, unknown.

## 6. The ten-millisecond tick and the doorbell

`CobaltInitialize` starts three timers (`0x116f1`..`0x1172f`): round robin (`+0xf58`, DPC `0x17cd6`), wait on completion (`+0xf80`, DPC
`0x17ded`) and idle (`+0xfa8`, DPC `0x17f1a`). The idle timer fires after 2 s at attach and every 10 ms (`0xfeced300` is -20,000,000 units of
100 ns), and `0x18094` restarts its phase each time it chooses something. Each DPC runs a routine at device interrupt level that queues a
timer item and the deferred routine, with the value 1 (round robin, `0x17d78`), 2 (wait on completion, `0x17e86`) or 4 (idle, `0x17fb3`) in the
item's `+0x10`; an idle item is not queued twice (`0x17f9d`). `0x17a6c` acts on 2 and 4 only: value 1 falls through to the exit
(`0x17a79`..`0x17a82`), so the round-robin timer does nothing in this routine. Value 2 first clears bit 6 (`0x40`) of the status of every
node in queues 2 and 3 (`0x17a9b`..`0x17ad2`), then both end the same way (`0x17ad5`):

- **Idle flag set** (nothing was chosen last time): drop the lock and run the pick-and-start loop. This is how a node whose first link
  became owned after the engine went quiet gets started, at most about 10 ms later.
- **Otherwise**, when `currentQueue` is 2, a node is in hardware and its `chunkCount` is 0: write `0x10008 = 0x400` (`0x17b1c`..`0x17b22`).

The other two doorbell writers (the engine's; the display block's `0x10008` is a different register at `0xd0000000`):

| Site | Condition | Purpose in the code |
|---|---|---|
| `0x1891c` (drop queueing, `0x188c4`..) | node flag bit 1 set (immediate drop), `currentQueue` 2, node in hardware, `chunkCount` 0 | the drop can only run after the engine has stopped; afterwards, if the idle flag is set, an idle event is queued (`0x18956`..`0x18962`) |
| `0x18642` (`CoSuspendRNode` `0x185c6`) | node is scheduled or in hardware (status byte 1 non-zero), `chunkCount` not above 0 (signed `jg` at 0x185fe), no wake bit yet | the waiter (wait bits `0x10`, `0x20`, `0x40`) is released only by a stop with a non-zero cause (`0x178fc`) |

The writers at `0x17b22` and `0x1891c` need `chunkCount` exactly 0; `0x18642` needs it not above 0. Each guard means no interrupt-flagged
node would stop the engine on its own, and the second and third need a stop interrupt with a non-zero cause to follow. That is the basis
of "the doorbell asks the engine to stop and interrupt"; it is inferred, because no document names the register and a "look at the link
again" reading also satisfies the guards.

`0x1b53c` also writes `0x10008`, but with a computed window value, so it is not a doorbell write.

## 7. What the PROM shows

`1.0006@0xf03370` (1.1005 `0x11031b0`) is the I/O mapper the start-up code calls with one physical base and a page count. The platform
bases it maps in order are `0xf0000000`, `0xf4000000`, `0xfc800000`, `0xfd800000`, `0xf8000000` to `0xfb000000`, `0xfe000000`, `0xff01c000`,
`0xd0000000` (the display block), `0xfc000000`, `0xfd000000`, `0xff004000`, `0xff018000`, then `0xc2000000`, `0xc4000000`, `0xc6000000`,
`0xca000000`, `0xfee00000`, `0xfff80000`, `0xff000000` (`1.0006@0xf03987`..`0xf03cac`, `1.1005@0x1103737`..`0x1103a0c`;
`0xc2`..`0xca` at `1.0006@0xf03bb5`..`0xf03c1e`, `1.1005@0x1103922`..`0x1103989`). **`0xc8000000`, the engine window, is not in it.** A byte
search of the unpacked main modules, data modules, copied block and the self-test module of both images finds no `0xc8000000`
immediate in any code (its 22 byte hits are in the second data module, among tables of small numbers, and one misaligned pointer in the
copied block; none was read in full), no `0x19000`
window size, and no engine header such as `0x98804000`, `0x97000040` or `0x932ac040`. So the firmware contributes nothing about the idle
count, the start word, the doorbell or the link protocol. Established as a scan; a firmware path that reaches the engine through an
address built at run time was not excluded.

## The flush marker and the sync flag

The marker is the header-only packet `0x98804000` ([packet-set](../../devices/cobalt-graphics/packet-set.md): register `0x18620`, no
payload). Its uses are the ones in [the completion points page](icd-completion-points.md) and nothing in
the miniport (`0x162ba`, `0x16bef`, `0x16ef8`, `0x171bf`), the PROM or the stop path reads or tests it. The sync flag is link bit 2 and is
written by the ICD (request 4), by the display driver (link `7`) and by escape `0x59`; the stop handler never inspects it and no
register reports it. Hardware meaning of both: unknown. The reading that fits every use is "all earlier writes of the stream are
in memory before the engine goes on" for the marker and "before this node's owner bit and bit 31 are written" for the sync flag
(inferred; this page adds no use to the list).

## Findings

| Finding | Rating |
|---|---|
| `0x18094` chooses the next node or drop; `0x15e36` is the context switch; the tail loops them | established |
| A node whose next packet is not owned is started only while its `idleCount` is under `IdleOnOpenGL` 20, `IdleOnGDI` 18 (0 with an OpenGL context active) or `IdleOnD3D` 20 | established (code and initial values) |
| The engine does not advance past an unowned link | inferred (the miniport owner test at `savedPktOffset`, the doorbell guards) |
| The engine stops by itself, with an interrupt, at an unowned link | unknown: the counters work if it does and if it does not (the tick's doorbell makes the stops) |
| The `IdleOn*` thresholds count 10 ms ticks (about 200, 180 and 200 ms) | inferred, on the reading that the engine waits without limit |
| The engine re-checks an unowned link: at the start-word write and at the doorbell write | inferred |
| The engine re-checks at an interval of its own, or gives up after a number of polls | unknown; the idle count 2 might be that number |
| The miniport re-evaluates every 10 ms (idle tick), on every stop, on a kick, and when a drop is queued with the idle flag set | established |
| The doorbell stops the engine at its next opportunity and raises an interrupt with a non-zero cause | inferred |
| Cause `0x40000000` is the end of an interrupt-flagged node; `0x20000000` is every other stop | inferred |
| The PROM never maps or writes the engine window | established (scan) |
| What the flush marker and the sync flag do in hardware | unknown |

## What the engine must do to match

1. At a link whose target's owner bit is clear: do not advance, do not write memory, keep `0x10000` readable as that node's position.
   Waiting there without limit is enough (it is also what the family's published patent describes: the engine polls the ready bit
   until it is true, with no period, count or give-up rule, col. 8, ll. 27-33 of US 6,075,546; context, not Cobalt).
2. Re-examine that bit **at least** when `0x10000` is written with bit 11 set and when `0x10008` is written with `0x400`. Looking more often
   (at the flush-view store, or every tick) is also safe: the miniport has a slower path for every case.
3. Doorbell: stop at the next node boundary or at once if idle at an unowned link, record the position in `0x10000`, and raise the stop
   interrupt (`0x10018` non-zero, interrupt mask `0x60000000`) with cause `0x20000000`, or `0x40000000` if the engine has no way to tell:
   the handler accepts both and differs only in the chunk decrement, which only matters while a drop is the current queue entry.
4. A node flagged for interrupt: after its chain packet has written `0x185c0` and `0x185c8`, clear the owner bit, stop and raise cause
   `0x40000000` exactly once.
5. Keep `0x185c8` at 0 after a start until a chain packet runs; the miniport counts idle stops by it.
6. Dump request: a write to `0x18800` must make bit 31 of `0x10018` read 1 whether the engine is running, polling or stopped; the
   bit is not an interrupt source (the mask is `0x60000000`).
7. Do not time out and do not raise an error on an unowned link; the miniport has no engine timeout (every wait is unbounded or repeats).

## Still unknown, and what would settle it

- **The interval or count at which the engine re-checks, and its timeout.** No shipped file reads `pktIdleCount` back. Route: a document
  on the engine's packet fetch, or a hardware trace of how long `0x10000` takes to change after a node becomes owned (read-only, and
  last resort).
- **What 2 counts in the start word's low byte, and what bit 6 of the idle word `0xfffff040` is.** Route: the same document.
- **Which cause bit a doorbell stop and an idle stop raise.** Route: the same; the software accepts both.
- **Whether the engine stops with an interrupt at an unowned link by itself**, or only on the doorbell. Route: a trace of `0x10018` while a
  context is idle.
- **What the flush marker and the sync flag do inside the pipeline.** Route: the same document.
- **What the round-robin timer is for** (its event is ignored by `0x17a6c`), and the exact use of `+0x100` and the `+0x1179` byte. Not needed
  for the engine; the labels here are descriptive. Route: read `0x17534`, `0x17e5a` and the `KeSetTimer` site `0x187a2` in full.
- **The April 1999 and NT 4.0 stop handlers were matched by body, not re-read in every branch** (NT 4.0 `0x17f2c`: 231 against 294
  instructions with a different prologue). Route: the same read at those addresses.
