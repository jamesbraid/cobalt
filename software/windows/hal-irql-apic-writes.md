# How the NT 4.0 and Windows 2000 HALs write the local APIC task priority register

What every raise and lower of the interrupt level costs in the Visual Workstation's own HAL (`halborg.dll`): how many times the
local APIC's task priority register (TPR, `0xfee00080`) is read and written by each routine, which other APIC registers the same
routines touch, and whether either HAL keeps the level anywhere else. The platform around the graphics is the
[chips repository's](https://github.com/jamesbraid/chips) subject, and its
[interrupt hot-path page](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-hot-path.md) owns the NT 4.0 account of
the device, clock, IPI and profile interrupts; this page adds what that page does not have: the spin lock and fast mutex
routines, the Windows 2000 SP4 addresses, the answer on a lazy TPR, and where the builds differ. It sits here because
the graphics drivers raise and lower the level through these routines (`sgcomp.sys` imports `KfAcquireSpinLock` and
`KfReleaseSpinLock`, [the XP page](w2k-xp-compatibility.md#the-files)).

Source: `halborg.dll` of the NT 4.0 multiprocessor build 1.3 (142,496 bytes, PE time stamp 1999-04-27, SHA-256 prefix `0926cd50`,
vendor symbol file applied for the names) and of Windows 2000 SP4 (5.00.2195.6655, 148,960 bytes, SHA-256 prefix `213b3d97`, no
symbols; the 97 code exports name the routines, every other address is unnamed). Both images are based at `0x80010000`; every
address below is a virtual address in the named image ([file list](../../references/windows-files.md#hal-files-read-for-the-irql-page)).
Each routine was read in a linear disassembly and every APIC offset was found by searching the whole image for the fixed mapping
`0xfffe0000` the HAL uses (the local APIC's physical base `0xfee00000` is mapped there once, by `HalInitializeProcessor`).
Grades as in [AGENTS.md](../../AGENTS.md). Uniprocessor builds (`halbrgup.dll`), the other Windows 2000 builds and the Windows XP build 2223 HAL
were not read for this page.

## Short answers

- **Every IRQL change is a TPR access, and nothing is skipped. Established for both images.** `KfRaiseIrql` reads the register and
  writes it; `KfLowerIrql` writes it and reads it back; no routine compares the new level with the old, so a raise to the level
  already held still writes.
- **Neither HAL has a software IRQL or a lazy TPR path. Established for both images.** The level lives only in the TPR.
  `KeGetCurrentIrql` reads the register and maps its top four bits back through a 16-byte table; no HAL instruction touches the
  kernel's own level byte (`fs:0x24` appears nowhere in either image); no routine tests whether a write is needed. The only
  state the HAL keeps in memory is two per-processor flag bytes (`fs:0x95`, `fs:0x96`) that spare a DPC request its self-IPI;
  they replace no TPR write.
- **The other APIC register on the IRQL path is end of interrupt (`+0xb0`). Established.** The interrupt entry and exit routines
  write it; the command register (`+0x300`, `+0x310`) is used by software-interrupt requests and IPIs. No routine in either image reads the in-service,
  request or processor-priority registers (`+0x100` to `+0x270`, `+0xa0`): neither the fixed-address accesses nor the routines that use the mapped pointer instead (start-up, reset, the self-IPI generator, the timer set-up) have such an operand.
- **A device interrupt costs two TPR writes, two reads and one EOI at least** (`HalBeginSystemInterrupt` plus `HalEndSystemInterrupt`), before any raise, lower or
  spin lock the driver's own routine does. Established.

## What the TPR holds

Each HAL has a 256-byte table from level to TPR value and a 16-byte table from `TPR >> 4` back to a level (NT 4.0 `0x8002027c` and
`0x8002039c`; Windows 2000 SP4 `0x8002036c` and `0x8002048c`). Established (the tables dumped and compared with the code that indexes them).

| Level | 0 | 1 (APC) | 2, 3 (DPC) | 4 | 5 | 6 | 7 | 8 | 9 | `0xa` to `0x1a` | `0x1b` | `0x1c` | `0x1d` | `0x1e` | `0x1f` and up |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TPR written | 0 | `0x3d` | `0x41` | `0x51` | `0x61` | `0x71` | `0x81` | `0x91` | `0xa1` | `0xb1` | `0xc1` | `0xd1` | `0xe1` | `0xef` | `0xff` |

The two images' forward tables are the same. Their reverse tables differ in one entry. Established: TPR class `0xb` (every level from
`0xa` to `0x1a`) maps back to level `0x1a` in the NT 4.0 image and to `0xff`, no level, in the Windows 2000 SP4 image; class `0xf`
(TPR `0xff`) maps back to `0x1e`, never to `0x1f`, in both. Inferred, not followed through the kernel: in the Windows 2000 image a
raise taken while the processor is at one of those levels (a device interrupt routine at a device level, say) returns `0xff` as the old
level, and lowering to that value writes TPR `0xff`, which holds off every interrupt until the interrupt's own exit routine restores the saved level.
Whether the Windows 2000 kernel ever raises from such a level through this path was not traced.

The local APIC delivers a vector only if its top four bits are above the TPR's top four (Intel Architecture Software Developer's
Manual, volume 3, "Task Priority Register", printed pages 7-31 and 7-32, [public sources](../../references/documents/INDEX.md)). So at TPR `0x41`
(class 4) the DPC self-interrupt vector `0x41` is held off and anything from `0x50` up is let through; at TPR `0x3d` (class 3) the vector `0x41` is let
through and the APC vector `0x3d` is held off. Both follow from the manual's rule and the two values; they were not observed.

## Per routine

TPR accesses are per call; R is a read, W a write. Established for every row (each routine read in full) except where a cell says otherwise.

| Routine | NT 4.0 address | NT 4.0 TPR | Windows 2000 SP4 address | Windows 2000 SP4 TPR | Other APIC accesses |
|---|---|---|---|---|---|
| `KfRaiseIrql` | `0x800125f4` | R, W (level's value); no read-back | `0x800127a0` | same | none |
| `KeRaiseIrqlToDpcLevel` | `0x80012618` | R, W `0x41` | `0x800127c0` | same | none |
| `KeRaiseIrqlToSynchLevel` | `0x80012634` | R, W `0xd1` | `0x800127dc` | same | none |
| `KfLowerIrql` | `0x80012650` | W, then R (not tested by the routine; left in EAX on return) | `0x800127f8` | same | none |
| `KeGetCurrentIrql` | `0x80012668` | R | `0x80012810` | same | none |
| `KeRaiseIrql`, `KeLowerIrql` (stack-argument exports) | `0x800185a0`, `0x800185c0` | as the routine each calls | `0x800183d4`, `0x800183e6` | same | none |
| `KfAcquireSpinLock` | `0x80013a50` | R, W `0x41`, then the lock; no APIC access while spinning | `0x80013a30` | same (the spin loop adds `pause`) | none |
| `KeAcquireSpinLockRaiseToSynch` | `0x80013a80` | R; lock looks free: W `0xd1` then the lock; one W (old value) and a wait for each lost race | `0x80013a70` | same | none |
| copy of that routine for early Pentium Pro steppings | `0x80013ac0` (`KeAcquireSpinLockRaiseToSynchMCE`) | same accesses | `0x80013ab0` | same | none |
| `KfReleaseSpinLock` | `0x80013b10` | W (old value), then R (not tested by the routine; left in EAX on return) | `0x80013b00` | same | none |
| `ExAcquireFastMutex` | `0x80013b4c` | R, W `0x3d` | `0x80013b40` | same | none |
| `ExReleaseFastMutex` | `0x80013b80` | W (old value), R | `0x80013b74` | same | none |
| `ExTryToAcquireFastMutex` | `0x80013ba8` | held: none; free: R, W `0x3d`; a lost race adds W (old value), R | `0x80013b9c` | same | none |
| `HalpAcquireHighLevelLock`, `HalpReleaseHighLevelLock` | `0x80013b2c`, `0x80013b44` | none (interrupts disabled with `cli`, flags restored) | `0x80013b1c`, `0x80013b38` | none | none |
| `KeAcquireQueuedSpinLock` | not in this image | | `0x80013bf0` | R, W `0x41`, then the lock | none |
| `KeAcquireQueuedSpinLockRaiseToSynch` | not in this image | | `0x80013be0` | R, W `0x41` (it calls the routine above), then W `0xd1` | none |
| `KeReleaseQueuedSpinLock` | not in this image | | `0x80013c44` | W (old value), R | none |
| `KeTryToAcquireQueuedSpinLock`, `...RaiseToSynch` | not in this image | | `0x80013ca8`, `0x80013ca0` | lock busy: none; acquired (after `cli`): R, W `0x41` or `0xd1` | none |
| `HalBeginSystemInterrupt` | `0x800135a8` | R, W (level's value); no read-back; `sti` after | `0x80013654` | same | none |
| `HalEndSystemInterrupt` | `0x80013538` | W (old level's value), R; if the old level is below DPC and a DPC is pending: W `0x41`, `sti`, `KiDispatchInterrupt`, `cli`, then W, R | `0x800135f8` | same | EOI (`+0xb0` = 0) written first, before any TPR write |
| `HalRequestSoftwareInterrupt` | `0x80016810` | none | `0x80013288` | none | DPC while an interrupt that started below DPC level is in progress: none. Otherwise a self-IPI: wait for command register bit 12 clear, write `+0x300` = `0x40000` OR the level's TPR value, wait again |
| DPC interrupt handler | body `0x80013178` (TPR accesses `0x80013201` to `0x80013224`) | R, W `0x41`, W (saved value), R | accesses `0x80013431` to `0x80013454` | same | `sti`, then EOI, then `KiDispatchInterrupt` (EOI after `sti`) |
| APC interrupt handler | body `0x800132fc` (`0x80013385` to `0x800133b3`) | R, W `0x3d`, W (saved value), R | accesses `0x800135bd` to `0x800135eb` | same | EOI before `sti` |
| processor reboot interrupt | `0x80012830` | R, W `0x50`, then a call to `HalpResetThisProcessor` `0x8001a170` that is taken to halt the processor (it writes `0xff` itself; the halt itself was not confirmed, so whether the restore at `0x80012851` is ever reached is inferred) | `0x800129f0` | same | EOI before the call |
| `HalpDeliverPending8259Ints` | `0x80013dd4` | R at `0x80013dfe`, no write | start not located (same `fs:0xa8` loop, R at `0x80013f26`) | R, no write | none |
| `HalpDisableAllInterrupts` | `0x80012678` | as `KfRaiseIrql(0x1f)`: R, W `0xff` | `0x80012820` | same | none |

`HalEndSystemInterrupt` differs between the builds only at its end: the NT 4.0 routine also tests a per-processor deferred-8259 word (`fs:0xa8`) and would run `HalpDeliverPending8259Ints` `0x80013dd4`; the Windows 2000 SP4 routine has no such test, although the same deferred-8259 loop exists elsewhere in that image. Nothing in the NT 4.0 image sets the word (the [hot-path page](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-hot-path.md#one-device-interrupt-cobalt-entries-other-than-the-clock-nmi-and-memory-error-entries) reads the block that would as unreachable; inferred).

Other entry points use Begin and End as above and add nothing of their own to the TPR. The call sites of `HalBeginSystemInterrupt`
(level, vector) are in NT 4.0 / Windows 2000 SP4: clock through the local APIC timer `0x8001167c` / `0x80011764` (`0x1c`, `0xd1`), the
clock for another processor `0x8001181c` / `0x8001190c`, broadcast call `0x800129bc` / `0x80012b84` (`0x1b`, `0xc1`), IPI `0x80012e14` / `0x80012fec`
(`0x1d`, `0xe1`), profile timer `0x800137ec` / `0x80013874` (`0x1f`, `0xfd`), performance counter `0x80013970` / `0x80013a00` (`0x1f`, `0xfe`), soft power
`0x80013fa3` / `0x800140db` (`0xb1`, `0xb1`), the Cobalt clock and device entry `0x80014120` / `0x80014268` (`0x1c`, `0xd1`), memory error
`0x80013520` / `0x80014604` (`0x1f`, `0xfd`).

The Cobalt entry for the 8259 cascade is a raw interrupt gate in both images and does not change the TPR at all (the
[hot-path page](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-hot-path.md#a-legacy-8259-interrupt) has its port sequence for NT 4.0).

### Setting up and resetting the register

`HalpInitLocalAPIC` (NT 4.0 `0x8001b520`; Windows 2000 SP4 `0x8001ae76`, unnamed) writes TPR `0xff` through the mapped pointer first
(`0x8001b53c`; `0x8001ae8d`), the spurious-vector register `+0xf0` = `0x100` and later `0x11f` (`0x8001b546`, `0x8001b5e2`; `0x8001ae9d`, `0x8001af1e`),
and TPR 0 last (`0x8001b681`; `0x8001afbb`). `HalInitializeProcessor` (NT 4.0 `0x8002e2f0`; Windows 2000 SP4 `0x8002f86a`) maps the register
page and then raises to level `0x1f` once (`0x8002e38a`; `0x8002f907`). `HalpResetThisProcessor` (NT 4.0 `0x8001a170`; Windows 2000 SP4 `0x8001990e`) writes TPR `0xff`
(`0x8001a18a`; `0x8001992a`) and masks the local vector entries.

### Static tally

Instructions that store to the register through its fixed address: 23 in the NT 4.0 image, 27 in Windows 2000 SP4; loads: 21 and 24;
plus the three stores through the mapped pointer above in each. The difference of four stores and three loads is exactly the four
queued spin lock routines. That counts code sites; how often each runs was not measured (no trace of a running system is held).

## The spin lock routines' behaviour under contention

`KfAcquireSpinLock` raises first and spins afterwards, with no APIC access while it waits. `KeAcquireSpinLockRaiseToSynch` is
different: it raises to the synchronisation priority only when the lock looks free, and when the atomic test loses the race it
writes the old TPR value back before waiting, so a contended acquisition costs two TPR writes per lost round (established).

The copy at `0x80013ac0` (NT 4.0) and `0x80013ab0` (Windows 2000 SP4) differs from the standard routine only by padding between its first test and its
branch. The routine that installs it (NT 4.0 `0x8002e1e0` to `0x8002e2e4`, Windows 2000 SP4 `0x8002f766` to `0x8002f861`) overwrites the first bytes of the
standard routine with a short jump to the copy when all of these hold: a vendor-string test passes, the processor is number 0, the CPUID feature word has bit 14 set, and the signature has family 6, model 1, stepping 0 to 7
(established for the code; the vendor string table at `0x80030710` in NT 4.0 was not decoded; that this is a workaround for early Pentium Pro parts is inferred from the signature and the padding).

## Is there a lazy or software IRQL path?

No, in both images. Established by reading every routine in the table, plus a search of each image for the three things a lazy
scheme needs:

1. **A stored level.** A search of every instruction for an operand `fs:0x24` (the kernel's per-processor level byte) finds none in either image; the HAL's own per-processor
   fields are `fs:0x94` to `0xa8` and `0xac` ([structure tables](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-builds/w2k-sp4.md#kernel-structure-use-vw-hal-pcr-vw-hal-prcb)).
   `KeGetCurrentIrql` is a TPR read.
2. **A test before the write.** None of the raise, lower, acquire, release or begin routines compares the old and new value.
3. **A delayed write.** The only deferral is the DPC flag: `HalBeginSystemInterrupt` sets `fs:0x95` to 2 when the old level is below 2, `HalEndSystemInterrupt`
   clears it and, when `fs:0x96` is set, runs the dispatcher itself. `HalRequestSoftwareInterrupt` for the DPC level, called while `fs:0x95` holds 2, only
   sets `fs:0x96` to 1 (NT 4.0 through `HalpCmpShortDpc` `0x800135e4` and `HalpSetDpcPending` `0x80013600`; inline at `0x80013288` in Windows 2000 SP4). This
   spares the command-register self-IPI of a DPC request made inside an interrupt; the TPR writes around it are not spared. APC requests always send the IPI.

### Which writes cannot be avoided

Inferred from the code (no hardware document says what the machine needs beyond the manual's TPR rule). With the level held only in the TPR and the kernel asking
the HAL for it, a replacement that keeps the same exported behaviour needs:

- one write for every raise and every lower that changes the class, since the register is the only mask (every row above except the level-already-held cases);
- one read on each raise, because the old level is returned and is kept nowhere else;
- the EOI write of `HalEndSystemInterrupt`, which the HAL issues before the TPR is lowered, so the same interrupt's class is still blocked while it is acknowledged.

Avoidable in the sense that no later code uses the result: the read-back after the write in `KfLowerIrql`, `KfReleaseSpinLock`, `HalEndSystemInterrupt`, the
fast mutex release, the queued release, and the DPC and APC handlers (the value is left in a register and never tested), and the
writes of a value equal to the current one. Whether those reads order anything on the real machine is unknown: no document states it, and the HAL's authors' intent is not
recorded (the same read-after-write shape appears on the Cobalt status register, [the hot-path page](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-hot-path.md#one-clock-tick)).

## Still unknown, and what would settle it

- **How often each routine runs.** The table gives accesses per call; no count per second, per interrupt or per boot is held, and none follows from the HAL alone. A counted run of the shipped kernel and HAL
  (graded inferred, since it shows that run, not the hardware) would give it; the kernel's callers (`ntoskrnl.exe`, not held for NT 4.0) would show only which paths exist.
- **Whether the class-`0xb` reverse entry in the Windows 2000 image is ever reached by a raise.** Route: the callers of `KfRaiseIrql` in a device interrupt routine's synchronisation path in the Windows 2000 kernel.
- **What the kernel's synchronisation level is against the HAL's `0xd1`.** The HAL maps level `0x1c` back from `0xd1`; the kernel's own `SYNCH_LEVEL` for this build was not read, so which level `KeRaiseIrqlToSynchLevel` hands back is not shown here. Route: the kernel's definition in the matching `ntoskrnl.exe`.
- **Whether the Cobalt interrupt controller does anything on the local APIC's EOI.** Both images write it and never touch the controller; the chips repository lists the question. Route: the Cobalt specification, which is not held.
- **Whether the TPR read-back orders anything.** Route: the Pentium II and III local APIC documents beyond the manual cited, or a measurement; neither is held.
- **The uniprocessor and the other Windows 2000 builds.** The uniprocessor NT 4.0 build, the Windows 2000 RC3, RTM and SP4 beta images and the XP build 2223 image were not read for this page; the chips repository's build pages say their shapes match for the interrupt entry points, not their spin lock routines. Route: the same read at the same routines.
