# Cobalt rendering engine: drawing, buffers and textures as the OpenGL driver programs them

What the packets in [packet-set.md](packet-set.md) do together. Source: the NT 4.0 OpenGL driver `sgcoicd.dll` 5.2.4
and its symbols, read as described there; the miniport `sgcomp.sys` 5.2.4 and display driver `sgcodd.dll` 5.2.4 for the
rows marked so. A statement about what a routine does is **established** where it cites a routine read in full (`file@address`) and
**inferred** otherwise, decompiled C included. The engine's own behaviour is **unknown**
unless the SGI white paper ([board-data.md](board-data.md)) names it, and then the white paper is cited only as
agreement.

## Questions answered here

**Does the dither enable (pixel-pipe mode bit 25) change a 32-bit colour buffer?** The driver sets the bit for every colour
depth, 32 bits included, so no shipped software separates them ([dither](#dither)). The only published statements are feature
lists naming dithering for 4- and 5-bit colour components, so a 32-bit buffer is inferred to stay undithered. **Unknown** in
hardware; would be settled by a screenshot of a gradient from a 320 or 540 or the engine's specification. Emulator choice:
leave 32-bit colour undithered.

**What does the engine's dither do (matrix size and values, channel bits, depths, interaction with blend and alpha), and can it
be derived from the host span path's table?** No shipped driver packet, register or table carries a matrix, a seed or a channel
rule (established as an absence in all four OpenGL driver builds), so the engine's matrix is unknown. The host span path's 4 by 4 table (`0x690f6168`) and
the display driver's 8 by 8 table for palette brushes are CPU code and are not evidence for the engine: the host path turns every
engine stage off, bit 25 included, for the spans it stores. Sent independently of blend and alpha (bit 25 is separate from the
blend, logic-operation, alpha-test and write-mask bits), so a draw can carry dither with any of them; the engine's order against
blend and the logic operation, and whether alpha is dithered, are unknown. Texture uploads are never dithered (mode word
`0xc0000`). Would be settled by a published read-back of a gradient in a 12- or 15-bit buffer, or the engine's specification.
Full table: [dither, 4:4:4:4 and polygon offset](../../software/windows/opengl-dither-4444-polygon-offset.md#short-answers).

**What is the layout of the polygon-offset packet at register `0x499`, and how does the engine turn it into a depth offset?**
Header `0x932ac040`, two payload words, both IEEE singles: word 1 is the `factor` argument unscaled; word 2 is `units`
multiplied by `r`, the depth buffer's smallest step, `2^-16` for a 16-bit and `2^-24` for a 24-bit depth buffer. There is no
fixed-point field. The enable is not in the packet: it is bit 28 of the pixel-pipe mode word, set by the driver when depth test
is on, an offset enable is on and the factor or units is non-zero ([polygon offset](#polygon-offset)). Established for the
packet (`__glCoPassPolygonOffset` read in full). **Unknown:** the engine's slope measure (the larger of the two partial derivatives, as the host path uses, or another),
the number format and rounding of the sum, the clamp and the sign with a reversed depth range. Inferred reading: add
`m * word 1 + word 2` to window depth. Would be settled by a published coplanar-decal screenshot or depth read-back, or the
engine's specification.

**Which overlay planes, clip IDs, occlusion counting, line, point and stipple behaviours and texture formats does the driver emit?**
Overlay: an 8-bit plane (descriptor id 5, back buffer id 6), fetched by the display back end and drawn by the engine as an
ordinary buffer ([display-engine.md](display-engine.md#overlay-normal-plane-did)). Clip IDs: the window-parameter packet carries a
clip-ID word beside five clip rectangles; descriptor id 10 is the clip-ID plane the display driver uses for windows with more than
five rectangles ([family comparison](family-comparison.md#1-packet-and-command-formats)). Occlusion: one bit per retired sync-flagged node,
no count ([occlusion page](../../software/windows/opengl-occlusion-instruments.md#short-answers)). Texture formats: type codes 0, 2 to 10, 14 and 15 are
written ([type codes](textures.md#type-codes)). Stipple: the line pattern and repeat words and the opaque-stipple mode bits are
sent by the 2D paths ([2d-blit-video.md](2d-blit-video.md#mono-colour-expansion)); a polygon stipple the driver cannot reduce to
8 by 8 is drawn on the host. Line and point coverage rules, fill convention and attribute precision are **unknown** (see
[the open questions](../../questions/open-questions.md#texture-and-pixel-pipeline-what-the-shipped-software-does-not-settle)).
What the engine does with the clip-ID test, overlay priority and stipple words is inferred or unknown in each page cited.

**Can the engine expose a fragment or occlusion counter?** Nothing in the drivers reads a counter, a status word or a register for
one, so the software view is a single bit: bit 31 of the first dword of a retired sync-flagged node, read as a running latch
(inferred). Whether the hardware could count more is **unknown**. A constant 0 satisfies every caller. Would be settled by the
engine's specification ([occlusion page](../../software/windows/opengl-occlusion-instruments.md#4-what-the-engine-counts)).

## Who does what

The driver transforms and clips on the host and also has a path that leaves the transform to the engine. Which one runs
is decided per `glBegin`, and the lighting path is decided per validation. The flags are also read outside `___glcoim_Begin` (`computeDoBits`, `CoExecuteDlist`, `__glCoDlistExecutePackets` read `+0x2d583` and `+0x2d960`), so the decision is not only per `glBegin`: a compiled list is replayed with its own. Everything in this section about the
decision is **inferred** from routines read in disassembly (**established** where a routine is marked read in full); what the engine does on each path is
**unknown**.

**Transform: engine or host.** `___glcoim_Begin@0x6904319e` sets the draw flags word (`gc+0x2dbb0` (`xformmodeReg`), sent as
`0x00210020`) before every primitive, from the primitive's mask word (`vertex.primNeeds[type]`, `gc+0x2d920 + 4 * type`):

| Condition | Draw flags bits 31:30 | Meaning |
|---|---|---|
| mask bit `0x400` set: the primitive is drawn by a host fill routine | `00` | the host sends window x, y, z (the vertex record's `window`, `+0x40`) and the context's w |
| else, engine transform not allowed or not requested | `10` | the host sends the four clip coordinates (`clip`, `+0x20`), which it computed; the vendor's names for the bits are `enViewportXform` (31) and `enModelXform` (30), so the engine applies only the viewport transform |
| else, engine transform on | `11` | the vertex packets carry the four object coordinates (`obj`, `+0x00`), and the modelview-projection matrix is resent if it changed (`__glCoPassMVPMatrix`); the vertex-send routine tests bit 30 first, so `11` reads as `01`: the engine applies the model transform, and the viewport transform if bit 31 is also set |

Engine transform is on when (`gc+0x2d583` is nonzero and `gc+0x2d960` is nonzero) or bit 2 of `gc+0x2e494` (`glCoStateFlags1`) is set
(`sgcoicd.dll@0x69043267`..`0x690432b5`). `gc+0x2d583` (`modes.allowChipXForm`) is 1 unless the variable `GLCOALLOWCHIPXFORM` is set to 0.
`gc+0x2d960` (`vertex.noNeedToClip`) has bit 0 from the variable `GLCOSIMFORCECHIPXFORM` (read once, `GetBoardInfo@0x6901ae92`) and bit 1 set
while the hint `0x80F0` (`GL_CLIP_VOLUME_CLIPPING_HINT_EXT`; the context word `+0x1cd0` equal to `GL_FASTEST`) is in force (`___glcoim_Hint@0x69029090`,
`__glCoProcessHints@0x690291c8`). `gc+0x2e494` bit 2 comes from a control-panel registry value named `ShadowTransform`,
read only for 32-bit RGBA contexts. So an application gets the engine transform by setting that hint, which is its
promise that the geometry needs no clipping, or the user turns it on in the control panel; otherwise the driver transforms
and frustum-clips on the host. The mask bit `0x400` is set (with `0x40`, as `mask | 0x440`) in
`__glCoPickTriangleProcs@0x690353ac` when the triangle goes through a host fill routine: anti-aliased polygons
(`__glCoFillAntiAliasTriangle`), a polygon stipple that `__glCoConvertStipple` could not reduce to an 8 by 8 pattern
(`__glCoFillStippledTriangle`) and two-sided processing (`__glCoFillFrontBackTriangle`); `__glCoPickPointProcs` sets
`0xc40` or `0x440` for points the same way. In feedback and selection mode every mask is `0x40`.

**Display lists take the engine transform after a bounding-box test.** Established (`CoExecuteDlist@0x69033758` and `__glCoDlistExecutePackets@0x6906227a` read in full;
the readings marked inferred are about what the test's inputs are). `__glCoDlistExecutePackets` sends draw flags `0xc0000000` and replays the list's recorded
object-space packets only when `noNeedToClip` (`gc+0x2d960`, any bit) and `gc+0x2d583` are nonzero, the list has recorded packets and a run of state checks pass; otherwise it
returns 0 and `CoExecuteDlist` interprets the list on the host (`__glDoInterpret`), which clips. For a list whose flags bit 0 is set (inferred: the list has a bounding box, the eight `corner` entries of its
info record) and that is the outermost one being executed (`gc+0x2ae0` equal to 1, inferred) or whose bit 3 is already set, `CoExecuteDlist` runs eight rounds of a transform followed by
`__glCoIsOutsideBigFrustum@0x6902eb3e`, ORs the results and sets bit 3 of `noNeedToClip` only if none is outside. Before any of that, a list with flags bit 10 set, or any list while `gc+0x1c60` is nonzero, only clears bit 3 (what those two mean was not read). That routine accepts a clip position whose x, y and z lie strictly inside plus and minus a
viewport factor (`gc+0x2d950`, `+0x2d954`, `+0x2d958`) times its w and whose w is below 2^24 (the overflow the release note names). The bit is cleared when the outermost list ends.
If the corners are those of the box around the list's vertices (inferred), then because the clip coordinates are linear in the object coordinates every vertex of a list that passes has w above zero
and lies in the same volume, so the engine is never given geometry that the host would have had to clip. A nonzero `noNeedToClip` from the application hint or `GLCOSIMFORCECHIPXFORM` replays every
list through the engine whatever the test finds: the test still runs and changes only bit 3.

**Clip.** The host clips. The guard-band factors are computed from the viewport in `UpdateViewport@0x690198ee` (the
variable `GLCOFORCECLIP` turns the factors off, `GLCOCLIPTOBIGFRUSTUM` copies them to a global table). Whether the engine
clips when it transforms is not read; the hint above is the application's promise that nothing needs clipping.

**Lighting: engine or host** (`__glCoValidateLighting@0x690269f6`, `__glCoValidateSoftLighting@0x6902702a`,
`LoadLightPath@0x690267b4`, `__glCoPickSetMask@0x6902ddf8`, `GetBoardInfo`):

1. Soft lighting. `gc+0x2d57e` (`modes.softLighting`) is set at start-up when the context is colour-index (`gc+0x2459` (`gc.modes.colorIndexMode`)) or the variable
   `GLCOSOFTLIGHTING` is nonzero. Then `InitFnPtrs` (stores at `sgcoicd.dll@0x6901a668` and `0x6901a67e`) installs `__glCoValidateSoftLighting` and the generic
   colour-material pick: the lighting-mode packet is sent with bit 23 clear, the path word is 2 (10 with `+0x3d80` bit
   28), the host computes every colour and the vertex packets carry it. This is the only lighting the driver has for
   colour-index contexts.
2. Otherwise `__glCoValidateLighting` installs and runs. With `GL_LIGHTING` off the path word is 0 and no lighting
   packet is sent (the vertex colour is sent, plus the secondary colour when `+0x3d80` bit 29 is set). With it on the
   path word is 1 and the engine does the lighting for the lights it was given, lights loaded in order into at most four
   slots (`LoadLightSource`). A light is left to the host, and the path word becomes 3 (engine lighting plus a host contribution), when any of:
   - it is the fifth or later enabled light;
   - one of its ambient, diffuse or specular colours is outside 0 to 1 (`IsColorOutOfRange@0x6902978c`, called by
     `___glcoim_Lightfv` for each of the three, sets a bit in the light record's `outOfRange` word, `+0x108`);
   - it is positional, its constant attenuation is below 0.5 and either the variable `GLCOLIGHTINGWAR` is nonzero or its
     linear and quadratic attenuation are both zero (the light record's `constantAttenuation`, `linearAttenuation` and
     `quadraticAttenuation`, `+0xf0`, `+0xf4` and `+0xf8` of the vendor's `__GLlightSourceMachineRec`, are the stores
     `___glcoim_Lightfv` makes for `GL_CONSTANT_ATTENUATION`, `GL_LINEAR_ATTENUATION` and `GL_QUADRATIC_ATTENUATION`; the
     structure is the one the program database declares).
3. A material or scene colour outside 0 to 1 also puts the colour on the host. `light.cOutOfRange` (`gc+0x2d5a8`) holds one flag per
   colour parameter: `ApplyParameterF2` sets bit `n` for the front side's ambient (0), diffuse (1), specular (2) and emission (3), shifted
   up by 4 for the back side, through `IsColorOutOfRange` (which tests the red, green and blue components against 0 and 1), and
   `___glcoim_LightModelfv` and `___glcoim_LightModeliv` set `0x100` for the light-model ambient. When any bit of `0x199` (front and back ambient, front and back
   emission, light-model ambient) is set and lighting is on, `__glCoEnableLighting` and `__glCoValidateLighting` call `LoadLightPath`
   with the host flag, which clears bit 23 of the lighting mode word, and `light.calcColor` (`gc+0x2d608`) becomes `__glCoCalcRGBColor`
   (the host computes the lit colour per vertex).
4. With the engine path, the per-vertex helper in `gc+0x2d608` is picked from a table by a small index: 2 for a host
   flag, 1 for local lights, 4 for `+0x3d80` bit 28 (index 1 `__glCoCalcLightVectors`, 2 `__glCoCalcExtraColor`, 4
   `__glCoCalcSpecColor`, every combination `__glCoCalcAllCases`, 0 a no-op; `sgcoicd.dll@0x690f390c`). These produce the extra per-vertex packets the engine needs:
   the light vector and scalar packets for positional lights (attribute-mask bit `0x08`), and a host colour contribution
   (`0x02`) which matches the white paper's "accumulating a host-supplied contribution".
5. `__glCoPickSetMask` turns the path word into the vertex attribute mask (`gc+0x2d91c` (`vertex.attribSetMask`)): position `0x01` always; colour
   `0x02` when there is no lighting or a host colour; normal `0x04` when lighting is on; light vectors `0x08` for
   positional lights; secondary colour `0x10` (`+0x3d80` bit 29 without lighting, bit 28 with it); texture coordinate
   `0x20` (`+0x3d80` bit 3); fog `0x40` (`+0x3d80` bit 13, RGB mode); `0x80` calls the colour-material helper when colour
   material is enabled with lighting.

**Texture coordinates: always the host's. Established** (`__glCoPickCalcTextureProcs@0x6901f31a` and
`__glCoPickPhase1Procs@0x6903572a` read in full; every reference to the flag's offset listed). `GLCOSIMFORCECHIPTEXXFORM`
lands in `modes.forceChipTexXForm` (`gc+0x2d584`) and `GetBoardInfo` is the only routine that touches that byte: there
is no branch on it, so there is no engine rule to find. `__glCoPickCalcTextureProcs` chooses a host routine for the
context's texture-calc slot (`gc+0x3100` (`gc.procs.calcTexture`)) from the texture-generation enables (`gc+0x1c54` (`gc.state.enables.texture`), bits 3 to 6) and the S and T
generation modes (`gc+0x1d0c` (`gc.state.texture.set[0].s.mode`), `gc+0x1d30` (`gc.state.texture.set[0].t.mode`)): equal eye-linear modes pick `__glCalcEyeLinear` (state flag 1, and flag
`0x10` when the six plane components it tests are all zero), object-linear `__glCalcObjectLinear` (flag 2), sphere map
`__glCalcSphereMap` (flag 4 or 8 by bit 2 of `gc+0x2a24` (`gc.constants.cpuFlags`), after `__glValidateTexGenModelView`); any other mix with
generation on picks `__glCalcMixedTexture` (flag 8); none picks `__glCalcTexture`, or a no-op when the
texture matrix's type (`gc.transform.texture[0]`, `matrix.matrixType`) is 4.
Flag `0x20` is added when the type is not 4 and the texture matrix flag
`vertex.enableTexMatrix` (`gc+0x2d96e`) is clear. The flags go to `texture.controlWord` (`gc+0x2da78`), which the four
code generators (`GenerateValidate`, `GenerateCalcTexture` and their Pentium III versions) read to emit x86 code for
the vertex path. The texture coordinate the engine gets is the packet `0x198da080` the host fills, and the engine's own
transform mode has no texture bit that anything sets (`enTexXform` stays clear).

`__glCoPickPhase1Procs` makes no engine-or-host choice about transform or texture coordinates; it neither reads
`gc+0x2d583` nor `gc+0x2d960`. It is the first stage of state validation: it folds the dirty-state words, installs the
vertex procedures (`__glCoPickOGVertexProcs`, `__glCoPickVertexArraysProc`, `__glCoPickSetMask`), and builds the
attribute-need words. From the enables it sets the polygon-offset bits of `gc+0x3d80` (`gc.polygon.shader.modeFlags`) (the three enables, each only when the
offset factor or units is non-zero), the lighting and fog needs, and in `gc+0x3430` (`gc.vertex.needs`), `+0x3434` and `+0x3438` (the two-dword `gc.vertex.faceNeeds`) the coordinate
sets the host must produce (eye coordinates `8` for eye-linear or sphere-map generation, local lights, a local viewer or
clip planes; the normal `4` for lighting and sphere map; `0x80` for texturing), which it copies to the vertex needs
`gc+0x2d918` (`vertex.needs`), `+0x2d948` and `+0x2d94c` (`vertex.faceNeeds`), from the soft-lighting variants when `modes.softLighting` is set. Established (the routine is read in full, above).

**Display lists and arrays.** `__glCoPickVertexProcs@0x6902e4ba` does not choose the engine or host path. In feedback
mode it installs the colour-save routines; otherwise it indexes two tables (by lighting, colour-material and
sphere-map texgen state) to pick which per-vertex attributes (`CoSaveN`, `CoSaveNT`, `CoSaveCNT` and the generic
`__glSaveC` family) a compiled list records, and when `gc+0x3434` (`gc.vertex.faceNeeds`) is nonzero it installs `CoValidateVertex2/3/4` as the
per-vertex validators for glVertex2, 3 and 4. `__glCoPickOGVertexProcs@0x69030568` installs the run-time-generated
`GenerateVertex2fv/3fv/4fv` as the dispatch-table targets of `glVertex2fv`, `glVertex3fv` and `glVertex4fv` when
`GLCOUSEOG` is not zero (default 1); with it zero the generic functions stay. The generated handlers carry the same
header constants; `GLCOFASTSETATTRIBS` (default 1) turns the generated attribute-set code on.

The white paper lists vertex transform, frustum clip check, normal transform, lighting for up to four lights, face culling
and set-up as engine functions, and the ICD matches: it sends the model-view-projection matrix (`A` = `0x002`), the
normal matrix (`0x012`), the viewport (`0x01b`), material blocks, light blocks and the scene ambient, a cull field in the
primitive mode word, and in display-list replay it sets bits 31 and 30 of the flags word (`A` = `0x001`) and replays
recorded vertex packets (`__glCoDlistExecutePackets`, read in full).

- The three coordinate modes in bits 31:30 of the flags word are, from which vertex words the packet routine copies:
  `01` words 0 to 3 of the vertex record, `10` words 8 to 11, `00` the window x, y, z and the context's w; `11` reads as
  `01`. The vendor's record members at those offsets are `obj`, `clip` and `window`; that the engine treats the sets as object, clip and window coordinates is inferred from those names and the flag names.

## Primitive mode word

Header `0x18002020` (`A` = `0x0c0`). The ICD writes it from every `__glCoBegin*` and every `RestartDispatch*`
routine, from the fill routines and, in the miniport, from `CoCopyRect`. Fields, from the routines that build it:

| Bits | Meaning | Source |
|---|---|---|
| 31:29 | primitive type: 0 points (the display driver, and the ICD's point word below), 6 rectangle spans (display driver, [rectangle-spans.md](rectangle-spans.md)); in the ICD, 1 lines, 2 line strip and line loop, 3 triangles, 4 triangle strip and quad strip, 5 triangle fan, polygon and quads | the constants OR-ed in by `__glCoBeginLines`, `BeginLStrip`, `BeginLLoop`, `BeginTriangles`, `BeginTStrip`, `BeginQStrip`, `BeginTFan`, `BeginPolygon`, `RestartDispatchQuads` |
| 14:13 | cull: `01` cull front faces (bit 13), `10` cull back faces (bit 14), `11` both | `__glCoPassCullFace` (GL front `0x404`, back `0x405`, front and back `0x408`) |
| 26:15 (lines) | line width, 12 bits; the anti-aliased form ORs `0x3000` into the field. That value does not fit 12 bits; [packet-set.md](packet-set.md#the-vendors-register-word-types) puts the anti-aliased flag at bit 28, so the OR is probably applied after the shift by 15 (`0x3000 << 15` is bits 28:27). Unverified | `__glCoPickLineProcs` |
| 15, 11 (points) | a point is `(0x10 or aa) * 0x800`: bit 15 set, bit 11 for anti-aliased | `__glCoRenderPoint` |

The line and triangle mode words are different context words (`+0x2dba4` and `+0x2dba8`) with the same layout; the
driver keeps the last value it sent and does not resend an unchanged word. Other bits of the word are not decoded.
Polygon modes (point or line instead of fill) are generated into the handlers (`__glCoGeneratePolygonMode`); not read.

Quads are sent as fans of four (type 5), quad strips and triangle strips as strips (type 4), polygons as fans
(inferred, from the type constants the `__glCoBegin*` routines write). What the engine does with the types is unknown; the white paper's "connected
line and triangle mesh interface" is agreement, not the meaning. The driver calls the same vertex-send routine for every primitive; only the mode word and
the number of vertices differ.

## Vertex packets

Two ports, `0x18a33060` (`A` = `0x0c5`) and `0x18c33060` (`A` = `0x0c6`), each with count 3 and both register `B` =
`0x33`. `__glCoSetVertexAttribsMask@0x6902d69e` builds them, read in full. Its steps, in the order it writes:

1. For each attribute selected by the mask and enabled in the context, a packet of its own: bit 7 (`0x80`) a call to a
   colour-material helper; bit 3 (`0x08`) the per-light vector packets for lights 0 to 3; bit 4 the secondary colour
   (`0x190b1020`); bit 5 the texture coordinate (`0x198da080`); bit 6 the fog value (`0x192b2020`); bit 1 the colour
   (`0x09280080` or the colour index `0x18e84020`); bit 2 the normal (`0x19a85060`).
2. If bit 0 is set, the vertex itself: a header from the port table plus an **attribute-presence mask in the instance
   field**, then the payload in this order: the colour (four dwords) if instance bit 1, the normal (three dwords) if bit 2,
   a w dword if bit 4 (set when bit 30 of the draw flags is clear), the x and y coordinates, the z coordinate for port B
   only, and the texture coordinate (two dwords) if bit 3. With mask bit 0 set, the colour (RGB mode, when `gc+0x2d620` (`vertex.colorPerVertex`) is nonzero) and the
   normal go into the vertex packet instead of a packet of their own, and so does the texture coordinate when its fourth
   word equals 1.0 (`gc.constants.one`, `gc+0x250c`); otherwise each has its own packet. A colour index always has its own
   packet. A mask of zero means the
   coordinates only. The header count stays 3 for both ports whatever the mask adds, so it is not the payload length.
3. **The ports differ in the vertex's component count, and so in whether z is sent.** The routine chooses port A when
   bits 19:18 of the vertex record's `flags` word (offset `0x30`, the clip-code word) are `01` and either depth test is off in the pixel-pipe
   mode word (bit 29 clear) or bit 30 of the draw flags is set; otherwise port B. Those two bits are set by the
   immediate-mode entry points: `0x40000` by `glVertex2*`, `0x80000` by `glVertex3*` and `0xc0000` by `glVertex4*`
   (`___glim_Vertex2fv@0x690b391e`, `___glim_Vertex3fv@0x690b398e`, `___glim_Vertex4fv@0x690b3a03`). Port A therefore
   carries only x and y and is used for a two-component vertex when z is not needed (the engine transforms it, or no
   depth test uses it); port B carries x, y and z. The display driver and the miniport's copy use port A only, with
   instance 8 for the texture coordinate (`CoCopyRect` sends four dwords per vertex: x, y, then s and t equal to x and
   y). Established as the driver's rule; what the engine does with the missing z, and with w, is unknown.
4. A four-component vertex (clip-word bits 19:18 both set) sent while bit 30 of the draw flags is set is the one case
   where the routine changes the coordinate set: it clears bit 30, sends `0x00210020` with the new flags, sends the vertex
   from the other coordinate words, then sets bit 30 again and resends the flags at the end
   (`sgcoicd.dll@0x6902da62`..`0x6902da7c`, `0x6902dd8e`..`0x6902ddf1`).
5. A call with `last` set marks the end of a primitive; the routine avoids closing a packet node inside a primitive (it
   checks the context's no-break flag before it calls the overflow routine and holds the final dword back).

The fill routines call it with a fixed mask pattern. A smooth-shaded triangle calls the "send everything" entry
(`__glCoSetVertexAttribs`, mask `0xff`) for each of the three vertices. A flat-shaded triangle sends the attribute bits
`0x9e` once for the provoking vertex (colour, normal, lights, secondary colour) and then mask `0x61` (position, texture
coordinate, fog) for each of the three. Read in full for `__glCoFillFlatTriangle` and `__glCoFillSmoothTriangle`.
Clearing a buffer, writing a pixel in the software span stores and, in the display driver, every 2D fill, copy, glyph
and line is drawn with these ports (`CoCopyRect` sends `0x18002020` with type 4 and four `0x18a33068` vertices in strip
order; `vFillSolid` sends the fill colour to `0x18e84020`, `0xa0000000` to the primitive mode and `0x18a33060` vertices).

## Lighting and material state

- Per-light state is a bank of four. `LoadLightSource` writes `0x0ca96120 | i` (9 words: the three colours of GL
  light `i`), `0x1129f020 | i` (one scalar, 1.0 for a directional light) and `0x09a900c0 | i` (6 words). For a light
  with a position the driver keeps per-light enable bits in a context word (`+0x2d5cc`) and resends the scalar and
  the six words with every vertex through the attribute-mask routine (bit 3).
- Materials are eight blocks, one per colour and side (front and back) (table in [packet-set.md](packet-set.md)):
  `ChangeMaterial*` send the single block, `__glCoValidateMaterial` sends all that changed. With colour-material
  tracking the driver sends the current colour and a `0x06c6d081` or `0x07a74081` form; the flag is inferred to
  make the colour also the ambient colour ([opengl-triangle-path.md](../../software/windows/opengl-triangle-path.md#lighting-words)).
- The scene ambient and a mode word (`0x05461060`, `0x05260020`) come from `LoadLightPath`. The mode word carries
  bit 31 from a lighting-model byte.

Agreement with the white paper: four lights; "support for accumulating a host-supplied contribution from other light
sources" fits the host lighting path and the `0x09280080` colour sent with a lit vertex. Not shown by the ICD: any use
of more than four lights in the engine.

## Colour, depth and stencil buffers

The two buffer descriptors are read-modify-write words kept in the context and sent after a flush marker.

**Draw-buffer descriptor** (`0x91aa0020`, context word `+0x2e30c`). Disassembly-checked: bits 24:19 are the low six
bits of the first dword of the buffer's record (the record that `CREATE_BUFFER` and `BIND_BUFFERS` set up), the other
bits are preserved. `__glCoInitRGB` clears bits 18:0 and sets the format field in bits 30:25 from the context's bits
per colour component (`gc+0x2460` (`gc.modes.redBits`)): 4 gives `0b001101`, 5 gives `0b001001`, 8 gives `0b010010`. What the driver does with the
field is inferred: `__glCoClearBuffers` reads `(descriptor >> 25) & 3` and branches on 0 (byte colour index), 1
(16-bit) and 2 (32-bit, per-byte write masks), which is why this page calls bits 26:25 a size class (1 for 4-4-4-4 and
5-5-5-1, 2 for 8-8-8-8) and bits 30:27 the layout. What the engine reads from the field is unknown; the white paper's 8-,
16- and 32-bit colour formats are agreement.

**Depth and stencil descriptor** (`0x930ab020`, context word `+0x2e310`). Disassembly-checked: bits 28:23 are the low
six bits of the first dword of the buffer record (the record the context keeps for the current depth buffer, chosen
by whether the draw buffer is the left or right one). `__glCoInitDepth` sets bits 31:29 to `001` for a 16-bit depth
buffer and to `110` for 24 bits, and `__glCoClearBuffers` reads `(descriptor >> 29) & 3` as 1 or 2 accordingly. The
white paper says 16-bit floating point and 24-bit fixed point depth, with 8-bit stencil; the driver's sizes (16 and 24)
match it, but what the engine reads from the field is unknown. Stencil is in the same 32-bit word as 24-bit depth (depth in the
low three bytes, stencil in the top byte), and the 16-bit depth word is a floating-point code that the driver decodes with a
table: both are inferred from the clear, transfer and read-back routines in
[opengl-depth-stencil-fog.md](../../software/windows/opengl-depth-stencil-fog.md).

Depth test (`0x936ae020`: function in 31:29), stencil (`0x938af040`), alpha test, blend, logic operation, colour mask
and fog colour are per-state registers; their layouts are in [packet-set.md](packet-set.md).

## Scissor, windows and clipping

- The scissor packet (`0x84e44040`) holds the minimum and maximum corner of the rectangle, x in the low half and y in
  the high half of each word, signed 16-bit, inclusive maximum. The ICD folds in the window origin and flips y
  against the window height before sending (decompiled C). The miniport's default is minimum `0xf000f000` and maximum
  `0x0fff0fff`, plus and minus 4096, which matches "addressing up to 4k x 4k" in the white paper.
- Window clipping ("screen masks and window clip IDs" in the white paper) is the miniport's work: it builds three
  window parameter packets (`0x98250160`, `0x9845b020`, `0x9865c020`) from the window record for each context switch
  and for GDI and pixel-transfer packets. The ICD never writes them. What the parameters are is in
  [packet-set.md](packet-set.md#window-parameter-packets): a valid mask, five clip rectangles and the window origin.
- Face culling is a field in the mode word; frustum clipping is on the host (`__glDrawVertexes_*`).

## Function and operand encodings

Every word below is the payload the named setter writes, read whole in disassembly (`sgcoicd.dll` 5.2.4): **established**
for what is written. What the hardware does with each code is **inferred**: the codes sit in the fields the vendor's types
declare and the GL meaning is the driver's. Bit positions are in [packet-set.md](packet-set.md#the-vendors-register-word-types).

**Comparison functions** (alpha test `__glCoPassAlphaFunc@0x6902c696`, depth test `__glCoPassDepthTest@0x6902ce58`,
stencil `__glCoPassStencil@0x69023ece`): the GL enum minus `0x200`, so 0 never, 1 less, 2 equal, 3 less or equal,
4 greater, 5 not equal, 6 greater or equal, 7 always. The alpha test sets bit 31 of its first word as an always-set
enable and holds the function in 27:25 and the reference in the second word's low byte (the float reference times 255,
plus 0.5, truncated); the depth function is in 31:29 of its word; the stencil function is in 19:16.

**Blend** (`__glCoPassBlend@0x6902c780`; first word destination 31:28, source 27:24, equation 23:20):

| Equation | Code |
|---|---:|
| `GL_FUNC_ADD_EXT` (`0x8006`) | 0 |
| `GL_MIN_EXT` (`0x8007`) | 1 |
| `GL_MAX_EXT` (`0x8008`) | 2 |
| `GL_FUNC_SUBTRACT_EXT` (`0x800a`) | 3 |
| `GL_FUNC_REVERSE_SUBTRACT_EXT` (`0x800b`) | 4 |

`GL_LOGIC_OP` as the equation (`0xbf1`) sends no blend packet; the logic-operation path is used. An equation outside this
list leaves the field as the routine's uninitialised local, so the value is not defined; the same holds for a factor outside the lists below.

| Factor | Source code | Destination code |
|---|---:|---:|
| `GL_ZERO` | 0 | 0 |
| `GL_ONE` | 1 | 1 |
| `GL_DST_COLOR` | 2 | not allowed |
| `GL_SRC_COLOR` | not allowed | 2 |
| `GL_ONE_MINUS_DST_COLOR` | 3 | not allowed |
| `GL_ONE_MINUS_SRC_COLOR` | not allowed | 3 |
| `GL_SRC_ALPHA` | 4 | 4 |
| `GL_ONE_MINUS_SRC_ALPHA` | 5 | 5 |
| `GL_DST_ALPHA` | 6 if the buffer has alpha, else 1 | 6 if the buffer has alpha, else 1 |
| `GL_ONE_MINUS_DST_ALPHA` | 7 if the buffer has alpha, else 0 | 7 if the buffer has alpha, else 0 |
| `GL_SRC_ALPHA_SATURATE` | 12 if the buffer has alpha, else 0 | not allowed |
| `GL_CONSTANT_COLOR_EXT` (`0x8001`) | 8 | 8 |
| `GL_ONE_MINUS_CONSTANT_COLOR_EXT` | 9 | 9 |
| `GL_CONSTANT_ALPHA_EXT` | 10 | 10 |
| `GL_ONE_MINUS_CONSTANT_ALPHA_EXT` | 11 | 11 |

So the codes 2 and 3 name "the other operand's colour": the destination colour in the source field and the source colour
in the destination field. "The buffer has alpha" is the context's alpha bit count above zero. The second word is the
constant colour packed red in 31:24, green 23:16, blue 15:8, alpha 7:0, each the float times 255 plus 0.5, truncated. The
blend is sent when the pixel-pipe mode word's blend bit is set; an RGBA context only (a colour-index context sends none).

**Logic operation** (`__glCoPassLogicOp@0x6902cafa`): the GL enum minus `0x1500` in 31:28 (clear 0, and 1, and-reverse 2,
copy 3, and-inverted 4, noop 5, xor 6, or 7, nor 8, equiv 9, invert 10, or-reverse 11, copy-inverted 12, or-inverted 13,
nand 14, set 15); an enum outside the sixteen sends 0. The ROP2 table the display driver uses is in
[2d-blit-video.md](2d-blit-video.md).

**Stencil operations** (31:28 pass, 27:24 depth fail, 23:20 stencil fail): 0 `GL_KEEP`, 1 `GL_ZERO`, 2 `GL_REPLACE`,
3 `GL_INCR`, 4 `GL_DECR`, 5 `GL_INVERT`; an unknown enum gives 0. The first word then has the function in 19:16, the
read mask in 15:8 and the reference in 7:0; the second word's low byte is the write mask.

**Depth test word** (`0x936ae020`): the function in 31:29; bits 28:27 are the occlusion-count control the instruments
extension drives, 11 to start (initialise and enable), 01 while counting, 00 otherwise; the context field that holds the
state is `gc+0x2e1c4`. The remaining bits are zero. The depth-write enable and the depth-test enable are in the pixel-pipe
mode word (bits 30 and 29), not here.

**Fog colour** (`__glCoPassFog@0x6902cc3e`): the three colour floats times 255 plus 0.5, red in 31:24, green 23:16, blue
15:8; not sent in a colour-index context.

**Cull and face orientation** (`__glCoPassCullFace@0x69024320`, `__glCoPassFrontFace@0x69024378`): when face culling
is enabled the primitive mode word's bits 14:13 get 01 for `GL_FRONT`, 10 for `GL_BACK` and 11 for
`GL_FRONT_AND_BACK` (so bit 13 culls front faces and bit 14 culls back faces); with culling off both are cleared; an unknown cull or front-face enum leaves the bits as they were, and `__glCoFillStippledTriangle@0x69025634` rewrites the cull bits (`0x69025947`) while it draws. Bit 12
is set for `GL_CCW` (`0x901`) and cleared for `GL_CW` (`0x900`).

**Polygon offset** and **dither** have their own sections, [below](#polygon-offset) and [below](#dither).

## Polygon offset

What the OpenGL driver does with `glPolygonOffset`, read from `sgcoicd.dll` 5.2.4 for NT 4.0 (the Windows 2000 build's packet
emitter is the same routine with the same context offsets, `@0x69024a29`). The engine's side is the unknown at the end. GL meaning:
OpenGL 1.2.1 section 3.5.5 (offset `o = m * factor + r * units`, `m` the maximum depth slope of the polygon, `r` the smallest
resolvable depth difference of the implementation, `o` added to window depth in the range 0 to 1, then clamped to that range).

**The packet** (`0x932ac040`, register `0x499`, two payload words; `__glCoPassPolygonOffset@0x69024398`, read in full).
Established.

| Word | Content |
|---|---|
| 1 | the `factor` argument as an IEEE single, unscaled (context `+0x177c`) |
| 2 | the `units` argument (context `+0x1780`) times `r`, as an IEEE single (the product is formed in the routine, `r` at context `+0x4244`) |

`r` is the depth buffer record's `minResolution`, set once by `__glCoInitDepth@0x6902cfbe` as `1 / pow(2, bits)` (the disassembly
loads 2.0, converts the depth bit count `gc+0x2498` and calls the C library's `_CIpow`, then divides 1.0 by it,
`@0x6902d05c`..`@0x6902d06a`). So `r` is 2^-16 for a 16-bit depth buffer and 2^-24 for a 24-bit one, in units of window depth in
0 to 1. The 16-bit depth word is a floating-point code ([opengl-depth-stencil-fog.md](../../software/windows/opengl-depth-stencil-fog.md)),
so one step of it is not 2^-16 everywhere; the driver uses that one constant regardless. Inferred for the driver (only the instructions cited were read); the
reading that the constant is a deliberate stand-in is inferred too.
`glPolygonOffsetEXT` (`__glcoim_PolygonOffsetEXT@0x6902a8fa`) stores its bias divided by `r` as the units, so the packet's word 2
is the bias again. `glPolygonOffset` (`__glcoim_PolygonOffset@0x6902a8a2`) stores both arguments as given. Both then send the packet
at once, as do `__glCoUpdateHardwareState@0x6901918a` (called from `MakeCurrentRead@0x69019f84`) and
`__glcoim_PopAttrib@0x6902ab1a`, so the packet appears in every run, not only in those that call `glPolygonOffset`. In a default context both words are the GL initial values, zero; inferred (the
initial store was not traced).

**When the mode word's bit 28 (the vendor's `enDepthOffset`) is set.** Established for the enable test (`__glCoPickPhase1Procs@0x6903572a`,
`@0x69035949`..`@0x690359e5`, the depth test check at its start and the three enables from `@0x69035965`, read in full above); inferred for the bit's set and clear in `__glCoPickTriangleProcs@0x69034f4e` (`@0x6903517b`..`@0x690351a2`, the instructions cited). All of these together:

1. depth test is enabled and the context has a hardware depth buffer (`+0x245d`);
2. at least one of `GL_POLYGON_OFFSET_POINT`, `_LINE`, `_FILL` is enabled (enable-word bits 18, 19, 20,
   from enables `0x2a01`, `0x2a02`, `0x8037` in `__glcoim_Enable@0x6902b31a`) and the factor or the units is not zero. Without
   a nonzero value the three offset flags in the triangle-state word `+0x3d80` stay clear;
3. the polygon mode of every face that can be drawn is `GL_FILL` (`0x1b02`): front and back both, or the one that is
   not culled.

Any of the three enables is enough for the bit. The driver does not pick the enable that matches the fill mode, so with only
`GL_POLYGON_OFFSET_LINE` on and `GL_FILL` polygons, the engine offsets filled triangles, which OpenGL does not. The pick clears
bit 28 first (`and byte [gc+0x2db9f], 0xef` at `@0x6903517b`), so the bit follows the state at the last pick. A zero factor and
zero units, or no enable, never sets it, which agrees with logs that show the packet and never the bit.

**When the host applies the offset instead.** If an offset enable is on but the polygon mode is not fill, the triangle goes to
`__glCoRenderGenericTriangle@0x69024d04` and bit 28 stays clear. That routine reads which of the three offset flags applies to the
face's polygon mode, computes `m` as the larger of `|dz/dx|` and `|dz/dy|` from the three window vertices (GL's equation 3.6),
and adds `m * factor + r * units` to the window depth of all three vertices (the float at vertex `+0x48`), draws, and restores the
vertices (`@0x690250b8`..`@0x69025112`, disassembly-read). Inferred. The offset is in window depth floats before any encoding.

The words are the same in all three OpenGL driver builds, with the `r` computation, in [the dither, 4:4:4:4 and polygon offset page](../../software/windows/opengl-dither-4444-polygon-offset.md#3-polygon-offset): the product in word 2 is formed in single precision and `r` exists only for a context with a hardware depth buffer.

**What the engine does with the packet and the bit: inferred and unknown.**

| Item | Rating |
|---|---|
| Bit 28 on makes the engine add `m * word 1 + word 2` to the depth of each fragment of the triangle, with `m` per triangle | inferred: the driver pre-multiplies `r` into word 2 and passes the factor raw, which is exactly what equation 3.7 needs; the host path does the same sum |
| The slope measure (maximum of the two partial derivatives, or the square-root form, 3.5) and per-triangle versus per-fragment evaluation | unknown |
| The number format of the sum (window depth float, 24-bit integer, or the 16-bit code), rounding, and the clamp to the depth range | unknown |
| The sign convention when the viewport's depth scale is mirrored (the context's depth-reversal byte `gc+0x423e`, whose setter was not found; see [the viewport section](#viewport-and-coordinate-conventions)) | unknown: neither the packet nor the host path compensates the sign |
| Whether bit 28 changes lines and points the engine draws | unknown: only the triangle pick clears the bit, so it can still be set when a line or point is drawn after an offset triangle (inferred from the single clear site) |

Unknown: no shipped software or published source depends on these. Routes tried: the packet emitter, the pick routines and the
host triangle path in the NT 4.0 OpenGL driver, the Windows 2000 build's emitter, the display driver and the miniport (neither
sets bit 28), and OpenGL 1.2.1 for the meaning. Next route: a published depth read-back or a screenshot of coplanar decals from a
320 or 540 (review articles, forum posts, archived demos), none found so far. The seven SGI patent documents read ([family-comparison.md](family-comparison.md#7-sgi-patents-of-the-period)) say nothing about depth offset. An emulator may implement equation 3.7 with the maximum-slope form in window
depth floats, clamped, before the depth encode, and say so.

## Dither

What the OpenGL driver sends for `GL_DITHER`, read from `sgcoicd.dll` 5.2.4 for NT 4.0 (same routine in the Windows 2000 build,
`@0x6902d012`). The engine's behaviour is unknown beyond the published feature lists. GL meaning: OpenGL 1.2.1 section 4.1.7 (dither
selects, per colour component, one of the two framebuffer values next to the incoming value, as a function of the value and the
pixel's x and y only; disabled means truncation; initially enabled; appendix A.4 item 20 lets alpha be dithered differently or not at all).

| Fact | Rating |
|---|---|
| Pixel-pipe mode word bit 25 is `GL_DITHER` and nothing else: `__glCoEnableDither@0x6902c9ba` sets it (`or byte [gc+0x2db9f], 2` at `@0x6902c9c6`) or clears it (`and ... 0xfd` at `@0x6902c9cf`) from enable-word bit 3 (enable `0xbd0` in `__glcoim_Enable@0x6902b31a` and `__glcoim_Disable@0x6902bc64`), reads no colour format, depth, blend or alpha state, and sends the word only if it differs from the last one sent and the context's phase word at `gc+0x2448` is not 2 (its meaning was not traced) | established (read in full) |
| No other emitted packet carries a dither pattern, seed, matrix or rounding control; the 52 header values the driver emits were classified and none is dither state | established for the driver |
| The driver sets the bit the same way for every colour buffer kind it lists: 8:8:8:8 (32 bits), 5:5:5 (the 15-bit kind, no alpha), 4:4:4:4 (12 bits) and 8-bit colour index, and for every primitive type | established (it follows from the setter in the first row, which reads no format; [formats](../../software/windows/opengl-swap-points-formats-faces.md#the-display-drivers-pixel-format-list-escape-0x5d-and-the-accumulation-buffer) lists the kinds) |
| The word's other stages are independent bits. Blend is bit 23, logic operation 24, alpha test 22, colour write mask 26 and 27, fog 21; none of those setters touches bit 25, so a draw can carry dither together with any of them | inferred |
| Pixel transfers and copies that draw through the texture path to a colour buffer keep bits 31:21 of the current mode word, bit 25 included, so a `glDrawPixels` draws with whatever dither state the context has ([opengl-pixel-transfers.md](../../software/windows/opengl-pixel-transfers.md)). A host-to-tile transfer whose destination is a texture level builds the word from 0 (`0xc0000`, plus bit 20 with the colour matrix), so a texture upload is never dithered ([the page](../../software/windows/opengl-dither-4444-polygon-offset.md#1-dither)) | inferred |
| The driver's own span stores (points drawn pixel by pixel) set the mode word to `word & 0x4000000`, which turns bit 25 off, and dither on the host with a generic 4 by 4 ordered table ([opengl-swap-points-formats-faces.md](../../software/windows/opengl-swap-points-formats-faces.md#host-span-stores-and-the-dither-pattern)) | inferred; the table is generic code and says nothing of the engine |
| SGI's white paper lists "dithering for 5-bit RGB components" among the rasterisation features (page 3, [board-data.md](board-data.md#the-white-paper)); the datasheet (page 2, section "COBALT GRAPHICS CHIPSET") lists "Dithering for 4-, 5-bit RGB components" and the product guide (page 12, specifications) lists "Dithering for 4- and 5-bit RGB components" | established as the published statements (the white paper's wording): the engine dithers 4-bit and 5-bit colour components. That these are the 12-bit (4:4:4:4) and 15-bit (5:5:5) formats is inferred: they are the only colour formats the driver lists with components under 8 bits |
| The engine leaves a 32-bit (8-bit component) buffer undithered | inferred only from the three feature lists above, which name 4- and 5-bit components and nothing wider; no shipped software separates the formats (the driver sets the bit at 32 bits too) |
| Whether alpha is dithered | unknown: the feature lists name RGB components only |
| Matrix size, entries, which low bits of each channel are added or dropped, whether the pattern depends on x and y only, any seed or per-frame change, and rounding when dither is off | unknown |
| Position in the pipe relative to blend, logic operation and the colour mask | unknown. GL orders blend, then dither, then logic operation (section 4.1); nothing shows the engine's order |
| The host span path's 4 by 4 table as evidence for the engine | **not evidence.** [The host path](../../software/windows/opengl-swap-points-formats-faces.md#host-span-stores-and-the-dither-pattern) turns every engine stage off, bit 25 included, for the spans it stores and dithers on the CPU with SGI's generic ordered dither (the table is data of the generic span code, `@0x690f6168`); nothing in either driver ties its matrix, its 1/16 rounding or its channel set to what the engine does with bit 25. The Linux sources for this machine (the frame buffer driver and the platform code, 2.4.37 to 2.6.39) contain no engine code at all, and the seven SGI patent documents read for this family ([family-comparison.md](family-comparison.md#7-sgi-patents-of-the-period)) contain no colour dither; the only "dithering" in them is of the level-of-detail fraction in a minified-texture cache (US 6,104,415, col. 15, ll. 62-66), a different thing. Unknown |

Routes tried: the 52 packet headers; every store to the mode word in the OpenGL driver (only `__glCoEnableDither` sets or clears
bit 25 from state; the others copy the word, keep bits 31:21 for transfers or mask bit 25 away for host spans); the display
driver's mode-word immediates (none has bit 25, [nt-display-driver-video.md](../../software/windows/nt-display-driver-video.md));
the display back end's register set (no dither field); the white paper, the datasheet and the product guide (feature lists: the component widths above, nothing else); the pages here on the PROM's display set-up and the Linux frame buffer (no mention). The display driver's 8 by 8
dither is GDI's 8-bit palette brush (`DrvDitherColor`), computed on the host. A dithered pixel from the engine was never
published. Unknown: no shipped software or published source depends on the pattern. Next route: a published screenshot of a
gradient drawn into a 15-bit buffer on a 320 or 540 (review articles, forum posts, archived demos), none found so far.

Which colour buffers can be 4:4:4:4 (only an extended-list pbuffer, never a window), the two writers of colour type 3 and the setter's callers and
initial state are in [the dither, 4:4:4:4 and polygon offset page](../../software/windows/opengl-dither-4444-polygon-offset.md).

**Emulator choice, until then:** at 32 bits leave pixels undithered; for the 15-bit and 12-bit formats apply any ordered pattern that
depends on x and y and moves each component by at most one step, as section 4.1.7 allows; leave the index format alone or
truncate; document the choice as inferred.

## Viewport and coordinate conventions

What the driver sends for the viewport (`__glCoSetViewMatrix@0x69018dfa`, `UpdateViewport@0x690198ee`, both read in full)
fixes the coordinate space it expects. Established as what is written; the engine's reading is inferred.

- The six words of `0x0362a0c0` are x scale, y scale, z scale, x offset, y offset, z offset. The x scale is half the
  viewport width, the y scale is the negative of half the height (the engine's y runs down the screen: the driver flips it
  against the window height), the z scale and offset come from `glDepthRange` as
  `(far - near) * 0.49999997` (`0x3effffff`, so a window z never reaches 1.0 exactly) and `(far + near) * 0.49999997`
  (`__glCoUpdateDepthRange@0x6902cee2`, called from `___glcoim_DepthRange@0x6902cf7e`). When a depth-reversal byte in the
  context is set, each value is first mirrored (`max - x`, with `max` the context's `one` constant at `gc+0x250c`), not
  swapped, so the packet carries `(near - far) * k` and `(2 * max - near - far) * k`. A second writer of the same state exists:
  `__glUpdateDepthRange@0x690823fc` calls `__glSetDepthRange`, reached through `__glValidateZCount` from
  `__glGenericPickDepthProcs` (procedure slot `gc+0x3060`); whether it runs on the Cobalt path was not traced.
- The x offset is the viewport's left edge plus half its width, plus the float x adjustment, less `0.492`; the y offset is
  the window height less (the viewport's bottom edge plus half its height), plus the float y adjustment, less `0.508`.
  The adjustments are -1024.0 each: `__glCoCreateContext` stores `0xfffffc00` to `gc+0x2550` and `gc+0x2554`
  (`0x69019604`, `0x6901960a`), `__glEarlyInitContext` converts them to floats at `gc+0x2558` and `gc+0x255c`
  (`0x6907651f` to `0x69076533`), and `UpdateViewport` adds them (`0x69019920`, `0x69019956`). So the x offset is
  `left + halfWidth - 1024 - 0.492` and the y offset is `H - (bottom + halfHeight) - 1024 - 0.508`, which matches the
  miniport adding 1024 to the window origin it sends in `0x9845b020` ([packet-set.md](packet-set.md#window-parameter-packets));
  how the engine combines the two is unknown. The constants are at `0x69002680` (0.492) and `0x6900267c` (0.508): the
  half-pixel of OpenGL's pixel centres, offset by 0.008 (about 1/125 pixel) in opposite directions. The driver's
  `subpixelBits` is 6, so the engine is expected to take window coordinates with 1/64 pixel resolution; that the offset
  exists to settle ties in the engine's fill rule is inferred, and the fill rule itself is unknown.
- The integer adjustments also enter a range test (`0x69019a6c`) that decides whether the viewport lies inside the
  guard-band rectangle the host clipper assumes.
- Clip volume: guard-band factors come from the viewport and the viewport maximum of 2048 by 2048
  ([opengl-expectations.md](../../software/windows/opengl-expectations.md#limits)).
- The rasterisation rules proper (coverage, top-left or other fill convention, pixel centre, rounding of the fixed-point
  position, interpolation precision, the perspective correction of texture coordinates) are **unknown**: no shipped
  routine depends on them, and the host path that draws a fill itself (`__glCoFillAntiAliasTriangle`, the stipple and
  two-sided fills) sends window coordinates to the same vertex port the engine rasterises from.
  [questions/open-questions.md](../../questions/open-questions.md#texture-and-pixel-pipeline-what-the-shipped-software-does-not-settle)
  records what a model must choose.

## Clears

Two ways. A clear that needs the depth or stencil operations is drawn: `__glCoClearBuffers` sets the depth function
to "always" (`0x936ae020`, payload `0xe0000000`), the stencil registers (`0x938af040`, payload `0x2227ff00` OR a byte)
and the colour write mask, then sends the rectangle as vertex packets. A plain colour or depth clear uses the
hardware rectangle clear, `0x99ce00a0` (and `0x9e7200a0`, a second register bank, when `fastClear` is set), five words:

1. the buffer's descriptor word (`tlbDesc` of the clear request), so the clear names the buffer it writes;
2. a byte-enable mask for the 32-byte row;
3. the value to write (a colour in the layout of the buffer, or the depth);
4. the minimum corner as `y << 16 | tile column`;
5. the maximum corner, same form.

That is the order both builders write and the vendor's `CoClearModeReg` declares (descriptor, mask, value, start, end). The second bank (`0x9e7200a0`) is chosen by the context's `fastClear` byte
(`gc+0x2e2cc` (`fastClear`)), not by a second buffer.

The rectangle is in units of 32-byte memory rows: 32 pixels per column at 8 bits, 16 at 16 bits and 8 at 32 bits
(`coClearBuffers`, the part that builds the packets, and the miniport's `CoClearRect`, read in full). A rectangle that does not start or end on a
column boundary is split into a left edge, a middle and a right edge, and the edge packets carry a partial mask:
`-1 << (pixels * bits)` on the left, `-1 >> ...` on the right, where a pixel is 1, 2 or 4 mask bits. The driver's unit and mask
width are established from the two routines: 32-byte rows, and the mask carries one bit per byte of the row. What the
engine does with the mask and the unit is unknown; the white paper's 288-bit main memory bus and its "clear operations at
full memory bandwidth" are agreement, not the meaning.

## Pixel transfers and textures

- **Pixel transfers** (`glDrawPixels`, `glReadPixels`, `glCopyPixels`, and bitmaps) are done with the same packets: a
  primitive-mode word, vertex packets for the destination rectangle, the transfer parameters (`0x93cc0080`,
  `0x91ea2040`), the colour matrix (`0x944c42c0`) and the 4 by 4 scale-and-bias the white paper calls "4x4 color
  matrix for color space conversion, scale/bias, and component swizzling". The four context fields packed into the two
  parameter packets are the source type, depth, linear flag and descriptor id; the packet sequence of each routine, the
  colour-matrix words and the host formats' types are in
  [opengl-pixel-transfers.md](../../software/windows/opengl-pixel-transfers.md). The routines are `__glCoLinearToTileXfer`,
  `__glCoTileToLinearXfer`, `__glCoTileToTileXfer`, `coProcess*` and `coLoadLinearTlb`.
- **Texture images** reach texture memory by one of three routes, set out in [textures.md](textures.md#how-texels-get-into-texture-memory):
  by default through the engine (the vendor's `dmaXferTextures` is 1: a pixel-transfer packet sequence draws a linear host
  image into the tiled level, and the context's colour matrix converts channel order and depth), otherwise by converting into
  a host copy of the level first and then the same transfer (no routine of the driver stores into the tile pages by CPU,
  [opengl-texture-levels.md](../../software/windows/opengl-texture-levels.md#question-5-texel-order-inside-a-tile-and-tile-order-in-a-level)),
  and, only when a global that
  defaults to 0 is set (`vhdlLoadTextures`), through the packet `0x9ed380e0` (`coVhdlTexImage`), whose name says VHDL: a
  simulation hook with three caller words, a pixel count, the width and the corner pair. Read in full. The white paper's "memory management hardware for allocation of graphics buffers in
  system memory" and the miniport's translation table are the allocation side.
- **Texture level lifecycle.** `__glCoCreateTexLevel` computes the level's size (`coComputeTexLevelSize`), asks for
  pages, and, if the texture is currently bound, writes `0x97400020` with payload 0 before freeing the old pages.
- **Binding.** `coCreateTexBindPkt` asks the miniport (escape `0x57`, `CREATE_TEXTLBPKT`) for a prebuilt packet that
  loads the translation-table entries for the texture's pages (class `11` headers, built by `CoBuildTlbPacket`, which
  starts the body with a flush marker and ends it with a chain packet). The ICD replaces the marker at the start of
  the body with the chain header `0x97000040`; `coDispatchTexBindPkt` then ends the current node with a chain packet
  and stores the position words of the texture packet, so the texture packet runs between two ICD nodes. A bind is
  therefore made of chain packets, not of a register write from the ICD. The order of the jump into the packet and the
  return is not decoded. Texture addressing, filtering and wrap modes are not packets of their own in anything
  read: the texture parameters go in the two packets `coSetTexParam` writes, `0x91ea2040` and `0x93cc0080`, whose fields are all
  decoded in [textures.md](textures.md). The vendor's
  types for them are the texture environment and the texture-generator parameters (format, filters, wraps, map size,
  level of detail and border colour: [packet-set.md](packet-set.md#the-vendors-register-word-types)); this page calls
  them "transfer parameters" because the pixel-transfer routines load the same two packets.
- **Texture memory and unified memory addressing.** Buffers and textures sit in 4 KB-multiple pages named through the
  engine's translation table, 2048 entries of 8 bytes at `0x8000` ([graphics-engine.md](graphics-engine.md)), with
  the 64-entry buffer descriptor table at `0xc000`. The white paper says the pages are "organized linearly (without
  tiles)". An entry is a 4 KB page frame number and the descriptor carries the buffer's first slot and tile geometry
  ([packet-set.md](packet-set.md#texture-table-packets-class-11)). The packet pool is descriptor 0, so packet fetch goes
  through the table too (`CoInitHw` loads the pool's pages into it); that pixel and texture accesses go through it is the
  same reading, inferred.

## Unknown, with the route

- What the engine does with the attribute-presence mask in the vertex header, and with a port A vertex that has no z.
  The drivers' side is read ([packet-set.md](packet-set.md#instance-bits-per-block)); no shipped software or published source depends on the engine's side. Would be settled by the Cobalt engine specification, which is not published.
  The per-mode table of which words a port A and a port B vertex carry, the viewport and origin arithmetic and the
  lighting words are in [opengl-triangle-path.md](../../software/windows/opengl-triangle-path.md).
- What the flush marker does, and what the engine does with every field the vendor's types name but no routine sets
  (mode-word bits 12:0 are declared reserved). No shipped software depends on either; [packet-set.md](packet-set.md#engine-register-file-class-10) records why the marker's meaning is unknown (the miniport never touches its register). Would be settled by the Cobalt engine specification.

## What must be exact and what may be approximated

For a model of the engine that runs the shipped OpenGL driver and display driver. Grades are the repository's three.

| Item | Class | Why | Grade |
|---|---|---|---|
| Header decoding: class, `A`, `B`, count, instance; vertex port word order and the attribute-presence mask | exact | every packet the drivers write is parsed by these | established (what the drivers write), inferred (engine) |
| Descriptor and translation-table words, tile geometry of levels and buffers, class-11 table loads | exact | the drivers allocate memory by them and the kernel driver reads the packet pool through them | established (what the drivers write), inferred (engine) |
| Format words: type, depth and id of colour, depth and texture buffers; the colour byte order (red in the top byte at 32 bits) | exact | the display driver writes the screen through them | established (what the drivers write), inferred (engine) |
| Link words, chain packets, serial numbers, stop interrupts, the context-switch handshake | exact | [graphics-engine.md](graphics-engine.md) | established (what the drivers write), inferred (engine) |
| Comparison, blend, logic-operation, stencil and cull codes and the occlusion control bits | exact | GL state the drivers rely on; the codes are in the tables above | established (what the setters write), inferred (engine) |
| Texture filter, wrap, environment and level-of-detail codes, GL-format-to-type mapping, linear-source uploads | exact | [textures.md](textures.md) | inferred (what the drivers write, as [textures.md](textures.md) grades each code), inferred (engine) |
| Rectangle clear and copy with the valid mask, the stipple and styled-line repeat words | exact | the 2D paths of the display driver | see [2d-blit-video.md](2d-blit-video.md) |
| Coverage and fill convention, 1/64 pixel rounding, attribute interpolation precision | approximable | no shipped routine reads a pixel back to depend on them; an exact-pixel guest check would | unknown |
| Filter arithmetic, level selection, blend rounding, dither, perspective correction | approximable | same | unknown |
| Texel order inside a tile, channel order of type 5 | approximable while the model reads back what it wrote | the driver never reads a level back through the engine | unknown |
| The 16-bit depth representation and precision, polygon-offset arithmetic | approximable | not shown | unknown |
| Throughput, packet fetch timing | approximable | only the stop and idle handshakes are observed | inferred |

