# Changelog

## 28 December 2026 — r63.1

Release build `VT-20261226-local-r63.1`, byte-identical to the tested local file
(SHA-256 `bea24a1162a0d6614fabfc7e345fc2a212d377309608b78868653ea1dd66c15f`).
r63.1 fixes two faults that a test of r63 with ChatGPT found, a third that a second independent check (Codex) found in the
first candidate, and several smaller ones found while fixing them. Embroidery files differ from r63 in two cases. First, filled
areas with a positive pull compensation that have a narrow gap, slit, hole or inward corner (a heart, a star, the toes of a
gecko): there the row ends and the connecting stitches between them move. Second, with any pull compensation, places where a
connecting stitch used to be sewn across an open gap: there the thread now takes a small detour inside the area or is trimmed.
Shapes without gaps, holes or notches are stitched as before. The stitch cache version stays 287.

Embroidery, fixed:
- A slit closed with a positive pull compensation. If a gap inside a filled area was exactly twice as wide as the value (for
  example 0.6 mm at +0.30 mm), both sides were extended until they met in the middle. The slit was stitched shut, and one side
  became irregular because end points on the same spot were dropped. A row end is now only extended if at least 0.2 mm stay
  free afterwards, measured along the stitch row (with slanted rows the clearance across the slit is smaller, about 0.17 mm at
  45 degrees). Otherwise that end stays where it is. The outer edge grows as before. Present since r63.

- Connecting stitches were sewn across open gaps inside a filled area: across a 0.6 mm wide ring gap between an island and
  the area around it, diagonally across the corners of holes, across the notch of a star. Two causes. With a positive pull
  compensation, the final check treated every point up to the value beside the outline as material, for all stitches and not
  only for the row ends. Without it, the check correctly set a jump, but the export sewed every jump shorter than 3 mm inside
  one shape as a stitch. Now only the extended row ends and the turns between them may lie outside the area. A connection that
  would leave the area by more than half a thread width (0.175 mm) is sewn with a small detour inside the area, or else trimmed and tied
  off. A connection that a shape stitched later covers stays as it was. Present since r63 with a positive value, longer without.

Embroidery view, "View only" (an imported embroidery file is shown):
- The stitch order of the user's own drawing stayed operable while an imported file was shown. Settings, visibility and order
  of the own shapes could be changed without the change being visible. The list is now hidden in this state, and an open
  settings popover closes when a file is imported.
- Undo and redo, pasting, dropping a drawing onto the window and the hoop selection changed the own drawing in the same state.
  They are blocked while an imported file is shown. Dropping another embroidery file still shows that file. Anything else is
  rejected as a whole, including text or a drawing that comes along with an embroidery file.
- "Back to my drawing" with an empty sheet, or with all shapes hidden, kept counter and statistics of the imported file, or
  did not lead back at all. The view is now reset to the empty state.
- The same embroidery file could not be imported twice in a row. The second attempt did nothing.
- The Backspace key no longer leaves the embroidery view in browsers that treat it as "back".

Dropping files onto the embroidery view:
- A rejected drop now says what can be shown here (DST, PES, EXP, PEC). The dashed "drop here" hint no longer stays visible.
- A text file or DXF dropped onto the embroidery view ended in "DST export failed". Files that are not embroidery files are now
  turned away before the reader. A read error is called a read error, and the view keeps showing what it showed before.
- Of several embroidery files dropped at once, the first is shown and the others are named. An embroidery file without
  stitches is reported. A file without a file extension is no longer accepted in the embroidery view.

Known limits:
- New: more thread trims where connecting stitches used to cross something. Simple motifs are hardly affected (65 trims
  instead of 61 over 42 test cases, gecko and star at default settings as before). Traced photos get about 15 percent more
  trims (4092 to 4704 over the ten test images, the stitch count rises by 0.4 percent), lettering one or two per text. Counted
  on three photos, 197 of 257 new trims replace a thread that used to lie across an already stitched area of another colour,
  16 one across bare fabric, and 42 are unnecessary because a later area covers the place anyway. Shapes with many narrow
  notches are hit hardest: an extreme needle-shaped star in a random test went from about 14 jumps to 35 to 41. A narrower rule
  for the unnecessary trims and a route along the edge inside the area are prepared for r63.2.
- Gaps narrower than the thread (0.35 mm) are still sewn over.
- The extension at a gap is all or nothing: a row end is extended by the full value or not at all.
- The rule for row ends applies to gaps inside one filled area. Two separate filled areas that lie closer together than twice
  the pull compensation still meet. Connecting stitches between two separate shapes of one colour are still sewn below 3 mm.
- The contour fill style with a positive pull compensation is not corrected.

Checked: fixed tests for all three faults (slits of 0.40 to 0.90 mm at 0 and 45 degrees and mirrored, attempts to change the own
drawing in "View only", the way back without stitchable shapes, connecting stitches at a ring gap, slits and a star measured in
the exported file) in Chrome, Firefox and WebKit, each with a counter-check that the test fails on the old behaviour. Six
independent reviews by non-authors, one of which measured 111 embroidery files of 20 motifs with its own reader. Two further AI
models (ChatGPT, Codex) checked the candidates; Codex measured the files with its own reader and its finding is the third fault
above. PES, PEC and EXP carry the same stitches, jumps and trims as the DST file. A project saved with r63 is recalculated.
Not checked: real Safari, a stitch-out on a machine.

The full regression in Chrome, Firefox and WebKit against r63 (78 test runs, none failed): 1605 exported files are identical,
160 differ as intended, all in tests with traced images, the gecko, the stitch matrix, lettering and islands, each listed with
its reason. The fill fuzz test reports two new severe findings of its jump rule, both at the needle-shaped stars named above.
The time to calculate the stitches of a traced photo is the same as in r63 within measuring accuracy.

## 26 December 2026 — r63

Release build `VT-20261226-local-r63`, byte-identical to the tested local file
(SHA-256 `d389cd0e7fb3d7d61a67fd128834f6196a7e47fcb902cbe20f306109eb295481`).
r63 corrects the order of underlay and fill, tidies the embroidery view and fixes a font fault in Firefox. Embroidery files
differ from r62.3 where a change listed below applies: filled areas next to other objects, designs with several outlines of
one colour, a positive pull compensation, satin lettering made of a single run, running-stitch lettering and the test card.
Everything else is stitched as before. The stitch cache version is 287.

Embroidery, fixed:
- Underlay on top of the fill. In some shapes the underlay of a filled area was stitched after the top layer and would have
  been visible on the fabric. Route planning turned the whole run of a shape around to shorten the way to the next shape, and
  underlay and fill are one run. On the standard test card this hit 3 of 16 fields, with a fill angle of 45 degrees all four
  shapes of a test design, in a mirrored group 14 of 30 parts. The underlay now always comes first. The price is travel only:
  about 6 % more on the test card and on the mirrored group. Jumps, trims and stitch counts stay the same. Present since r32.
  Found by an analysis of exported files with ChatGPT.
- The same for satin lettering that is stitched in a single run: its running stitches under the satin could end up on top.
  Such a run is no longer turned around.
- Running-stitch lettering lost the first stitch of every part. Short parts vanished: accents, the hyphen, dots. A zero stayed
  open. The first stitch is now there, as it already was for running-stitch lines. Present since r56.
- A very small dot in lettering is stitched as a small cross (0.44 × 0.44 mm) instead of a single dash, so that it holds and
  stays visible.
- Text stitched in a substitute font in Firefox. Right after loading the page, Firefox had sometimes not loaded the embedded
  font yet, and text was then calculated with a system font. The same design gave three different files in ten runs. The font
  is now loaded before text is calculated, and stitching waits for it, for at most 8 seconds. If loading fails or takes
  longer, the existing message appears instead of stitches, and a new attempt is possible. Present at least since r26.
- No export while an imported embroidery file is shown. The export would have written the user's own drawing, not what was on
  screen. The message names "Recalculate" as the way back.

Embroidery, changed:
- Fewer colour changes. Outlines of the same colour are collected, as long as nothing that lies above in the drawing ends up
  below. A mirrored group now has 6 colour blocks instead of 60, a design of 130 circles 2 instead of 260 and can be saved as
  PES and PEC again. The price is longer travel (85 to 128 % in the large cases) and one trim per saved change. A stitch order
  set by hand is followed exactly as before.
- Positive pull compensation now works. A positive value lengthens the rows of the top layer beyond the edge by that value at
  each end, up to 0.5 mm. The underlay does not grow. Until now positive values were cut to zero. The default stays at
  −0.10 mm, so designs without a positive value are stitched exactly as in r62.3. There is no extension at a row end whose gap
  to the next segment is smaller than twice the value, and text with a fill stays limited. The hint next to the field says so.
  The hoop check and the file dimensions use the stitched size. Which value suits which fabric can only be found with a test
  stitch.

Embroidery view:
- The stitch order lists shapes by name ("Rectangle 2", "Text "Lena"") instead of numbers.
- The sections for fills, lines and text appear only if the design contains such objects.
- An imported embroidery file is marked "View only", with a button back to the own drawing.
- Fine controls sit behind "More settings" in each group, collapsed at first. A mark shows how many were changed.
- "Centre design" and "Fit to hoop". Fitting scales the drawing itself, says so in a message and can be undone in one step. It
  uses the stitched size and the hoop check of the app, also for the oval hoop.
- The section headers say what they act on ("All fills (4)") and how many objects were set individually. A gear opens the
  settings of one object.
- The section controls no longer overwrite values that were set for a single object. Such objects are skipped, the header
  counts them ("2 differ"), and "align" brings them back to the value of the section.
- "Stitch points" distinguishes the layers: needle points of the underlay are small and grey. Before, underlay, top layer and
  edge points were all drawn alike, which made a regular fill look irregular.
- The space bar on a button of the embroidery view now presses the button instead of starting playback.

Stitch test card:
- The dialog is translated into all 31 languages. The stitched labels follow the language of the interface for the 19
  languages in Latin script and Vietnamese, with umlauts and accents. For the twelve other languages they are in English.
- Values with a decimal comma are read correctly ("2,5, 3,0, 3,5, 4,0" gives four columns).
- An empty or invalid value field is reported at once and "Generate" is disabled.
- A long title is no longer shrunk below 3 mm. If it still does not fit, it is shortened.
- The labels are stitched in running-stitch lettering and from 4 mm height. With the standard values the card no longer
  triggers its own warning about small lettering.
- The dialog is wider, long axis names in the selection list are no longer cut off.
- The sentence comparing the card to a laser test matrix is removed.

Other:
- Borders of input fields have a contrast of at least 3:1.
- The line style "Wavy" no longer grows with the stroke width above 4.
- SVG import keeps shapes that have an opacity. They are drawn opaque and the message counts them.
- Opening a file of 300 kB or more shows a loading indicator.

Known and open:
- With text that has a fill, a positive pull compensation stays without effect. The field shows the value entered and the hint
  says "limited".
- In "3D thread" the underlay threads are drawn above the top threads where the fill is loose. The view draws in the order of
  the file. This concerns the picture only and was so before.
- If the language is switched while the test card dialog is open, the selection list keeps the old language until the dialog
  is opened again.
- DXF export still stops when the drawing contains text.
- The new help texts were translated by machine and not checked by native speakers.
- Embroidery has not been checked on a physical machine.

Verification: every change was reviewed by a session that did not write it, with exported DST and PES files read by an
independent decoder. Findings were fixed and checked again. Full regression on the release file in Chrome, WebKit and Firefox
(77 test runs, 26 December 2026): of 1770 compared files 132 differ from r62.3 and 6 are new. The 132 are embroidery files of
designs with fills next to other objects (38 files each in Chrome and WebKit in the material test, the gecko in Chrome and
Firefox, two traced motifs, one fill with outline) and of the seven designs with a pull compensation of +0.2 mm in all three
browsers. The 6 new files belong to the import case with opacity, which was refused before. As a cross-check the nine
stitch tests were repeated with the r63 stitch changes switched off: all their embroidery files are byte-identical to r62.3.
Saved project files are unchanged, and ten designs give byte-identical files when calculated twice and with a four times
throttled CPU. Three checks of the regression now fail on purpose and will be adapted: the import of partly transparent
colours (was: refused), "no stitch outside the shape" with positive pull compensation, and a fixed reference file for one
fill with outline. Known deviations are unchanged: one case of SVG text per browser (T03), the format label with direction
marks in right-to-left languages (T12), the travel length of one small tatami text in Firefox (T23) and one backup-download
check (T01b) that depends on timing. A smoke test operated 362 controls of the interface in Chrome and found no fault. The
fill controls of the embroidery view, which it does not reach, were operated separately and behave as in r62.3. Not checked:
the section controls with individually set objects in WebKit, the smoke test in Firefox and WebKit, and embroidery on a
physical machine.

## 25 December 2026 — r62.3

Release build `VT-20261225-local-r62.3`, byte-identical to the tested local file
(SHA-256 `0c0ebd5d3094e842163b72d76cec52c2acadbe4a80bfc097f5425fea266a87d2`).
r62.3 fixes one fault and corrects three statements in earlier entries. Stitching is unchanged: embroidery files are
byte-identical to r62.2, and the stitch cache version stays at 286.

Fixed (fault in r62.2 and earlier, at least since r59):
- The stitch test card ("Test pattern (test card)" in the embroidery view) showed nothing after it was generated. Its labels
  were set in Arial, which is not embedded in the app, and the embroidery preview refuses fonts that are not embedded. So no
  field got stitches, nothing could be exported, and the message "Font Arial is not available" appeared. The labels now use the
  embedded font Nunito. Without labels the card already worked. Reported by the author himself; no test had operated the card.

