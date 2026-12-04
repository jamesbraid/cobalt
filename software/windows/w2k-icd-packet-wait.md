# How the Windows 2000 OpenGL driver waits for the engine

What the busy-wait in `sgcoicd.dll` 5.2.4 (Windows 2000 pack) waits for, where its four wait sites are, what completion
signals the driver and miniport have besides polling, and whether the driver assumes any engine latency. The commands and
node layout are in [the engine page](../../devices/cobalt-graphics/graphics-engine.md#how-the-opengl-driver-builds-and-submits-packets-sgcoicddll-524);
the memory the nodes live in is in [the pool page](../../devices/cobalt-graphics/packet-pool-window.md). Grades as in
[AGENTS.md](../../AGENTS.md). Addresses are the Windows 2000 file's (image base `0x69000000`) unless marked.

## Short answers

- **What the hot loop waits for.** Bit 0 of dword 0 of one packet node, the owner bit, to read clear. The node is either the
  next node of the context's four-node ring (it must be retired before the driver writes into it again) or the jump node of a
  texture bind. It is a wait for one node to retire, not for the end of a walk. Established.
- **The second site, `0x6901bccf`.** A bare spin on the node the driver has just closed, with no back-off and no kernel
  call. No call site in the driver reaches it: it needs a close request whose low bits are `01`, and none sends one.
  Established for the code and the call-site scan; "never executed" is inferred (seven sites could not be resolved).
- **A completion interrupt or event.** The engine raises a stop interrupt and the miniport turns it into events. The driver
  waits on an event only for `Finish`-class closes, and, after a long busy-wait, to wait for the miniport to **load** a node
  onto the engine. It never waits on an event for a node to retire. Established for the driver.
- **Minimum engine latency.** None assumed. The first poll comes before any delay, and the loops end on the first read that
  shows the bit clear. It is legal for the engine to retire a node before the driver ever polls it, if the engine has finished
  reading the node. Established for the driver; the engine's own rules are inferred.

## Address map

The Windows 2000 file has no symbols. Each row was matched to the NT 4.0 5.2.4 routine of the same body by instruction
sequence (immediates and branch targets ignored); the NT 4.0 name is the vendor's, from the debug symbols (`.dbg` and `.pdb`) shipped beside the NT 4.0 driver; see [nt-opengl-icd.md](nt-opengl-icd.md).

| Routine | NT 4.0 | Windows 2000 |
|---|---|---|
| `CoWaitForPacket` | `0x6901b50c` | `0x6901c6b0` |
| `DispatchCurrentPkt` | `0x6901a83a` | `0x6901bb6f` |
| `InitCoPktBuffer` | `0x690186f2` | `0x69019cf0` |
| `waitForPacket` (display-list path; the NT 4.0 address is its escape step) | `0x690614c2` | `0x69061604` (escape step `0x69061644`) |
| `ClosePacket` | `0x69062118` | `0x69062299` |
| `__glCoIcdFinish` | `0x6901852c` | `0x69019b2c` |
| `coCreateTexBindPkt` | `0x6901d422` | `0x6901e20e` |
| texture bind dispatcher (`coDispatchTexBindPkt` by position and use) | `0x6901d5df` | `0x6901e397` |
| bind-record reaper | `0x6901b7a8` | `0x6901c916` |
| `GenerateSetAttribs` | `0x6904e980` | `0x6904eb15` |
| `__glCoGenerateNoXformHandler` | `0x690486e2` | `0x69048878` |
| `__glCoPickOGVertexProcs` | `0x69030568` | `0x69030b8f` |

The escape wrapper `__glCoExtEscape` is `0x69019924`. The dispatcher is called through a function pointer in the context
(`gc+0x2e2c0`, set to `0x6901bb6f` at `0x6901ba9a`; a discard mode sets it to `0x6901c680`, which only resets the write
pointer). Established.

**Correction to the engine page.** It names `0x6901d5e5` (NT 4.0) "the display-list close". That address is inside the texture bind
dispatcher above, whose only caller is the bind routine that also calls `coCreateTexBindPkt`
(Windows 2000 `0x6901e12b`, NT 4.0 `0x6901d2e0`). It is not a display-list routine. The display-list compiler's close is
`ClosePacket`.

## The wait sites

All of them test bit 0 of the node's first dword through the node view and end on nothing else. Established (each routine
read in full).

