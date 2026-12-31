# Vektortool

**From vector to object.** Draw. Embroider. Laser-cut. 3D-print.
Free. No install, no account, works offline. A vector graphics editor that runs
entirely in your browser - a single HTML file, no server.

➡ **[vektortool.app](https://vektortool.app)**

Examples of what can be drawn and made, with project files to open (in German): **[vektortool.app/demo](https://vektortool.app/demo/)**

![Vektortool](preview.png)

## Release status

The 31 December 2026 release uses the tested `VT-20261230-local-r63.3` build
(the local identifier is retained so the released application stays byte-identical
to the tested file; SHA-256 `d1626d2cab2ed43a0cd0300720f6fe1cb6e9e22f8a35282308a78dead09312db`).
r63.3 fixes faults found by reviews of the laser and drawing export, of the editor core, of the image tracer and of the
embroidery file formats, and makes the accessibility findings rated high operable with the keyboard. For the laser, a
perforation from an imported SVG was cut through, edges of different length were cut twice, and shapes with 64 or more holes
were refused. In the editor, open lines rotated twice as far as dragged, curves were deformed when rotated or flipped, and
text on a path disappeared with its path. In embroidery, the underlay of a filled area was stitched on top of the finished
layer where two parts of the area touch (366 mm in 24 of 408 test shapes, now none), a closed satin outline could lose the
band on its closing edge, and a positive pull compensation now leaves 0.2 mm free at narrow gaps instead of switching between
no extension and the full one.
A spoked wheel with wide spokes as a wide outline has 3 thread trims again instead of 9.
Embroidery files change in these cases, in tracings of semi-transparent images or with smoothing, and in the colour list of
PES and PEC, where different colours no longer share a Brother thread number. Single shapes with touching parts need more
thread trims than before. The embroidery view shows a hint when shapes are stitched differently from how they are drawn. The
image tracer keeps the colours of semi-transparent areas and traces white logos on a transparent ground. The settings of a
shape, the stitch order, the context menu, the line style tiles and the textures can be operated with the keyboard, and the
stitch settings scroll at 200 % zoom in windows up to 520 px high. 804 translation cells are corrected in all 31 languages
(by AI models, not checked by native speakers). On touch devices a quick short drag at the rotation handle over a small
neighbouring shape now selects that shape instead of rotating. Nothing in this release has been tested on an embroidery
machine, on a laser, in real Safari, on a touch device or with a screen reader.
r63.2, released on 30 December, fixed faults found by reviews of the embroidery core, of loading and import, of the
translations and of accessibility: spoked wheels and gears were stitched as a disc, rectangles with a radius and stars with
rounding got sharp corners, imported paths with crossing subpaths lost area, automatic saving could store a state that did not
load again, and a font name in a project file could trigger a request to a foreign server. It also reduced the thread trims of
connecting stitches.
r63.1, released on 28 December, fixed three faults found by independent tests of r63 and of its candidates: a slit in a filled
area was stitched shut when a positive pull compensation was exactly half as wide as the slit, the user's own drawing could be
changed unseen while an imported embroidery file was shown, and connecting stitches were sewn across open gaps inside a filled
area.
r63, released on 26 December, corrects the order of underlay and fill in embroidery (in some shapes the underlay was
stitched on top), collects outlines of one colour into fewer colour changes, makes a positive pull compensation work, fixes text
that Firefox sometimes stitched in a substitute font, and tidies the embroidery view. The stitch test card is translated, and
its labels are stitched as running-stitch lettering. Embroidery has not yet been tested on a physical machine.
r62.3, released on 25 December, fixed the stitch test card, which showed nothing after it was generated because its labels
used a font that is not embedded.
r62.2, released the same day, fixed faults found by operating the tools through the interface and inspecting the
results (not every tool was covered, see the changelog): the spoked wheel was cut twice in laser and DXF files so the hub fell
out, tracing an outline could add a loop that blocked the laser export, PES and PEC files with more than 256 colour blocks were
unreadable, line styles with varying width broke apart at corners, radial mirror copies were turned the wrong way, and aligning
took groups apart.
r62.1 (24 December 2026) fixed interface and translation faults found by an independent test of the live site and added licence
and privacy information.
r62, released the same day, split satin lettering from 10 mm into satin columns with a new core, added mitres at sharp
satin corners, stitched the outer ring of spiral fills completely, showed the numbers of the exported file in the embroidery view,
made the controls of the main view, the panels and the dialogs at least 44 px on touch devices (the handles on the
drawing area are 28 px) and kept Save visible in right-to-left languages on narrow windows.
r61.1 repaired fill stitch faults found by random testing, made the undo history use far less memory and fixed six small interface
faults.
r60 changed only the groundwork: undo skips empty steps after number fields, the embroidery cache recalculates for every setting
that changes stitches, and project files carry a format number with a notice for projects from newer versions.
r59 split satin lettering into strokes where this is safe (fewer trims, less stacked thread), tied in and off every thread section
of traced line drawings and photos, split long stitches into equal parts, left out specks below 1 mm in traced line drawings
while keeping dotted lines, and added running stitch for small lettering.
r58.1 brought satin lettering, satin outlines, running and bean stitch, fills and traced photos closer to Ink/Stitch 3.3 and fixed
faults of r56: satin outlines of shapes with holes, missing pieces in narrow satin bands, holes in traced photos, the EXP start stitch
and unreadable very large projects. Traced photos need well over half fewer trims.
r56 brought embroidery closer to Ink/Stitch 3.3: fill angles are counted counterclockwise, every fill gets an
underlay, satin bands are a true zigzag (new satin shapes twice as dense), and traced photos need fewer trims
and leave less loose thread on top. Projects from older versions are converted once when opened; r56 files
opened in older versions show mirrored fill angles and half-density satin.
r54.2 fixed layout problems with long translations, right-to-left languages and small screens,
limited very large imports and added a Content Security Policy.
r54.1 restored the anonymous visit counter of the web version.
r54 closes three ways for dropped text and embroidery files to insert active content,
revises the translations in all 31 languages, keeps embroidery caches out of the undo
history and autosave, and raises the laser point limit for engraving areas.
r53 makes embroidery reproducible on every device (work-based limits, software letter raster),
cuts the fill bucket exactly at line centres and adds smaller usability fixes.
r52 plans satin lettering word by word (jumps 310 → 257, trims 218 → 182 on 30 words),
fixes the satin offset at its root, drops the white background in the image tracer,
engraves black areas and cuts their outline in the laser export, and brings all new
texts to all 31 languages.
r51a exports pattern generator parts as laser cuts again instead of engraving.
r51 fixes the embroidery window (Ctrl+Z no longer deletes the last shape), mirroring with
tilt, mirror copies in the layers panel, touch context menu and handles, and the laser export,
and keeps satin lettering within 0.25 mm of the letter outline.
r50 brings usability fixes from a structured test of r48: multiple selection, focus and
shortcuts, open drawings, double click in Chromium and on touch, text editing, panel values,
undo, Escape and keyboard focus, zoom, boolean operations, node tool, import and export,
image tracer, pattern generator and toasts. Stitches are unchanged.
r49 rebuilds satin lettering: strokes come from a triangulation of the glyph outline
(chordal axis) instead of a pixel skeleton, columns are a true zigzag, narrow columns are
no longer split, and satin text gets 0.2 mm pull compensation and underlay from 1.0 mm
(252 letters in 12 fonts: jumps 784 → 525, stitches outside 43.6 → 4.2 mm).
r48 gives the font size slider the full panel width, so text can be enlarged again.
r47 sews thin outlines as running stitch, splits satin only from 7 mm with alternating
offsets and turns imported wide lines into satin bands, as drawn lines.
r46 speeds up the fill-area checks (longest calculation block 2.1 s → 1.4 s in Chrome) and
stops satin stroke-end extensions at hairline tapers.
r45 sews short jumps only over sewn area, imports SVG `use`/`symbol` references, spreads
satin stitches at tight inner corners and roughly halves the fill calculation time in WebKit.
r44 sews same-colour moves under 3 mm as stitches, drops tiny satin patches that cost a
jump and speeds up the final routing check in WebKit.
r43 keeps satin stitches parallel at obliquely cut stroke ends (no more fan into the corner).
r42 brings large traced motifs back to the r37 calculation time, sews moves under 1 mm
as stitches instead of jumps, splits long single travel stitches and uses English layer
names in laser files.
r41 adds a laser and cutting-plotter export (xTool Studio, LightBurn, Silhouette
Studio; red hairline = cut, black = engrave) and two-colour outline tracing for it,
a link to the Design und Technik website in the status bar, the classic four-row
tatami stagger, and fill routing that hides travel under rows sewn later. Tatami and
outlined lettering choose per letter between routing variants. Over six outlined
fonts, visible travel across finished rows falls from 218 mm (r37) to 34 mm, close to
Ink/Stitch 2.2.0 (35 mm).
r37 improves embroidery routing and lettering: the final material check reroutes
stitches through the interior instead of cutting them into jumps, the underlay and
travel around holes take shorter interior routes, tatami and satin text are sewn
letter by letter, satin text gets a centre-walk underlay, and crossings in script
letters (such as the looped "t" of Pacifico) become clean columns, and satin stitches
follow the cross-section of the stroke, so thick bowls no longer fan. Over five test
texts satin trims fall from 51 to 32 compared with the state before these changes, and in a comparison of 16 shapes with Ink/Stitch
no Vektortool shape has stitches outside. r31 reworked fill-stitch routing: rows at sharp corners reach the edge again,
travel runs just inside the outline instead of on it, stitches that graze an
inward-curved edge are bent inward instead of being cut into chains of short
jumps, and the underlay leads into the fill without a trim. For a traced gecko
this reduces jumps in the needle points from 260 to 49 and trims from 3 to 1.
The pattern generator starts with "Fill canvas" and keeps a free gap between
scale arcs. r30 made the paint bucket cover the clicked area completely (no fringe of the
old colour, fill placed below the lines and reaching to their middle), adds
a "Smooth edges" switch with its slider to outline tracing, keeps the tracer
preview zoom while adjusting, and shows colour groups in a second column. r29
adjusted the tracer interface
(colour count on its own line, clearer colour family option, fill option visible
in outline tracing). Both build on r28, which
repaired findings of an independent re-verification of r27: SVG
files with gradient or pattern paint are imported again, import notices name
the actual cause, Gecko no longer stitches path-text characters the browser
does not draw, heavy fills are no longer locked by a 5-second time limit in the
background calculation, late camera streams are stopped, and 59 messages are
translated in all languages. See the changelog for scope and limitations.

The releases were tested in isolated Chrome, Firefox and WebKit profiles with
actual saved browser downloads and independent machine-file decoding. Every
embroidery file that r27 produced in these tests is byte-identical, apart from
the corrected Gecko path-text overflow cases; r29 and r30 output is byte-identical
to r28. r31, r37 and r41 change routing on purpose; their files were compared with the
previous release by coverage, stitches outside the shape, jumps, trims and short
stitches, and r37 and r41 also with Ink/Stitch 2.2.0. r37 and r41 were tested in Chrome and WebKit only. These are targeted repair checks,
not exhaustive browser or machine certification.
Direct paste into the tested macOS Inkscape 1.2.1 remains unsuccessful; selected
artwork can instead be saved with Ctrl/Cmd+Shift+C for SVG file import.

Remaining work includes complex-image and large-text calculation limits, SVG
typography, gradients and `use` references outside the supported subset, broader
device/target-application checks including LightBurn, and physical machine/material
trials. Worker execution improves responsiveness, not total calculation time.
Fine lettering can still contain many short stitches and jumps. Very
small subpaths inside otherwise valid compound objects can still disappear on
the machine grid. There is no manufacturing approval. Existing projects are not
silently cleaned, and previously saved hidden objects are not automatically
unhidden. Back up important work and inspect exports in the intended target
application.
Pushing `main` automatically deploys `vektortool.html` to GitHub Pages.

## What it does

- **Draw** - shapes, paths, freehand, text (also on a path), mirror/repeat, layers
- **Fill** - flood a connected visible colour into a separate vector shape,
  with adjustable tolerance; originals stay unchanged
- **Trace images** - turn a pixel image into vector paths (tracer) plus outline mode
- **Embroider** - stitch types, stitch order, export as an embroidery file (DST/PES)
- **3D printing & laser** - pattern generator (origami and more) and SVG templates
  to extrude in a slicer or cut on a laser cutter
- **Box generator** - finger-joint boxes for laser cutting

Save editable work as **SVG (project)**. It embeds all canvases, hidden objects,
fonts and settings. For sharing visible artwork without this extra project data,
choose **SVG graphic** instead. Existing `.linea` projects can still be imported.

## For school and workshop

Made for school, FabLab and hobby use: **no sign-up, no cloud**, works offline.
Your drawings stay on your device. The web version counts visits anonymously with GoatCounter (no cookies), and the host GitHub Pages logs IP addresses for security, see [PRIVACY.md](PRIVACY.md). The interface is available in German and more
than 30 other languages.

## Use it locally

The app is a single file. Open the info panel (ℹ), download the file and open
`vektortool.html` in your browser. It works fully offline. The downloaded file does not count visits, and your
drawings never leave your device.

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)
- free for non-commercial use. © Lukas Jordi.

Files and objects you make with Vektortool are yours to use and sell, see [LICENSE.md](LICENSE.md).
Third-party fonts and libraries: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