Corrections to earlier entries:
- r62.2 said that every tool was operated through the interface. That went too far. Grid and snapping, smoothing, curve
  conversion and hatching were not checked, and the test card was listed as checked although only its creation in a new tab
  had been looked at, not its preview.
- r62.2 said that every commit was reviewed with before-and-after pictures in three browsers. The wheel export for laser and
  DXF was reviewed in Chrome only, and the tracing fix in Chrome and Firefox.
- r62 said that every control is at least 44 px on touch devices. The handles for scaling and rotating on the drawing area
  are 28 px.

Verification: the fix was reviewed by a session that did not write it, in Chrome, Firefox and WebKit, with all hoop sizes of
the dialog, one axis only, without labels, and label heights 3 and 12 mm; the exported DST and PES files were drawn with an
independent decoder. Full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 25 December 2026): all
842 embroidery files are byte-identical to r62.2, saved project files are unchanged, and ten designs give byte-identical files
when calculated twice and with a four times throttled CPU. Known deviations are unchanged: one case of SVG text per browser
(T03; a layout difference in Chrome and Firefox, in WebKit the embroidery preview of partly overflowing text on a path is
refused), the format label with direction marks in right-to-left languages (T12), the travel length of one small tatami text
in Firefox (T23) and one backup-download check (T01b) that depends on timing. Embroidery has not been checked on a physical
machine.

## 25 December 2026 — r62.2

Release build `VT-20261225-local-r62.2`, byte-identical to the tested local file
(SHA-256 `802dc99295194bfb0df7c21a4b1c75d6af111cbb757c5730effd6811cdaa1ac7`).
r62.2 fixes faults found by looking at results instead of only checking that a file was produced: every tool was operated
through the interface, and the exported files and screenshots were inspected and measured. Stitch planning is unchanged:
embroidery files are byte-identical to r62.1, and the stitch cache version stays at 286.

Fixed (faults in r62.1 and earlier):
- Laser and DXF: the spoked wheel was cut twice at every spoke root (two lines 0.05 mm apart), so the hub fell out. Wheels are
  now exported as one part with separate closed contours, each line once. Wheels with crossed spokes from older projects are
  covered as well.
- "Trace outline" with "Two colors" and "Smooth edges" could add a small loop at a sharp corner. The shape then counted as
  self-intersecting, the laser dialog saved nothing and the DXF export stopped. The corner is now rebuilt without loop or spike.
  Only contours with such a loop change, all other tracing results are unchanged.
- PES and PEC with more than 256 colour blocks were written with a wrong colour count in the header and could not be read
  correctly. These two formats are now refused above the limit with a message, DST and EXP remain available. Files up to the
  limit are byte-identical.
- Line styles with varying width ("Thick→Thin", "Thin→Thick", "Bulbous", "Calligraphy") broke apart at corners into
  shifted wedges with gaps. They are now joined at corners, very sharp corners are flattened. "Bulbous" had no effect on a
  straight line of two points and now swells along its length.
- Radial mirroring with "Axis mirror": the mirrored copies of rectangles, stars, polygons and ellipses were turned the wrong way
  with 5, 6 and 8 axes, and rectangles, stars and polygons were rotated twice. Copies are now true mirror images, and the guide
  lines show the actual mirror axes.
- Align and distribute took groups apart when aligning to the selection, and used the unrotated frame of rotated shapes, so a
  corner could end up outside the sheet. Groups now move as one unit and rotated shapes are aligned by their visible outline.
  Unrotated single shapes land exactly where they did before.
- Keyboard: the info panel now keeps the focus inside while open, Escape closes the embroidery view from every control, and the
  embroidery view, the tracer and the playback slider have accessible names.

What changes for existing drawings:
- Lines with one of the four width styles look different at corners. "Calligraphy" is now calculated like a broad nib and gets
  slanted ends, also on smooth curves.
- Mirror copies saved in a project stay as they are, including wrongly turned ones. Only newly created mirror groups are
  different.
- Project files can be exchanged between r62.1 and r62.2 in both directions.

Known and unchanged, found in the same tests: "Wavy" becomes a tangle on thick lines; text is only moved, not mirrored, by
radial mirroring; an SVG shape with opacity below 1 is skipped on import (with a message); exporting after importing an
embroidery file exports the drawing, not the imported file; a DXF with 50,000 lines blocks the page for about a minute.

The new message for PES and PEC is machine-translated into 31 languages and not yet checked by native speakers.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 25 December 2026). All 842
embroidery files (DST and PES) are byte-identical to r62.1, saved project files are unchanged, and ten designs give byte-identical
files when calculated twice and with a four times throttled CPU. The timing test of ten satin letters passes in Chrome and
Firefox. Every commit was reviewed by a session that did not write it, with the diff and with before-and-after pictures in three
browsers; one commit (focus handling of the info panel) was returned because it broke arrow keys after closing the panel with the
mouse, and was corrected before release. The sessions that had found the faults tested them again on the corrected build, and
compared 383 exported files (SVG, DXF, laser, PNG, PDF) and 129 imports of foreign SVG and DXF files with r62.1: all are
byte-identical except the wheel, the four width styles and the one traced image that were meant to change. Known deviations are
unchanged: one SVG text layout case per browser (T03), the format label with direction marks in right-to-left languages (T12),
the travel length of one small tatami text in Firefox (T23) and one backup-download check (T01b) that depends on timing.
Embroidery has not been checked on a physical machine, laser files not on a physical laser, the touch layout not on a physical
iPad, and keyboard access not with a real screen reader.

## 24 December 2026 — r62.1

Release build `VT-20261224-local-r62.1`, byte-identical to the tested local file
(SHA-256 `fe0fee6344043f01df30271b6ffc66e21c27895a1da0cf129687945941c3ae09`).
r62.1 follows r62 on the same day. It fixes interface and translation faults found by an independent test of the live site in
nine languages, and adds the licence and privacy information that was missing. Stitching is unchanged: embroidery files are
byte-identical to r62, and the stitch cache version stays at 286.

Fixed (faults in r62 and earlier):
- The stroke width slider was practically 0 px wide in every language, so only the number field worked. It now has its own row
  and is 104 px wide everywhere.
- Several texts were fixed in German and never translated: the hints under "Position & size", the text outline size, the
  progress messages of the embroidery calculation, the grid label of the embroidery preview and the tool name "Box". They are now
  translated in all 31 languages.
- "Flächen" in the embroidery view was translated as the faces of a box ("Faces", and worse in Polish and Arabic). It now reads
  "Filled areas" there, and five more ambiguous source texts were translated again from their intended meaning.
- The satin tooltip called satin the default for lettering although tatami is preselected; the heading of the lettering stitch
  types did not mention running stitch; "Pull compensation (Pull)" was doubled in English.
- The four lettering stitch buttons stuck out of the panel in 15 languages (up to 50 px). They are now arranged two by two.
- Arabic, Hebrew and Persian: measurements with units are kept together left to right, so the sheet size reads "297 × 210 mm"
  instead of "210 × 297".
- The licence link in the app and in this repository led to a 404 page.
- The info panel named Potrace, which has not been part of the app since June 2026.

New:
- The info panel has an "Open Source" section with the copyright lines of all embedded fonts and libraries and the full texts of
  their licences (SIL OFL 1.1, Apache 2.0, MIT), and a short privacy section. This repository now contains `LICENSE.md`,
  `THIRD-PARTY-NOTICES.md` and `PRIVACY.md`.
- Files and pieces made with Vektortool may be used freely and also sold. The app itself remains free for non-commercial use.

The new and corrected texts are machine-translated and not yet checked by native speakers. The licence addition and the privacy
text have not been reviewed by a lawyer.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 24 December 2026). All 842
embroidery files (DST and PES) are byte-identical to r62, saved project files are unchanged, and ten designs give byte-identical
files when calculated twice and with a four times throttled CPU. A timing test of ten satin letters takes the same time as in
r62. Both parts of the change were reviewed independently before merging: the interface fixes in all 31 languages, and every
statement of the privacy text against what the app actually loads and stores. A first candidate failed the language catalogue
test in three points; two were corrected before release (the Arabic word for the contour fill, and "font size" capitalised in
the middle of an import message in English, Dutch and Polish). The third remains as an intended change: custom format labels in
Arabic, Hebrew and Persian now contain direction marks around the measurements. One test (T03d in Chrome) stopped because the
test browser did not start and passed when repeated on its own. Known deviations are unchanged: one SVG text layout case per
browser (T03), the travel length of one small tatami text in Firefox (T23) and one backup-download check (T01b) that depends on
timing. Embroidery has not been checked on a physical machine, the touch layout not on a physical iPad.

## 24 December 2026 — r62

Release build `VT-20261223-local-r62`, byte-identical to the tested local file
(SHA-256 `5d104fabae522f68cd9a539a1a65a251cf3fa4fd4e375c334b9023ef64c72f2d`).
r62 follows r61.1. It changes how satin lettering, sharp satin corners and spiral fills are stitched, makes the embroidery view show
the numbers of the exported file, and makes the interface usable by touch. The stitch cache version changes from 285 to 286, so
all designs are recalculated once.

New and changed:
- Satin lettering from 10 mm font size is split into satin columns by a new core: hairlines and serifs are stitched as columns at
  least 0.8 mm wide. Measured on 169 lettering cases: trims 1803 → 410, stitches below 0.5 mm 15,095 → 1,148, no case stacks more
  than 8 needle points unless it already did. Below 10 mm lettering is stitched as in r61.1, because the new core looked
  rougher at 6 mm. In Firefox this lettering now calculates about twice as fast.
- Satin bands and satin outlines get a mitre at sharp corners. Closed shapes start in the middle of their longest edge, so every
  sharp corner can get one. Wide bands keep their full width up to the tip.
- Spiral fills: the outermost ring is now stitched completely (it used to drift inwards during the first turn), rings of
  different shape are no longer chained, and narrow ridges get their own cover. Free area at the edge of the changed random fills
  drops to about an eighth.
- The embroidery view takes its numbers from the same stitch plan as the export: "Jumps" now counts real jumps instead of jump
  records, and there is a new line "Trims". The check formerly called jump/stitch ratio is now "Jump commands per stitch".
- Touch devices: every control in the main view, the panels and the dialogs is at least 44 px, no text is below 11 px, and the
  colour palette always fits the window. With a mouse nothing changes. On an iPad the drawing area is 41 px lower in return.
- Arabic, Hebrew and Persian: Save, Import and Delete stay visible in windows 600 to 1023 px wide.

Fixed (faults in r61.1 and earlier):
- When an old, unreadable saved state was repaired on loading, the first automatic save replaced it without keeping a copy. The
  original is now kept once as a saved state.
- Very large pixel-like spiral fills could stop with "calculation limit reached"; they now finish.
- The autosave kept a second copy of the project in memory.

Some individual shapes are slightly worse, all within the limits used for testing: 14 of 363 words have one trim more, a few
fills have one or two trims more or slightly more short stitches, and some satin tips have 0.06 to 0.12 mm more distance between
stitches. Satin lettering below 10 mm can still sit up to 1.3 mm beside the drawn text in multi-word lines (since r59).

The new texts are machine-translated and not yet checked by native speakers.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 23 and 24 December 2026). The
computer slept during the run; the two runs this disturbed were repeated singly and pass. Compared with r61.1, 724 of 842
embroidery files (DST and PES) are byte-identical and 118 differ, all in the expected places: satin lettering from 10 mm, spiral
fills, and one satin outline with mitres. Photo motifs, material tests and non-satin lettering are byte-identical. In the stitch
matrix the uncovered area drops from 53.3 to 39.6 mm² at the same number of trims; one case has one trim more. Ten designs give
byte-identical files when calculated twice and with a four times throttled CPU. Random-shape tests (9,000 shapes, 1,200 fills)
find no new serious fault. A timing test of ten satin letters is not slower in Chrome and about twice as fast in Firefox. 211
embroidery files of this run were read with an independent reader (pyembroidery, Ink/Stitch command line): all read without
messages and give the same needle points. Each branch was reviewed independently before merging. Known deviations are unchanged:
one SVG text layout case per browser (T03) and the travel length of one small tatami text in Firefox (T23). Embroidery has not
been checked on a physical machine, the touch layout not on a physical iPad.

## 23 December 2026 — r61.1

Release build `VT-20261223-local-r61.1`, byte-identical to the tested local file
(SHA-256 `0d5dc98b02262daf71d02207c1bbe0538b5071579e07ed19031d3c741555209a`).
r61.1 follows r60. It repairs a few fill stitch faults found by random testing, makes the undo history use far less memory and
fixes six small interface faults. An internal candidate r61 was not released. The stitch cache version changes from 284 to 285,
so all designs are recalculated once.

Fixed (faults in r60 and earlier):
- Fills in very narrow teeth and bridges produced chains of stitches far below the minimum stitch length. Such chains are now
  tightened where the replacement stitch stays inside the shape. In teeth narrower than the thread, short stitches remain.
- Spiral fills: the travel between two spiral chains could give one stitch longer than the stitch length setting (up to 7.3 mm at
  3 mm). It is now split at the stitch length. Tiny caps at the centre of a spiral that stacked up to 18 needle points in one
  spot are left out.
- A fill made of two areas that touch only at a corner could leave one area almost empty. The choice between fill variants now
  compares the whole shape in that case.
- The label of the active "Pattern" / "Embroidery" button was white on light pink and practically invisible.
- The laser dialog did not keep the keyboard focus inside the dialog. After Escape the focus returns to the export button.
- A hidden button could receive the keyboard focus.
- Windows 600 to 1023 px wide (iPad in portrait): Save, Import and Delete were outside the screen. The file group now stays
  visible. Not yet for Arabic, Hebrew and Persian, where the toolbar behaves as before.
- The embroidery preview turned black at small sizes because the stitch dots covered the thread colours. Dots are now drawn only
  where a stitch is at least 6 px long on screen.
