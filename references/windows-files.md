# Files needed for the Cobalt graphics reverse engineering

This lists the proprietary files a reader copies from their own copies of SGI's Windows software into a local `root/` directory. They are not tracked in source control. Paths and roles only: this repository holds no file contents.

From the SGI Cobalt Graphics 5.2.4 driver pack for Windows NT 4.0 (patch SG0020054, 12 December 2001; the pack is a self-extracting InstallShield archive whose `data1.cab` holds the files):

```files
sgcomp.sys
sgcodd.dll
sgcoicd.dll
sgcotab.cpl
```

The matching `.dbg` symbol files ship in the pack and give the vendor's own function and variable names.

From the Windows 2000 install CD (build 2195), `\I386\`:

```files
sgibvid.dll
sglfb.sys
sglfb.dll
```

From the same Windows 2000 install CD, `\I386\`, the Microsoft files the [swap path page](../software/windows/w2k-swap-path.md) reads (exports only, no symbols):

```files
opengl32.dll
gdi32.dll
win32k.sys
```

The same page also reads the Windows 2000 Service Pack 4 (build 2195.6717) `opengl32.dll` (692,496 bytes) and `gdi32.dll` (233,744 bytes); they share the RTM files' names, so keep them in a separate directory.

From the SGI Cobalt Graphics 5.2.4 driver pack for Windows 2000 (`SGICoGraphics524w2k.exe`, the same InstallShield layout; its `.dbg` files hold no symbol table):

```files
sgcomp.sys
sgcodd.dll
sgcoicd.dll
```

From the SGI 320/540 Supplemental Software Kit v5.1 for Windows 2000 (`sgi_ssk.exe`, English; `sgi_ssk-sgi-jp.exe` is the Japanese build): the self-extractor holds a `Launcher`, `SGIFw` and `SGISw` set of InstallShield 5 cabinets, and the [swap path page](../software/windows/w2k-swap-path.md) reads the header and cabinet of `SGISw` (`data1.hdr`, whose string table and registry records carry the OpenGL driver's registration, and `data1.cab`):

```files
SGISw/data1.hdr
OpenGL/System32/sgcoicd.dll
```

The 5.2.1, 5.2.3 and 5.2.4 graphics patches for Windows 2000 (`SGICoGraphics521Win2KJPN.exe`, `SGICoGraphics523Win2KJPN.exe`, `SGICoGraphics524w2k.exe`) are read the same way, for the `data1.hdr` of each.

From the Windows 2000 install CD (build 2195), `\I386\`, the setup files the [setup loader block page](../software/windows/xp-setup-loader-block.md) reads (SHA-256 prefixes of the expanded files: `setupdd.sys` `fec141ff6e09`, `ntkrnlmp.exe` `c03ff0de7840`, `setupldr.bin` `93db0eafc5fe`), and from the SGI files added to that CD, `ARCSETUP.EXE` (162,816 bytes, `db3d882a8abb`):

```files
setupdd.sys
ntkrnlmp.exe
setupldr.bin
ARCSETUP.EXE
```

From the Windows XP Professional SP3 install CD (5.1.2600.5512), `\I386\` (expanded where stored compressed; prefixes `557d0cc4cb95`, `f086434f85441`, `7d9951a0007f`), with the public symbol files for `ntkrnlmp.exe` and `setupdd.sys` from Microsoft's symbol server:

```files
setupdd.sys
ntkrnlmp.exe
setupldr.bin
```

From the SGI Visual Workstation 320 and 540 Windows NT 4.0 OEM disc set, disc 1 (identical to the same two files on Silicon Graphics Recovery CD-1 v1.1), `\I386\`, April 1999 builds:

```files
SGCODD.DLL
SGCOMP.SYS
```

From the same disc set, disc 2: the top-level `data1.cab` is an InstallShield 5 cabinet (`unshield x data1.cab` opens it; 7z does not) that holds the April 1999 OpenGL driver and the same two display files in the language-specific directory:

```files
Open GL\sgcoicd.dll
Language Specfic - ENU\system32\sgcodd.dll
Language Specfic - ENU\system32\drivers\sgcomp.sys
```

Loose on the same disc, the matching symbol files (`Symbols\cpl\sgcoicd.dbg`, `Symbols\dll\sgcodd.dbg`, `Symbols\sys\sgcomp.dbg`). These three carry a CodeView table of public names and no COFF symbol table, unlike the 5.2.4 `.dbg` files.

From the Windows XP Professional build 2223 retail x86 disc (a pre-release, `5.1.2223.1.main.000411-2307`, Internet Archive item `windows-xp-build-2223`, ISO SHA-256 `13f418b2fabb46ea62ab5a8e5ef987d49b55fbdb629497d6ff1cc0aa84b2629b`), `\I386\`. `HALBORG.DLL` is stored uncompressed; `SGIBVID.DL_` is a cabinet and was expanded. The [compatibility page](../software/windows/w2k-xp-compatibility.md#the-windows-xp-build-2223-hal-pre-release-2026-11-29) and the [display driver page](../software/windows/w2k-display-drivers.md) read them:

```files
HALBORG.DLL
SGIBVID.DL_
```

| File | Size | SHA-256 |
|---|---:|---|
| `HALBORG.DLL` (version 5.1.2223.1, PE time stamp 2000-04-12) | 139,648 | `77bb1f4a883c032613736e696dcdc6eaad71d14702645a090e4fb6350079efb3` |
| `sgibvid.dll` (expanded from `SGIBVID.DL_`) | 9,888 | `7c962e97f231aeafe177dd4787a6974921a45e2ba55aca837ad8ed96384c05c5` |

`HALBORG.DLL` is SGI's pre-release XP HAL for the machine; the same name appears in builds 2202 and 2211, and 2223 is the last that carries it. It is the file the chips repository's [build page](https://github.com/jamesbraid/chips/blob/main/software/visws/hal-builds/xp-2223.md) reads.

## HAL files read for the IRQL page

The [IRQL page](../software/windows/hal-irql-apic-writes.md) reads the Visual Workstation HAL of two systems.

From the SGI Visual Workstation 320 and 540 Windows NT 4.0 OEM disc set, disc 1 (the same file as on Silicon Graphics Recovery CD-1 v1.1), `\I386\`, April 1999, with its symbol file from the same disc's debug tree:

```files
HALBORG.DLL
```

From the Windows 2000 Service Pack 4 install tree, `\I386\`, expanded (the same bytes are in the Professional, Server and Advanced Server trees of one SP4 compilation; the file's own version is 5.00.2195.6655):

```files
HALBORG.DLL
```

| File | Size | SHA-256 (first 16 digits) |
|---|---:|---|
| NT 4.0 OEM `halborg.dll` (multiprocessor, built 1999-04-27) | 142,496 | `0926cd500c19401c` |
| Windows 2000 SP4 `halborg.dll` (5.00.2195.6655, PE time stamp 2003-01-15) | 148,960 | `213b3d9769620378` |

## Platform drivers read for the guest-observable gaps page

The [gaps page](../software/windows/guest-observable-gaps.md) re-reads the entry points of the platform drivers that sit beside the graphics pack, and the HAL files above.

From the SGI Digital Media Software 5.2.2 pack for Windows 2000 (`SGIDMediaSW522w2k.exe`, `data1.cab`, unpacked with `unshield`), the Windows 2000 builds of the platform drivers (the NT 4.0 build of `sgilivid.sys` is listed above):

```files
Audio_Driver_-_ENU/System32/Drivers/sgisound.sys
Ust_Driver/System32/Drivers/sgiust.sys
Jack_Driver/System32/Drivers/sgijack.sys
Livid_Driver/System32/Drivers/sgilivid.sys
```

From the SGI IEEE 1394 package (`SgiIeee1394.zip`), the link driver:

```files
Sgi1394.sys
```

| File | Size | SHA-256 (first 16 digits) |
|---|---:|---|
| Windows 2000 `sgisound.sys` (5.2.2, built 2001-10-29) | 27,168 | `289a9c5f71046b55` |
| Windows 2000 `sgiust.sys` | 3,696 | `d655217de6cf789c` |
| Windows 2000 `sgijack.sys` | 20,320 | `7f94ba7d7f768008` |
| Windows 2000 `sgilivid.sys` | 18,288 | `24baed48907ee4a4` |
| NT 4.0 `sgilivid.sys` (listed above) | 17,648 | `ecdedddb2ebdaaf8` |
| `Sgi1394.sys` (1.0, built 1999-06-28) | 85,323 | `9495f8bc5902d7f0` |

## Files read, with SHA-256 prefixes

| Product and file | Size | SHA-256 (first 16 digits) |
|---|---:|---|
| 5.2.4 NT 4.0 `sgcoicd.dll` (file version 1.1.5.24) | 1,069,328 | `ca772f62c1a1553c` |
| 5.2.4 NT 4.0 `sgcodd.dll` | 299,696 | `aa932e96561ec739` |
| 5.2.4 NT 4.0 `sgcomp.sys` | 62,992 | `872607c081b0d1ca` |
| 5.2.4 NT 4.0 `sgcoicd.dbg` (COFF symbols) / `sgcoicd.pdb` (PDB 2.00) | 365,904 / 4,293,632 | `ac0ca0770ecfe8c9` / `2364380191a47bda` |
| 5.2.4 NT 4.0 `sgcodd.pdb`, `sgcomp.pdb` | 795,648, 410,624 | `273bfeaa4386db44`, `982839e30ea220c5` |
| 5.2.4 Windows 2000 `sgcoicd.dll` (file version 1.1.5.24) | 1,120,336 | `ee1b8202d9399af2` |
| 5.2.4 Windows 2000 `sgcodd.dll`, `sgcomp.sys` | 339,040, 65,808 | `24b07c7e6a69e7ac`, `d472cb91bae2ecdf` |
| 5.2.4 Windows 2000 `sgcoicd.pdb` (PDB 2.00) | 4,400,128 | `268d1132ef9df236` |
| 5.2.4 Windows 2000 `sgcodd.pdb`, `sgcomp.pdb` (PDB 2.00) | 1,033,216, 492,544 | `5a5c3803f411b88d`, `ca316cf989c80cae` |
| Windows 2000 RTM (build 2195) `opengl32.dll` | 691,984 | `38671d6ee82e68ff` |
| Windows 2000 RTM `gdi32.dll` | 234,256 | `c82bf3ca428b7858` |
| Windows 2000 RTM `win32k.sys` | 1,726,256 | `cf96bd76273e29d6` |
| April 1999 `sgcoicd.dll` (file version 1.1.4.0, built 1999-04-27) | 1,245,456 | `8fc6a926fb699014` |
| April 1999 `sgcodd.dll` (file version 4.1.1) | 334,704 | `0a6be6e30120dc74` |
| April 1999 `sgcomp.sys` | 65,296 | `77ca10cf9b13b93a` |
| April 1999 `sgcoicd.dbg` | 304,936 | `e79955dafd9f5d17` |

The Windows 2000 pack's `.dbg` files hold frame-pointer data and a reference to the `.pdb` only. The NT 4.0 pack ships a `.pdb` for every driver as well; the NT 4.0 and Windows 2000 `sgcoicd.pdb` files declare the same engine register types and the same context layout (the OpenGL driver page says how they were read).

From the SGI Digital Media Software 5.2.2 pack for Windows NT 4.0 (`SGIDMediaSW522nt4.exe`, the same InstallShield layout; `data1.cab`), the video capture driver:

```files
sgilivid.sys
```

`sgilivid.sys` is 17,648 bytes, built 2001-10-29. Its installed path is `Livid_Driver\System32\Drivers\`. The 2D, blit and video page reads its mappings and entry points only.

## Windows 2000 frame buffer driver (sglfb)

The "Cobalt Graphics" frame buffer pair from the Windows 2000 install CD's `\I386\`, in two builds. The [display drivers page](../software/windows/w2k-display-drivers.md) reads both. Full SHA-256:

| File | Build | Size | SHA-256 | Source medium |
|---|---|---:|---|---|
| `sglfb.sys` | Windows 2000 SP4 Professional (2195.6717) | 6,992 | `d320f45f52dba08d14bfe0eab20cc2590fb7eda62cd43b6681fba71652636639` | MSDN Windows 2000 SP4 Professional ISO |
| `sglfb.sys` | Windows 2000 Professional RC3 (2183) | 6,992 | `d320f45f52dba08d14bfe0eab20cc2590fb7eda62cd43b6681fba71652636639` | Windows 2000 Professional RC3 2183 ISO |
| `sglfb.dll` | Windows 2000 SP4 Professional (2195.6717) | 9,136 | `1550976fdf7821aff2aaea7ec5ab0fcda7ce448eef7769d1723d003f8db53f8b` | MSDN Windows 2000 SP4 Professional ISO |
| `sglfb.dll` | Windows 2000 Professional RC3 (2183) | 9,136 | `5537b025dbe4b987ea201a7554713f79b4b5477627d11041fff7775287d1b614` | Windows 2000 Professional RC3 2183 ISO |

PE time stamps (UTC): `sglfb.sys` 1999-10-11 in both builds; `sglfb.dll` 1999-11-30 in SP4 and 1999-11-15 in RC3.

The page's `sglfb.sys` addresses (`0x109f1`, `0x10a8e`, `0x10c93`, `0x10c9a`, `0x10ca1`) and its `sglfb.dll` addresses (`0x67e20a84`, `0x67e20b52`, `0x67e20b61`, `0x67e20876`, `0x67e2174e`, `0x67e2138b`) are in both builds. The two `sglfb.sys` files are identical. The two `sglfb.dll` files have identical `.text` code; they differ in the PE header and in the first `0x30` bytes of `.rdata`, the import address table. The addresses therefore do not say which build was read. The page's `sglfb.dll` source line names the Windows 2000 RTM CD (build 2195), whose copy is not among the held files; the SP4 copy's time stamp is the one the page quotes (1999-11-30).

## Panel programs and the Linux kernels

From the SGI 320/540 Supplemental Software Kit v5.1 for Windows 2000 (`sgi_ssk.exe`), the ColorLock set and the flat-panel library:

```files
ColorLock/System32/ColorLock.exe
ColorLock/System32/CLDetect.exe
SgiFP_Library/System32/sgiFP.dll
Graphics_Driver/System32/sssgipwr.scr
```

`sgiFP.dll` is read in four builds: the April 1999 OEM disc build (`ColorLock` directory of disc 2's `data1.cab`), the 5.2.4 NT 4.0 pack's, the 5.2.4 Windows 2000 pack's and the Supplemental Software Kit's. `PwrSave.exe` and `PwrSave.sgi` are not held in any copy: only `PwrSave.exe`'s symbol file (`Symbols\exe\PwrSave.dbg` of the OEM disc) and the Kit's screen saver `sssgipwr.scr` are, so the page's statements about their call sites are marked unverified.

| File | Size | SHA-256 (first 16 digits) |
|---|---:|---|
| April 1999 OEM disc `sgiFP.dll` | 11,536 | `77f7ca2e215b2699` |
| 5.2.4 NT 4.0 pack `sgiFP.dll` | 7,440 | `def54bbe8652d824` |
| 5.2.4 Windows 2000 pack `sgiFP.dll` | 7,824 | `60d846a59e1eaa2d` |
| Supplemental Software Kit `sgiFP.dll` | 7,824 | `ef28828c4e95ff05` |
| Supplemental Software Kit `ColorLock.exe` | 1,286,238 | `9023cdf0ce4e941d` |
| Supplemental Software Kit `CLDetect.exe` | 229,376 | `08ec86866bc3e5e0` |
| Supplemental Software Kit `sssgipwr.scr` | 28912 | `7cb4dcbe82180dc8` |

The public Linux kernels read for the frame buffer driver are listed in [the document index](documents/INDEX.md#panel-and-owner-documentation). The 2.2.10 kernel image is an ELF i386 static kernel (not stripped), SHA-256 `2084e3a5c4a6c52efa70a556ffd7ea5f159f6852bb1ece61358779c779903163`, with its configuration (`CONFIG_FB_SGIVW=y`, no VGA console).
From the SGI Linux Environment 1.0 source disc: `kernel-2.2.5-15SGI_3.src.rpm` (`afe7ac937f80...`) and, in its `linux-2.2.5.tar.bz2`, `drivers/video/sgivwfb.c` (`5372ab83ed1e...`).

From the IRIX 6.3 1600SW patch disc (part 812-0892-001, ISO SHA-256 `5a7d9d35d7f8f98a...`), the shipped files read by address (extracted from the patch subsystems with the archive record format described in the extraction tool; the paths are the installed paths):

```files
usr/cpu/firmware/ip32prom.image
usr/lib/X11/dyDDX/crm.so
usr/cpu/sysgen/IP32boot/crime.a
```

| File (patch) | Size | Notes |
|---|---:|---|
| `ip32prom.image` (SG0003106) | 429,312 | `8501e01709210833`; O2 PROM, read at file offsets |
| `crm.so` (SG0003239) | 1,220,468 | `63cb0d3ab9582efd`; O2 X display driver, `.data` and `.rodata` addresses |
| `crime.a` (SG0003443) | 206,116 | `74fdf3684f359760`; O2 kernel graphics objects, member `crime_i2c.o` at file offsets |

## Image identity: the NT 4.0 5.2.4 miniport

The pages cite the miniport as `sgcomp.sys@ADDRESS`. The image behind those addresses is the NT 4.0 file of the 5.2.4 pack:

| | |
|---|---|
| File | `sgcomp.sys` from the NT 4.0 pack (patch SG0020054), 62,992 bytes |
| SHA-256 | `872607c081b0d1cab9cdaead053c90f7d6b25b62d83345e74b5fcbfe123d1e84` |
| PE header | time stamp 2001-12-13 03:12:07 UTC, linker 6.0, image base `0x10000`, size of image `0xf500`, entry `0x10b18`, checksum field `0x197e1` |
| Sections (virtual address, size) | `.text` `0x10360`, `0xd12c`; `.data` `0x1d4a0`, `0xfb4`; `INIT` `0x1e460`, `0x6ec`; `.rsrc` `0x1eb60`; `.reloc` `0x1ef00` |
| Symbols | `sgcomp.pdb` from the same pack, 410,624 bytes, SHA-256 `982839e30ea220c5c0e91ef55508f3509bf21f60a05eaa84bc7dd4e4764b925b`; the routine names below are its |
| Address form | the virtual address at the preferred base; for every section of this file it is the file offset plus `0x10000` |

Routines the retrace and scan-line reading uses, with the vendor's names:

| Address | Name | Role |
|---|---|---|
| `0x11e24`, `0x11e59` | `CobaltInitialize` (`0x11828`), the two `IoConnectInterrupt` calls | connects `CoInterruptHandler` (`0x17be8`) to bus interrupt level `0x19` and the retrace handler to level `0x18` |
| `0x191ab` | `CoVRetraceHandler` | the retrace interrupt service routine |
| `0x18314` | `CoDPC` | the deferred routine; dispatches the queued records |
| `0x17dae` | `CoProcessRetraceEvent` | the deferred routine's handler for a retrace record |
| `0x17d12` | `CoMoveChunksFromRetraceToSerializedQueue` | releases the held chunks |
| `0x17ce1` | `CoAllocIdleEvent` | takes a record from the free list |
| `0x1a293` | `CoSetMode` | arms the scan-line interrupts (the line is stored at `0x1a312`; the two `asSetInterrupt` calls are at `0x1a318` and `0x1a338`) |
| `0x1c378`, `0x1c3f8` | `asSetInterrupt`, `asGetScanline` | the writer of `vt_intr01` and `vt_intr23`, and the reader of the live line |
| `0x1d4a0` | the built-in mode table | 27 consecutive records of `0x30` bytes (`cobalt_timing_info`) up to `0x1d9b0`, the first 640 by 480 at 59.94 Hz |
| `0x1de84` | `cmcfrtsqOverhead` | the constant 3; only read |
| `0x14715` | `CoSetupGlobalData` (`0x146c4`) | the only write of `asPreblankInterval`, 300 |