| Site | In | Waits on | Back-off | Kernel fallback |
|---|---|---|---|---|
| `0x6901c6c1` first read, `0x6901c734` polls | `CoWaitForPacket`, called by the texture bind dispatcher only (`0x6901e4e1`, `0x6901e57b`) | the node passed in `edx` | ladder, table `0x690f28a8` | escape `0x62` then event |
| `0x6901bd0f`..`0x6901bd8e` | `DispatchCurrentPkt`, after the ring has advanced | the ring node that is now current | ladder, table `0x690f27c0` (same 18 values) | escape `0x62` then event |
| `0x6901bccf` | `DispatchCurrentPkt`, before the kick | the node just closed | none | none |
| `0x69061610`..`0x69061689` | `waitForPacket`, called from `ClosePacket` and two display-list routines (`0x690339f3`, `0x69033f4f`) | the node in `edx` | ladder, table `0x690f3bec` (same 18 values) | escape `0x62` then event |
| `0x690629ab`..`0x69062a2d` | a second display-list wait (`0x6906299f`) | the node in `edx` | ladder, table `0x690f3bec` | escape `0x62` then event |

**The ladder. Established** (`@0x6901c6b0`..`0x6901c73d`). The table has 18 trip counts: 8 five times, 16 four times, 32
three times, 64 twice, then 128, 256, 512 and 1024. After each delay the loop polls again (a 1-byte load, `test byte [node], 1`) and
moves to the next count. A trip is six instructions (`mov`, `dec`, `test`, two branches and a compare) and a count `N` is
`N + 1` trips; one full pass of the first 17 steps and the last is 2,248 trips, about 13,500 instructions. At the
last step, unless the context flag `gc+0x2e494` bit 1 is set, the loop asks the kernel and starts again from the first count; with the
flag set it stays at 1024 and polls forever. The flag comes from the environment variable `GLCOBUSYWAITFORPACKET` read as a
positive integer (`@0x6901c1e0`..`0x6901c1f4`).