- Several small texts were below a contrast of 4.5:1. Errors and warnings in the embroidery status and in notices now also carry
  a sign, so they can be told apart without relying on colour.

Changed:
- Each undo step used to keep a full copy of all shapes. Unchanged shapes are now shared between steps. Measured in Chrome after
  200 edits: 91 → 35 MB with a photo, 62 → 15 MB with 600 shapes. Undo and redo behave as before.

Internal:
- Stitch planning (trims, jumps, tie-in and tie-off) is separated from the DST, PES and EXP writers. Output is byte-identical.
- A new satin mitre for sharp corners is included but switched off.

Embroidery files change only where the fixes apply. In the regression this is text with spiral fill, three spiral fill cases of
the stitch matrix and three colour photo motifs (same coverage, fewer stitches below 0.5 mm). Measured on 1,800 random fills, 132
change: stacking improves on 91 and worsens on 1, short stitches improve on 84 and worsen on 6, and no fill breaks a limit it kept
before. Some changed fills lose a little coverage at the spiral centre or in teeth narrower than the thread (at most 0.8 mm²), a
few have one trim more.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 23 December 2026), run as four
parallel strands, with the timing-sensitive tests (T04, T23) run alone afterwards. All 842 embroidery files (DST and PES) are
byte-identical to the internal r61 candidate with the same stitch logic. Compared with r60, 32 of them differ (text with spiral
fill, the spiral cases of the stitch matrix, three colour motifs), all others are byte-identical. Saved project files are
unchanged. Ten designs give byte-identical DST and PES files when calculated twice and with a four times throttled CPU. A
random-shape test with 9,000 shapes in three seeds finds no new serious fault compared with r56, 1,200 random fills in two seeds
find none compared with r60. The checks for undo, the project format number and the settings that must trigger a recalculation
pass in all three browsers. The interface fixes were measured before and after in all three browsers and reviewed independently.
Known deviations: one SVG text layout case per browser (T03) and the travel length of one small tatami text in Firefox (T23), both
as in r60. One upgrade check (T01b) reports that the unreadable raw record of a very old version is replaced by the repaired one
without keeping a copy. r60 behaves the same; the check only reads later now. A zoom check of the tracer preview in Firefox
fails under parallel load and passes when run alone. Embroidery has not been checked on a physical machine, the interface not on
a physical iPad or with a screen reader.

## 8 December 2026 — r60

Release build `VT-20261208-local-r60`, byte-identical to the tested local file
(SHA-256 `42926cbd9b4790facae23f7635a41d188150ba88a1160e5ed462f6996c097943`).
r60 follows r59 and changes only the groundwork: undo, the embroidery cache and the project file format. Embroidery files (DST, PES,
EXP) are byte-identical to r59. The stitch cache version changes from 283 to 284, so all designs are recalculated once, with the same
result.

Fixed (faults in r59 and earlier):
- Undo after typing in a number field (stitch settings in the embroidery window, and the geometry fields of ellipses, stars,
  polygons and gears) did nothing visible: an input without a real change left an empty undo step behind. Such empty steps are
  now skipped. Ctrl+Z / Cmd+Z with the cursor in a number field of the embroidery window now goes to the undo history, as in the editor.
- Changing a few settings could keep showing the old stitches until the next full recalculation: fill style of spirals, connection
  between fill rows per shape, row spacing at the end of a fill, turning off smoothing of freehand lines or exact nodes of imported
  paths, turning off a satin band, and the offset of lengthwise lettering. These settings now always trigger a recalculation.
  Removing the fill of a shape now switches it to running stitch before the background recalculation starts.

New:
- Project files now carry a format number. Projects saved by a newer version of Vektortool still open, with a notice that some
  settings may not load correctly. Older projects open exactly as before.

The notice text is machine-translated and not yet checked by native speakers.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 8 December 2026), run as four
parallel strands, with the timing-sensitive tests (T04, T23) run alone afterwards. Compared with the tested r59 build, all 842
embroidery files (DST and PES) of the satin, gecko, text-island, material, SVG text, font, satin band, stitch matrix, report and
motif tests are byte-identical, and the motif and stitch matrix measurements (coverage, jumps, trims) are unchanged. Saved project
files differ from r59 only by the new format number: 95 files differ by that number alone, 6 only by their autosave time, 206 are
identical, none differs otherwise. Ten designs give byte-identical DST and PES files when calculated twice and with a four times
throttled CPU, and the same files as r59. A random-shape test with 9,000 shapes in three seeds finds no new serious fault compared
with r56, and 600 random fills in two seeds give point-identical stitches to r59. The new checks for undo, the number fields of the
stitch window, the project format number and the settings that must trigger a recalculation pass in all three browsers. Known
deviations are unchanged from r59: one SVG text layout case per browser (T03), the travel length of one small tatami text in
Firefox (T23) and one backup-download check (T01b) that occasionally fails in earlier builds alike. Embroidery has not been checked
on a physical machine.

## 8 December 2026 — r59

Release build `VT-20261208-local-r59`, byte-identical to the tested local file
(SHA-256 `cd83056d4129b6f2a9d5853e61b3aa641a0973ce2e0c8de6cf2fc5cfdafe646d`).
r59 follows r58.1. Satin lettering is built from strokes where this is safe, traced line drawings are tied in and off properly,
and small lettering can be embroidered as running stitch. All designs are recalculated: the stitch cache version changes from 282 to
283. Embroidery files with satin lettering, traced line drawings and traced photos with very small areas can differ from r58.1,
everything else stays the same.

Fixed (faults in r58.1):
- Traced line drawings and traced photos: thread sections made only of tiny pieces were embroidered without any tie-in or tie-off
  (up to several hundred per design). They are now secured at their start and end, and a section that starts with tiny pieces is
  tied in at its start instead of a few millimetres later.
- Tie-in and tie-off stitches are never shorter than 0.3 mm (before, some were 0.1 to 0.3 mm on the same spot).
- Stitches longer than 7 mm are split into equal parts in DST, PES and EXP (before, a 0.1 mm rest or a zero-length stitch could remain).
- Undo and redo with the embroidery window open: the preview and the selected lettering button now show the restored state.

New and changed:
- Satin lettering: a word is split into strokes and every stroke gets its own satin column, as in hand-digitized fonts. This
  gives fewer trims and less stacked thread (test set of 48 words: 196 → 159 trims, Pacifico 25 → 0 trims, densest spot in split
  words at most 21 stitches instead of up to 46.8). A word is only split when every stroke is wide enough for satin and nothing of the
  letter would be left out: words with hairlines or thin crossbars longer than 1 mm, or where the split would leave a gap, keep the
  r58.1 satin. In the test set about one word in three is split (mostly rounded fonts such as Pacifico and Nunito, while Lobster
  and Playfair mostly stay as before). Text on a path is embroidered as before.
- Small lettering: lettering can be embroidered as running stitch (fourth lettering button, also offered in the warning for
  lettering below 6 mm). Only when chosen.
- Traced line drawings: specks smaller than 1 mm are left out, unless they belong to a dotted line. Fewer trims and shorter
  embroidery time (sunflower photo: 2377 → 1620 trims, 260 → 188 min).
  In the two traced test photos the left-out specks are 1 to 2 % of the traced area.

Not included, kept as options for testing: cutting open jumps of 2 mm and more in traced line drawings.
Please make a test stitch-out before relying on the new satin lettering and on traced line drawings.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 8 December 2026), run as four
parallel strands, with the timing-sensitive tests (T04, T23) run alone afterwards. Embroidery is calculated by counted work, so the
parallel run does not change any embroidery file. Compared with the tested r58.1 build, every embroidery file that differs was traced
to its cause: satin lettering differs only because of the new split into strokes (with that change switched off, all 279 lettering
files of the satin, report, text-island and font tests are byte-identical to r58.1); traced line drawings and traced photos with very
small areas differ as intended (tie-in and tie-off, left-out specks); a few SVG text files differ only in their tie-in and tie-off
stitches, which are now at least 0.3 mm long. Fills, satin bands, outlines, the stitch matrix and the material test are unchanged.
Ten designs give byte-identical DST and PES files when calculated twice and with a four times throttled CPU. A random-shape test with
9,000 shapes in three seeds finds no new serious fault compared with r56. Known deviations are unchanged from r58.1: one SVG text
layout case per browser (T03), the travel length of one small tatami text in Firefox (T23) and one backup-download check (T01b) that
occasionally fails in earlier builds alike. Embroidery has not been checked on a physical machine.

## 8 December 2026 — r58.1

Release build `VT-20261208-local-r58.1`, byte-identical to the tested local file
(SHA-256 `e8426ddbfd7277e5b1ebc532ca1cf1dce114917498725728a82ccf084d97d806`).
r58.1 follows r56 and brings embroidery closer to Ink/Stitch 3.3 for satin lettering, satin outlines, running and bean stitch,
fills and traced photos, and fixes several faults of the live version. All designs are recalculated: the stitch cache version
changes from 279 to 282. Most embroidery files with fills, satin lettering, satin outlines or traced photos differ from r56.

Fixed (faults in r56):
- Satin outline of a shape with a hole: the band no longer runs straight across the filled area; every ring gets its own band.
- Satin bands and outlines no longer lose pieces at narrow places (an L-shaped outline could miss 15 mm of band).
- Traced photos: areas that were left as holes in some photos are now embroidered (largest test photo: 148 mm² of holes → none),
  and one traced image that could not be exported (an object made only of tiny specks) now exports.
- EXP export: the needle now also goes down at the start of an open line, as in DST and PES.
- Large projects: projects with more than about 22,700 shapes were saved but could not be read back after reloading. The limit is
  now much higher, and a note appears when a project gets very large.
- Ellipses with a pointed end and gears: changing the point or the number of teeth now recalculates the stitches.
- PES files no longer contain extra zero-length stitches after jumps, so PES and DST contain the same stitches.

New and changed:
- Satin lettering: in tight inner curves the needle points are spread out instead of piling up on one spot. Lettering smaller
  than 6 mm gets a warning that it may not embroider cleanly.
- Satin outline of a filled shape: the band has the width of the drawn outline instead of a fixed 2.5 mm, as in Ink/Stitch, and
  the fill reaches 0.5 mm under it. Projects from earlier versions with a satin outline embroider narrower.
- Satin: a satin column can be made from two lines (context menu), satin has its own pull compensation, and the satin underlay
  offers centre line, contour, zigzag and their combinations.
- Running stitch: stitches are spread evenly along curves as in Ink/Stitch. Bean stitch (triple stitch) can be chosen for lines,
  running stitch can be repeated, and a zigzag option is available for lines.
- Fills: overlong edge stitches are split as in Ink/Stitch (a few more stitches, same thread).
- Traced photos: specks smaller than 1 mm² join the surrounding colour, and the parts of each colour are planned and ordered
  better. The three largest test photos need 56 to 72 % fewer trims than in r56 (1423 → 398, 935 → 413, 666 → 248) and
  22 to 45 % less machine time.
  A note in the embroidery panel says how many specks were joined or left out.
- SVG import: dash patterns are kept, nested groups are kept when a file is imported again, files from Illustrator that come in
  too small can be scaled to 72 dpi with one click, and pasting only a pixel image shows a hint once per session.
- Background recalculation: changing a slider no longer blocks the interface while the embroidery is recalculated.
- Translations: corrections and terminology clean-up in all 31 interface languages; new texts in all languages. They have not
  been reviewed by native speakers.

Embroidery has not been tested on a physical machine.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 8 December 2026), run as four
parallel strands, with the timing-sensitive tests (T04, T23) run alone afterwards. Embroidery is calculated by counted work, so the
parallel run does not change any embroidery file. Compared with the tested r57 build, every embroidery file that differs was traced
to its cause: all differences in the stitch matrix, the material, lettering-as-fill and gecko tests come only from the new split of
overlong fill edge stitches (with that change switched off, 241 of 241 files are byte-identical); the satin band test differs only in
the two outline cases that were fixed; traced photos and line drawings differ as intended. Satin lettering files are unchanged. Ten
designs give byte-identical DST and PES files when calculated twice and with a four times throttled CPU. A random-shape test with
9,000 shapes in three seeds finds no new serious fault compared with r56 and removes several hundred faults that r56 had. Known
deviations are unchanged from r56: one SVG text layout case per browser (T03), the travel length of one small tatami text in Firefox
(T23) and one backup-download check (T01b) that occasionally fails in r56, r57 and r58.1 alike. Embroidery has not been checked on a
physical machine.

## 7 December 2026 — r56

Release build `VT-20261207-local-r56`, byte-identical to the tested local file
(SHA-256 `356f94a878454a68f6fe368f15129bac73f582cdaec8758fb74efd3e323be4e7`).
Embroidery now follows Ink/Stitch 3.3 for fill angle, fill underlay and satin, and plans trims in traced areas anew.
It includes r54.2. All designs are recalculated: the stitch cache version changes from 275 to 279. Most embroidery
files differ from r54.1.

- Fill angle: the angle of fill rows is now measured counterclockwise, as in Ink/Stitch. A fill set to 30° now runs
  up to the right instead of down to the right. Projects, autosaves and files from earlier versions are converted once
  when they are opened, so they keep their row direction. The conversion is not applied twice. Vertical rows (90°)
  are calculated as before.
- Fill underlay: every fill now gets an underlay like Ink/Stitch, also small shapes, with rows three times the fill row
  spacing apart. Underlay rows shorter than 2 mm are left out, so narrow tips no longer collect stitches. The underlay
  sliders have a new leftmost position «Auto», which follows the fill settings; values you set yourself are kept.
  Fills therefore embroider differently from r54.1: the largest traced photos have about 12 % more stitches.
