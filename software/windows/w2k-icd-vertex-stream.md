# The vertex stream the OpenGL driver writes, the code that writes it, and why it closes a node

What the run-time code generator in `sgcoicd.dll` 5.2.4 (Windows 2000 pack) produces, the bytes the driver stores per vertex and
per primitive, whether the engine has an indirect packet list the driver could use instead of storing through the pool
window, and what makes the driver end a node. Packet layouts are in [packet-set.md](../../devices/cobalt-graphics/packet-set.md)
and [draw-and-buffers.md](../../devices/cobalt-graphics/draw-and-buffers.md); the memory and views in
[the pool page](../../devices/cobalt-graphics/packet-pool-window.md); the waits in [the wait page](w2k-icd-packet-wait.md),
which also has the NT 4.0 to Windows 2000 [address map](w2k-icd-packet-wait.md#address-map). Grades as in
[AGENTS.md](../../AGENTS.md). Addresses are Windows 2000 (image base `0x69000000`) unless marked.

## Short answers

- **What is generated.** x86 routines for `glVertex2fv`, `glVertex3fv` and `glVertex4fv` (and the attribute-set and
  transform paths) that store engine packets through the packet write pointer. They are built on first use for each
  combination of state, put in a cache, and are in no module of the image. The routines were not read; only the
  generator's entry and its inputs were. Established for the mechanism, inferred for the shape of the generated code.
- **Bytes per vertex.** One header dword plus the payload the attribute mask names: 3 dwords (12 bytes) for an x, y vertex
  up to 14 dwords (56 bytes) with colour, normal, w, z and texture coordinate. A coloured, textured, z-and-w vertex is 11
  dwords, 44 bytes. Established for what the driver writes.
- **An indirect list.** The packet stream itself is a linked list of nodes in the pool, fetched by the engine. A
  hardware display list is the same nodes, recorded once and re-chained; it is off unless a registry value is set. No
  vertex-array or index fetch exists among the packets the driver emits, so vertices always go through the pool. Established for the
  driver; the engine's capabilities beyond the driver's use are unknown.
- **Why it closes.** A node closes when it is full, at finish-class and swap requests, and at each change of the bound texture, because the
  bind's table and descriptor load is a separate node chained between two of the driver's nodes. Established for the stores.

## The generator

**Lazy generators installed as dispatch entries. Established** (`__glCoPickOGVertexProcs@0x69030b8f`, read in full). When the
context's `useOG` byte (`gc+0x2d57f`, from `GLCOUSEOG`, default 1) is set, it stores three stub addresses into the context's OpenGL
dispatch table (the table at `gc+0x1558`, offsets `+0x208`, `+0x228` and `+0x248`, the slots for `glVertex2fv`, `glVertex3fv`
and `glVertex4fv`) and the same three into the calling thread's block (`fs:[0x18]` plus `0x930`, `0x950`, `0x970`). The first
stub (`0x69030c08`) takes the context from `fs:[0xbf0]`, calls the generator `0x69030c47` with the vertex size, stores the
returned routine into the dispatch slot and the thread-block slot, and calls it with the original argument. The other two stubs
are at `0x69031562` and `0x690315a1`; they were not read, and the vertex sizes 3 and 4 are by the pattern.

**State-keyed cache. Inferred** (`@0x69030c47`..`0x69030d68` read; the rest not). The generator hashes two state words
(`@0x69030e57` and `@0x6903126e`), reduces the hash by the table size at `gc+0x2e338`, and looks the result up (`@0x690916b9`). On a hit it returns the cached
routine. On a miss it builds the routine and caches it.

**An intermediate form, then x86. Inferred.** Builders at `0x690cd408`..`0x690cdb68` each take 20-byte records from a pool at
`gc+0x2b510` (an opcode and four operands); `GenerateSetAttribs@0x6904eb15` and `__glCoGenerateNoXformHandler@0x69048878` call them
with the packet headers as immediates (`0x06c6d081`, the light and material headers). A back end turns the records into machine
code. The back end was not read, so the byte-level template the generated code follows is not known from the image. The
NT 4.0 build has the same generators.

**Where the code lives. Established from the imports.** `sgcoicd.dll` imports no `VirtualAlloc`, `VirtualProtect` or
`FlushInstructionCache` (its allocator imports are `GlobalAlloc`, `malloc` and `calloc`), so the generated code sits in
ordinary heap memory and nothing flushes it.

**Not in the image.** The generated routines exist only in the process after the first call. Their addresses depend on the heap.

## What the driver stores

**Vertex packets. Established** (`__glCoSetVertexAttribsMask`, [draw-and-buffers.md](../../devices/cobalt-graphics/draw-and-buffers.md#vertex-packets),
read in full for NT 4.0; the Windows 2000 inline copies at `0x690422a7`..`0x69042384` agree). The header is port A
`0x18a33060` or port B `0x18c33060` plus the attribute mask in the instance bits; the payload follows in this order:

| Part | Dwords | Mask bit |
|---|---|---|
| header | 1 | |
| colour | 4 | `0x02` |
| normal | 3 | `0x04` |
| w | 1 | `0x10` (set when draw-flags bit 30 is clear) |
| x, y | 2 | |
| z | 1, port B only | |
| texture coordinate | 2 | `0x08` |

Port A is a two-component vertex that needs no z; port B carries z. Sizes: port A with no attributes 12 bytes; port A with
a texture coordinate 20; port B with w, `0x18c33070` and four dwords, 20; port B with colour, w and texture coordinate 11 dwords,
44 bytes; with colour, normal, w and texture coordinate 14 dwords, 56 bytes. The colour (RGB mode) and normal ride in the vertex
packet only with mask bit 0 set; otherwise each has a packet of its own, and a colour index always does.

**Per primitive. Established** ([primitive mode word](../../devices/cobalt-graphics/draw-and-buffers.md#primitive-mode-word)).
Each `glBegin` sends the mode packet `0x18002020` and one payload dword (8 bytes), unless the driver's remembered last mode word is
unchanged. Lines are type 1, line strips and loops 2, triangles 3, strips 4, fans, polygons and quads 5 (quads as fans of
four). Triangles are sent as three vertex packets each; a flat-shaded triangle sends the attribute packets once for the
provoking vertex and then position-only masks. The vertex packets are not framed by a count: the header count stays 3.
No packet the driver emits carries an index list.

**The write pattern. Established for the inline code, inferred for the generated code.** The inline routines store each dword at the
write pointer in the context (`gc+0x2e29c`), advance it by 4 and, after each vertex, compare it with the node's limit
(`gc+0x2e2a0`); past the limit they call the dispatcher with request 0 (`0x6901bb6f`). The limit is the node end minus `0x180` bytes, which
leaves room for the largest vertex packet, the chain packet and its padding. The driver does not close a node inside a primitive.
A generated routine does the same stores for the same packets (the headers are immediates in the generators); whether it
keeps the pointer in a register between stores was not read.

## Indirection the engine offers, and what the driver uses

| Mechanism | Offered by | Used by the driver |
|---|---|---|
| Linked nodes in the pool, followed by the engine through the link word and chain packet | every driver | all drawing |
| Recorded display lists, replayed by chaining a recorded node run | the OpenGL driver (`__glCoDlistToPackets`, `__glCoDlistExecutePackets`) | only when the context byte `gc+0x2d587` is set |
| Vertex arrays, index lists, a vertex fetch from system RAM | nothing found | no: arrays are read on the CPU and written as vertex packets |
| Host buffers read by the engine through table and descriptor entries | pixel transfers and textures | not for vertices |

**Hardware display lists are off by default. Established.** `gc+0x2d587` is set from the registry value `EnableDisplayLists`
under `HKLM\Software\Silicon Graphics\Control Panel\Graphics` (`@0x6901c1fb`..`0x6901c287`), read as 4 bytes into a local that is
zero when the key or value is absent. Whether any installer writes the value was not checked.

**Vertex arrays are host work. Established** for the 52 header values: none carries a base address, stride or count for
vertices, the vertex ports take their values inline, and `__glCoPickVertexArraysProc` selects host routines
([draw-and-buffers.md](../../devices/cobalt-graphics/draw-and-buffers.md)). Whether the engine could
fetch vertices through a host-buffer descriptor, and how, is unknown: nothing in the shipped software does it.

**Could the driver store vertices anywhere but the pool?** No: the engine fetches packets by position in the pool. The
driver only has the two views of the pool to write through ([pool page](../../devices/cobalt-graphics/packet-pool-window.md)).
Inferred (positions are pool-relative; no other packet source was found).

## What closes a node

By a scan of all 261 call and jump sites through the dispatcher pointer `gc+0x2e2c0`
([wait page](w2k-icd-packet-wait.md#the-wait-sites)), plus the bind dispatcher, which does its own close:

| Close | Request | Sites | Cause |
|---|---|---|---|
| overflow, write pointer past the limit | 0 | 234 | node full; after a vertex or a state packet |
| finish class (interrupt flag and sleep on the finish event) | 3 or `0xb` | 11 | `glFinish`, texture level creation and storage, host transfers |
| swap, clear and similar | 2 | 6 | job escapes: swap, clear, bind and unbind, pixel-transfer set-up |
| instruments | 4 | 3 | the occlusion closers |
| texture bind | its own close, request 0 | 1 routine (`0x6901e397`) | below |

The counts are sites whose request was read in the Windows 2000 file; seven were not. The causes in the third column are from
the NT 4.0 reading ([link word flags](../../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)).
A **flush marker** (`0x98804000`) is
also stored in the stream, inside a node, ahead of draw-mode changes (`@0x690423e6`: if the draw-mode word differs from the last
one sent, the marker and then `0x80003020`), ahead of descriptor writes ([packet-set.md](../../devices/cobalt-graphics/packet-set.md)), and as the first dword of a
close when the request has bit 3. It ends no node.

### Why a texture bind closes a node

**Established for the stores** (`coBindTexture` `@0x6901e0f9`..`0x6901e133`; `coCreateTexBindPkt@0x6901e20e` and the dispatcher
`@0x6901e397`, both read in full). The roles given to the record's `+0x10` and `+0x14` are inferred from those stores and from
`CoBuildUserTexTlbPacket`'s layout ([textures](../../devices/cobalt-graphics/textures.md)).

1. **The engine's table and descriptors are only reachable by packets.** The ICD touches no engine register
   ([engine page](../../devices/cobalt-graphics/graphics-engine.md)). A texture's translation-table entries and buffer descriptors
   are therefore loaded by a node of class 11 packets, which the miniport builds once per bind record when the ICD sends escape
   `0x57` and which the ICD then re-uses (`@0x6901e0f2` skips `coCreateTexBindPkt` when the context already holds a bind packet;
   inferred).
2. **That node is not part of the ICD's ring.** It is a miniport-built node, followed by a one-unit jump node the ICD owns
   (the record's `+0x14`). The ICD cannot append packets to either.
3. **So the ICD splices.** It closes its current ring node with a link whose next position is the table node (the record's
   `+0x10`), pads and publishes it as usual; advances the ring; waits for the jump node and the new ring node to be free
   ([wait page](w2k-icd-packet-wait.md#what-the-hot-loop-waits-for)); rewrites the jump node's chain payload and link word (next
   = the new ring node, length 1, owner set) and publishes that; and appends the record to a pending list at `gc+0x2d9d4`.
4. **Re-arming.** Once the engine has retired the jump node, the reaper (`@0x6901c916`) takes the record off the list and,
   in batches of up to ten, sends escape `0x59`; the miniport then rewrites the table node's link word with the owner and sync
   flags (link 5; [engine page](../../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)).
   When ten records are pending the dispatcher sets a flag (`gc+0x2d9e0`, bit 9) that makes the next
   `coCreateTexBindPkt` reap before it creates a record.

Every bind that reaches the dispatcher costs a node boundary and the two links around the table node. The dispatcher does not
compare the bind record with the table's contents. `coBindTexture` (`@0x6901dba1`..`0x6901e185`, read in part) looks the
texture's bind packet up for this context (`@0x6901e1bf`) and, when the bind record's current packet (`+0x60`) is the one found,
leaves without dispatching (`@0x6901dd34`..`0x6901dd3e`, `0x6901dd91`..`0x6901ddc9`). So a bind closes a node when the
bound texture changes, not on every call. Inferred (control flow of a routine read in part).

**Why a drain.** The link into the table node carries the sync flag, and the ICD's closing chain packet ends with a flush marker (`0x6901e425`); the table node the miniport builds has none ([completion points](../windows/icd-completion-points.md#the-flush-marker-and-the-sync-flag)). Software
expectation, read as: the engine finishes earlier work before running the table writes. The entries retarget pages that earlier
draws may still sample, so the contract the driver relies on is that a table or descriptor write applies to the draws after it
in stream order and not to those before. Inferred (the flags and marker are established; their meaning is not documented).

The number of binds per frame is the application's; the driver closes one node per bind and nothing else per bind.

## Still unknown, and what would settle it

- **The shape of the generated routines.** Not in the image. Route: the back end that turns the 20-byte records into x86
  (called from `0x690cd7cf`, `0x690cdb68` and their callers), or a copy of one generated routine from a running process.
- **Which of the three stubs is which size, and the hash inputs.** Route: read `0x69031562`, `0x690315a1` and `0x69030e57`,
  `0x6903126e`.
- **Everything `coBindTexture` does besides the dispatch** (multi-level and per-size descriptor slots, the other early exits).
  Route: read the routine in full; the NT 4.0 pages cover the descriptor loop.
- **What the engine does with the sync flag and the flush marker** (what the software uses each for is in [the completion points](icd-completion-points.md#the-flush-marker-and-the-sync-flag)), and whether a table write with the values already in
  place has any effect. Route: no shipped software depends on more.
- **Whether an installer sets `EnableDisplayLists`.** Route: the installers' registry tables in the driver packs.
- **Which packet or descriptor could make the engine fetch vertices from a host buffer.** Route: none in the shipped software;
  recorded as an open fact, not a gap.
