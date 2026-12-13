# Public sources

Public documents this workspace reads, by title and public URL only. Nothing here is a copy. A claim that rests on one of them cites it by title, revision and page in the owning page.

## The workstations

- SGI 320 Visual Workstation datasheet (Silicon Graphics, 1999): feature list, supported modes, driver list.
- SGI 320 Visual Workstation Product Guide (Silicon Graphics, 1999): architecture overview, chip names.
- "SGI Chip Set Powers NT Workstations", Microprocessor Report, 15 February 1999: bandwidth split, fill and triangle rates, unified memory rationale.
- "SGI reinvents NT workstations", Design News, 1999: three-ASIC structure, static memory split.

## Graphics and board data

- "The Silicon Graphics 320 and Silicon Graphics 540 Visual Workstation Graphics Subsystem", Silicon Graphics white paper, form J10043 (2351 6/99), five pages: https://sgi320.wordpress.com/wp-content/uploads/2013/01/320_gfx_subsystem.pdf
- "Contents of the HKLM\HARDWARE registry key", a registry export of a running SGI 320, linked from the ReactOS wiki page "SGI 320/540": https://pastebin.com/raw/dnE1xn5q and https://reactos.org/wiki/SGI_320/540

## Panel and owner documentation

- "Silicon Graphics 1600SW Flat Panel Monitor Owner's Guide", Silicon Graphics document 007-3869-001 (1998): electro-optical and power specifications (Tables 3-1 and 3-2), the monitor's state indicator, software-controlled brightness and white point. Library `visws/007-3869-001-techpubs.pdf`.
- "Silicon Graphics 1600SW Flat Panel Monitor" datasheet, form 2348 (8/99): resolution, interface, supported platforms. Library `visws/1600sw-datasheet.pdf`.
- "ColorLock User's Guide", Silicon Graphics document 007-3939-001: brightness ("the intensity of the backlight"), gamma and calibration chapters, by printed page.
- "Silicon Graphics Visual Workstation 320 Owner's Guide" (007-3701-001) and "540 Owner's Guide" (007-3882-001): Table B-14, the flat-panel connector pinout (the I2C clock and data pins). Both at https://techpubs.sgi.com/ under their document numbers.
- Third-party "SGI 1600SW CCFL lamp replacement" instructions (NIKTEC, revision A, five pages): the module's lamp sets, inverter, glue-logic and timing-controller boards. Library `visws/niktec-sgi-1600sw-ccfl-lamp-replace.pdf`.
- Intersil/Renesas X9221A datasheet, FN8163 rev 2.00, 30 August 2006 (https://www.renesas.com/en/document/dst/x9221a-datasheet): the dual 64-tap potentiometer's slave address and instruction set, used only to match the brightness device's command bytes.
- "Octane2+V12+DCD+MLA+1600SW !", public forum thread, 3 March 2014 (https://nekonomicon.irixnet.org/forum/3/16728430/1.html): a pasted EDID read through the 1600SW's Multi-Link Adapter (manufacturer, product, version, two detailed timings); read for the adapter's timings only, not the panel's store.
- "SGI 1600SW Flat Panel Patches for IRIX 6.3", part 812-0892-001: the release notes of patches SG0003034, SG0003106, SG0003239, SG0003443, SG0003450 and SG0003507, and the shipped O2 PROM image, X server display driver and kernel objects they carry (shipped files read by address, nothing copied).
- "SGI Linux Environment 1.0 Source CD": `SRPMS/kernel-2.2.5-15SGI_3.src.rpm` (SHA-256 `afe7ac937f800e3fcaf7cb2529709ac6966b005d352fc19496a285df1ce04747`), whose `linux-2.2.5.tar.bz2` holds `drivers/video/sgivwfb.c`.
- Linux Visual Workstation project (SourceForge), the 2.2.10 kernel `linux-visws-sf-la2210.vw` and its `visws.2210.28jul99` patch of the same frame buffer driver.

## Processor documentation

- "Intel Architecture Software Developer's Manual, Volume 3: System Programming Guide", Intel order number 243192 (Pentium II era): the local APIC chapter, Task Priority Register and End-Of-Interrupt sections (printed pages 7-31 to 7-33). Library `datasheets/intel-pentium2-sdm-vol3-system-programming.pdf`.

## Patents

Silicon Graphics patents of the same period, read as family context only: none names Cobalt, the Visual Workstation or any
product, so a statement in one never raises a grade here ([family-comparison.md](../../devices/cobalt-graphics/family-comparison.md#7-sgi-patents-of-the-period)).
Column and line cites follow the printed line numbers and are good to about two lines; for the publications, paragraph or page and line.

- US 6,104,417, "Unified memory computer architecture with dynamic graphics memory allocation" (filed 13 September 1996, granted 15 August 2000), and its same-description counterparts US 2001/0019331 A1, "Unified memory architecture for use in computer system" (continuation filed 20 August 1998, published 6 September 2001), and EP 0 829 820 A2, "A unified memory architecture with dynamic graphics memory allocation" (filed 5 September 1997, published 18 March 1998): https://patents.google.com/patent/US6104417A/en, https://patents.google.com/patent/US20010019331A1/en, https://patents.google.com/patent/EP0829820A2/en. Memory controller and rendering engine on one chip, tiled pixel buffers behind translation tables; its signal tables name CRIME (the Table 1 header reads "CRIME Pin Name"), the O2's memory-controller chip. The O2 link is inferred.
- US 6,075,546, "Packetized command interface to graphics processor" (filed 10 November 1997, granted 13 June 2000): https://patents.google.com/patent/US6075546A/en. Packet descriptors with ready and interrupt bits, queues, context save through the same interface.
- US 6,513,099, "Enhanced graphics cache memory" (filed 22 December 1998, granted 28 January 2003): https://patents.google.com/patent/US6513099B1/en. A graphics cache in an AGP memory bridge.
- US 6,233,647, "Hashed direct-mapped texture cache" (filed 7 July 1998, granted 15 May 2001): https://patents.google.com/patent/US6233647B1/en. Address hashing of a texture cache.
- US 6,104,415, "Method for accelerating minified textured cache access" (filed 26 March 1998, granted 15 August 2000): https://patents.google.com/patent/US6104415A/en. Strided sampling for minified non-mipmapped textures in a crossbar-attached single-chip engine.

## Software

- SGI Cobalt Graphics Driver 5.2.4 for Windows NT 4.0 and for Windows 2000: Library cache `drivers/visws/SGICoGraphics524nt4.exe` (SHA-256 `5097ff4e911a73b892e3072d0db439afb42e9e5db099c8937ee8d38ed810d5e6`) and file `SGICoGraphics524w2k.exe` (SHA-256 `c09ea6c6e059b0a887b48dd8ffa66703783d5ba7308efccf994dc7e7ef675363`).
- SGI Visual Workstation 320 and 540 Windows NT 4.0 OEM disc set, discs 1 and 2 (April 1999 builds of the display driver and miniport on disc 1, `I386`; the April 1999 OpenGL driver in the top-level `data1.cab` of disc 2, whose image has SHA-256 `a382074fb24d3884e82d84aab4788921e305fda854b7759818ccba0d020b1900`, and the OpenGL driver's symbol files and the display driver's loose on disc 2, `SYMBOLS`), and Silicon Graphics Recovery CD-1 v1.1 (the same display driver and miniport builds in `I386`).
- Linux visws code (history tree): `drivers/video/sgivwfb.c`, `include/video/sgivw.h`, `arch/x86/kernel/visws_quirks.c`, `arch/x86/include/asm/visws/cobalt.h`.
- Usenet, comp.sys.sgi.admin, 2003 to 2004: history and the absence of Linux 3D support.
- linux-mips mailing list, 9 December 2005, "SGI O2: working framebuffer/X11 modes?" and its replies (message `4399CD04.2781@c-lab.de`): a user report of which `sgivwfb` modes work under X11 on a real 320.
- ReactOS source, `sdk/include/reactos/arc/setupblk.h` (public, https://github.com/reactos/reactos): the declaration of the Windows XP setup loader block, used only to compare names and offsets with the binaries.
- Usenet, comp.sys.sgi.misc, April and October 2001, and comp.sys.sgi.hardware, January 2002: replies from an SGI address and from a reader on whether Windows XP runs on the 320 and 540.