- Satin: satin bands are now a true zigzag counted from tip to tip, as in Ink/Stitch, without stitches shorter than
  0.5 mm. With the new default spacing of 0.4 mm, new satin shapes are twice as dense as in r54.1. Satin in projects
  from earlier versions is converted once when opened (spacing doubled), so it embroiders with the same density as
  before. Very wide satin that is split from 7 mm on now staggers the split points, and the stitch order in tight
  curves no longer leaves long stitches (longest stitch in a test spiral 7.0 → 3.1 mm). Lettering is unchanged.
- Start stitch: after a jump to an open line (running stitch, bean stitch, zigzag, satin band) the needle now goes down
  at the start point, as in Ink/Stitch.
- Trims in fills: the parts of a traced colour area are now embroidered one after another, underlay and fill per part,
  instead of all underlays first. In fills, a jump between parts that would leave thread lying visibly on top is
  trimmed from 2 mm on, longer jumps from 5 mm on as before. The largest test photos need fewer trims than in r54.1
  (1372 → 935, 757 → 666) and leave less loose thread on top. Very short sections between two trims are no longer
  tied off, which avoids knots of tiny stitches. Lettering keeps its trims.
- Calculation time: the underlay of every fill and the new trim planning both take time. The trim planning alone adds
  about 15 to 20 % for a large traced photo.
- Translations: the two new help texts for the underlay sliders are available in all 31 interface languages. They have
  not been reviewed by native speakers.
- Opening r56 files in older versions: an older version shows fill angles of r56 files mirrored (30° as 150°) and
  embroiders satin with half the density, without a warning. Open r56 files only with r56 or later.

Embroidery has not been tested on a physical machine. A test sample (100 × 100 mm) with the same design in r54.1 and
r56 is prepared for the first stitch-out.

Verification: full regression on the release file in Chrome, WebKit and Firefox (77 test runs, 7 December 2026), run as
four parallel strands, with the timing-sensitive tests (T04, T23) run alone afterwards. Embroidery is calculated by counted
work, so the parallel run does not change any embroidery file. One upgrade check (T01b, a downloaded backup compared with
the stored record) differed under the parallel load in all three browsers and passed 9 of 9 in each browser when run alone.
Compared with the tested r56 build before the trim change in fills, all embroidery files are identical except multi-part
fills with jumps of 2 to 5 mm that would leave thread on top: those now have additional trims (traced colour motifs
9,120 → 10,102 trims in Chrome) and no other change, with the same coverage. Lettering, satin bands, the shape matrix
without multi-part fills and black-and-white traced motifs are unchanged. Ten designs give byte-identical DST and PES files
when calculated twice and with a four times throttled CPU. Known deviations are unchanged from r54: one SVG text layout
case per browser (T03) and the travel length of one small tatami text in Firefox (T23). One island check of the lettering
test (T23) now counts one more trim with island planning than without in one case, because a jump that left 7 mm of thread
over bare fabric is now trimmed; this is intended. 61 further quality test cases (shapes, hard cases, lettering) give the
same files as the r56 build before the trim change. Embroidery has not yet been checked on a physical machine; a 100 × 100 mm
test sample for r54.1 and r56 is prepared.

## 7 December 2026 — r54.2

Release build `VT-20261207-local-r54.2`, byte-identical to the tested local file
(SHA-256 `d7677b07212a863cee2558b45bcd9642ffbf827920149a978012a3c7d0e7b682`).
Layout fixes for long translations, right-to-left languages and small screens, limits for very large imports and a Content Security Policy. Embroidery is unchanged: the stitch cache version stays at 275, so designs are not recalculated.

- Layout: the image tracer header wraps onto a second line when the texts do not fit, so «Test image» and «More options» no longer overlap in Russian, Ukrainian, Bulgarian and Greek at 1280 and 1440 px. The colour palette stays inside the window in Arabic, Hebrew and Persian. On phones the mirror and line style popups stay on screen. In the embroidery panel the «mixed» note of a slider value (for example «3.0 mm · mixed») moves to its own line instead of being cut off, and the embroidery preview shows its «Speed» label again at tablet width. The context menu is kept inside the window at the bottom, so its last entries can be reached, and its «Duplicate mirrored» submenu opens on the side with free space.
- Import limits: an SVG file that expands to more than 100,000 elements (copies made through `use` references included) or to more than 50,000 shapes is refused with a message before anything is inserted. Before, 971 bytes of nested `use` references gave 10,000 shapes, and one more level could freeze the tab. Images larger than 40 MB or 100 megapixels are not opened, both when inserted unchanged and in the image tracer. The largest traced test motif has 10,589 shapes, and photos from current phones have 12 to 50 megapixels.
- Images in drawings: an image object may only hold an embedded raster image (PNG, JPEG, GIF, WebP, AVIF or BMP), the same rule that already applied when opening project files. Nothing that could be saved before changes.
- Content Security Policy: the page now declares which sources it may use. Scripts run only from the page itself and from the visit counter, network requests go only to the page itself and to the visit counter, and forms, plugins and frames are blocked. Images dragged in from other websites keep working. Because the app is a single file with inline code, the policy cannot stop injected code from running. It limits what such code could load or send.

Verification: full regression on the release file in Chrome, WebKit and Firefox (74 test runs, 7 December 2026).
Traced motifs (T08) and the shape matrix (T21) give the same embroidery files as r54 in all compared browsers. Ten
designs give byte-identical DST and PES files when calculated twice and with a four times throttled CPU, and the same
DST and PES files as r54. Known deviations are unchanged from r54: one SVG text layout case per browser (T03) and the
travel length of one small tatami text in Firefox (T23). The SVG text test had to be adapted because the new policy
blocks string evaluation inside the page, which only the test itself used. The import limits were checked with
harmless test files in all three browsers: nested `use` references, 120,000 elements, 60,000 shapes, an image of
100 megapixels and a 41 MB file are refused with a message, while a 99 megapixel image, normal PNG, JPEG and SVG files
and the largest traced test motif open as in r54.1. The Content Security Policy caused no violation when the file was
opened locally, from a local server and under the vektortool.app address (simulated) in all three browsers: fonts,
workers, the image tracer, the camera (simulated device), export, import, pasting and dragged web images work, and the
visit counter runs only under vektortool.app. The five new messages were then added in all 31 languages. The release file differs from
the first tested file only in six lines of the language table, and the full regression was repeated on it with the
same result. Embroidery has not yet been checked on a physical machine, and the translations of the new messages
have not been reviewed by native speakers.

## 3 December 2026 — r54.1

Release build `VT-20261203-local-r54.1`, byte-identical to the tested local file
(SHA-256 `3692aefddfd3211746c28aa280558b9124e5d8443360cf8fe4322a7daa96dd09`).
Restores the visit counter of the web version. Everything else, including embroidery, is unchanged from r54.

- Visit counter: since 6 September 2026 the published file was a local copy without the GoatCounter script, so visits to the web version were no longer counted although the privacy note said they were. The counter is back and only runs on https://vektortool.app. Local copies and copies on other servers do not load the counting script and do not request the visit total.

Verification: the counter was checked in Chrome, WebKit and Firefox with intercepted requests (3 December 2026). On the web address one count request is sent and the visit total is read. A copy on another host and a local file send nothing. Apart from the counter block and the build identifier the file is identical to r54 (17 changed lines), so no full regression was run.

## 2 December 2026 — r54

Release build `VT-20261201-local-r54`, byte-identical to the tested local file
(SHA-256 `8af1a67168c8577f92d709f408f6ae13d81abc18faff37306cc1c007057f7515`).
Security fixes for dropped content and embroidery files, translations, a memory fix for several photos, laser export and smaller fixes. Embroidery is unchanged: the stitch cache version stays at 275, so designs are not recalculated.

- Security: dropping text or a link onto the window, or loading a prepared embroidery file in the embroidery preview, could insert active content into the page. A dropped image link is now only accepted if its bytes are a raster image (PNG, JPEG, GIF, WebP, BMP or AVIF); the image type is taken from the bytes, never from the link or the file name. The tracer builds its preview image as an element instead of from text. Header fields of an embroidery file are shown as plain text, and the label is cut to the 16 characters of the DST format. These issues existed since r52 or earlier. Path text in the side panel now shows characters such as «&» exactly as stored.
- Translations: 3,382 entries changed and 3,055 added across the 31 interface languages, and 100 previously missing texts are translated, including the guide page. Portuguese is now Brazilian Portuguese and English is American English throughout. All translations are stored in one table, so the file is smaller than r53 (10.13 instead of 10.49 MB). Four texts that no longer fitted keep their r53 wording (Russian, Dutch, Hungarian, Hebrew). The translations have not been reviewed by native speakers.
- Memory with several photos: embroidery calculation caches are no longer stored in undo steps, autosave and project files. In Chrome, a run with several traced and stitched photos crashed 2 of 2 times in r53 and ran through with this change. Undo or redo with the embroidery window open now recalculates and can take noticeably longer (largest test photo 1.6 s → 7.5 s); the embroidery file after undo is the same as before.
- Undo history: with very large drawings, older steps are now dropped from 20 steps upwards once the history exceeds 200 million characters, with the existing message.
- Laser export: an engraving area may now have up to 8,192 points per contour instead of 2,048 (up to 16,384 points per shape as soon as one contour exceeds 2,048), and a self-intersecting area loses loops of up to 0.5 mm instead of being skipped. Everything r53 exported is exported unchanged. The boolean operations use the same check.
- Image tracer: when the laser export would skip a traced shape, the message says so and why.
- Pointed ellipse: a newly drawn upright pointed ellipse has its points at top and bottom and keeps its full height. The panel shows it as a landscape shape rotated by 90°. Existing drawings are unchanged.
- Mirroring: deleting a selected mirror or repeat copy still deletes the whole set, and now says so with the undo shortcut (Ctrl/⌘+Z). Deleting the original gives no message.

Verification: full regression on the release file in Chrome, WebKit and Firefox (74 test runs, 1 December 2026).
Traced motifs (T08) and the shape matrix (T21) give the same embroidery files as r53 in all compared browsers, and
the largest photo motif finishes in all three browsers. Known deviations are unchanged from r53: one SVG text layout
case per browser (T03) and the travel length of one small tatami text in Firefox (T23). Ten designs give
byte-identical DST and PES files when calculated twice and with a four times throttled CPU, and the same DST files
as r53. The security fixes were checked with harmless test files in all three browsers: the prepared drops and the
prepared embroidery file no longer run anything, while dropping and opening PNG, JPEG and SVG files, dropped image
links, embroidery previews of normal DST and PES files and pasting SVG work as in r53. A run with several traced and
stitched photos completed in Chrome and WebKit, and two tabs with r54 and r53 at once lost no shape (a conflict keeps the other version as a draft). Embroidery
has not yet been checked on a physical machine, and the translations have not been reviewed by native speakers.

## 24 November 2026 — r53

Release build `VT-20261109-local-r53`, byte-identical to the tested local file
(SHA-256 `161544b331613db6a28b3db886a28d87ee090cfc752cad1191a2452a4b0793f8`).
Reproducible embroidery, exact fill bucket and smaller usability fixes. The stitch cache version changes from 274 to 275, so designs are recalculated once.

- Reproducible embroidery: the same design now gives the same embroidery file on every device and under load. Decisions that depended on measured calculation time (corner variants, abort limits, lettering limits) now depend on counted work, and letters are rasterised in software instead of on the graphics card. In r52, 16 of 75 test cases could give a different file when calculated again; now 0 of 75 in 450 runs. Satin and tatami lettering changes slightly as a result.
- Calculation limit: a very large object stops with a message after counted work instead of after 5 s, and no incomplete embroidery file is written. The limit is set so that the largest test motif still finishes in every browser: Safari/WebKit traces that photo into different shapes, which need about twice as much work as in Chrome and Firefox (60 of 90 million units). The same test objects stop as in r52, no new ones.
- Fill bucket: the fill now ends exactly at the centre of the surrounding lines instead of a pixel staircase (overhang 0.5 → at most 0.03 px, gaps at corners up to 1.8 → 0 px). Embroidered bucket fills have 93 % fewer short stitches and no needle points outside the area. In WebKit a bucket click takes about 45 to 60 % longer.
- Embroidery window: arrow keys on a slider within one second are one undo step, playback of small designs lasts at least about 3 s.
- Laser export: a «Select» button in the dialog selects and shows the shapes that were skipped.
- Mirroring: a small arrow next to the active mirror button opens its settings without switching mirroring off.
- Tabs: zooming or panning in a second browser tab no longer causes a save conflict.
- Text and lines: Escape leaves the text field in the panel, dragging with the line tool draws a two-point line.

Verification: full regression on the release file in Chrome, WebKit and Firefox (68 test runs, 23 and 24 November 2026).
Traced motifs (T08) and the shape matrix (T21) give the same embroidery files as r52 in Chrome and WebKit, and the
largest photo motif finishes in all three browsers. Known deviations are unchanged from r52: one SVG text layout
case per browser (T03) and the travel length of one small tatami text in Firefox (T23). Before the release an
independent code review and five test strands (texts, usability, embroidery, browser comparison, clipboard) were
run on the candidate. They found two defects, both fixed and retested in this release: the two new texts were not
translated, and a save race between two tabs could drop a shape. Reproducibility was confirmed on 28 further
designs (504 files, also with a throttled CPU and a second calculating page). Copy and paste to and from other
programs is unchanged from r52. Embroidery has not yet been checked on a physical machine, and the new texts have
not been reviewed by native speakers.

## 9 November 2026 — r52

Release build `VT-20261109-local-r52`, byte-identical to the tested local file
(SHA-256 `1cda360589274b6162363e31819cf31cc56bb6bdeebc7a2c901e6d98cac7bc4d`).
Satin lettering, image tracer, pattern and box generator, laser export, translations and a review of r51. The stitch cache version changes from 272 to 274, so designs are recalculated once.