**The kernel step. Established.** It reads the awaited node's serial (dword 3), compares it with the last serial it asked about
(all ones at the start), and if different sends escape `0x62` (`WAIT_FOR_HARDWARE`, input `0x18` bytes with the serial at `+0x14`,
output 4 bytes `goToSleep`). On a non-zero answer it calls `WaitForSingleObject` on the event at `gc+0x2e324`
(`ctxLoadObj`) with no timeout. The miniport signals that event when it next **loads that node onto the engine**, not when the
engine finishes it ([escapes](opengl-escapes.md#what-wait_for_hardware-really-waits-for)). `CoWaitForPacket` keeps the serial across
passes, so it asks once per distinct serial; the sibling loops reset it to all ones at each ladder reload (inside
`DispatchCurrentPkt` `@0x6901bd1e`).

**The bare spin. Established.** `@0x6901bcc7`..`0x6901bcd2` loads the current node pointer once and then re-reads the byte until
it is clear. It runs only when request bit 0 is set and the low two request bits are not both set (the request `3` and `0xb`
cases sleep on the finish event instead). The close requests in the driver are, by a scan of all 261 call and jump sites
through `gc+0x2e2c0` (the value in `edx` read from the instructions before each): 234 are `0`, 11 are `3` or `0xb` (finish
class), 9 are `2` or `4`, and 7 could not be read. None of the 254 that could is `1`, `5`, `9` or `0xd`. The context word `gc+0x2e2c8` that could add bits is
written by no routine ([link word flags](../../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)).
The same site exists in the NT 4.0 build (`@0x6901a99a`), which the engine page's "all three loops" list omitted.

## What the hot loop waits for

**A ring node, once per texture bind. Established.** The bind dispatcher (read in full; [vertex stream](w2k-icd-vertex-stream.md#why-a-texture-bind-closes-a-node))
calls `CoWaitForPacket` at two places, and each is guarded by a plain test of the owner bit, so the call is made only when the
bit is still set:

- `0x6901e4e1`: before it rewrites its **jump node** (the record's `+0x14`), once the closed ring node has been linked to the
  bind's table node. The jump node is still owned only if the same bind record was dispatched earlier and the engine has
  not retired it.
- `0x6901e57b`: for the **new current ring node**, after the ring has advanced one step. This is the one that spins in practice.

Each context has a ring of four nodes of `0x4000` bytes (defaults of `GLCOSIMPKTCOUNT` and `GLCOSIMPKTSIZE`), allocated as one block
([pool page](../../devices/cobalt-graphics/packet-pool-window.md#the-two-views-the-opengl-driver-gets)). Every close
advances to the next node and must find it free, so the driver can be at most three closed nodes ahead of the engine, and each
texture bind closes one. The hot wait is therefore a throttle at node granularity: four poll addresses, the first dword of each
node, for as long as one context runs. The nodes of one context sit `0x4000` bytes apart in the pool.

**Per batch, not end of walk.** The owner bit is per node. A node ends at a texture bind, at a finish-class or swap
request, or when the write pointer passes the node's limit (end minus `0x180`).

## Completion signals other than polling

**The engine's stop interrupt. Inferred for the engine; Established for what the miniport does with it.** Engine interrupt
pin 25: the handler (`sgcomp.sys@0x17420`..`0x17442`) reads `0x10018`, clears it, and queues a deferred routine
(`@0x177b4`..`0x177f8` reads `0x10000`, `0x185c0`, `0x185c8`, `0x185d0`) that wakes the events of the node's wait mask. Only nodes whose
link word carries the interrupt flag (value 2 of the request bits) stop the engine and raise it
([link word flags](../../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)). An
ordinary close, request 0, does not. The Windows 2000 routine addresses are matched to the NT 4.0 ones by body, not read line by line.

**The doorbell `0x10008`. Established.** Written `0x400` from three miniport routines (`sgcomp.sys@0x17b22`, `@0x18642`,
`@0x1891c`). The ICD has no access to it.

**Events in the ICD. Established.**

- `WaitForSingleObject` is called at `0x69019b57` (after escape `0x4c`, `Finish`, on `gc+0x2e320`, the `waitobj` event) and at
  `0x6901bd76`, `0x6901c727`, `0x69061674`, `0x69062a15` (the kernel step above, on `gc+0x2e324`).
- `Finish` follows every close made with request `3` or `0xb`: it sends escape `0x4c` and sleeps if the miniport answers 1.
  So the interrupt path is the completion signal for `glFinish`-class work: texture level creation and storage, host
  transfers and `glFinish` itself. The reaper at `0x6901c916` also sends a request-3 close once when it finds a flagged bind
  record that has not retired.
- The back-pressure rule of the escape wrapper (a `FINISH` after more than `CO_GL_DROPLIMIT` swap, clear and unbind
  escapes, default 10) is read in the NT 4.0 build ([the command path](nt-opengl-icd.md#command-dma-in-one-place)); the Windows
  2000 wrapper was not re-read.

No loop waits on an event for a node to retire, and nothing in the driver sleeps on the stop interrupt except `Finish`.

## Latency and instant completion

**The driver assumes no minimum latency. Established** (`CoWaitForPacket`, `DispatchCurrentPkt`). `CoWaitForPacket` reads dword
0 and returns if bit 0 is clear before it enters the ladder; the callers do not call it at all when the guarded test shows the bit
clear; `DispatchCurrentPkt`'s wait on the next node tests first and leaves. No timer, no count of polls and no
elapsed-time check decides anything: the only timeouts are the 18-step ladder, after which the kernel step runs, and the
`Sleep(1)` retry loop of the escape wrapper when `ExtEscape` fails (`@0x69019a36`).

**Instant completion is legal if three things hold. Inferred** (the driver's side is established, the engine's is not
documented):

1. The engine has started: the miniport wrote the start word (`0x10000`) for a node of that context, and has not stopped it at an
   interrupt-flagged node. The ICD chains ordinary nodes without a kick and expects a running engine to pick them up.
2. The engine has finished reading the node's data before it clears bit 0. The ICD reuses a node, including its data bytes, the
   moment it sees the bit clear.
3. The bookkeeping the miniport reads at a stop stays consistent: for an interrupt-flagged node, the chain registers
   (`0x185c0`, `0x185c8`) and the stop cause; for a tagged node (occlusion), bit 31 of dword 0 in the same write that clears bit 0
   ([engine read-backs](engine-readbacks.md#1-the-packet-nodes-first-dword)).

If an engine retires a node the driver has linked but the miniport never started, the owner bit is cleared although the
hardware would not have: the driver tolerates that, since a clear bit is the only thing it tests.

## Driver knobs that bound how far the CPU runs ahead

Read at context creation (`@0x69019761`..`0x69019803`): `GLCOSIMPKTCOUNT` (nodes, default 4) and `GLCOSIMPKTSIZE` (bytes per node,
default `0x4000`, rounded up to a multiple of 32). The pool allocation is count times size, limited by the miniport to 24
pools of at most 16 MiB each. The driver does not need four; the number is a default. Established.

What else the software depends on besides the ring node (finish and stop paths, swap, read-back, texture memory, pool growth, timeouts) is in [the completion points](icd-completion-points.md).

## Still unknown, and what would settle it

- **What starts the engine for ordinary nodes.** The ICD kicks only after a node that asked for an interrupt; the engine
  is expected to keep walking nodes handed over later. Whether the hardware notices a new owner bit by re-polling (the start
  word's idle count is 2), by a flush-view store, or only at a kick is not known. Route: no shipped software or document
  depends on more; the driver's wait walks until it finds a clear bit and polls again.
- **Which routines call the miniport's scheduler timers that start an unkicked node,** and their periods. Route: the timer routines
  in `sgcomp.sys` (`CoProcessTimeoutEvent` and the registry-driven idle values).
- **The seven call sites whose request was not read:** `0x69047895` and `0x69047bcd` (they OR a context word into the request)
  and `0x6902041c`, `0x69020513`, `0x6902084a`, `0x690208de`, `0x69044380` (the value comes from an earlier push). Route: read each.
- **The routine at `0x6906299f`** was identified by its ladder and escape only; its callers were not traced.
