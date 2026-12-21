# The occlusion query: the instruments extension in the OpenGL driver

How `sgcoicd.dll` 5.2.4 turns the `GL_SGIX_instruments` and `GL_SGIX_depth_pass_instrument` calls into packets and node flags,
what it reads back and when, and what an engine has to do for the answers to come out right. It completes the occlusion
paragraphs of [the read-backs page](engine-readbacks.md#1-the-packet-nodes-first-dword) and
[the completion points](icd-completion-points.md), and corrects one sentence of the first.

Ratings follow [AGENTS.md](../../AGENTS.md): established, observed, software expectation, inferred, approximation, unknown. **Established**: read in the disassembly. **Inferred**: a
reasoned reading, with the reasoning. **Unknown**: nothing shipped or published decides it. Addresses are the NT 4.0 5.2.4
build's unless marked `w2k` (Windows 2000 5.2.4); image base `0x69000000`. The two builds' routines have the same bodies
(instruction by instruction, with the offsets and call targets shifted). The extension itself is described by SGI's programming
guide ("OpenGL on Silicon Graphics Systems", 007-2392-003, the instruments section); the depth-pass instrument has no published
specification in the library held, so what it measures comes only from the driver.

## Short answers

| Question | Answer | Grade |
|---|---|---|
| Which entry points | The six `GL_SGIX_instruments` functions, with `glEnable(0x8310)` (`GL_DEPTH_PASS_INSTRUMENT_SGIX`) choosing the instrument. No `HP_occlusion_test`, no `NV_occlusion_query`, no other occlusion name or enum | established |
| What close request 4 sends | A node closed with link flags `5` (owner and sync): no interrupt flag, no flush marker, no wait. The node holds whatever was written since the last close, plus (Stop only) the depth word that turns the counting off | established |
| What the engine counts | One bit. The ICD reads bit 31 of the node's first dword and turns it into 0 or 1; no counter, no register, no pixel count is ever read | established (driver), inferred (engine) |
| When it writes bit 31 | In the same write that clears the owner bit of a node closed with the sync flag, after the node's drawing is complete | inferred |
| The tag byte at `[record+0x20]` (`w2k 0x6901bda8`) | Set by Stop and Read before they dispatch; non-zero means "this node's bit 31 is owed to the oldest unfilled instrument entry". Read when the ring comes round to the node again | established |
| What `0x690439c9` (`w2k`; NT 4.0 `0x690437e6`) does | Reads node dword 0, stores 1 or 0 from bit 31 into the instrument buffer, advances the retire position, clears the tag | established |

## 1. The entry points

The extension string of the hardware context, identical in both builds, holds `GL_SGIX_depth_pass_instrument` and
`GL_SGIX_instruments` and no other occlusion or query name. The name table at `0x690f3218`..`0x690f3244` lists
`glGetInstrumentsSGIX`, `glInstrumentsBufferSGIX`, `glPollInstrumentsSGIX`, `glReadInstrumentsSGIX`, `glStartInstrumentsSGIX` and
`glStopInstrumentsSGIX`; each has a three-instruction thunk (`0x69074d4c`..) that jumps through a slot of the context's dispatch table
at `+0x63c`..`+0x650`. No `Occlusion` or `HP_` name exists in the strings of either build, and the only `Query` strings are the pbuffer calls of WGL and a registry call. The
code holds no immediate `0x8165` or `0x8166` (`GL_OCCLUSION_TEST_HP`, `GL_OCCLUSION_TEST_RESULT_HP`). Established for the strings and enum, inferred for "no other route".

| Entry | Slot | NT 4.0 | `w2k` | Does |
|---|---:|---|---|---|
| `glGetInstrumentsSGIX` | `+0x63c` | `0x69043798` | `0x6904397b` | returns the number of integers retired since the last call, or -1 on overflow |
| `glInstrumentsBufferSGIX` | `+0x640` | `0x6904342e` | `0x69043614` | sets the buffer pointer and size in integers, clears every ring record's tag, clears the run state, the four buffer positions, the entries-requested count and the overflow flag |
| `glPollInstrumentsSGIX` | `+0x644` | `0x6904371a` | `0x690438fe` | returns 1 and the marker of the next retired entry; with none retired, sends a node (below) and returns 0; -1 after overflow |
| `glReadInstrumentsSGIX` | `+0x648` | `0x6904366a` | `0x6904384f` | tags and dispatches the node, appends an entry; counting continues |
| `glStartInstrumentsSGIX` | `+0x64c` | `0x690434e2` | `0x690436c7` | switches the occlusion bits on |
| `glStopInstrumentsSGIX` | `+0x650` | `0x6904353c` | `0x69043721` | switches them off, tags and dispatches the node, appends an entry |

All six return `GL_INVALID_OPERATION` (`0x502`) inside `glBegin`/`glEnd` (`[gc+0x2448] == 1`); that check was read in each.
Buffer never tests the enable bit and also refuses a negative size with `0x501`. Whether Poll and Get test the enable bit is
not checked: their bodies past the begin/end check were not read. `glGet` of `0x8181`
(`GL_INSTRUMENT_MEASUREMENTS_SGIX`) returns `[gc+0x2a94]`, the count of entries requested (Stop and Read each add one, even on
overflow; `0x690a0f01`..`0x690a0f73`, the surrounding switch not re-read).

**Enable.** `glEnable(0x8310)` sets bit 26 (`0x4000000`) of the enable word at `gc+0x1c4c` and marks state dirty (`0x6902bbcc`..`0x6902bbf7`
inside the enable switch at `0x6902b31a`; `w2k` `0x6902b976`, set at `0x6902c234`). Start, Stop and Read test that bit and return
silently, with no error and no write, when it is clear. Established (the disable switch was not read; clearing is inferred).

**Display lists.** The compile table maps Read, Start and Stop to list items `0xdb`, `0xdc`, `0xdd` (`0x690acd98`, `0x690acdd8`,
`0x690ace0c`), and the replay routines (`0x690a743c`, `0x690a7452`, `0x690a7466`) call dispatch slots `+0x648`, `+0x64c`, `+0x650`.
Get, Poll and Buffer map to the same routines in the immediate and the compile table, so they run at once and are not listed.
Established.

## 2. The state machine and the packets

The context keeps the run state at `gc+0x2e1c4`: 0 stopped, 1 during the first depth update of Start, 2 running.
Buffer positions, in integers: write `gc+0x2e1c8`, retire `+0x2e1cc`, poll `+0x2e1d0`, get `+0x2e1d4`; overflow flag byte `+0x2e1d8`;
buffer base and size `gc+0x2a8c`, `+0x2a90`; entries requested `+0x2a94`. Established.

**The depth word.** `0x6902ce58` (`w2k` `0x6902d4ab`; read in full) writes packet `0x936ae020` with the depth function in 31:29 and, by
the run state, bits 28:27: state 1 gives `11` (initialise and enable), state 2 gives `01`, state 0 gives `00`. It is called for the
first write by Start (state 1, then state set to 2), for the last by Stop (state set to 0 first), and again by the depth-state
setters (`0x690191c5`, `0x69028ccb`, `0x6902ac3b`) and after a clear (`0x6902d51e`, `0x690473a8`). The clears themselves send
`0xe0000000` (function always, bits 28:27 zero; `0x6902d34d`, `0x69046fb7`), so a clear in the middle of a measurement switches
counting off and the next update switches it on again with `01`, never `11`. Established.

**Stop** (`0x6904353c`): error if in begin/end or no buffer; return if the instrument is not enabled; `0x502` if state is 0; set state
0 and write the depth word `00`; set the tag byte at `[[gc+0x2e298]+0x20]` to 1; dispatch the open node with request 4; then
append the four-integer entry `{0x8310, 4, <result, filled later>, marker}` at the write position if it fits (write position plus 4
not above the size), else set the overflow flag; add one to the requested count.

**Read** (`0x6904366a`): the same without the depth word and without stopping: `0x502` if state is 0, tag, dispatch with request 4, append
an entry. The occlusion bits stay on. Established.

**Start** (`0x690434e2`): `0x502` for begin/end, no buffer, or state already 2; returns silently when not enabled; else the depth word with
`11`, then state 2.

**Close request 4** (`DispatchCurrentPkt@0x6901a83a`, `w2k` `0x6901bb6f`; read in full): the link flags are `(request & 6) | 1` = 5. No
flush marker (request bit 3 clear), no wait (bit 0 clear), no interrupt flag (bit 1 clear), and the "finish" test `(request & 3) == 3`
is false, so no `0x62` sleep. The routine writes the chain packet (`0x97000040`, the next and this node's positions), pads to 32
bytes, stores the link word at node dword 2 through the node view and at dword 0 through the flush view, then advances the ring
to the next record, waits for that node's owner bit to clear, and, only then, tests the new current record's tag byte
(`0x6901aa6d` NT 4.0, `w2k 0x6901bda2`..`0x6901bdb0`). The closed node's request flags go to the next record's `+0x18` field; the following close kicks the
ring only if those flags had bit 1, so a sync-only node is never followed by a kick
([the sync flag](../../devices/cobalt-graphics/graphics-engine.md#link-word-flags-what-the-software-expects-of-the-engine)). Established.

**The tag test.** Because the ring advances before the test, the tag read is of the record the ring has just come back to, three
closes after the tagged one in the default ring of four nodes (`GLCOSIMPKTCOUNT`). The routine at `0x690437e6` is called from two
places: the end of `DispatchCurrentPkt` and the end of the texture-bind dispatcher (`0x6901d7d6`, `w2k 0x6901e58e`), both right after a
wait for the current node's owner bit. Established.

**Poll with nothing retired** (`0x6904375e`..`0x69043772`): stores a zero dword at the write pointer, advances it by 4 and calls the
dispatcher with request 4. The node holds only that padding dword and the chain packet. This is what moves the ring on while an
application polls, so that the tagged node is revisited. Established.

## 3. What `__glCoProcessOcclusion` does

NT 4.0 `0x690437e6`, `w2k 0x690439c9` (read in full; called with the context in `ecx` and the record in `edx`):

1. Read dword 0 of the current record's node through the node view, once.
2. If the retire position plus 4 is above the buffer size, skip to step 4: no result is stored and the retire position does not move.
3. Store 1 at buffer integer `retire + 2` if bit 31 of the dword is set, else 0; add 4 to the retire position.
4. Clear the tag byte of the record.

So the application's buffer is written by the driver's own CPU code, not by the engine. The result word is the instrument's data:
an entry is `{0x8310, 4, 0 or 1, marker}`. A larger count never appears. Established.

## 4. What the engine counts

The depth-test word's field names in the vendor's types are `init_occlusion_test` (28) and `en_occlusion_test` (27)
([the register page](../../devices/rendering-engine/registers.md)); the node-word type `CoPktRespType` has an `occlusionTest` bit at 31
beside `ready` at 0. Everything below is **inferred** from how the driver uses them:

- Start sends initialise and enable together, once. No later update sends bit 28. Stop and the clears send bit 27 clear. A result
  taken by the final node therefore has to include fragments passed **before** the last depth word of that node, and, since the
  driver does not tag the intermediate nodes (a long measurement closes many nodes when a node fills), before earlier nodes. The
  verdict is a **running latch**: cleared by a depth word with bit 28, set by a fragment that passes the depth test while bit 27 is on,
  and not cleared by turning bit 27 off.
- The latch is published into node dword 0 when a node with the sync flag retires. The ICD never reads it from a node without the
  tag, so whether other nodes also carry it is not decided.
- One bit is enough for every use: the driver reports 0 or 1 and the extension's only users read "any fragment passed".

Whether a fragment counts after the alpha, stencil and scissor tests, whether early depth rejection counts, whether bit 28 clears the
latch at the packet or at the node, whether the latch resets when published (a second Read after the first, with no drawing between,
returns the same bit if it does not), and whether the depth test must be enabled are unknown. A constant 0 satisfies every caller
and is the shipped driver's only mandatory behaviour ([completion points](icd-completion-points.md)).

## 5. What an engine implementation must do

1. **Link word.** Honour the sync flag (bit 2 of the link) of a node that the interrupt flag does not accompany: do not stop; retire
   the node like any other. Write bit 31 and clear bit 0 of node dword 0 in **one** 32-bit store, bit 31 first or together. The ICD tests
   bit 0 and then reads the whole dword once; a bit 31 written after bit 0 is lost for that read.
2. **Ordering.** Publish a sync node's owner clear only after every fragment of that node and of all earlier nodes has been through the
   depth test. Node dword 0 is the only place the result is read; no register, interrupt or event is involved.
3. **Latch.** If it models the bit rather than a constant 0: keep one latch per engine context; clear it on a depth word with bit 28;
   set it when a fragment passes depth while bit 27 is on; do not clear it when bit 27 drops; write it as bit 31 of a sync node's
   dword 0 when that node retires. Whether the saved context image carries the latch is unknown.
4. **Depth word.** Decode 31:29 as the depth function and 28:27 as above for packet `0x936ae020`; the clears' `0xe0000000` is a normal
   write of function always with both bits zero.
5. **Cost of being late.** The ICD reads the verdict when the ring returns to the node: a polling application sends up to four more
   closes, each waiting for the next node's owner clear. A node that never retires blocks the ring and so blocks the occlusion path
   exactly as it blocks every other path.
6. Nothing else: no counter registers, no fragment count, no `GL_OCCLUSION_TEST_HP`-style state.

## Still unknown, and what would settle it

- **What counts as a passing fragment, and whether the verdict is cumulative** (section 4): the engine's rule, the effect of the
  alpha, stencil and scissor tests, early rejection, the clear of the latch and of bit 31. Route tried: both builds' instrument,
  depth-word, clear and dispatch routines, the vendor type names, the SGIX instruments text. Next: nothing shipped decides it; a
  published application that uses the extension and its result against a known scene would.
- **Whether the engine writes bit 31 on nodes without the tag**, and whether it does so for link flags other than 5. No shipped path
  reads them.
- **The disable switch** (`0x6902bc64`): whether it clears bit 26 of `gc+0x1c4c`, so whether `glDisable(0x8310)` stops later Stop and
  Read calls from tagging. Route: read its `0x8310` case.
- **The depth-pass specification.** `GL_SGIX_depth_pass_instrument` has no published text in the library held; the enum `0x8310` and
  the entry layout come from the driver. Route: a published registry or manual page for the extension.
- **Behaviour across a context switch or a node that overflows the instrument buffer:** only the driver side (the entry is dropped and
  the overflow flag set) is read.