- Satin lettering: the stroke calculation sampled the letter mask at pixel corners instead of pixel centres, so satin columns sat about 0.05 mm up and to the left. Fixed at the root. Letters now start where the previous one ended, connecting pieces are sewn in place instead of at the end of the word, and short jumps inside a word run as hidden running stitches under satin that is sewn later. On 30 words in 5 fonts jumps fall from 310 to 257, trims from 218 to 182 and stitches outside the letter from 35 to 11 mm; on 252 letters jumps fall from 509 to about 393 and the calculation is about 20 % faster.
- Embroidery export: no extra trim right after a colour change (gecko: 15 to 12 jump records). Fill calculation runs in shorter blocks (longest block 55 to 73 % shorter in Chrome) with byte-identical stitches.
- Image tracer: a white image background is no longer taken over and is shown dimmed in the preview. Antialiasing seams no longer become colour layers of their own. The detail slider starts at 25. Lost manual colour work is announced with an undo button. Small vector images are scaled up to the drawing area.
- Laser export: a black area with an outline is engraved and its outline is cut; a black area without an outline is engraved, coloured areas stay cut lines. Gradients get a clear reason when skipped, and colour formats such as #rrggbbaa, hsl() and rgb(%) are recognised. Pattern generator parts stay cut lines.
- Pattern and box generator: fixes from a structured test of the tracer, outline, pattern and box tools (inserted parts selected and focused, layout, Starshade cell spacing with a 0.4 mm minimum, rounded box parts, alignment).
- Review fixes for r51: small shapes can be moved on touch and with the mouse instead of being scaled, mirroring stays off after taking over the state of another browser tab, eye and lock no longer hit mirror copies of other duplicates, duplicating a single mirror copy makes it independent, and redo of a format change survives a selection click.
- Smaller fixes: the embroidery preview updates for the unlimited format, eye tooltips in the embroidery window are translated, the mirror popup shows stored values after import, text on a path is one undo step, the hoop field follows undo of a format change, and smoothing in the outline tracer is consistent after leaving the colour mode.
- Translations: all new texts since r50 are now available in all 31 interface languages (before 12). They have not yet been reviewed by native speakers.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all completed.
The known deviation remains one check in T03 per engine; the fill bucket test (T15) now restarts WebKit every
ten cases because Playwright's WebKit stops loading pages after 64 pages per browser, and passes 56/56 in both
engines. Compared with r51, the stroke test matrix (T21) has the same stitches and jumps with 51 → 45 trims, and
traced motifs (T08) have fewer stitches (Chrome 615 780 → 509 236) because the white background is no longer
taken over. Satin lettering (T23) passes all checks. The tests of all work streams were repeated on combined
builds, and an independent code review and an adversarial test of the new features were done; their findings
are fixed in this release. Satin lettering has not yet been checked on a physical machine.

## 9 November 2026 — r51a

Release build `VT-20261109-local-r51a`, byte-identical to the tested local file
(SHA-256 `b1b60b375d463e430121b3930bb2272e599ffb06639565eaf0b58dee96e6db24`).
Hotfix for the laser export. Stitches are unchanged and the stitch cache version stays at 272.

- Pattern generator: parts inserted from the pattern generator are cut lines in the laser and plotter export again. Since r51, filled black areas without an outline are engraved, and pattern cells are such areas, so whole patterns (for example Starshade, hexagons, Miura) were exported as engraving instead of cutting. Pattern parts are now marked as cut when inserted. Patterns inserted with r51 keep their old state; insert them again to export them as cuts.

Verification in isolated Chrome and WebKit profiles on this file: the new pattern laser test (T25: Starshade,
hexagons and Miura, normal, filled and inverted) passes 6/6 in both engines, while r51 exported all of them as
engraving. Laser (T24 and the r51 laser checks), pattern scales (T19), format catalog (T12), import hints (T13),
colours (T01) and languages (T07b) pass all checks, and traced motifs (T08) are identical to r51. The change is
one line in the pattern generator's insert function.

## 9 November 2026 — r51

Release build `VT-20261108-local-r51`, byte-identical to the tested local file
(SHA-256 `0a603b60daaab25baf483e4929c55921b764f83ec675816ed8334d3615ddac39`).
Fixes for the embroidery window, mirroring, layers, touch and laser export, and tighter satin lettering. The stitch cache version changes from 271 to 272, so designs with satin text are recalculated once. All other stitch types are unchanged.

- Embroidery window: Ctrl+Z no longer deletes the last drawn shape. Every embroidery setting now creates one undo step per slider gesture. The preview is recalculated after reordering, sliders follow undo and the gear menu, Escape first closes an open gear popover, the hoop and format choice update the preview, fine direct entries keep two decimals and clamped values are reported. PES and EXP exports carry the document name like DST.
- Satin lettering: stitches no longer stand more than 0.25 mm outside the letter (before up to 0.5 mm). Pull compensation is kept, but points more than 0.15 mm outside are pulled back to the outline. On 252 letters in 12 fonts jumps fall from 525 to about 508, three of the nine weaker letters from r49 are fixed.
- Mirroring with tilt: the drawn shape stays exactly under the pointer and the copy is a true mirror image at the displayed axis. Editing the original no longer makes the copy jump. Repeat patterns start from the cell the shape is drawn in, the chosen direction is kept when the mirror is switched on again, an imported project no longer leaves mirroring invisibly active, and the axis spacing shows the real millimetres.
- Layers: eye, lock, delete and reordering act on mirror copies too. Group members are listed in stacking order, dropping a group on its own member does nothing, locking updates the panel. Changing the format can be undone. Undo keeps up to 300 steps and says once when older steps are dropped.
- Tabs and saving: a second browser tab without own changes takes over the newer state instead of reporting a conflict, renamed tabs are saved, the restore hint can be dismissed, and saved states are listed with type, local time and content.
- Touch: submenus in the context menu open with a tap, a long press opens the context menu, and selection handles have larger touch targets. Mouse behaviour is unchanged.
- Laser export: a single shape with a self-intersection or line effect no longer blocks the whole export. It is skipped and named. Black filled areas without an outline are engraved as promised, coloured ones stay cut lines.
- Box generator: the box and the test strip are inserted as one group and ignore active mirroring.
- Image tracer: small vector images (SVG) are scaled up to the drawing area, raster images are still only scaled down.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. Traced motifs (T08) and the stroke test matrix (T21) are identical to r50, the fill
bucket (T15) passes all 56 checks, and satin text (T23) now passes all 11 checks in both engines.
The known deviation remains one check in T03 per engine. The tests of all six work streams
(embroidery window, satin, mirroring, layers, touch, laser) were repeated on this combined build
with the same results as on their single builds; DST and PES output of non-satin designs is
byte-identical to r50. Touch was tested with emulated touch events, not on a physical iPad.

## 8 November 2026 — r50

Release build `VT-20261108-local-r50`, byte-identical to the tested local file
(SHA-256 `d6009c71d726c4a3dc15c5670efb7215f945a361b58f2131f4a6177a3b68eb5b`).
Usability fixes from a structured test of r48 (179 confirmed findings, headless in Chromium and WebKit). Stitches are unchanged and the stitch cache version stays at 271.

- Focus: a focused slider or number field no longer swallows shortcuts, undo, Delete and Escape.
- Multiple selection: position and size, colour and font size now show and change the whole selection instead of only the first object.
- Drawing: Ctrl+Z, Enter and switching tools while a line or shape is still open now act on the open drawing.
- Double click now works in Chromium and on touch. It is recognised as in the operating system: in the selection it acts on the second release without dragging, so clicking an object and dragging it right away still moves it. A double click on a group member enters the group instead of converting the shape to a path.
- Text: undo inside text editing, empty invisible text objects and empty mirrored text are fixed. Text scales, mirrors and takes width and height like other shapes where possible.
- Panel values follow dragging, scaling, rotating and node dragging. Position and size fields accept Enter, Escape and Tab and check their range. Stroke and number fields use even steps and accept a decimal comma.
- Undo keeps the selection, and colour picker and font size no longer create one undo step per tiny change.
- Escape closes popups, dialogs and generators one level at a time. Ctrl+Z and tool keys no longer act behind the open image tracer or overlays. Keyboard focus no longer gets trapped and popups can be reached by keyboard.
- Tabs ask before closing a tab with changes, and the layers panel follows changes immediately.
- Zoom: mouse wheel steps, pinch, zoom centre, rulers and top bar.
- Boolean operations keep the outline instead of a solid area, and the fields stay editable.
- Node and pen tool: paths no longer break, nodes move instead of the whole shape, delete sequences and the mirror switch are fixed.
- Import and export: SVG text that cannot be imported is skipped with a message instead of rejecting the whole file, DXF can be dropped, file names and placement are fixed, pasting works in WebKit.
- Image tracer: preview state, mouse wheel zoom, colour undo and the two-colour mode.
- Pattern generator: filling, limits, width and height, no layout jump.
- Toasts no longer pile up, stay longer and pause on hover. Camera errors now show a readable message instead of the raw browser error.
- Texts, translations, spelling and units, the custom format label shows tenths of a millimetre.

Not included: small traced images are still only scaled down, not up to the drawing area (an enlarged low-resolution image gives a coarse embroidery file). A newly drawn shape stays unselected.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. Traced motifs (T08), the fill bucket (T15) and the stroke test matrix (T21) are identical
to r49. The known deviations remain one check in T03 per engine and T23 "outside" from the satin pull
compensation. The usability fixes were checked with the test scripts of the usability study in
Chromium and WebKit, the double click additionally with 22 checks for click, drag and touch.
Tests for the camera message, the format label and the new import message were updated to the
intended behaviour, and the import message is translated into all 13 languages.

## 8 November 2026 — r49

Release build `VT-20261107-local-r49`, byte-identical to the tested local file
(SHA-256 `f362d408c4dcf118909aed8395466964f05787274ea15a169402aadc7fd41751`).
Satin lettering rebuilt. The stitch cache version changes from 270 to 271, so existing designs are recalculated once.

- Stroke decomposition: satin text no longer derives its columns from a thinned pixel skeleton. The glyph outline is now triangulated (constrained Delaunay) and the strokes are taken from its chordal axis: sleeve triangles give stroke axis and width, junction triangles give the junction zones, end triangles the caps. At a junction the best-continuing arms run through as one column, the other arms end at the edge of the through stroke with 0.3 mm overlap (T joints such as the H crossbar or the bowl of the "a"). Parts wider than 7 mm are filled instead of satin-stitched. The old skeleton path stays as fallback and is used per glyph only when the new result scores clearly worse.
- Zigzag instead of ladder: satin columns were partly sewn as a ladder (cross stitch, 0.3 mm along the edge, cross stitch back), which the micro-stitch filter turned into a sawtooth. Columns are now a true zigzag, paired cross-section by cross-section. The inner rail is untangled in tight curves without piling needle points into one spot.
- No split below 7 mm: narrow satin columns (3 mm) were split into several stitches per row and looked like tatami (a 30 mm Nunito "T" had 1014 stitches, now 382).
- Pull compensation: satin text is now widened by 0.2 mm per side (at most 7.5 % of the column width), so the sewn column matches the letter instead of 0.96 of it. Counters and gaps are not bridged.
- Underlay: the centre-walk underlay now starts at 1.0 mm column width (was 1.5 mm), so small text gets underlay too.
- Stroke ends and joints: square feet (Nunito "a") are no longer sewn as a diagonal spur with horizontal filler rows, and filler rows from the coverage backstop now count against a glyph variant.
- Travel along the outline now runs 0.25 mm inside the letter and is checked every 0.05 mm, so it no longer cuts across concave corners (serif to stem).

Measured on 252 letters in 12 fonts at 15 mm against the r48 path (pull compensation off for the
outside measure): jumps 784 → 525, stitches outside the letter 43.6 → 4.2 mm, uncovered area
10.3 → 8.4, calculation time 11.3 → 10.1 s. 44 letters have clearly fewer jumps, 9 are slightly
worse. In an audit of all glyphs at 30 mm the letters with a visible fault fall from 977 to 582
(ladders 323 → 23, filler rows 366 → 165, fans 414 → 142).

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. The known deviation remains one check in T03 per engine. One T01b run (Chrome) failed
the download check once, the repeated run passed all 9 checks. T23 "outside" now reports satin text
up to 0.3 mm (in a few places 0.5 mm) outside the exact letter outline, which is the intended pull
compensation; with 0.5 mm tolerance all satin cases pass. Traced motifs (T08) and the stroke test
matrix (T21) are identical to r48.

## 7 November 2026 — r48

Release build `VT-20261107-local-r48`, byte-identical to the tested local file
(SHA-256 `98b15b03b211623d4e7ec6432d2349f986a67ee7151019e449dada8b43873d0f`).
Font size slider. Stitches are unchanged and the stitch cache version stays at 270.

- Font size: in the 180 px wide side panel the label "Schriftgrösse (px)" and the value left the slider only 15 px. Every click or drag ended at the left end, so text could be made smaller but hardly larger again (only the arrow keys still worked). The label now sits on its own line and the slider uses the full panel width, for the selected text and for the text tool. Other sliders in the side panel are at least 48 px wide and unchanged.

Verification in isolated Chrome and WebKit profiles: clicking, dragging and arrow keys on the font
size slider reach the full range from 8 to 200 px in both directions; all sliders of the ten drawing
tools were measured. The full regression on this file was still running at release time.

## 3 November 2026 — r47

Release build `VT-20261103-local-r47`, byte-identical to the tested local file
(SHA-256 `dc0f3e2142453a38249558cab2993d4aff32820559a84034eb8cf11888aa16a1`).
Thin outlines, satin splitting and imported wide lines, from a comparison with Ink/Stitch 3.3 on 40
test shapes. The stitch cache version changes from 269 to 270, so existing designs are recalculated once.

- Thin outlines: a differently coloured outline under 0.8 mm around a filled shape was sewn as a satin band in stroke width, even at 0.3 mm (1059 stitches under 0.5 mm around a 30 mm circle). It is now a running stitch along the outline, as for lines: 106 short stitches, Ink/Stitch 115.
- Satin splitting: wide satin bands are now split from 7 mm instead of 6 mm, and the parts really alternate between two offsets. Until now every split stitch got the same offset, so a 6 mm band was sewn as 4.5 + 1.5 mm with a row of needle points 1.5 mm from the edge. The 6 mm band is now unsplit (269 stitches, Ink/Stitch 288); at 8 and 12 mm the longest stitch is 5.7 mm and no stitch exceeds 7 mm (Ink/Stitch: 277 stitches over 7 mm).
- Imported lines: an imported open SVG path with a single subpath and a stroke of at least 0.8 mm now becomes a satin band like a drawn line, instead of a thin running stitch. Paths with several subpaths stay running stitch.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. The only known deviation remains one check in T03 per engine. In one T15 run (WebKit) a
page load timed out once and the dependent checks failed; the repeated run passed all 56 checks.
Traced motifs and the stroke test matrix are unchanged compared with r46 (jumps, trims and
stitches identical).

## 3 November 2026 — r46

Release build `VT-20261103-local-r46`, byte-identical to the tested local file
(SHA-256 `3fdd29773a260922746b34637f0f1c363e705bed674a89f9be1296e24b81f1db`).
Faster area checks and satin at hairline stroke ends. The stitch cache version changes from 268
to 269, so existing designs are recalculated once.

- Calculation time: the indexed fill-area test now counts the first query of a scanline directly instead of building and sorting a full scanline for every new position, and holes are assigned to their outer regions through the existing bounding-box tree. Output is byte-identical; in Chrome the Fronalpstock motif takes 8.5 s instead of 10.5 s and the longest uninterrupted calculation block falls from 2.1 s to 1.4 s.
- Satin lettering: the stroke-end extension of r43 now stops where a stroke tapers into a hairline on both sides. At the thin right end of the Great Vibes "T" crossbar stitches outside the letter fall from 3.4 to 2.0 mm, and the Lobster "d" no longer crosses at the stem junction. Obliquely cut ends (top of the Lobster "b") are still extended. Over 252 letters in 12 fonts uncovered area falls from 10.6 to 10.4 and stitches outside the letter from 43.3 to 43.2 mm.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. The only known deviation remains one check in T03 per engine. The T23 travel criterion
now allows at most 5 % more travel than the legacy comparison mode (fewer jump sequences are still
required); T23 passes in both engines. Traced motifs and the stroke test matrix are unchanged
compared with r45 (jumps, trims and stitches identical).

## 3 November 2026 — r45

Release build `VT-20261103-local-r45`, byte-identical to the tested local file
(SHA-256 `d6eb20f6c57827fec7a606076a6bec82191550859d076cbf890272b7529c3162`).
Short jumps only over sewn area, SVG `use`/`symbol` import, satin at inner corners and faster fill
calculation. The stitch cache version changes from 267 to 268, so existing designs are recalculated once.

- Short jumps: r44 sewed every same-colour move under 3 mm as a stitch. Over empty fabric a loose jump thread is better, because it can be clipped after embroidering and a stitch cannot. From 1 mm on, a move is now only sewn as a stitch when it runs within 0.5 mm of stitches of the same colour along its whole length. In the traced motifs stitches counted outside the shape are back at the r43 level; about two thirds of the jump saving of r44 remain.
- SVG import: `use` and `symbol` references are now imported (including the symbol viewport mapping) instead of only being reported. They inherit colour and style from the `use` element as in a browser. References with percentage sizes, "slice" or reference cycles are still reported as not imported.
- Satin lettering: at a tight inner corner (for example where the stem of the Lobster "b" turns into the bowl) the inner needle points no longer pile up in one spot. They are spread evenly along the inner edge, so the stitches turn gradually instead of fanning from a point. This is only applied where every new stitch stays inside the letter. Over 252 letters in 12 fonts jumps fall from 795 to 791, stitches outside the letter from 43.7 to 43.3 mm and uncovered area from 10.9 to 10.6.
- Calculation time: the final material check, the assignment of fill rows to separate regions and the search for the nearest outline point use spatial indexes. Output is byte-identical; large photo motifs are about twice as fast in WebKit (Fronalpstock 42.3 s → 21.7 s) and markedly faster in Chrome.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. The known deviations remain (one check in T03 per engine). T09 (content of `use`/`symbol`)
now passes; T13 expects the imported references instead of the former notice. One T01b check in
Chrome failed once and passed on repetition. In T23 (WebKit) the tatami lettering travel of the
long test text (308 mm, r43: 313 mm) is now slightly above that of the legacy comparison mode,
which gained more from the short-jump stitches since r44; this deviation already existed in r44.
Fill stitches of the traced motifs are byte-identical to the r44 rules with the new short-jump
condition; trims are unchanged.

## 3 November 2026 — r44

Release build `VT-20261103-local-r44`, byte-identical to the tested local file
(SHA-256 `63dad2b0e3fd956c1f205d06e7d528996ec077d24f654ffcdb6294da5b3cd3e6`).
Fewer jumps in lettering and small satin patches, faster final check in WebKit. The stitch
cache version changes from 266 to 267, so existing designs are recalculated once.

- Short jumps: a move of less than 3 mm (previously 1 mm) between two parts of the same colour is now sewn as a stitch instead of a jump. Such a move is below the trim threshold, so the thread already lay across the same gap; as a stitch it lies tight. This follows the documented 3 mm "collapse length" default of Ink/Stitch. Satin lettering jump sequences fall from 27 to 15 (Lobster) and from 22 to 13 (Pacifico); in the stroke test shapes short jumps fall from 141 to 22, trims are unchanged.
- Satin lettering: a tiny coverage patch (sewn length under 1.5 mm, more than 3 mm away) is no longer added at the end of a letter. It cost a jump and often a trim (for example the extra trims on the Lobster "b" in r43). Over 252 letters in 12 fonts jumps fall from 896 to 775; the price is tiny uncovered corners of at most 0.45 % of a letter.
- Calculation time: the final travel routing skips searches between regions that are not connected, and the closing guard check reuses its results. Output is byte-identical; WebKit is about 2 s faster on large photo motifs (Fronalpstock 40.7 s → 38.7 s).

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. The known deviations remain (one check in T03 per engine and one in T09). In traced
motifs trims are unchanged compared with r43 and jump records fall by about 3 500; stitches
counted outside the shape rise slightly in black-and-white motifs (at most 1.1 %), because the
former loose short jumps are now counted as stitches.

## 28 October 2026 — r43

Release build `VT-20261028-local-r43`, byte-identical to the tested local file
(SHA-256 `ef0058f3f62fd18fffd56010022099715f2a7dee39e581b47d19d66be1a7c95c`).
Satin lettering at obliquely cut stroke ends. The stitch cache version changes from 265
to 266, so existing designs are recalculated once.

- Satin lettering: at an obliquely cut free stroke end (for example the top of the Lobster "b"), the centre line of the stroke ran into the acute corner and the satin stitches fanned into that corner. Such a spur is now cut off and the centre line continues straight to the edge, so the stitches stay parallel and become shorter along the slanted end. Rounded ends, curved tails and pointed joins (W, K, X) are left unchanged. In the satin test words trims fall from 10 to 9 (Lobster) and from 7 to 6 (Great Vibes); over 252 letters in 12 fonts jumps fall from 904 to 896 and stitches outside the letter from 50 to 49 mm.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all
completed. The known deviations remain (one check in T03 per engine and one in T09). Fill
stitches and traced motifs are unchanged compared with r42.

## 28 October 2026 — r42

Release build `VT-20261028-local-r42`, byte-identical to the tested local file
(SHA-256 `6b73f0069064f6bdd92f0248ae4fcaae984339f8a01cd21a43d1735e03082a9f`).
Follow-up to r41: calculation time, short jumps, long travel stitches and laser layer
names. The stitch cache version changes from 264 to 265, so existing designs are
recalculated once.

- Calculation time: the per-letter routing variants of r41 are only calculated where they can help (shapes up to 6 000 needle points where the new fill routing applies; the order of the parts is still chosen for all shapes up to 20 000 points). Large traced motifs are back to about the r37 calculation time (octopus 4.0 s → 1.6 s, mandala 9.2 s → 4.0 s in Chrome).
- Short jumps: a move of less than 1 mm between two parts of the same colour is now sewn as a normal stitch instead of a jump (fewer jump sequences in lettering, e.g. Great Vibes 8 → 5, Pacifico 6 → 3; satin lettering Great Vibes 17 → 10, Pacifico 33 → 22).
- Long stitches: fill and tatami stitches longer than 1.35 × the stitch length (single travel stitches up to 5.9 mm) are split into equal stitches along the same line. Satin is unchanged. In the "Jumps" connection mode such a move becomes a jump.
- Laser / cutting plotter: layer names in the exported files are now English (`Cut`, `Engrave` in SVG; `CUT`, `ENGRAVE` in DXF), independent of the interface language. Colours are unchanged (LightBurn assigns layers by colour).

Checked and left unchanged: the contour fill gaps measured since r39 move with the ring
phase of the stitches (some shapes better, others worse), a fixed phase pattern did not
improve them overall and added jumps; lock stitches are already placed before and after
every trim; the fern photo stays blocked (more than 100 000 contour points per shape,
a coarser contour only moved the block to the calculation limit).

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all completed. The known deviations
remain (one check in T03 per engine and one in T09, both present before r37). Traced motifs export
as in r41 (18 of 20), with at most one or two more trims per motif; the Fronalpstock photo still takes
longer in WebKit than in r37 (41 s instead of 32 s).

## 28 October 2026 — r41

Release build `VT-20261028-local-r41`, byte-identical to the tested local file
(SHA-256 `e109b7f1d9c09c2e7cd6e7917f01a5028cbc0fe84b2626d6df284cb88573a753`).
Laser and cutting-plotter export, fill-stitch routing and lettering, on top of r37 (the
intermediate builds r38 to r40 were not released separately). The routing work was
written independently from published methods (boustrophedon cell decomposition, Choset
2000; depth-first coverage of the cell graph, Acar and Choset 2002; the rural postman
problem, Frederickson 1979; weighted-sum multi-objective choice, Marler and Arora 2004;
dynamic programming, Bellman 1957); Ink/Stitch 2.2.0 was used only as a black box for
comparison. The stitch cache version changes from 260 to 264, so existing designs are
recalculated once.

- Laser / cutting plotter: new export "Laser / cutting plotter …" with files for xTool Studio (SVG), LightBurn (SVG, DXF with layers by colour) and Silhouette Studio (DXF, SVG). Red #FF0000 hairlines are cuts, black areas are engraving, sizes in mm; engraving comes before cutting and inner contours before outer ones.
- Outline tracing: new option "Two colours: cut black, engrave colour". The outer edge of the black part becomes the cut line, coloured parts become the engraving; tiny black specks are dropped and "Smooth edges" is switched on.
- Status bar: a globe link next to "i" opens the Design und Technik website in a new tab; the info window lists it too. Opening the info or the shortcuts window now closes the other one (they used to stay open on top of each other).
- Fill stitch: the default row offset is the classic four-row tatami stagger on a fixed grid; the previous irregular offset remains available as "Scatter stitches". The last stitch of a row is never longer than 1.05 × the stitch length (it could reach 4 mm).
- Fill stitch, routing: each cell of the fill is first crossed while it is still empty and sewn on the way back, so travel lies under rows sewn later instead of on top of finished rows. The transition from underlay to fill keeps the planned order. Jumps shorter than 1 mm become stitches. Not used in the "Jumps" connection mode, which keeps its previous behaviour.
- Fill stitch and tatami text: each letter or part is planned in up to six variants (new routing, previous routing, four start corners) and sewn in the order (nearest next or reading order) with the lowest cost of visible travel, jump sequences and trims; a new choice must be clearly better. Limited to shapes up to 20 000 needle points.
- Translations: the new texts are available in all 31 languages.

Measurements against r37 and Ink/Stitch 2.2.0 (same shapes and settings, needle points
decoded from DST; visible travel = stitches of 1 mm or more across rows already sewn):
over nine test shapes visible travel falls from about 204 mm (r37) to about 32 mm
(Ink/Stitch: 17 mm), stitches over 4 mm disappear, the longest stitch is 3.4 mm
(Ink/Stitch 3.1 mm). Over six outlined fonts visible travel falls from 218 mm (r37) to
34 mm (Ink/Stitch 35 mm) at the same number of trims; Ink/Stitch still has fewer jump
sequences (mostly jumps under 1 mm across narrow gaps inside letters). Large traced
motifs take about 20 to 50 % longer to calculate.

Verification in isolated Chrome and WebKit profiles: full regression on this file (48 runs), all completed. The known deviations
remain (one check in T03 per engine and one in T09, both present before r37). Traced motifs
export as in r37 (18 of 20; both versions of the fern photo stay blocked by shapes without
stitches), with about 2 % more trims in the Hershey calligraphy motif.

## 27 October 2026 — r37

Release build `VT-20261027-local-r37`, byte-identical to the tested local file
(SHA-256 `61f1615e5ea9554ede9f5bfd0678dd6185935141215e19bb73254d595eb58efd`).
Embroidery routing and lettering, on top of r31 (the intermediate builds r32 to r36
were not released separately). The work followed a comparison of fill motifs and
lettering with Ink/Stitch 2.2.0 and its source code. The stitch
cache version changes from 254 to 260, so existing designs are recalculated once.

- Fill stitch: the final material check now reroutes a stitch that crosses a bay or a hole along the outline or through the interior instead of cutting it into jumps; the route avoids already sewn rows.
- Fill stitch: the underlay leads into the fill through the interior, its planning points lie 0.35 mm inside the outline and its stitches are at most 3 mm long. Export skips empty pieces, which caused travel moves of up to 160 mm with two trims.
- Fill stitch: around holes, outline travel between rows is replaced by a shorter interior route where one exists (as Ink/Stitch collapses sequential outline edges); loops and the final return are dropped.
- Contour fill: rings are sampled within 0.1 mm instead of at a fixed step, which closes most gaps at bends.
- Fill stitch: positive pull compensation is limited at the shape boundary instead of producing stitches outside; a notice says so.
- Text, tatami: text objects use the regular fill, letter by letter (underlay and fill per letter, letters in the order with the shortest travel), instead of an older scan fill that jumped between letters.
- Text outline: the pixel staircase of the text outline is simplified within 0.05 mm.
- Text, satin: a centre-walk underlay (there and back) under columns from 1.5 mm width and 3 mm length.
- Text, satin: letters are sewn one after the other in the order with the shortest travel; within a letter, columns are reordered and reversed so that the next one starts where the previous one ends. Short jumps inside a letter become a sewn path only where later satin covers it. Jumps shorter than 1 mm caused by column ends grazing the outline are merged.
- Text, satin, crossings (for example the looped "t" of Pacifico): a short stroke end next to a crossing is joined to its stroke instead of being dropped, cross-sections in overlap zones keep the stroke width, and the centre line runs straight through the crossing. Because these rules improve most letters but not all, each letter is computed in three variants and the best one by jumps, long stitches, stitches outside, uncovered area and crossing neighbour stitches is used; a new variant must be clearly better, otherwise the previous result stays.
- Text, satin: each satin stitch follows one cross-section of the stroke, instead of pairing the two edges by their share of length in 2 mm sections. In thick, tight bowls (Pacifico "g", "d") the inner edge is much shorter, and the old pairing pulled the stitches into fans across the counter, many of them cut into jumps. Where the inner edge gets crowded, every other stitch is shortened, so stitches do not all meet in one hole.

Verification in isolated Chrome and WebKit profiles: the full regression (routing,
patterns, paint bucket, tracer, Gecko, catalogue, path text, font strokes, colours,
upgrade, materials, paint servers, import notices, camera, satin text, languages,
motifs and the stitch matrix) passed on the r36 build without new deviation; the
remaining path-text and import-notice deviations are identical in r32 to r35. The
final r37 file, which only changes how satin columns are paired, passed the satin
text, satin and lettering tests in both engines; every sewn stretch of the five test
texts was checked every 0.1 mm against the text outline: nothing lies more than
0.1 mm outside. Against Ink/Stitch 2.2.0 with the same 16 shapes and settings, no
Vektortool shape has stitches outside (Ink/Stitch: 9 shapes, up to 9 mm), at similar
stitch count, thread and time. Over 252 letters in 12 fonts at 20 mm, r35 → r37:
jumps 1485 → 904, stitches over 5 mm 875 → 76, stretches outside the letter before
the final check 444 → 50 mm, uncovered area −94 %. Satin lettering over five test
texts, r34 (before the lettering changes) → r37: trims 51 → 32, jump sequences
147 → 101, travel 755 → 529 mm, about 15 % more stitches. The embroidery files were
also opened in two online viewers that process them in the browser.

Limits: Firefox could not be tested in this round (the test engine does not start
after a macOS update). The full regression of the final r37 file is still running
after this release. The embroidery files are not byte-identical to r31. Single
letters can get a few more jumps (for example "x" and "W" in some fonts), and the
script word "Liebe" in Lobster has more jumps than before; computing a satin letter
takes about twice as long. Every jump of 5 mm or more is still trimmed (Ink/Stitch
leaves jump threads between letters). Physical machine trials are pending.

## 26 October 2026 — r31

Release build `VT-20261019-local-r31`, byte-identical to the tested local file
(SHA-256 `b499d655ddd24b348b5d107cbe7ec7feabfba598919b6be57d0395aa38251ade`).
Fill-stitch routing at sharp corners and along inward-curved edges, and pattern
generator defaults and scale spacing, on top of r30. The stitch cache version
changes from 253 to 254, so existing designs are recalculated once.

- Fill stitch: rows at sharp corners reach the edge again. Where the return travel along the edge passed the row ends, the removal of stacked needle penetrations dropped the row ends instead of the travel points. The row then stopped at its last interior stitch and a long diagonal stitch led to the next row (for example at star points). Travel points next to a row end are now dropped, or placed into the same hole.
- Fill stitch: travel along the outline runs 0.35 mm inside it in steps of at most 1.2 mm, instead of exactly on it at every outline vertex. On inward-curved stretches (toes, legs, holes, the inside of curls) every chord between two outline points lay slightly outside, and the final material check cut it into chains of short jumps. Each of them is a machine stop with the needle up, which made stitching slow and loud and added many stitches under 1 mm at the edge.
- Fill stitch: a stitch whose ends lie inside the shape but which runs slightly outside in between is now bent inward by at most 0.6 mm (one or two bend points, checked exactly against the outline) before the material check falls back to a jump. No stitch leaves the shape.
- Fill stitch: the transition from underlay to fill is a travel inside the shape, hidden by the fill that follows, instead of a jump that was trimmed from 5 mm. The connection mode "Jumps" keeps trimmed jumps by design.
- Pattern generator: start with "Fill canvas (10 mm margin)"; "Reset" returns to it.
- Pattern generator, scales: "Spacing" is the free gap between the walls of neighbouring arcs, within a row and to the next row, and the line width no longer closes it. Arcs no longer touch at a spacing above 0 %; at 0 % they meet as before.

Verification on the final file in isolated Chrome, Firefox and WebKit profiles:
a new routing test (five-pointed star and the reported traced gecko SVG, default
settings and "Jumps" mode) passed 8 checks per engine. Every sewn stretch was
checked every 0.1 mm against the curve geometry of its shape: nothing lies more
than 0.05 mm outside. For the gecko, r30 → r31: jumps in the needle points
260 → 49, short jumps in the DST 95 → 29, trims 3 → 1, stitches under 1 mm
2015 → 1296; the star has no cut-off row ends (r30: 3). The pattern generator
test passed 15 checks per engine (spacing measured on the inserted shapes). The
ten public motifs produced the same 18 of 20 DST/PES pairs per engine with no
loss of coverage and nothing additionally outside; jump records fell by about
20 % and stitches under 0.5 mm by about 25 %, while trims stayed equal in total
(+0 to +3 out of 11 600 to 13 200; single photo motifs up to +5). The paint
bucket, tracer, Gecko, catalogue, camera, satin-text, paint-server, import and
language checks were repeated without deviation.

Limits: the embroidery files are no longer byte-identical to r30. The underlay
still changes from line to line along the outline, also around toes; that travel
is hidden by the fill but takes time, and a route through the interior would be
a separate change. Bending moves single connector or row stitches up to 0.6 mm
inward. The "Jumps" connection mode still trims every transition. Physical
machine trials are pending.

## 14 October 2026 — r30

Release build `VT-20261014-local-r30`, byte-identical to the tested local file
(SHA-256 `dc861e0c54623fa6ca8b3c92185380ce15805cfbc3babb2af2b9793b2a70e0ff`).
Paint bucket coverage, smoothing for outline tracing and tracer layout fixes on
top of r29; no tracing or embroidery calculation changed.

- Paint bucket: cover the clicked area completely. The fill ended at the last fully coloured raster pixel, so a fringe of the old colour up to half a pixel wide stayed visible around every fill, and a white gap stayed between a fill and the line around it. Antialiased edge pixels now belong to the area, along thin parts such as spikes and notches up to three pixels deep (not inside bitmaps, whose soft edges would be painted over). In addition, the outline of the fill reaches an eighth of a pixel beyond the raster pixel edges, because the browser's own rasteriser is only that precise: Chrome, Edge and Firefox round horizontal path edges to quarter raster pixels and approximate curves, which hid slivers of the old colour from the bucket.
- Paint bucket: place the fill directly above the area it colours instead of on top of the drawing. Lines drawn above the area stay above the fill. Under a line the fill reaches to the middle of the line, because lines keep their width on screen and become thinner in the drawing when zooming in; under a filled shape it reaches one raster pixel. Seams between two areas that meet under the edge of a shape above are covered. A fill between two members of a group joins the group.
- Paint bucket: recolouring an earlier fill reproduces its outline instead of growing by its own overlap with every click.
- Outline (black-and-white) tracing: new checkbox "Smooth edges" below "Filled instead of outline", with the "Path smoothing" slider moved from "More options" directly below it. The checkbox switches smoothing on (1.5 px, or the strength chosen last) and off. The default stays off, with the pixel outline as before. Without smoothing the outline is byte-identical to r29.
- Tracer preview: keep the zoom and position set with pinch or Ctrl+wheel when a slider or checkbox changes the result. Each new preview image started at the base size and visibly zoomed back within a tenth of a second.
- Colour tracing: show "Group and hide colours" as a second column next to the controls once colours are detected (from a window width of 900 px; narrower windows keep one column). "More options" then open below it in the same column instead of as a third column. The empty box below the source image is hidden; it only appears when it holds the note about reduced processing resolution.
- Add the two new texts in all 31 non-German languages.

Verification on the final file in isolated Chrome, Firefox and WebKit profiles:
the paint bucket in 19 situations per engine with actual mouse clicks and saved
SVG downloads (56 checks per engine). Coverage was measured on the exact
geometry, independent of any rasterisation: at about 45 000 points per engine
along the edges of the covered shapes the old colour is exposed nowhere (apart
from one point in a slit narrower than a pixel), and the fill reaches on average
0.13 to 0.58 px, at thin parts at most 1.6 px, beyond the covered edge. 4 000 random
rasters exercised the flood and outline code without a browser. The smoothing
switch and slider passed 15 checks per engine including actual imports, the
tracer layout and preview zoom 9 checks per engine. The ten public
motifs produced the same 18 of 20 DST/PES pairs per engine, all byte-identical
to r28; the tracer interface, Gecko, satin-text, catalogue, camera, paint-server
and import checks were repeated without deviation.

Limits: the fill remains a raster result. Its outline is a staircase of half
pixels and lies up to about 0.6 px outside the covered edge, at thin parts up to
1.6 px; slits narrower than about one raster pixel are left open, so some of the
old colour can remain inside them. At corners
of thin outlines the fill can show one raster pixel (0.5 px) beyond the line at
very high zoom; its position relative to the middle of a line is accurate to
half a raster pixel. Under lines thinner than about 0.6 px the fill can show on
the other side. A click takes 80 to 170 ms on an A4 page instead of 45 to
130 ms, and up to about 0.3 s for the whole page background. The new
translations were not reviewed by native speakers. Otherwise unchanged from r29.

## 13 October 2026 — r29

Release build `VT-20261012-local-r29`, byte-identical to the tested local file
(SHA-256 `75ccbd71a877bd2fae4f4e9f3d253247d06a7a58d525660142c927c671f76ee5`).
Tracer interface adjustments on top of r28; no tracing or embroidery calculation changed.

- Show the colour count below the heading "Group and hide colours" on its own line instead of inside the wrapped heading.
- Replace the collapsible "presort colours" entry by a single checkbox, "Arrange colour circles by colour family", with a note saying that it only changes the display and helps when merging by hand. The function itself is unchanged.
- Show "Filled instead of outline" directly below the threshold in outline (black-and-white) tracing. It was only reachable under "More options"; a retained setting is now visible when the tracer is reopened. "With inner shapes" stays under "More options".
- Add the two new texts in all 31 non-German languages.

Verification on the final file in isolated Chrome, Firefox and WebKit profiles:
11 interface checks per engine including an actual filled import; the ten
public motifs produced the same 18 of 20 DST/PES pairs per engine, all
byte-identical to r28; the Gecko, satin-text, catalogue, camera and import
checks were repeated without deviation.

Limits: unchanged from r28. The new translations were not reviewed by native
speakers.

## 12 October 2026 — r28

Release build `VT-20261011-local-r28`, byte-identical to the tested local file
(SHA-256 `82b267ce32212d2ed1f14fef8a74926dd16d693379c10b2bbaa0c1522f5b8829`).
Repairs from an independent re-verification of r27.

- Import SVG files that use gradient or pattern paint again. r27 rejected the whole file as invalid; as before r27, an object painted only by a gradient or pattern is skipped and counted, and everything else is imported.
- Name the actual cause in import notices: separate notices for skipped gradient, pattern and image objects, for `use` references, and for objects imported without their gradient or pattern paint. Unpainted objects such as an artboard frame no longer raise a loss notice. The notices also appear when nothing could be imported.
- Do not stitch characters of imported SVG path text that Gecko does not draw. Characters beyond the end of the path were piled up at the path end and characters before its start were continued in a straight line; text that lies completely off its path is now rejected in Gecko as in Chromium. Chromium output is unchanged. Stitch cache version 253.
- Keep the fixed limit of five million calculation steps per object, but allow 30 s instead of 5 s of active computing time in the pausing background calculation. The 5-s limit made the same design export or lock depending on device speed and load. The synchronous calculation keeps its 5-s limit.
- Let the fill underlay pause between its passes like the main fill and remove a quadratic scan from the short-stitch merge. Stitch output is unchanged.
- Stop a camera stream that arrives after Cancel or after switching cameras, and remove the Escape handler when the camera view closes.
- Complete 59 messages in all 31 non-German languages: SVG import diagnostics and notices, the empty laser export, the custom format label and the caption in the tracer help illustration. The fill style and satin underlay option "Kontur" is no longer shown as "Stroke".

Integrated verification on the final file in isolated Chrome, Firefox and WebKit
profiles with actual saved downloads: the ten public motifs in colour and
black-and-white mode produced 18 of 20 DST/PES pairs in each engine (r27:
17 or 16, 14 and 16). All pairs that r27 produced are byte-identical (17 in
two Chrome runs, 14 in Firefox, 16 in WebKit); the newly exported sunflower
equals the output of r27 with only the time limit changed. The files of the
material, satin-text, Gecko and font tests are byte-identical to r27 in every
engine; the only changed files are the corrected Gecko path-text overflow
cases. Further checks: eight gradient/pattern imports and 18 notice cases per
engine, 13 path-text visibility cases per engine compared against the
browser's own rendering, 14 camera checks with a simulated device, and the new
messages in 32 languages through the application's own translation function.

Limits: gradient and pattern paint itself is still not imported, and `use`
references are reported, not resolved. WebKit still locks imported path text
that overflows its path. The main fill pass of one object remains a single
block (longest observed main-thread task 2.4 s in the landscape motif,
unchanged; butterfly 3.4 s to 1.2 s, sunflower 3.9 s to 2.1 s). The
synchronous 5-s limit, the 2.5-s outline check and all fixed safety limits are
unchanged; the fern motif still exceeds the 100,000 contour-point limit. Runs
of very short jump records in satin-text DST files were observed and left
unchanged because their effect on a machine is untested. The new translations
were not reviewed by native speakers. No complete SVG/browser/device
certification and no physical machine/material approval is implied.

## 5 October 2026 — r27

Release build `VT-20261005-local-r27`, byte-identical to the tested local file
(SHA-256 `28c15f5bd5ee6c87777d5437355439bdd6e18ba49adb6983a051611095cae73c`).

- Canonicalise supported static CSS paints before project persistence, including escaped colours, modern RGB/HSL and inherited SVG currentColor. Migrate known paint fields in detached legacy project/undo data while retaining strict validation and original recovery downloads.
- Exclude alpha-zero and zero-width unpainted geometry from embroidery and DXF, including gear/wheel exceptions and conversion paths. Preserve visible controls and correctly convert named/RGB/HSL red to the PES thread palette.
- Preserve supported SVG path-text geometry, anchors, baseline offsets and positioned text spans. Wait for registered fonts before measuring; cancellation cannot commit stale text. Correct exact-path rotation and reject fully overflowed text instead of generating phantom stitches.
- Preserve imported SVG line caps, joins and miter limits. Scale non-scaling strokes correctly for PNG/PDF raster export; project/graphic SVG semantics remain unchanged.
- Run Satin/lengthwise text skeletonisation and routing in a local Worker with revision, cancellation and export guards. Missing fonts and Worker failures do not silently substitute text or release incomplete files. Keep the existing large-raster limit, checked before expensive calculation. Stitch cache version 252.
- Protect strong light/dark contrast during automatic colour merging, including the tested WebKit Gecko. Automatic merging, exact target group count and original source pixels are retained.

Integrated verification: three browser engines; actual project-SVG, DXF, DST,
PES, PNG and PDF downloads; project reimports and historical IDB recovery.
The dedicated stitch suite saved 30 files, independently decoded all 15 DST/PES
pairs and retained byte parity in 30 comparisons. SVG tests covered 14 import/
roundtrip cases plus four rotation/overflow cases. Gecko passed in all three
engines, with six independently decoded embroidery files. A fresh network-offline
Chrome launch of the final local file also passed through actual export.

Limits: unsupported SVG typography and partial alpha are explicitly rejected;
new SVG diagnostics are not yet fully translated. Worker execution reduces the
long UI block, not total compute cost (10 large M glyphs: 16.194 s total,
167 ms maximum observed main-thread LongTask in the integrated test). Very large
text still reaches the existing raster limit. Stronger contrast protection can
increase complexity in photographs: the tested fern produced 69.3% more paths;
nine other public motif groupings remained unchanged. PDF remains JPEG-based.
No complete SVG/browser/device certification, LightBurn validation or physical
machine/material approval is implied. Already lost source detail or incorrect
historical imports may require reimporting/retracing the original.

## 4 October 2026 — r26

Release build `VT-20261004-local-r26`, byte-identical to the tested local file
(SHA-256 `fedad10331bf614c0cd02cae95700543de1725d43d08e8d63fd3f9c4027f879b`).
Includes the preceding local r23-r25 interface and contour-preview changes.

- Keep test-card embroidery and parameter locks scoped to the active canvas. Do not change other canvases' persistent stitch visibility; do not blindly unhide previously saved objects.
- Reject an active export object if all its sewn movement disappears after actual 0.1-mm machine-grid quantisation. Report the object ID and an explanation; applies to DST/PES/PEC/EXP.
- Improve lengthwise lettering against the shaped whole-word contour while preserving existing main rows. Connect compact repair runs only through checked material, preserve holes, and decline reordering that increases remaining jump distance. Add bounded reference-word caching and computation limits. Stitch cache version 251.
- Add an optional blue finishing-contour display guide for internal previews. It does not add stitches and is hidden for stale/error previews, external files and partial playback.
- Restore consistent round, contrasting help buttons and organise area settings.
- Refresh canvas dimensions without stitch data and suppress frame warnings based on a previous drawing's stale bounding box.
- Complete 31 targeted UI/message keys in all 31 non-German languages, including dynamic text controls, export warnings and help. Fix the desktop RTL preview/header column placement.
- Update version notes and stop presenting unresolved historical symbolic identifiers as GitHub commit links.

Verified: real-browser Gecko/test-card/return/reload, imported micro-object error
handling, Pacifico in three sizes, DE/EN/AR views and a mobile layout. Targeted
source tests include 28 test-card checks, 56 export-guard cases, 40 text cases,
eight text safety checks and translation/syntax regressions. Twenty regular
exports remain byte-identical; 160 additional saved text files were independently
decoded with matching ordered stitch geometry across all four formats. Twenty
Satin text cases retain their previous point arrays. These counts are bounded
tests, not complete end-to-end coverage.

Remaining limitations: fine lettering still has short detail stitches and jumps;
large lengthwise words can take longer. Whole-word coverage improved in 17/20
measured lengthwise cases, not every possible font or design. Tiny subpaths inside
otherwise valid compound objects can still collapse. Machine-grid rounding can
slightly exceed a nominal stitch-length setting (observed Satin maximum 7.052 mm
for a nominal 7 mm). Actual browser-download round trips, cold-offline and final
cross-browser/target-application checks, and physical sew-outs remain incomplete.
No general error-free or manufacturing approval is implied.

## 3 October 2026 — r22

Release build `VT-20261003-local-r22`, byte-identical to the tested local file.
Includes the preceding local r20/r21 tracer and palette-interface work.

- Keep the final assigned tracer pixels in an owned buffer instead of re-reading the display canvas. Controlled one-unit RGB readback differences no longer create extra islands; automatic colour merging and intentional one-pixel features remain supported.
- Preserve the geometry of tiny closed running-stitch contours with size-dependent simplification. Ordinary contours and open paths keep their previous rules. This can create more micro-stitches, not necessarily better sew-outs.
- Do not exempt an entire micro-stitch-only run from the quality warning as if it consisted solely of tie stitches.
- Use the existing 0.001-pixel source-frame minimum consistently in SVG rendering, node editing, separation and stitch mapping. Valid source frames below 0.5 pixels no longer shrink again or shift incorrectly.
- Include texture pattern definitions and rotated bounds in copied/selection SVG. Keep existing clipboard MIME fallbacks; replace universal compatibility claims with a short translated file-export shortcut hint.
- Stitch cache version 249.

Verified on the integrated build: 1,522 stitch/geometry regressions, 11 tracer
readback/worker checks, 41 automatic-merge checks, 55 crop/scale/alpha checks,
28 selection-SVG checks and 32 clipboard API checks. The broader tracer quality
suite remains 318/322, with the same four existing quantisation deviations.
Additional project/export checks and 19 independently decoded saved DST files
passed. Machine files from isolated encoder checks are not browser downloads.

The real-browser fresh Gecko workflow (automatic merge, background removal,
apply, embroidery preview) completed without hiding micro-objects. DST export
was triggered, but its saved browser file was not independently confirmed.
Direct paste into the tested macOS Inkscape 1.2.1 remains unresolved. Complex
motifs still meet calculation limits; complete browser round trips, cold-offline,
final cross-browser, target-program and machine/material checks remain open.
Other geometries collapsing below the machine format's 0.1-mm grid still need
a general post-quantisation export guard. Existing projects are not silently
rewritten. No general error-free or manufacturing approval is implied.

## 2 October 2026 — r16

- Keep the routine storage notice closed even when archived conflict backups exist. Backup details remain available through the status bar.
- Remove the loaded-backup timestamp from the notice; the recovery list retains its entry dates.
- Preserve warnings for real save/restore failures, active conflicts, degraded storage, reset operations and a resumed tab whose own prior state differs from the displayed main document.
- Storage writes, recovery data and loading logic are unchanged. Verified with 19 regression assertions and a real two-tab conflict, reload, and recovery-list workflow.

## 2 October 2026 — r15

Release build `VT-20261002-local-r15`, byte-identical to the tested local file.

- Replace the misleading missing-DST placeholder for editor drawings with actual preparation, empty, inactive-object and calculation-error states. A direct **Recalculate** button is available in the empty preview.
- Preserve the last valid preview on calculation failure and explicitly mark it as not updated. Reset playback controls when the current drawing has no active embroidery; restore them after a successful calculation.
- Use one eligibility check for preview and export. Hidden, disabled or ignored whole objects are excluded; a separately active differently coloured outline remains available when only the fill is hidden.
- Add contextual hints in all 32 supported languages. Numerical stitch algorithms, stitch cache 245 and strict export error guards remain unchanged.

Verified with real browser failure/retry/recovery, hidden-fill/active-outline,
manual recalculation and language-switch flows; 382 source-function, pipeline,
translation and syntax assertions passed. Additional eligibility and production
DST/PES/PEC/EXP encoder tests passed. The exact cause in the unavailable reported
user drawing remains undetermined; no new machine/material approval.

## 2 October 2026 — r14

Release build `VT-20261002-local-r14`, byte-identical to the tested local file.
Includes the previously unpublished r13 fixes.

- Split compound SVG colour shapes into separate components while retaining holes; one combined selection frame for multi-selection.
- Dedicated **SVG for laser (text as outlines)** export: raster-derived text/path-text contours with an expanded export page where needed. Editable project SVG retains its text. DXF text export remains unsupported.
- Tracer colour/black-and-white demo switching, visible background selection and interface translations improved.
- Background removal now follows the existing colour-distance threshold without stranding darker JPEG background pixels at a second brightness cutoff. Automatic colour merging and contour tracing are unchanged. Similar light foreground edges can still be removed.
- Short embroidery rows can no longer mutually eliminate each other; negative pull compensation cannot collapse a usable short row. Stitch cache updated to 245. Empty active objects still block export.
- Reproduced the Gecko-without-background workflow: after component splitting, 8 objects instead of 127 and no empty-stitch errors in the tested configuration. Existing vector documents are not silently cleaned; retrace the source image.

Actual Gecko DST/PES downloads were independently decoded: identical ordered
nonzero sewn segments and colour blocks after origin alignment. Format-specific
trim commands are not a guarantee of identical machine behaviour. Actual project
SVG metadata and laser SVG output were also inspected. Cross-browser, cold-offline,
LightBurn and physical material validation remain incomplete; no manufacturing approval.

## 2 October 2026

Release build `VT-20261002-local-r12`. Application bytes are unchanged from the tested local candidate.

- Distinct freehand, line and curve preview cards with interaction hints in all 32 languages; Bezier handles retained in previews.
- Consistent micro-stitch quality warnings across legal zero-length stitch records; exported stitch geometry unchanged by this warning fix.
- Visible-colour paint bucket with tolerance, independent vector output, undo and cancellation safeguards.
- Editable SVG projects replace the `.linea` save option; legacy project import remains available.
- Triangle/Brackets living-hinge cutouts, quieter snap confirmation and independent colour/black-and-white tracer previews.
- Includes the preceding local tracing, text, embroidery, project-storage and translation repairs.

Known validation gaps: real browser downloads and reimports, final cross-browser and cold-offline checks. Fine embroidery details and laser/material behaviour require physical samples; this is not a manufacturing approval.

## 2026-06-17
- Text on a path: distance slider (outside / on the line / inside), arc side, letter spacing and text colour; glyphs now sit straight on rectangles, polygons and stars
- Image tracer: camera capture and a test-image button
- English README and repository metadata

## 2026-06-16
- Image tracer: full coverage, no dropped shapes; enclosed same-colour areas are kept and raw trace colours are preserved
- Same-colour fragments are combined into one shape per colour

## 2026-06-15
- Embroidery fill: cleaner dense rows without diagonal or staircase artefacts
- Tie stitches are recognised correctly by external analyzers

## 2026-06-14
- Embroidery settings: value input boxes, translated density warnings

## 2026-06-13
- File import: SVG and DXF as real vectors, embroidery files (DST/PES/EXP/PEC)
- Contour fill as a real spiral
- In-app changelog, manual value entry in the embroidery settings

## 2026-06-12
- Reworked embroidery panel: help cards, stitch types and stitch order
- Pattern generator fixes (3D / origami)
- Additional export formats (EXP/PEC), tracer mode-switch fixes
- Many interface strings translated across 31 languages

## 2026-06-11
- First public release: browser-based vector editor (draw, trace images, embroider, 3D/laser templates, box generator)
- All editor fonts embedded, 31-language interface, text-on-path embroidery
