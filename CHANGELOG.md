# Changelog

## 2 January 2027 — r63.6

Release build `VT-20270102-local-r63.6`, byte-identical to the tested local file
(SHA-256 `5f988e8fd109af10b3936d410eba8d4dd91becf698c96073e79bce9b58c2308b`).
r63.6 keeps the row that r63.5 moves into a gap narrower than 0.2 mm from being sewn over thread of another colour. r63.5 had
named this as open for thin filled shapes. The checks for this release showed that it is wider: a running stitch line, a satin
line or an outline band of another colour in such a gap was sewn over as well, and in these cases r63.5 was worse than r63.4.
Embroidery files differ from r63.5 only in filled areas that have such a gap with something of another colour stitched in
it, and in shapes with a stored end row spacing of 0. Traced images are unchanged. With underlay, which is the default,
the release changes little at a single stroke in the gap, because the underlay of the area covers most of it in r63.4,
r63.5 and now. The correction has a price, which is named below: the filled area concerned is calculated as in r63.4
again, so the open strips of r63.4 come back there. The stitch cache version goes from 292 to 293, so every shape is
recalculated once.

Embroidery, fixed:
- Another colour in the gap. If the embroidery shows something stitched in another colour on top in a gap below 0.2 mm
  between two parts of one filled area, the whole area is calculated as in r63.4: no row is moved into its gaps and the
  underlay stays where r63.4 had it. Counted are filled shapes and closed satin areas (by their area), and running stitch,
  bean stitch, satin lines, satin columns, outline bands, the grid lines of a rectangle and the spokes and bore of a wheel or
  gear (by the distance to their path, half the stitched width and at least half a thread of 0.35 mm). Own thread on thread of
  the other colour in r63.4, r63.5 and now, sum of eight positions with 160 mm of gap, row spacing 0.3 mm, no underlay,
  calculated outside the browser: a filled stroke 5 mm long 0, 41.5 and 0 mm, a running stitch line along the gap 0, 147 and
  0 mm, a satin line of 0.8 mm 71, 219 and 71 mm, an outline band of 1.5 mm 0, 73 and 0 mm, a satin column made of two lines
  131, 262 and 131 mm, a grid line of a rectangle 2, 161 and 2 mm.
- In the app in Chrome, 3000 drawings from 14 templates were stitched. In 1463 of them another shape stitches in the gap.
  r63.5 moved the row in every one of them. Now 787 are held back, 63 are backgrounds and 605 are lines that only cross the
  gap (both see below), and 8 are not recognised (see the limits).
- End row spacing of 0. With a stored end row spacing of 0, a negative or an empty value, r63.5 did not move the row into
  the gap at all, but the underlay withdrew as if it had. With underlay 5.2 instead of 2.2 mm were open in one measured
  shape and 3.0 instead of 2.4 mm in another (r63.5 and r63.4), without underlay the strip stayed open as in r63.4 (19.7 mm
  of 20 in the picture comparison, now 0). Such a shape is now calculated like one without end row spacing (32 of 32
  positions per value). Whether the interface can produce this value was not checked, a stored project can carry it.

What changes in embroidery files and what does not:
- The rule decides for the whole filled area, not for the single gap. Holding back only the occupied piece made the thread
  run back along the gap and twice over the stroke (82.9 mm on a stroke of 5 mm, where r63.5 had 41.5 mm). Holding back only the
  occupied gaps gave the area a row plan that neither r63.4 nor r63.5 has, with more fabric open than in both (one curved
  gap: 16.9 instead of 1.8 mm). With the rule for the whole area every shape is stitch-identical either to r63.5 or to r63.5
  with the correction switched off, which is the calculation of r63.4 (1109 of 1109 random shapes of the review, 206 of 206
  of the author). No shape has more fabric open than the worse of r63.4 and r63.5.
- A background does not hold the correction back. If a filled shape of another colour runs on under both parts (it covers
  everything across the rows from 0.5 mm beside one edge of the gap to 0.5 mm beside the other), the gap counts as a gap in
  the cover and the row is moved as in r63.5. With 0.3 mm instead of 0.5 mm a stripe of 1 mm passed as background, 0.5 and
  1.0 mm gave the same results. Lines and bands never count as background.
- A line that only crosses the gap does not hold the correction back. A line or band counts as lying in the gap when it
  occupies the gap in one piece for more than 1.5 times its stitched width plus 0.35 mm, or a shorter gap from end to end.
  Several lines one after the other are counted together. Without this exception every contour line over two areas took the
  correction from the whole area (154 instead of 0 mm open without underlay in the measured case).
- The order that decides what is on top is the stitch order that also decides which fill is cut out of which, not the order
  in the drawing.
- Unchanged against r63.5: filled areas without another colour in a gap (400 of 400 calculated cases stitch-identical) and
  shapes made by the tracer of the app, which stay excluded from the correction as in r63.5 (391 of 391 and 975 of 975
  calculated shapes with the mark of the tracer stitch-identical to r63.5, at the last and at an earlier build, also beside
  shapes of other colours and with an end row spacing of 0). For the files of the tests see the regression at the end.

Worse than in r63.5, or still open:
- With underlay, which is the default, the rule changes little at a single stroke or line in the gap. The underlay of the
  area itself runs along such a gap and lies on the other colour, in r63.4, r63.5 and now (on 17.7 of 20 mm in the picture
  comparison). Own thread on a stroke over the whole width with underlay, sum of eight positions: 459, 567 and 459 mm in
  r63.4, r63.5 and now. So the stroke is not made visible there, the rule only takes the additional row away again. What it
  protects in full is the case without underlay and shapes with several thin lines between their parts, see the picture
  comparison below. The underlay in such a gap was not changed.
- Fabric open again where the rule holds back. An area that is held back shows the strips of r63.4 at all of its gaps, also
  at gaps without another colour. The test drawings of the review were built to have something of another colour at one gap.
  Open fabric in r63.4, r63.5 and with the rule, without underlay: 600 drawings with one gap 3235, 260 and 1842 mm, 300
  drawings with three gaps 5081, 280 and 2976 mm (holding back single gaps would have left 1804 mm). With underlay 230, 44
  and 134 mm and 199, 32 and 124 mm. These sums were measured at an earlier build and are not typical, they show the price
  per area concerned.
- A background with the same row grid is still sewn over, as in r63.5. If the background has the same angle and the same
  row spacing, one of its rows falls into the gap as well and closes it. The moved row then lies on it: 1.7, 120.5 and
  120.5 mm of own thread on background thread in r63.4, r63.5 and now, with no fabric open in all three. r63.4 was better
  here. The same holds for a background at 45 degrees, which fills the gap with its own rows (4.7, 162.9 and 162.9 mm in
  another set of shapes), and a filled stripe of another colour from about 1.1 mm width on counts as background. It was left
  like this, because holding back would open the fabric wherever the background row in the gap is dropped.
- A line that crosses is sewn over on its width. Most per position measured: 8.2 mm at a satin band of 5 mm crossing at 40
  degrees, 3.5 mm at a band of 2 mm, 0.8 mm at a running stitch line at 30 degrees. In the drawings stitched in Chrome the
  mean was 2.1 mm, 62 of 605 were above 4 mm. A comb of lines 0.5 mm apart or more counts as crossing (12.8 of 16 mm sewn
  over), as does a dashed line with gaps of 0.8 mm (10.8 mm). Five running stitch lines of 0.5 mm side by side stay free (14
  instead of 7 mm).
- Lines close together hold back although each only crosses: two satin lines of 2 mm crossing side by side take the
  correction from the area (15.3 mm open instead of 0 in six positions of the review, 146 mm in eight positions of another
  shape of the author), and so does a single crossing running stitch line if the gap is only about 0.5 mm long.
- A stroke shorter than the gap. The whole area is held back, so the gap is open beside the stroke as in r63.4 (14.4 of 20
  mm without underlay at a stroke of 5 mm). If that stroke is stitched after the area, r63.5 was better: the row under it
  did no harm. The rule does not use the stitch order between the area and the stroke, because the order can still be
  regrouped by colour afterwards (read in the source, no example was calculated).
- A gap that slants with a line in it. At a gap of 0.1 mm rising by 2.3 and 3 mm over 20 mm the area is held back, and the
  rows of r63.4 lie on the line more than those of r63.5 did (356 instead of 298 mm and 314 instead of 291 mm).
- Not recognised: the mitre tip of a satin band reaches beyond the width that is tested (0.58 mm at most), and an outline
  band of another colour that belongs to an area of the own colour underneath is also stitched along the cut edge, which
  the rule does not see (7 of 1463 drawings, two of them looked at). The band along the cut edge is older behaviour.
- Too careful: text holds back with its whole frame, a satin column made of two lines with its frame plus 1.25 mm. A
  background with a hole 0.2 mm beside the gap, or made of two shapes that meet in the gap, does not count as background
  (118.2 mm open in six positions at an angle of 90 degrees).
- Sizes that cannot be stitched: the gap is tested every 0.1 mm along and at three places across, its ends are left out on
  0.02 mm. A filled shape thinner than about 0.03 mm at the edge of the gap can lie between the test points.
- Traced images still do not get the correction of r63.5. Giving it back to them was built and dropped: with the rule as it
  then was, a hatching of black lines 0.55 mm apart in a traced image would have had 321.6 instead of 4.8 mm of white on
  black. The rule was corrected, the exclusion was kept. A traced shape that has lost its mark (united or cut with another
  shape, pasted into another tab, exchanged as plain SVG) is now protected by the rule like a drawn one (the cat of r63.5
  without the mark: 0 instead of 1.9 mm of white on black).
- Calculation time. 300 shapes with such gaps took about 3.54 instead of 3.39 s in Chrome (an earlier build), 300 imported
  SVG paths 28.9 instead of 28.5 s, 300 drawn shapes 25.4 instead of 25.0 s. For 401 SVG paths that cannot be edited, all
  stitch cache keys once took 270 instead of 53 ms outside the browser (an earlier build, not measured again).
- Older and unchanged: if a fill has no angle stored, the top layer uses 45 degrees and the underlay 0, so the underlay
  does not see the rows of the top layer at such gaps. And r63.5 leaves more fabric open than r63.4 in 2 of 560 random
  drawings of the review (14 and 27 mm, 0.3 and 2.9 mm, both at a row spacing of 0.4 mm), which fits the limits named for
  r63.5.

How this was checked: the rule was built in several rounds, and each round was read by someone who did not write it. A
different AI model read the first version, which tried to calculate where the other shape stitches, and refuted it with two
examples. The rule was then changed to ask what lies on top in the gap. The same model read the second and third version
and found real faults each time: a curved line was dropped because its frame only used the anchor points, separate parts of
one shape passed as background, a satin column with a second rail was not seen, several lines side by side passed as
background. All were reproduced with the real stitch calculation and corrected. Its fourth round broke off after two of
five points, it named three further special cases, which were corrected, and gave no final verdict. It did not read the last
three changes (crossing lines, counting lines together, gaps occupied from end to end).
A session that wrote none of the code reviewed every version with its own shapes and the real stitch calculation, and the
last version with 1109 random shapes, 391 shapes with the mark of the tracer and the 3000 drawings in Chrome named above. It
found the cause of the row plan that was worse than r63.4, the lines that were not protected in r63.5, the jagged line that
passed the first rule for crossing lines, and the two cases closed by the last change. Its verdict on the last version: no
known fault that speaks against it, with the limits named above. It changed a neighbouring shape in Chrome step by step
(moved, recoloured, hidden, deleted, stitch type and width changed, only a curve handle dragged): the area was recalculated
correctly every time.
The numbers in this entry come from the author and from this review. Most were calculated outside the browser with the
stitch calculation of the app. Where «an earlier build» is said, the shapes concerned are stitch-identical between that
build and the release build in the comparisons made (248 values of the drawn cases, 400 calculated cases).

A picture comparison in the thread view (Chrome, rows at 0 degrees, gap 0.1 mm, row spacing 0.3 mm, two positions per case)
was made at the release build by a session that wrote none of the code, with r63.4 and r63.5 beside it. The stitch files of
the 32 cases of the comparison for r63.5 are byte-identical at the release build, and the 2 pictures of curves are
pixel-identical. Of 31 new cases, against r63.5 6 are better, 17 equal (15 byte-identical), 1 mixed, 6 slightly worse and 1
worse. Against r63.4 24 are equal (16 byte-identical), 4 better, 3 mixed and none worse. Better than r63.5: without underlay a
stroke over the whole width, a running stitch line and a satin line (own thread on the other colour on 20 mm of gap 20.2 to
0.4 mm, 18.3 to 0 mm and 36.6 to 18.3 mm), a drawn hatching with and without underlay (black visible 7.0 instead of 1.7 mm²
and 11.6 instead of 1.7 mm²), and an end row spacing of 0 without underlay. Equal: crossing lines, backgrounds, a hatching
with the mark of the tracer, a comb of 1 mm. Slightly worse than r63.5: with underlay a stroke of 5 mm, a stroke over the
whole width, a running stitch line, a satin line, a jagged line and a dense comb in the gap. The underlay covers most of them
in every version, as named above, and the release build leaves separate pieces of the stroke where r63.5 left a thin line with
windows (0.32 instead of 0.47 mm² visible at the stroke over the whole width, 0.20 instead of 0.29 mm² at the stroke of 5 mm).
Worse than r63.5: the stroke of 5 mm stitched after the area, without underlay, named above. The same stroke stitched before
the area is mixed: it is visible in full, and 14.4 of 20 mm of the gap are open. Against r63.4 the backgrounds without
underlay are mixed: the strip of background in the gap shrinks to about a third of its width, and the gain that is the reason
for the exception for backgrounds showed in one of three drawings with a background at 90 degrees, in the other two the
background thread already ran through the gap. Not every picture was looked at singly, and the page of the comparison was only
checked for its links, not opened in a browser.

The fixed test of r63.5 for such gaps passes unchanged at the release build, with 103 of 103 checks in Chrome and 92 of 92
each in WebKit and Firefox, in a single run and again in the regression. A new fixed test measures the rule in the app at 18
points: a filled stroke of 5 and of 1 mm and a running stitch line in the gap are not sewn over. Five lines side by side, a
jagged line, a dense comb, a chain of 30 short lines and a line through a gap of 0.85 mm hold the area back. A line crossing
at 90 and at 60 degrees, a background at 90 and at 45 degrees, a stroke of the own colour and a hidden stroke do not. An area
that is held back is stitch-identical to the calculation without the correction in 16 of 16 positions, with and without
underlay. An end row spacing of 0, a negative and an empty one give the stitches of no end row spacing in 24 of 24. A shape
with the mark of the tracer gets no row in 16 of 16, the same shape without it does. The release build passes 18 of 18 in
Chrome, Firefox and WebKit, r63.5 passes 8 of 18 in Chrome. The test belongs to the regression from now on. In a single run
before the regression the 76 files of the tracing test were byte-identical to r63.5 in Chrome and in WebKit.

The two fuzz tests contain no shape on which the rule works. They only show whether anything else changed. At the release
build the fill fuzz test against r63.5 reported no new severe finding (two random seeds of 600 areas each and 20 fixed cases,
no page error), the stitch path fuzz test (3000 shapes) none against its reference.

Not checked: a stitch-out on a machine and on fabric, real Safari, touch devices, a laser. Also not checked: how often
these cases occur in real drawings, arrows, another shape on top of the area, loading older projects, row spacing above
0.5 mm. The filter that leaves out distant shapes when the stitch cache key is built was calculated at 20000 editable SVG
paths and 20000 drawn shapes, none was left out wrongly, but not at smoothed SVG paths.

The full regression in Chrome, Firefox and WebKit against r63.5 (100 test runs, 1 hour 12 minutes) ran once at the release
build and passed: 2170 output files are identical to r63.5, 6 differ only in a time stamp and none differs otherwise, in all
three browsers and including the traced images. No change had been entered as expected. The run reported the 13 known
deviations of older tests as at r63.5 and nothing else. The two fixed tests passed in it as stated above. Of 97 test times 96
lie between 0.92 and 1.10 times those of r63.5, and one test that runs outside the browser took 2 instead of 1 s. The computer
was on battery power for part of the run and did not sleep.

## 1 January 2027 — r63.5

Release build `VT-20270101-local-r63.5`, byte-identical to the tested local file
(SHA-256 `21f4d10a430933d333780d0b2cb3f4a1431bd5e34ea91d822f3b7b3d854b7775`).
r63.5 fixes the cause behind the three underlay corrections of r63.4: a row of the top layer that fell into a gap narrower
than 0.2 mm between two parts of one filled area was left out. Embroidery files differ from r63.4 only in filled areas that
have such a gap along the rows, and only where a row falls into it. Traced images are left as in r63.4, the reason is given
below. What was measured to be unchanged is named below. At the
default row spacing of 0.3 mm the open strips along these gaps are closed in nearly all shapes measured. A fine light line
can remain, and with wider row spacing some shapes are worse than in r63.4, see the section on that. The stitch cache version
goes from 291 to 292, so every shape is recalculated once.

Embroidery, fixed:
- The missing row is now sewn. It moves by at most 0.12 mm to the edge of one of the two parts. If the gap slants, the two
  pieces of the row each end in their own part. Without underlay, the two rows beside the gap were 0.60 mm apart in r63.3 and
  r63.4 and are now at most 0.36 mm apart with a straight gap of 0.1 mm, and 0.31 to 0.40 mm with straight gaps of 0.05 to
  0.19 mm (row spacing 0.3 mm). This is an older fault: r63.3 and r63.4 both left the row out, and r63.4 only closed the
  strip with the underlay, where it could.
- Total length of the open strip in r63.3, r63.4 and now, counted where more than 0.1 mm of fabric is free, sum of eight
  positions on the sheet, calculated outside the browser, row spacing 0.3 mm: twelve flat stacks of two parts 40.5, 1.3 and 0
  mm, five parts of 18 by 0.7 mm 0.5, 188 and 0 mm, two parts of 20 by 8 mm with a gap of 0.19 mm 15, 11 and 0 mm, three
  islands with ring gaps of 0.1 to 0.19 mm 46, 31 and 0 mm, twelve slanting gaps between parts of 18 by 8 mm 26, 12 and 1.6
  mm.
- In 120 random stacks the open strip fell from r63.4 to the build before the last change as follows, at the same eight
  positions: 30 stacks with a row spacing of 0.25 mm from 291 to 20 mm, 60 with 0.3 mm from 647 to 91 mm, 30 with 0.4 mm from
  665 to 356 mm. Only fabric inside the parts and in gaps below 0.2 mm is counted here.
- Fewer trims and jumps at most of these gaps, counted together in r63.3, r63.4 and now: 81, 32 and 0 at the twelve flat
  stacks, 269, 130 and 75 at the twelve slanting gaps, 2403, 1672 and 1235 in the 120 random stacks. At a gap between two
  flat parts that rises by 0.3 mm over a width of 18 mm they fall from 26 to 3, with 1 mm from 50 to 13. r63.4 had named both
  as worse than r63.3 (14 and 33).
- Equal flat stacks in one drawing look the same again. At the default row spacing flat parts get no underlay at a straight
  gap of this kind any more, because the top layer closes it.

What changes in embroidery files and what does not:
- The correction works for the stitch type fill, with a row spacing above 0.225 mm, at gaps below 0.2 mm between two
  different parts of one area, where the row runs in the gap for at least 0.5 mm (3 mm where the gap widens to 0.2 mm).
- It does not work for shapes made by the tracer of the app (colour, black and white, laser). They are calculated as in
  r63.4. The reason: in a traced image the gap between two parts of one colour can hold a thin stroke of another colour,
  and the new row was sewn over it. The regression found this at a traced cat in WebKit, where a black stroke 0.1 mm thin
  above each eye disappeared under a white row on about 1 to 1.4 mm. In the ten traced test images the correction had
  changed no other file, in Chrome none at all. Where a traced image has a real gap below 0.2 mm between two parts of one
  colour along a row, the row is still missing there, as in r63.4. In the test images this was measured at one place, in the
  same cat, see the checks below. This is
  not a complete protection of traced images: a traced shape counts as drawn again after it is united or cut with another
  shape, after it is pasted into another tab and after an exchange as plain SVG, and there the stroke can be sewn over
  again. Paint bucket areas count as drawn. A traced shape that is reworked by hand, and a drawing that is sent through the
  tracer, stay excluded from the correction.
- Unchanged against r63.4: shapes with gaps of 0.2 mm and more, with gaps across the rows, with holes, and single shapes (104
  of 104 calculated runs and 48 of 48 in Chrome in the second review, both at an earlier build). In Chrome all 76 files of
  the tracing test and all 382 files of the text test, the stitch matrix, the slit test, the connection test and two further
  fixed tests are byte-identical to r63.4. These tests contain no gap of this kind on which the correction works, so they
  show that nothing else changed. They say nothing about the correction itself. For Firefox and WebKit see the regression
  at the end.

Worse than in r63.4, or still open:
- A fine light line at gaps close to 0.19 mm and at slanting gaps, also at the default row spacing. Where it was calculated,
  it is about 0.05 mm of free fabric, so most of it is not counted in the strip lengths above, but it is visible in the
  thread view. At two flat parts of 20 by 2 mm with a gap of 0.19 mm it runs without a break at 2 of 8 positions, where r63.4
  showed broken strokes. Along a 40 mm long, slightly slanting gap of 0.19 mm there is a straight light stroke of about 5 to
  25 mm at all eight positions, where r63.4 was broken and jagged (more than 0.1 mm of fabric is free on 0.6 instead of 4.4
  mm). At a gap that rises by 0.5 mm over 18 mm a line of about 10 mm is visible at one position, where r63.4 had a few short
  strokes, and lines of about 6 mm at three others, where openings have closed.
- Row spacing of 0.25 and 0.3 mm. Single positions are still worse. In the random stacks 6 of 480 positions at 0.3 mm have
  more than 0.5 mm more open (108 are better), at most 3.6 mm (from 4.3 to 7.9 mm), and 2 of 240 at 0.25 mm (47 are better),
  at most 2.2 mm. The two shapes with the largest losses at 0.3 mm have a part of at most 0.2 mm height beside the gap, and
  no strip there is wider than 0.2 mm.
- Row spacing of 0.35 and 0.4 mm. Better in the sum, but not at every shape. At 0.35 mm 78 mm fall to 12 mm in one set of
  shapes and 141 to 31 mm in 30 random stacks, at 0.4 mm 1403 to 803 mm and 315 to 223 mm. In the random stacks one position
  has 10.2 mm more open. Two parts of 18 by 1.8 mm with a gap of 0.15 mm that rises by 1 mm have 11 instead of 1 mm at 0.35
  mm. Two parts 35 mm wide, 1.5 and 1.6 mm high, with a slanting gap of 0.19 mm have 13.1 instead of 0.4 mm at one position
  at 0.4 mm (earlier build). The strip there is mostly 0.12 to 0.18 mm wide.
- Row spacing of 0.45 mm is the weakest case. Strips with more than 0.1 mm of free fabric are longer than in r63.4: 224
  instead of 190 mm in one set of shapes, 497 instead of 412 mm in the random stacks and 582 instead of 252 mm in 42 further
  shapes (the last at an earlier build). The worst are long, slightly slanting gaps between flat parts, 45 mm wide with 70
  instead of 6 mm and 30 mm wide with 43 instead of 3 mm. Strips with more than 0.2 mm are shorter (4 instead of 49, 55
  instead of 166 and 12 instead of 101 mm). The slider has steps of 0.1 mm and does not offer this value, but a project can
  carry it as a stored value.
- Row spacing of 0.5 mm. Long slanting gaps between flat parts can be worse: two parts 45 mm wide, 1.5 and 1.7 mm high, have
  189 instead of 122 mm open in Chrome, at eight other positions 189 instead of 187 mm. Flat parts stay open over most of the
  width, two parts of 20 by 2 mm with 75, 138 and 135 mm in r63.3, r63.4 and now, five parts of 18 by 0.7 mm with 344, 547
  and 547 mm. At this spacing ordinary neighbouring rows already leave 0.15 mm of fabric free, so the measure also counts
  sound places. Wide openings have become fewer: strips with more than 0.2 mm of free fabric fall from 328 to 87 mm in one
  set of shapes and from 255 to 164 mm in 30 random stacks. In the picture two flat parts with a gap of 0.19 mm show a dense
  strip of three threads side by side at 2 of 8 positions, while the holes beside it are closed. At 0.4 mm the same is
  visible at one position, weaker.
- Gaps of about 0.18 mm and more that slant. Both pieces of the row tilt away from each other. Two parts of 16 by 6 mm with a
  gap of 0.19 mm that rises by 1.5 mm have 7.6, 4.9 and 6.0 mm open in r63.3, r63.4 and now (row spacing 0.3 mm). With a rise
  of 0.4, 0.8 and 3 mm the same parts are better than in r63.4. Flat parts of 18 by 1.8 mm with a rise of 2 mm stay open as
  before (28 mm, r63.4 30).
- More trims and jumps at some shapes, counted together. An island with a ring gap of 0.19 mm has 28 instead of 23 (r63.3:
  32), and 75 instead of 54 in the first review (sixteen positions, earlier build, r63.3: 87), at other positions of a
  similar island in the picture comparison they fell from 14 to 11. A ring of two halves, divided along the rows, has 20
  instead of 14 (r63.3: 24), in the picture comparison 15 instead of 11. A checkerboard with gaps of 0.1 mm has 97 instead of
  93. Without underlay two other sets of half rings have 75 instead of 58 and 137 instead of 102 trims (earlier build). A
  plate above several small parts has 58 instead of 49 jumps in Chrome (eight positions, earlier build). In 30 random stacks
  the trims rise from 309 to 316 at 0.4 mm and from 336 to 348 at 0.5 mm row spacing, while the jumps fall.
- Punctures close together at the ring. In the file of four rings of two halves 52 punctures have three neighbours within
  0.15 mm (r63.4: 21, r63.3: 94). No knot is visible in the thread view. At eight other positions of the same ring there is
  no increase.
- Distance between rows. Because the row moves, it comes closer to one neighbour. At 0.3 mm row spacing no two rows were
  measured closer than 0.15 mm, at 0.25 mm the smallest distance is 0.141 mm. The slider does not offer 0.25 mm either.
- Underlay on top of finished rows. In one test group of 48 shapes 384 instead of 248 underlay stitches lie there (earlier
  build, r63.3: 273), in 46 shapes with 0.4 and 0.5 mm row spacing 658 instead of 264 (r63.3: 680). In the 120 random stacks
  they fall from 1555 to 813.
- Very thin parts. A splinter of 0.005 mm between two parts is better than in r63.4 but not closed (Chrome, 0.3 mm row
  spacing 12 to 7 mm open, 0.4 mm 41 to 20 mm). The new row is checked every 0.015 mm, so a narrower constriction in a part
  can be missed. A part 0.4 mm high next to one 9 mm high has 13 mm open at one of eight positions, as in r63.4 (r63.3: 4
  mm). The measure looks 0.45 mm to both sides of the gap and so beyond this part, the number is probably too high and was
  not recalculated.
- Another shape on top of the gap. If the outline of the filled area does not leave that shape out, the correction does not
  work at this gap and the row is still missing, as in r63.4 (128 of 128 calculated runs identical, earlier build). How often
  this happens in practice was not checked.
- A thin filled shape of another colour inside the gap. The fill of a shape does not know shapes of another colour that are
  sewn before it. If such a shape is thinner than 0.2 mm and lies between two parts of one area along the rows, the new row
  is sewn over it, where r63.4 left it visible. Traced images are excluded for this reason, see above. In drawn and imported
  drawings, in paint bucket areas and in traced shapes that have lost their mark it can still happen. It is unlikely in a
  simple drawing, because it needs a very thin filled shape of another colour exactly in such a gap and on a row, and more
  likely in reduced logos and imported illustrations. Where it happens with strong contrast it is clearly visible. No such
  drawing was measured, and how often it occurs is not known.
- Calculation time. A checkerboard of 20 by 20 fields, 2 mm high, can take 3.3 instead of 0.8 s (calculated outside the
  browser, earlier build). The cause is older: with complete rows a part of the program runs that calculates five further
  variants, and r63.4 needs 2.7 s for the same board when its fields lie 2.10 instead of 2.13 mm apart. Two traced photos
  took as long as before in Chrome (three runs each, earlier build).
- Gaps from 0.2 mm on still count as drawn and stay open. The known limits of r63.4 for slits and notches of a single shape,
  for traced images and for pasting with mirroring are unchanged.

How this was checked: the change was built in four rounds. A session that did not write it reviewed the first build and
rejected it: along a long, slightly slanting gap the underlay had withdrawn although the row was missing in part (37 mm open
where r63.4 had 1 mm). The author had fixed the same cause in the meantime, after a finding of the different AI model named
below. A second session that wrote none of it reviewed the second build and accepted it with conditions. It found that from a
row spacing of about 0.38 mm the underlay withdrew although the moved row did not close the strip. This was corrected in the
third build, and what is left of it is named above. The same session checked the third build, found no fault in the new
condition and recalculated the random stacks, because the author's measure had also counted fabric in drawn gaps and outside
the shape. The other strip lengths above still come from measures with this weakness, which applies to all versions alike.
The fourth and last round corrected two calculation errors found by the different AI model. In 400 calculated random shapes
with row spacings of 0.35 to 0.42 mm the underlay had been told 16.7 mm of closed gap that was not closed, now none.
The session that had reviewed the second and third build then read the fourth round and checked the build made from it,
called the first candidate below. It confirmed both corrections. Recalculated on 540 shapes of its own, the closed gap
wrongly reported to the underlay falls from 74.3 to 0 mm at straight slanting stacks and from 9.8 to 0 mm at slanting outer
edges. At wavy bands 13.8 of 42.3 mm remain: where a gap is curved and both ends of a piece of row move, the value is
calculated before the second end is moved. This concerns row spacings of 0.35 to 0.42 mm only, was already in the third build
and was not corrected. At 0.3 mm the first candidate is identical to the third build in 336 of 336 calculated runs and in 8
of 8 files exported in Chrome. With the correction switched off it is identical to r63.4 in 1680 of 1680 calculated runs and
in 9 of 9 files in Chrome. On fabric the fourth round is neutral on average. 22 shapes on which the third build and the first
candidate differ were exported in Chrome at a row spacing of 0.4 mm. In the sum 9.5 mm are open in r63.4, 6.7 mm at the third
build and 6.8 mm at the first candidate. Three shapes are better (1.6, 2.1 and 1.8 to 0 mm) and three are worse (0.4 to 5.1
mm, 0.2 to 0.7 mm and one by 0.4 mm). Underlay on top of finished rows rises from 108 to 134 mm in these shapes (r63.4: 87
mm). In 1500 further shapes with two parts 57 differ, with 9.2 instead of 8.7 mm open (r63.4: 83.0 mm). In the 42 shapes of
this session three positions at 0.4 mm are worse than at the third build, at most 4.9 instead of 0 mm, and two are better. No
position has more fabric free over 0.2 mm.
The first candidate went through the full regression, and the regression found the traced cat described above. A session then
read the source to see what a general protection would need: the shapes of other colours in the row calculation and in the
key of the stitch cache, and a rule for coloured backgrounds. That was not built for this release. Instead one condition was
added, which switches the correction off for shapes that carry the mark of the tracer. The result is the release build. It
differs from the first candidate in this one condition and its comment. A session that did not write the condition reviewed
it and found no fault in it. In its own calculation 288 drawn shapes with such gaps are stitch-identical to the first
candidate, the same 288 shapes with the mark are stitch-identical to r63.4 (the correction changes 167 of them), and 24
filled shapes of seven traced test images are identical to r63.4. It also reproduced the limit named above: with the mark
removed, the release build sews white over the black stroke of the cat again. And it measured the price: with every colour of
the ten traced test images stitched alone in WebKit, 1 of 43 calculated shapes has a real gap where the row is still missing,
the white of the cat on about 1.9 mm. Three further shapes, all of the fern photo, are blocked for embroidery in every
version because of their size, as before.
The numbers in this entry come from the author, the reviews and the picture comparison. Where nothing else is said, they
hold for the build of the fourth round or for shapes whose stitches the fourth round did not change. At a row spacing of 0.3
mm it changed no stitch in 1624 calculated runs and in 2000 runs with slanting or flat outer edges. All strip lengths and
counts were measured at drawn shapes, none at a traced one. The release build differs from the build of the fourth round in
the version label, the stitch cache version, one line of the version list and the exclusion of traced images.

A different AI model checked the change in six rounds. It only read source code and ran small calculations on parts of it,
it did not run a browser. In the first round it wrote a test suite of 30 shapes and 3114 cases without knowing the
correction. The suite was then run in Chrome, without underlay and at earlier builds: at straight gaps below 0.2 mm no open
strip was left, and the shapes with gaps of 0.2 and 0.25 mm and its six control shapes were identical to r63.4 in 522 of 522
cases. At slanting gaps its measure reported strips, because it leaves out rows that lie slightly askew. Recalculated from
the stitch points, the rows there are 0.31 to 0.40 mm apart. In the second, third and fourth round it read the change and
advised against it each time. Every finding was measured or recalculated, and the real ones were corrected except for three,
which were left on purpose: the smallest row distance of 0.141 mm named above, an underlay that can withdraw up to 0.2 mm
beyond the end of the new row (1.3 mm open in the sum of 80 positions in its example, r63.4: 0), and a calculation time that
grows quickly with thousands of gaps in one row (1.7 s with 20000). In the fifth round it read the corrections of the fourth
round and found nothing in them that should prevent the release. It named one small remaining case: where the new row joins an existing piece
that has moved to the opposite side at its other end, a check compares the value with its sign instead of its size, and the
underlay can withdraw slightly too far. No shape in which this happens and no visible effect has been shown. It was not
corrected.
In the sixth round it read the condition for traced images and found no reason in it against the release. It found no way on
which a marked shape still gets the correction and no wrong hit in the stitch cache in normal use. It pointed out that the
exclusion is not a complete protection of traced images, because of the shapes that lose the mark, and it rated the remaining
general case as unlikely in simple drawings, but clearly visible where it occurs with strong contrast. Its test suite of the
first round was not run to the end at the first candidate or at the release build.

A picture comparison in the thread view (Chrome, rows at 0 degrees) was made at the third build. Against r63.4, of the 14
pairs of earlier releases 1 is better, the island with a ring gap, and 13 are equal. Of 15 new cases 11 are better, 2 equal
and 2 mixed, the two slanting gaps named above, and none is worse overall. Three older cases with gaps of 0.05 and 0.15 mm
and a letter B with rings are better. The places that look worse are named above. No thread outside the shapes was found.
The pictures were not made again for the release build. The stitch files of the comparison were exported again at the release
build and are byte-identical to those in the pictures (32 of 32, and the 2 pictures of curves are pixel-identical), so the
verdicts hold for it. None of these cases is a shape on which the fourth round makes a difference, and the three traced
images among them are identical to r63.4.

The fixed test of r63.4 was rewritten for this release, because six of its 49 checks presupposed the missing row. It now also
measures the distance of the rows beside the gap, a long slanting gap and a row spacing of 0.4 mm, and it belongs to the
regression from now on. The limits for 0.4 mm were set after the first runs: 4 mm had been estimated and the build failed it.
The limit is now 12 mm in total and 10 mm per shape (measured 9.2 and 9.1 mm, r63.4 28.3 mm in total).
At the release build the fixed test passed 103 of 103 checks in Chrome and 92 of 92 each in WebKit and Firefox, in a single
run and again in the regression. r63.4 passes 89 of the 103 checks in Chrome, the third build 101. It fails the two checks
for the errors corrected in the fourth round.
The two fuzz tests contain no shape on which the correction works. They only show whether anything else changed.
At the release build the fill fuzz test against r63.4 reported no new severe finding (two random seeds of 600 areas each and
20 fixed cases, no page error), the stitch path fuzz test (3000 shapes) none against its reference. Both had given the same
result at the first candidate.
Not checked: a stitch-out on a machine and on fabric, real Safari, touch devices, a laser. Also not checked: row spacing
above 0.5 mm, a thread width other than 0.35 mm, text with such gaps, and loading older projects. Shapes with such gaps ran
in Firefox and WebKit only in the fixed test. That a traced shape stays marked as traced after copying, mirroring, saving and
loading was read in the source and not tried in the browser. Whether the fine lines, the punctures close together and a row
moved by 0.12 mm are noticeable on fabric is open.

The full regression in Chrome, Firefox and WebKit against r63.4 ran twice, once at the first candidate and once at the
release build (97 test runs each, 1 hour 15 minutes and 1 hour 11 minutes). At the first candidate it ended as failed, for
two reasons. First, in the test that takes over the stored state of an older version Firefox and WebKit did not start within
180 s at the very beginning of the run. Repeated singly, the test passed 9 of 9 checks in both browsers. Second, two files
differed that had not been expected: the DST and PES file of one traced colour image, a low-resolution cat, in WebKit, with
6191 instead of 6184 stitches. Before the run the traced images had only been measured in Chrome, where all files stay
identical. WebKit traces this image differently. Calculated three more times singly, the first candidate gave the same file
again, and with the correction switched off it gave the file of r63.4. The new stitches are the white row over the black
stroke described above. All other files of that run were identical to r63.4 or differed only in a time stamp. At the release
build the run passed: 2098 output files are identical to r63.4, 6 differ only in a time stamp and none differs otherwise, in
all three browsers and including the cat in WebKit. No change was entered as expected. The fixed test passed in it as stated
above. The run reported 14 known deviations: the 13 of older tests as at r63.4, and one check of the test with the stored
state in WebKit. That check compares a downloaded state with the stored record and is known to depend on timing. Repeated
singly, the test passed 9 of 9 checks. No test took more than 1.06 times as long as with r63.4.

## 1 January 2027 — r63.4

Release build `VT-20261231-local-r63.4`, byte-identical to the tested local file
(SHA-256 `a51eb73a66134a466c71851f52d63f08c6cdedc9489987552b7caadb97231278`).
r63.4 fixes the missing rows in filled areas of several parts, which r63.3 named under its known limits, and four faults when
pasting with mirroring switched on. It also corrects one statement of the r63.3 entry. Embroidery files differ from r63.3 in
these cases: a filled area whose parts touch in a point or have a narrow gap between them (with default values up to about
0.37 mm, through the underlay also 0.4 to 0.7 mm), traced colour images (7 of 9 test motifs in Chrome, 8 of 9 in WebKit), and
curves, traced images and paint bucket areas that are newly pasted with mirroring. In the text test 2 of 47 embroidery files
differ. The 172 embroidery files of five fixed tests, which contain no such shapes, and the nine black and white tracings are
byte-identical. The stitch cache version goes from 288 to 291, so every shape is recalculated once.

Embroidery, fixed:
- Rows of the top layer were missing next to a touching point and along a narrow gap between two parts of one filled area.
  Where the gap was narrower than the sampling step of the rows, a row ran across both parts and was dropped later, and only
  the underlay showed. Such a row is now divided at the gap. A chain of diamonds lacked 44.8 mm of rows at one position on the
  sheet and now lacks none at all four positions of the test. In 190 shapes at six positions, calculated outside the browser,
  the missing length fell from 1581 to 205 mm, and in 362 shapes in Chrome from 984 to 188 mm. An older fault.
- Gaps narrower than 0.2 mm between two parts. The two row ends now lie centred on the gap and 0.2 mm apart, with every pull
  compensation from −0.30 to +0.30 mm. In r63.3 they were 0 to 0.7 mm apart in straight and ring-shaped gaps, and in part rows
  ran across. In the exported file of an island with a gap of 0.1 mm all 52 places now measure 0.2 mm (r63.3: 26 with 0.1 and
  26 with 0.3 mm). From 0.2 mm on a gap counts as drawn, and the rows end at its edges like at any other edge.
- A part with a notch next to a second part lost rows at the notch, depending on the position on the sheet. In 80 test runs
  with a distance of 0.22 to 0.36 mm between the parts 2129 mm of rows were missing in r63.3, now none.
- Travel stitches that ran along the rows of touching parts are gone: 1506 to 0 mm in 24 test cases.
- Areas with very many parts are calculated faster: 1200 squares with gaps of 0.3 mm took 3.8 and 3.6 s in r63.3 and now 1.9
  and 1.6 s. Traced photos take about as long as before (Chrome, one computer, two runs each, measured at an earlier build).
- What changes in traced colour images: stitches by −3.5 to +1.1 percent and trims by −7 to +6 per motif. The covered area is
  unchanged in five of the seven motifs and minimally smaller in two, see the known limits.

Editor, pasting with mirroring switched on:
- Curves lost their handles, the original included, and had a different shape afterwards (up to 24.4 px beside the copied
  curve, at 3.78 px per mm). They now lie exactly on it, in all mirror and repeat settings tested, also after cutting.
- Curves from an imported SVG file became polygons (10.5 to 46.8 px beside the expected line, now at most 0.001 px). The
  project, SVG, laser, DXF and embroidery files contained the polygon as well. The DXF export stopped with two such shapes, a
  filled ring and a traced image with node editing, and now writes the file.
- Text on the path of a mirror copy stayed on the old path, or became ordinary text on another canvas (a known limit of
  r63.3). Each new copy of the path now carries one text at the right place.
- A rotated closed shape of which only one mirror copy was copied lost its angle. This is fixed for shapes with nodes in all
  settings tested, and for rectangles and ellipses in part, see the known limits.
- Traced images without node editing and paint bucket areas were only moved, not mirrored or rotated, so a motif of several
  colours fell into disorder (58 to 126 px beside the expected place in the test picture). They are now mirrored and rotated
  correctly in all eleven mirror and repeat settings tested (at most 0.0002 px beside it). The SVG, laser, DXF and embroidery
  files of such copies change with them. Projects with the new copies show the same picture in r63.3. Copies that r63.3 pasted
  wrongly stay as they are, pasting the original again gives correct ones.
- The node tool rotated a paint bucket area that already had an angle a second time (up to 137.5 px away). It now stays in
  place (at most 0.013 px).

Correction to the r63.3 entry:
- Its known limits say that dragging the corner handle of several selected rectangles aligns the stored values and not the
  visible roundings. That is wrong: the program draws no corner handle for the rounding. The code for it exists but cannot be
  reached. The rounding is set with the "Radius" slider and the fields in the settings.

Known limits:
- Slits and notches of a single shape. If they are narrower than the sampling step (0.37 mm with default values), rows can
  still be missing next to them, as in r63.3. A test part with a notch and no second part lacks 1.2 to 117.6 mm of rows,
  depending on its position. The same rule for all shapes would have changed 114 instead of 19 of 600 random areas and is left
  for a separate step.
- Very narrow parts. An island 0.2 mm wide gets no top layer. Edge parts 0.3 mm wide at +0.20 mm lack more rows than in r63.3
  (14 to 32 mm, now 35 to 60 mm, measured at an earlier build).
- Gaps between parts. A gap of 0.2 or 0.25 mm now stands in the file with 0.40 or 0.45 mm between the row ends at the default
  pull compensation (r63.3: 0.20 and 0.25 mm, with rows missing at some positions). Parts with a gap below 0.2 mm are no longer
  sewn together by rows that run across. Single shapes need more trims, for example rings of segments (50 to 113 in one test
  group), while the total over the 362 shapes fell from 662 to 621. Stripes and rings 0.4 to 0.7 mm apart get less underlay,
  and narrow stripes none, where r63.3 gave some stripes an underlay and others not.
- Narrow gaps that run along the rows. If a row falls into a gap of up to about 0.15 mm between two parts, it is left out, as
  in r63.3, and the neighbouring rows are 0.6 mm apart. In r63.3 the underlay covered this strip. In the first state of this
  release it ended before the gap, and fabric up to 0.25 mm high showed along the gap. This was found in the pictures before
  the release and is corrected for the most part: the underlay now ends right beside the missing row. Total length of the
  open strip in r63.3, in the first state and now, counted where more than 0.1 mm of fabric is free: two rectangles 20 mm
  wide and 8 mm high, one above the other, at eight positions 1, 38 and 0 mm with a gap of 0.05 mm, 0, 38 and 0 mm with 0.1
  mm, 18, 58 and 0.5 mm with 0.15 mm. An island with a ring gap of 0.1 mm at six positions 4, 32 and 5 mm.
  Flat parts, up to about 2 mm high, needed a further correction. In the second state they lost their whole underlay at such
  a gap, because each divided underlay row was shorter than the minimum of 2 mm, and the strip stayed open across the whole
  width. At a gap into which a row falls, the two pieces are now measured together. Open strip in r63.3, in the second state
  and now, gap 0.1 mm, sum of eight positions, calculated outside the browser: two parts of 8 by 2 mm 1.5, 21 and 0.1 mm, two
  parts of 20 by 2 mm 3, 57 and 0 mm, three parts of 18 by 1.6 mm 0, 86 and 0 mm.
  What remains at flat parts: stacks of more than two very flat parts stay open, five parts of 18 by 0.7 mm with 0.5, 188 and
  188 mm. A very flat part next to a high one is only half corrected (14 by 0.4 mm next to 14 by 9 mm: 4, 27 and 13 mm). Two
  parts that are less than 2 mm high together get no underlay and stay open, as in r63.3. In 120 random stacks 2965, 5245 and
  3116 mm are open. With a row spacing of 0.5 mm two parts of 20 by 2 mm have 75, 152 and 138 mm open, and a slanting
  connecting thread shows through the loose top layer. With 0.4 mm two parts of 8 by 1.5 mm have 3, 14 and 5.5 mm. At gaps
  that slant slightly there are more trims and jumps than in r63.3: with a rise of 0.3 mm over a width of 18 mm 26 instead of
  14, with 1 mm 50 instead of 33 (second state 3 and 24). Only the stack whose gap a row falls into gets an underlay, so
  equal flat stacks in one drawing can differ, where r63.3 gave all of them one. In 2 of 1544 calculated runs the open strip
  is more than 0.5 mm longer than in the second state.
  What remains at all heights: with gaps of 0.05 and 0.1 mm a chain of fine light strokes is left across the width where a
  row falls into the gap, at 2 of 8 positions each. The strokes add up to 11.7 of 19 mm. They are calculated as 0.05 mm high,
  so the 0 mm above do not count them, and they are visible in the thread view. At three of these four places r63.3 was
  closed, wholly or except for a small gap, and at the fourth it shows strokes too. At single edges of an island, small
  windows of about 0.55 by 0.3 mm stay open in every second space between the underlay rows. With the default row spacing of
  0.3 mm this was so at 1 of 4 affected edges in one test and at none of 6 in another, and at 2 of 6 in the picture
  comparison, with 0.25 mm at 3 of 7, with rows at 45 degrees at 2 of 7, with 0.4 mm at 3 of 3. A ring made of two halves
  with a gap of 0.1 mm has such windows at 2 of 4 positions when the gap lies along the rows (at one place 0.17 mm² open,
  first state 0.37, r63.3 0.02), and when it is divided the other way a light point of about 0.1 mm in the seam at 2 of 4
  positions. With a row spacing of 0.4 mm a strip of 0.155 mm stays open along a gap of 0.1 mm (first state 0.254 mm, r63.3
  0.11 mm). From a gap width of 0.2 mm on the corrections change nothing: 67 mm are open with 0.2 mm (r63.3: 58 mm), 95 mm
  with 0.25 mm (73 mm) and 124 mm with 0.3 mm (111 mm). The six islands have 5 jumps without a trim (r63.3: 2). With rows
  across the gap there is no strip.
- Traced images. The butterfly and the calligraphy motif have slightly less coverage (0.9950 to 0.9948 and 0.9945 to 0.9942 of
  the drawn area). No lost spot is larger than 0.3 mm², and the butterfly has 6 trims more.
- Pasting with mirroring. Rotated copies of a traced image or a paint bucket area have three limits. They are new with the
  radial mirror, whose copies were not rotated before, and existed already with a tilted axis. If the whole set is stretched
  in one direction only, the rotated copies are distorted and the colour areas of a motif slip against each other (up to
  18 px with the radial mirror, up to 29 px with a tilted axis). "Convert to path" refuses rotated copies and wrongly says
  that there are no separate areas. The way around both: select the set and switch on "Nodes / direct selection (A)" first.
  The selection frame does not enclose rotated copies. A rotated rectangle or ellipse of which only one copy was copied
  still loses its angle with a tilted axis and at the rotated copies of the radial mirror (12 of 33 cases). With repeat and
  radial mirror together, a shape pasted onto a new canvas lands at another place. A mirror copy that was converted to a path
  and edited loses these edits when the whole set is pasted. If original and copy carry different texts on their paths, both
  texts lie on each other afterwards. Copies that r63.3 saved as polygons stay polygons, copying and pasting them again
  together with their original gives curves.
- Image tracer, since r63.3. A light sign with dark translucent writing gives the sign with the writing as holes in outline
  mode. To get the writing alone, open "Exclude colors" and click white. Lines with translucent edges can bring additional grey
  colours: a cat drawing has two grey colour blocks with 98 and 35 stitches, 20 trims instead of 12 (21 in this release) and one
  more colour change than in r63.2. "Detect colors" set to 2 removes the grey, but the outline is then open at these places.
- Slits with a positive pull compensation, also in r63.3: in a comb with slits of 0.5 mm one of seven slits has 0.1 mm free
  instead of 0.2 mm at +0.20 and +0.30 mm. In a comb with slits of 0.3 mm two of seven are sewn over, also without compensation.

How it was tested: this release was built in three steps, called first state, second state and release build here. The first
state was reviewed, tested and went through a full regression. Its pictures showed the open strip along narrow gaps, see the
known limits. Two corrections followed: the underlay at such gaps, and the mirroring of traced images and paint bucket areas.
Each was read and measured by a session that did not write it. A condition added to the underlay correction after that review
was read by a further session. This second state went through a full regression as well. Then an additional field for a test
stitch-out was built, and it showed that the strip was still open at flat parts. A third correction followed, again read and
measured by a session that did not write it. After that only a comment was corrected and the stitch cache version raised.
Where nothing else is said, the numbers below were measured at the first state or before it.

Both sets of changes of the first state were reviewed by sessions that did not write them, and reviewed again after the
findings were built in. A different AI model checked the fill change in three rounds. It has not seen the three later
corrections. In the first round it searched for the cause without being told the suspected one. It wrote test scripts with 128 cases, which ran in Chrome. Its own main suspicion was not
confirmed. It found a row end that was shortened without a gap, slow calculation with many parts, notches treated differently
depending on the position, and two limits that were off by less than 0.001 mm. All are corrected. Its 47 calculation cases ran
without an error at the last build of the fill change. The last two small corrections were read by a further reviewing
session, not by the other model. A fourth round of the other model, on the editor changes, stopped without a verdict when
its quota ran out.
In its 24 cases with touching parts, wholly missing row sections stayed at 9.3 mm (measured at an earlier build).
A new fixed test with five shapes and 31 checks passed 31 of 31 at the first state in Chrome, Firefox and WebKit, r63.3 passes
19. It did not measure the open strip. A sixth case with eight more checks does: in Chrome r63.3 passes 27 of these 39 checks
and the first state 37, and the second state passed 39 of 39 in Chrome, Firefox and WebKit. A seventh case with flat parts
adds ten more checks: in Chrome r63.3 passes 37 of the 49 and the second state 45. The release build passes 49 of 49 in Chrome, Firefox and WebKit.
At the first state the fill fuzz test against r63.3 reported no new severe finding (two random seeds of 600 areas each and 20
fixed cases), the stitch path fuzz test (3000 shapes) none against its reference. Both were repeated at the second state with
the same result: no new severe finding. They were repeated at the release build, again with no new severe finding.
With the switch of the fill change, r63.3 comes back exactly in 2184 of 2184 calculated runs and 362 of 362 shapes in Chrome.
The underlay correction has a switch of its own, which gives the first state exactly in 2184 of 2184 calculated runs. The
third correction has one too, which gives the second state exactly in 2184 of 2184 calculated runs of its author and in 1544
of 1544 of the reviewing session.
Pasting was measured in 172 cases with drawn shapes and 38 with imported and traced ones in Chrome, a part of them in Firefox.
The mirroring of traced images was measured in eleven mirror and repeat settings in Chrome and in nine cases in Firefox, not
in WebKit, and calculated for 1000 random shapes by the reviewing session.
Three projects saved with r63.3 load with the same drawing and the same DST file. The numbers were measured at the builds of
the two sets, part of the fill numbers before the last small corrections: these left 2180 of 2184 calculated runs and 74 of 76
files of the tracing test unchanged.
A picture comparison of 14 pairs (Chrome, thread view) was made at the first state and again at the second. Against r63.3 the
second state rated 5 better, 7 equal and 2 mixed: the island with a ring gap, which had led to the underlay correction, and
gaps of 0.2 and 0.25 mm across the rows, which stay open while 0.15 mm is now closed. Against the first state 1 was better,
the island, and 13 were equal. Three new cases were added: two rectangles side by side with rows at 45 degrees are better
(missing rows 29 to 0 mm), a checkerboard of 5 mm fields is byte-identical at 0 degrees and better at 45 degrees (52 to 0
mm), and a letter B with a ring made of two halves is mixed, see the known limits. This comparison was not repeated for the
release build. After the third correction only the flat parts were looked at again (three sheets and two enlarged pictures in
Chrome): the band across the whole width is gone, a few small windows remain at one position.
Not checked: real Safari, a screen reader, real touch devices, a laser, CAD and embroidery programs, a stitch-out on a machine.
Whether row ends 0.2 mm apart look closed on fabric is open.

The full regression in Chrome, Firefox and WebKit against r63.3 (94 test runs, 1 hour 10 minutes, none failed, 13 known
deviations of older tests) ran at the release build: 2062 output files are identical, 6 differ only in a time stamp, and 36
differ as intended, the same 36 files as at the second state. No other file changed, and none of the expected changes was
missing. No test that runs longer than 10 s took more than 1.5 times as long as with r63.3. Against the second state, the
release build changes 8 of the 36 files again: the mountain photo and the cat in Chrome, the cat and the sunflower in WebKit,
DST and PES each, by at most 20 stitches per file. All other files are identical to the second state. The files in WebKit
had not been measured before the run. Their counts were checked after it, and no thread picture of them was looked at.
The full regression at the second state, in Chrome, Firefox and WebKit against r63.3 (94 test runs, none failed, 13 known
deviations of older tests): 2062 output files were identical, 6 differed only in a time stamp, and 36 differed as intended,
each listed with its reason. 30 are embroidery files of traced colour images (seven motifs in Chrome, eight in WebKit, DST
and PES each), 6 are the two filled texts of the text test in the three browsers. No other file changed, and none of the
expected changes was missing. No test that runs longer than 10 s took more than 1.5 times as long as with r63.3. The same run
had been made at the first state. There the files in Chrome had been measured before the run, and those in WebKit and Firefox
were added to the list after it: the run reported exactly these files, and their counts were checked (in WebKit stitches by
−1.5 to +1.8 percent and trims by −29 to +2 per motif), but no thread picture of them was looked at. Against the first state,
the second changed 6 of the 36 files again (the mountain photo and the cat in Chrome, the cat in WebKit, DST and PES each),
by 2 or 3 stitches in one colour block each: the underlay correction. All other files were identical. One known deviation of
the text test in Firefox moved from 18.6 to 18.7 mm of travel with the changed file.
The third correction was measured on the traced images in Chrome before the regression: 4 of 76 files differ from the second
state, the mountain photo with the same number of stitches and the cat with 5815 instead of 5831 stitches and 21 instead of
20 trims, DST and PES each.

## 31 December 2026 — r63.3

Release build `VT-20261230-local-r63.3`, byte-identical to the tested local file
(SHA-256 `d1626d2cab2ed43a0cd0300720f6fe1cb6e9e22f8a35282308a78dead09312db`).
r63.3 fixes faults found by reviews of the laser and drawing export, of the editor core, of the image tracer and of the
embroidery file formats. It corrects three older faults in the embroidery core, makes the seven accessibility findings rated
high operable with the keyboard (five fully, two in part), brings a second round of translation corrections and adds hints in
the embroidery view. Embroidery files of drawn shapes differ from r63.2 in a few defined cases. With default settings these
are a filled area whose parts touch in a point or along a short edge (an hourglass, a checkerboard, a chain of diamonds), a
closed satin outline with an acute corner at its start point (mostly outlines 0.8 to under 1.4 mm wide), an imported open
line that ends on its own start, and a satin corner that got a mitre or not depending on its intermediate points.
A spoked wheel with a wide outline or a wide edge of another colour is stitched differently as well, clearly so with wide
spokes and by two stitches with default values, and so is a wheel with wide spokes as a thin outline.
With a positive pull compensation
(the default is −0.10 mm) every filled area can change, also one without a gap. Tracings of semi-transparent images in colour
mode and tracings with "Smooth edges" come out differently, and so do the embroidery and laser files made from them. In PES and
PEC files only the colour list changes, and only where two different colours had the same Brother thread number. An open line,
a freehand line or a spiral that is rotated from now on is stitched where it is drawn, and a shape converted to a path keeps
its embroidery settings instead of getting the defaults. Laser SVG and DXF change where a fault is fixed: perforation, double
cuts, curves with a dragged start handle, shapes with many holes and text in the DXF. Drawings from older versions load
unchanged, with three exceptions that look different after loading because line and fill now agree: a closed curve with a
dragged start handle, a rotated shape with a line effect and a closed curve with a line effect. Measured in Chrome at the
merged build against r63.2: 26 test motifs (11 texts as fills, 14 SVG files, the stitch test card) and three traced photos are
byte-identical as DST, 78 of the 84 files of the stitch matrix are identical and the other six belong to the three cases with
a positive pull compensation, and in the slit test and the connection test 2 of 7 and 5 of 10 files are identical, where all
changes come from the pull compensation that these tests set. The full regression is in the last paragraph. The stitch cache
version goes from 287 to 288, so every shape is recalculated once.

Embroidery, fixed:
- The underlay of a filled area was stitched on top of the finished top layer where two parts of the area touch in a point or
  along a short edge. The top layer ran through both parts without a jump, and the underlay of the second part followed
  afterwards, visible as stitches lying across the finished area. The underlay of each part now comes before its top layer. In
  408 test shapes with touching parts, 286 of them with an underlay, 24 shapes had 366 mm of underlay on a finished top layer
  in r63.2 and none has any now. In the exported file the order could also be reversed for a whole part (2 of these shapes, now
  0). Ordinary motifs were not affected: the 26 test motifs and three traced photos are byte-identical. An older fault, also
  in r63.1. The price is more thread trims in single shapes, see the known limits.
- A part of such an area could stay without a top layer while another part got it twice. In two test shapes 89 and 90 percent
  of one part had no top layer in r63.2, now 0 percent in both.
- With a positive pull compensation the row ends at a narrow gap (a slit, a wedge, a notch, the gap of a ring) were either not
  extended at all or extended in full. At +0.30 mm a slit of 0.79 mm got no extension and a slit of 0.80 mm the full one, so
  the edge of a fill stepped where a gap changed its width. Each row end is now extended as far as the gap allows while 0.2 mm
  stay free, measured across the gap, also with slanted rows. Slits of 0.40 to 0.79 mm at +0.30 mm, which stood in the file in
  full width, now have 0.2 mm free. In 34 test cases with 140 shapes the number of such steps between neighbouring rows fell
  from 148 to 29 (measured at the build of the change). At the merged build, in 457 comb shapes with slits no row is sewn
  across a slit any more in the needle points (81 rows in 26 shapes in r63.2), and in 450 shapes with gaps 2 instead of 5.
  Row ends that were dropped where an edge lies exactly on the stitch grid are back: the length of missing rows fell from 933
  to 557 mm in the 450 shapes. Without a positive pull compensation nothing changes (0 of 204 and 0 of 200 test shapes).
- A closed satin outline lost the band on its closing edge. The edge from the last point back to the first was stitched as a
  thin line instead of a zigzag band when the outline was 0.8 to under 1.4 mm wide (4 or 5 px), had few points and had an
  acute corner at its first and at its last point, and at wider outlines where an acute corner gets no mitre. A triangle of
  30 mm with a 1 mm outline had edges 1.0, 1.03 and 0.03 mm wide and now has 1.0 mm on the narrowest (thread 342 to 459 mm).
  A flat segment of a circle with a 2 mm outline had no band on its chord and now has 2.0 mm. A star with a 4 px outline had
  one edge of 0.52 mm and now has 1.01 to 1.09 mm on all ten. The default outline of 1 px is a running stitch and was not
  affected. An older fault, present since r56.
- An open line that ends on its own start lost the band of its last edge, which kept only the underlay. This is what an
  imported SVG path of a closed shape without the closing command gives. The last edge was 0.08 to 0.09 mm wide with a 2 mm
  band and is now 2.0 mm (thread 501 to 682 mm). An older fault, present since r56.
- The same satin corner was stitched with a mitre or with a tapered tip, depending on intermediate points on its legs or on
  the drawing direction. A corner of 57 degrees with a 2.5 mm band had 397 mm of thread and no mitre with five points and
  455 mm with three points, and now has 458 and 455 mm. Present since r62, when the mitre became the default.
- Outlines without these features are stitched as before. In the test of these three corrections a rectangle with a 1 mm
  outline, corners of 60 and 52 degrees and a triangle with a tip of 55 degrees are byte-identical to r63.2 as DST.

- Spoked wheel as a wide outline with wide spokes. Since r63.2 the connected pass was not used from spoke width 4 on a 50 mm
  wheel. Every drawn outline was its own band, the bands lay double at the spoke ends, and the wheel had 9 trims. The pass is
  now built from the real geometry of the joint, with short satin wedges where a wide spoke meets hub and rim. Wheels of 50
  and 80 mm with spoke width 4 and 8 and a 1.06 mm outline have 3 trims instead of 9 and fewer stitches (50 mm, spoke width 8:
  3688 to 3343). Over 54 wheels with a satin outline in a review the trims fell from 350 to 146 and the stitches under 0.3 mm
  from 710 to 411. A wide outline of another colour around a filled wheel with wide spokes now gets the lines of hub and rim
  across the spokes, which r63.2 left out.
- Spoked wheel as a thin outline with wide spokes. The connected run replaced a piece of the hub circle next to each spoke
  corner by a straight line, so the thread left the drawn line (calculated in r63.2 as up to 0.77 mm on an 80 mm wheel with
  spoke width 8, now measured there: 10.8 mm of thread more than 0.15 mm beside the drawing and 2.07 mm² of drawn line
  without thread). The run now changes over in the middle of the root edge of each spoke. On that wheel no thread lies beside
  the drawing and no drawn line stays open, with two trims as before.
- What else changes for wheels: a wheel with default values and a wide outline or a wide edge of another colour has two
  stitches fewer and the same trims (50 mm, 1.06 mm outline: 3131 to 3129 stitches, 3 trims). The default wheel of 120 mm as
  a thin outline has 603 stitches instead of 606. Default wheels of 50 and 80 mm as a thin outline, filled wheels and gears
  are byte-identical to r63.2.

Embroidery view:
- New hint when the drawing uses something that embroidery does not read: "Some shapes are stitched differently from how they
  are drawn, or not at all, for example line styles, arrowheads, textures and images." A tick next to it marks the shapes
  concerned. The hint appears for line styles, parallel lines, dash patterns of imported paths, arrowheads, the decorations
  inside shapes, textures, an image next to shapes, an outline from 0.8 mm that is stitched as a running stitch (spiral,
  closed imported path), an outline of the fill colour from 1 mm on a filled area, and an open line with a fill. It is a
  notice only and changes no stitches. Before, nothing pointed to these differences until the design was on the machine. A
  survey of 133 cases that compared the drawing with the exported DST found 71 stitched as drawn, 33 in part and 29 not. The
  hint appeared in 56 of the 133 cases (measured at an earlier build with a longer wording).
- "Runtime" promised more than is calculated (stitches divided by 800 per minute). The label is now "Runtime without thread
  trims and color changes". Size and runtime stand on one line, in Arabic, Hebrew and Persian in the right order.
- The stitch order list shows one row per shape and did not say that outlines are collected by colour and stitched at
  another place. A line above the list now says so when it applies: "Outlines are grouped by color and stitched later." After
  the order was changed by hand and a colour occurs in more than one block: "Custom order: colors are not grouped."
- A design larger than 100 × 100 mm with no hoop chosen was only checked against the sheet. A notice above the playback bar
  now says "The design is larger than 100 × 100 mm. Check that it fits your hoop." with the button "Choose hoop …". It does
  not appear when a hoop or a machine format is chosen or an imported file is shown.
- "Export embroidery file" started without any shape that would be stitched and gave no file. The export is now locked in
  this state, with the buttons "Back to drawing" or "Show all again" (one undo step).
- "Randomize stitch points" rolled a new random value every time it was switched on, so each time gave another file, and the
  new value stayed after switching off: one of five test motifs (lettering with the stitch type "Lengthwise") was stitched
  differently afterwards. Switching on now uses the
  value stored with the drawing, on and off gives the file from before, and on is repeatable.
- The name of the user's own drawing in the embroidery view said that it was not saved as a file, also after saving. It is
  now "Your own drawing".

Embroidery files (PES, PEC, DST, EXP) and the file viewer:
- Different colours with the same Brother thread number. Similar colours fell on the same number, so the display of the
  machine showed the same thread twice and the thread change could not be told. Each colour now gets its own number. A design
  with the colours `#ff0000 #d32f2f #00ff00 #7fff00 #ffffff #eeeeee #0a55a3` had the numbers 5 5 14 14 29 29 2 and now has
  5 28 37 14 29 42 2. With 255 colours 63 different numbers are used instead of 45. Only the colour list of PES and PEC
  changes. The stitches, DST and EXP stay as they are, and files without such a clash are byte-identical.
- A design with exactly 256 colour blocks wrote the value FF into the colour count of the PEC header, which readers take for
  "no colours". PES and PEC are now refused from 256 colour blocks with the message "Too many color blocks for PES/PEC (at
  most 255). Please export as DST or EXP, or split the design." DST and EXP are written.
- The DST header said `CO:000` for 1000 colour changes. It now says `CO:999`, the field has three digits.
- The viewer read truncated PES and PEC files without a message, in part with invalid coordinates or with the preview images
  as stitches. They are now refused with a message and the previous view stays. A file that only lacks its preview images is
  shown. In a calculation test the test file cut at 3725 places gave 1141 silently wrong results for PES and 1668 for PEC, and
  now none. The viewer reads the stitches up to the first end mark. If the length field of the file does not point there, the
  file is shown only when the preview images follow completely and the colour changes match the colour count. A file with a
  length field of 0 or 16 and no end mark, which r63.2 read with the preview images as stitches, is refused, and a complete
  file whose length field is too small by one or by five bytes is read (27 of 27 test files as expected, 472 real PES and PEC
  files read as before).
- The viewer counted fewer stitches in an EXP file than in the same design in the other formats. The test design now shows
  6500 stitches in all four formats.
- The viewer showed PES and PEC in arbitrary colours although the thread numbers are in the header. It now shows the thread
  colours.
- The colour list of the viewer is limited to 300 rows, the overview still gives the full number. A file with 100 000 colours
  of one stitch each blocked the page for 7.8 s in r63.2 and now loads in 0.17 s.

Image tracer:
- Semi-transparent areas ran into one colour, with stripes across the picture and missing parts. A translucent area now keeps
  its own colour, calculated on white, and only the soft edge towards transparency takes the colour of the nearest solid
  place. Below half opacity a pixel counts as empty. The test image with translucent dice has 52 paths instead of 27 and all
  pips, a logo with 70 percent opacity gives 3 colours instead of 1. A picture of red at 50 percent next to blue gives two
  colours with 50.0 and 50.0 percent of the area, where r63.2 took the red as opaque and added 0.8 percent of a mixed colour
  at the border. Opaque pictures are traced as before.
- "Smooth edges" produced needles and bumps where a short piece of a contour lay next to a long one. A curve handle is now at
  most a third as long as its own piece. In the laser test with two colours a spike of 4.1 mm at the end of a bar is gone, the
  smoothed contours have 17 to 40 percent fewer points and far fewer kinks over 30 degrees (103 to 28 on a heart, 183 to 71 on
  a circle), with the same area within 0.3 percent. The largest deviation from the pixel edge on the mandala test image at
  strength 1.5 fell from 17.22 to 2.93 px (calculated outside the browser). Every tracing with smoothing above 0 changes, for
  outline and laser. Without smoothing the outlines are the same.
- A picture file that cannot be read or is larger than 40 MB. The demo picture appeared with "Apply" active, or the previous
  picture stayed without a message. Now the preview, the status line and a message say "The image file is larger than 40 MB
  and is not loaded." or "The image file could not be read.", and "Apply" and "As image" are locked. A valid picture loads
  normally afterwards.
- A white logo on a transparent ground gave "No result" in outline mode and could not be applied in colour mode. A picture
  whose visible part is all light is now traced as the motif: the two test logos give one contour each, and a white ring with
  a dark blended edge gives one path where r63.2 gave 328 crumbs. While the threshold slider is moved, the preview marks the
  logo and not the ground. This changes other pictures as well, see the known limits.

Laser and export:
- A perforation from an imported SVG (a dashed line) was cut through. The drawing showed the dashes, but laser SVG, DXF and
  "SVG for laser" contained one continuous cut, without a notice, so the part fell apart. Every dash is now its own cut: a fold
  line of 60 mm with dashes of 2 mm gives 15 cuts instead of 1. A filled shape with a dash pattern is cut only at the dashes.
- A closed curve with a dragged start handle. The line ran up to 7.32 mm beside the edge of the fill, and the laser cut both
  ways (2 contours, 292.1 mm). Line and fill now agree (1 contour, 208.67 mm).
- A rotated shape with a line effect. The line was not rotated with the fill (13.7 mm beside it on a rectangle, 10.0 mm on an
  ellipse), on the drawing area, in the graphic SVG and so in PNG and PDF. The line now lies on the edge of the fill.
- A closed curve with a line effect became a polygon, fill and line up to 17.1 mm beside the drawn curve, while embroidery
  stitched it round. It now stays round. At seven test shapes the line lies at most 0.0031 mm beside the edge of the fill.
- A filled shape with 64 or more holes was refused for the laser. Up to about 1000 holes now work (1000 holes: 1001 contours,
  1100 holes are refused with a message). Rings without an area, which gave cuts of length 0, are dropped.
- Laser: edges of different length that lie on each other were cut twice (60 mm in a T joint). Now 0 mm.
- DXF: a filled path with a line stood twice in the file, on the line layer and on the area layer (176.62 and 225.39 mm
  double in two tests). Now once, within one shape.
- The DXF export stopped when the drawing contained text. Text is now written as outlines on the area layer. "Hallo" gives 7
  closed paths with 3120 points and no text object. The confirmation names the accuracy ("sampling at most 0.033 mm").
- The DXF import rounded to three decimals of the unit of the file. A plate of 123.4 × 67.8 mm from a file in metres arrived
  as 122.555 × 67.754 mm. It now arrives as 123.400 × 67.800 mm from files in millimetres, centimetres, inches, feet and
  metres.
- The DXF import turned large arcs into coarse polygons. A quarter circle with a radius of 1000 mm had 24 points and now has
  177, with a deviation of 0.01 mm.
- A DXF with blocks only gave a general message. The import now says "Blocks (INSERT) are not resolved. Use “Explode” in the
  CAD source."
- "SVG for laser" took 43.6 and 38.8 s in two measurements with 3000 shapes and now 0.12 and 0.08 s, with identical files.
- Very dense contours fell apart in the laser export: a circle of 6 mm with 3000 points became 8 open pieces and is now one
  closed contour.
- These are older faults. The 361 export files of the review were byte-identical between r63.1 and r63.2.

Editor:
- Open lines, freehand lines and spirals rotated twice as far as the handle was dragged (30 degrees gave 60), so motifs of
  an area and a line fell apart when rotated, and embroidery stitched what was shown. They now rotate as far as dragged
  (distance to the target for a line at 30 degrees: 57.5 px to 0, at 3.78 px per mm). Lines with a calligraphy stroke or a
  texture rotate as a whole.
- A rotated line from an older project jumped the first time it was scaled, flipped or duplicated. Dragging a corner handle
  by 1 px moved a line by 22.69 px in r63.2 and by 1.39 px now. Flipping no longer moves the centre of the frame, and Ctrl+D
  sets the copy at the same offset in both directions.
- Curves with handles were deformed when rotated, flipped or scaled, because the handles did not go with the points (rotating
  a curve by 90 degrees: 103.3 px to 0).
- Dragging a node of a rectangle with a grid, sectors or rings pulled all inner lines onto that node. They stay in place.
- Text on a path disappeared with its path. When the path was converted, dragged at a node or deleted in the layers panel,
  the text became invisible but stayed in the layer list. It now follows the new outline, or becomes ordinary text at the
  same place when the path is deleted.
- A copy of text on a path stayed attached to the original: both texts lay on each other, the copied shape was empty, and
  deleting the original removed both. Each copy now has its own text, by all four ways of copying, also onto another canvas.
- After a segment was deleted, the two parts still belonged together: dragging a node of one distorted the other, and a click
  selected both.
- After a mirror pair was moved, dragging a node made the copy jump back to the old axis (a node at 679.9 instead of
  839.9 px).
- Copies of connected lines pulled the original along (its common point moved by 150 px). Inserting or deleting a node
  shifted connections to the wrong node.
- A rotated star or polygon with an odd number of corners stood upside down after "Flip horizontally".
- Pasting with mirroring switched on lost the rotation and created duplicates (four shapes instead of two, each two on top
  of each other, which the laser cuts twice).
- "Convert to path", and dragging a node, which converts as well, lost the group, the name, the texture and the embroidery
  settings, and a star with a rotation jumped (36.9 px). All of these are kept now.
- A selection frame took only one member of a group, and moving then tore the group apart. It takes the whole group.
- Tab or Ctrl+A pressed while dragging made shapes jump (a shape jumped from 600, 400 to 220, 220 under the mouse). Both
  keys, and the new Enter key, have no effect during a drag.
- The texture sliders wrote one undo step per intermediate value (20 values, 20 steps) and could fill the history. One
  change is one step.
- Small points: "Clear all" reports the number of deleted shapes and how to undo. The paint bucket says "Whole page filled."
  when the click hit no shape. Inserting a shape that would create 1000 or more mirror copies asks first. A shape set to line
  style "None" without symbol and fill gets the message "Without a line, symbol or fill, the shape is invisible." Making the
  canvas smaller reports shapes that end up outside ("Shapes fully or partly outside the canvas: 2"). The "Radius" slider of
  the rectangle counts in millimetres like the fields next to it (value 8 drew a rounding of 6.35 mm and now draws 8.0 mm).
  With several rectangles selected it goes by the visible rounding: equal roundings are set to the slider value, different
  ones move by the same amount in millimetres, whichever shape was selected first.
  Dimension fields accept at most 11 890 mm (before, 99 999 mm were accepted). The spacing slider of text on a circle ends
  where the text is still readable (at 61 and 49 on a 50 mm circle instead of 80 with a tangle). After the embroidery view,
  the laser dialog or the tracer is closed, the arrow keys move the selected shape again.
- Touch: the hit area of the eight selection handles and of the rotation handle is 44 × 44 px instead of 28 × 28 px, the
  visible handles stay as they are. A small shape next to a selected one can still be chosen by a tap.

Keyboard and accessibility (second part of the review against WCAG 2.1 AA, the seven findings rated high):
- Settings of a selected shape. Tab still walks through the shapes on the drawing area. Enter on the drawing area now puts the
  focus into the first field of the settings panel with its content selected, and Enter or Escape in a field lead back. The
  shortcut window names the key.
- Stitch order. Each row has the buttons "Stitch earlier" and "Stitch later". Enter moves the row by one place, the focus
  stays on the button of the same row, and Ctrl/Cmd+Z takes the move back. Dragging with the mouse works as before.
- Context menu. The menu key and Shift+F10 open it for the selection with the focus on the first entry. Arrow keys, Home,
  End, Enter, Space, a submenu with arrow right and left, and Escape or Tab to close work, in the menu of the drawing area and
  in the layer menu. All 21 entries carry a role, the 7 locked ones are reported as disabled.
- Line style window. All 28 tiles for line pattern, arrow ends and body type can be reached with Tab and chosen with Enter or
  Space (0 of 28 before).
- Textures of the colour palette. All 20 textures are buttons with a name and a state, Enter or Space sets one (0 of 20
  before). On touch devices they are 44 × 44 px instead of 32 × 32 px, and the texture window stays inside a phone window.
- Tabs, layers, tracer. Tab leads from the active tab to "Close tab". In the layers panel the name of a row is a button:
  Enter selects, F2 renames, the menu key opens the layer menu, Escape closes the panel. Delete on the name of a row that is
  not selected does nothing. In the tracer the "+" of a colour is a button and the focus stays after a colour is chosen.
- Embroidery view at 200 % zoom. In a window up to 520 px high the whole settings area now scrolls. At 640 × 360 px (200 % of
  1280 × 720) the settings were 0 px high and 3 of 14 controls could be brought into view. Now the area is 337 px high and all
  14 can be reached, the export button included. Windows higher than 520 px are laid out as before.
- The keyboard test of these points passes 50 of 50 checks in Chrome and 49 of 50 in WebKit at the merged build (the one
  miss is the focus frame on buttons after Option+Tab in WebKit, which also concerns an older button).

Translations:
- 804 cells in 343 rows of the language table are corrected, in all 31 languages. They come from a review of the
  translations and were built in where a second, independent reading agreed in substance. A further reading of the 806
  cells of the correction set (two dropped out in the merge) rated 781 as good, 18 as equivalent to the old text, 5 as
  uncertain and 2 as wrong or worse. These two (Catalan, Hindi) were reworded afterwards. All readings are by AI models. Of
  the 24 corrections rated high that r63.2 left open, 17 are built in.
- Examples. A label that means a loose fill read as a narrow shape in eight languages. The thread trim read as trimming an
  edge in eight northern and central European languages. In Hungarian the contour fill, the stroke and the outline all had
  the same word. In Arabic the texture had, at one place, the word that also means motif. In English, "Capture colors" is
  now "Detect colors", "Tie-off" is "Lock stitches" and "Trace silhouette" is "Trace outline".
- 14 further cells quote a control by a name that the corrections changed and are brought in line with it, for example four
  Hungarian texts about the satin underlay and a Greek tooltip.
- 22 new texts of this release are translated into all 31 languages.
- The stitched label of the stitch test card changes in Italian and Portuguese (row spacing, underlay spacing).

Known limits:
- Touching parts of a fill. Single shapes need more thread trims, because the thread used to run on without a trim while the
  underlay was sewn on top. Of the 408 test shapes 14 have more trims and 26 fewer (310 to 301 in total), the worst go from 1
  to 4 and from 0 to 2. Short jumps under 1 mm are more frequent (jump sequences 671 to 723, those from 1 mm 521 to 485). In
  the exported file single rows cross the notch next to the touching point (6 shapes, one stitch of at most 0.5 mm each). A
  loop shape with +0.4 mm gets 230 mm of travel stitches under its top layer instead of 18 mm, with two trims fewer. Underlay on top of a
  finished layer remains in small amounts where the cause is another one: an island inside a hole (30.4 of 753 mm in one
  shape) and combs, the same as in r63.2. With many touching fields and a positive pull compensation the calculation takes
  longer: 200 squares with +0.3 mm at 45 degrees 1.48 s instead of 0.94 s, and a checkerboard of 72 squares has 71 trims
  instead of 63 (one computer, Chrome, two runs each). A row of the top layer can be missing next to a touching point: where
  the gap between two parts is narrower than the sampling step of the rows (0.37 mm), a row runs across both parts and is
  left out, and only the underlay shows there (two rows across two diamonds of a chain in one test, and 15 to 18 of the 408
  test shapes have such a gap, depending on the position on the sheet). This is an older fault, the same in r63.2, found in
  the pictures after the regression. A correction exists and is not part of this release: a review accepted it only with
  conditions that are not met yet (overlapping shapes, gaps below 0.1 mm, notches in a single shape).
- Positive pull compensation. Gaps of 0.40 to 0.79 mm at +0.30 mm now stand in the file with 0.2 mm free, which is narrower
  than a thread. Whether they stay open on fabric needs a stitch-out. A slit of 0.35 mm, exactly a thread wide, was sewn shut
  in 4 rows of the exported file in one test shape where r63.2 had none, because the remaining jump of 0.25 mm is sewn as a
  short connection. Over all comb shapes the rows across a slit in the exported file fell from 225 to 159. Two separate shapes
  0.6 mm apart still touch in the file at +0.30 mm and overlap at +0.50 mm (measured at an earlier build, not worked on).
  Values above +0.50 mm act like +0.50 mm. A traced photo with +0.3 mm on all areas ends with "Calculation limit reached" and
  a locked export on two of three test photos, the same as in r63.2. The third takes 9.6 s instead of 8.7 s.
- Satin outlines of shapes that are narrower than their band (thin wedges, needles, small triangles) can get less thread than
  before. In a random test outside the browser 48 of 3857 outlines have more than 20 percent less thread. A second random
  test that seeks shapes of this kind reports six severe findings where r63.2 had one, its extreme case is a needle of 69 mm
  with a 4 mm outline (2196 to 353 mm of thread). The cause, narrow parallel edges whose bands are narrowed on both sides, is not fixed:
  a hairpin of 20 mm with 0.3 mm between its legs and a 4 mm band gets two bands of 0.3 mm (140 mm of thread instead of about
  430, calculated). The thread of an outline still depends on its start point and direction in some shapes: a triangle of 25 × 1 mm with a 4 mm
  band gets 364, 275 or 352 mm of thread depending on the corner it starts at, the same as in r63.2. The slanted rungs
  on the closing edge of a rectangle, a house shape or a half circle are left as they were. In the same random test 645 of
  3857 outlines differ from r63.2.
- Wheels with wide spokes. The satin wedges leave splinters without thread: up to 0.068 mm² at six of 15 measured wheels, in
  a review up to 0.27 mm² per wheel at usual band widths (largest single spot 0.02 mm²). At strongly curved wide spokes the
  corners of the wedges stand up to 0.5 mm beyond the drawn line (24 strongly curved spokes: 11.8 mm of thread more than
  0.3 mm outside the drawing). Stitches under 0.3 mm increase at 5 of 127 wheels (5 to 28 at 24 crossed spokes) and decrease
  at 63. Three wheels have one trim more. The bands still overlap at the joint, calculated up to 0.75 mm deep with a 2.12 mm
  band on an 80 mm wheel with spoke width 8 (not measured on stitches, the target of 0.3 mm is not reached), and the wedges
  have no underlay. A wheel whose spokes are wider than its hub is stitched as in r63.2, every outline its own band, with the
  trims of r63.2. All wheel numbers are from DST files in Chrome.
- The hint about shapes that are stitched differently checks whether such a drawing means is set. It does not measure, so it
  also appears where the stitched result hardly differs (a dashed line of 0.26 mm). An image alone gets no hint, the
  embroidery view is empty then. The tick marks nothing for an image. The faults behind the hint are not fixed: still drawn
  but not stitched are the decorations inside shapes, arrowheads, double lines and line effects, a texture is stitched as a
  full area, a spiral always as a running stitch, an open line with a fill only as a line, and a wide outline in the fill
  colour is missing.
- Embroidery view. "Show all again" leaves shapes hidden that are hidden in the layers panel, without saying so. The notice
  for designs over 100 × 100 mm goes by dimensions: a sheet format with the dimensions of a hoop, such as the square of
  200 mm, counts as a hoop. There is no visible way to another random scatter any more, switching the option off and on gave
  one before. The counts of hidden areas stay German after a language change while the view is open, as before.
- Embroidery files. From 64 different colours the 63 threads do not suffice, and numbers repeat, also directly after each
  other (255 colours: 4 places, before 6). The thread name on the machine can surprise: `#eeeeee` next to white becomes
  "Flesh Pink", because the palette has no second light grey. A PES or PEC file with a wrong length field and without preview
  images is refused. The shortened colour list of the viewer does not say that it is shortened. The thread colours of the viewer were checked by their values, not on the
  picture.
- Image tracer. The changed tracings of semi-transparent test images need more thread trims in three of four cases (17 to
  24, 35 to 57, 14 to 22, measured at the build of the change), partly from parts that were missing before. A white card or
  an app icon with transparent corners now brings its whole white area in colour mode, which is a large additional fill in
  embroidery. The eye in the colour list hides it. A white opaque sign with dark translucent writing gives the sign with the
  writing as holes in outline mode, where r63.2 gave the writing alone. White lines of 2 px with a dark blended edge stay
  crumbs (344 in the test), a single opaque dark pixel prevents the recognition of a white logo, and of a white logo with a
  strong shadow the shadow is traced. A file that is too large also removes the previous picture and a colour grouping made by
  hand. In WebKit a test picture with a soft shadow gives 6 paths instead of 4.
- Laser and export. The perforation covers dash patterns of imported paths. The dashed line styles of the app itself are
  still refused by laser and DXF, and "SVG for laser" writes only the dash attribute for them. In the DXF a filled shape with
  a dash pattern loses its contour on the area layer. The general DXF removes double edges only within one shape: the common
  edge of two rectangles stands twice (40.2 mm double in a test), the laser dialog cuts it once. A filled open path whose end
  lies 0.05 mm or more beside its start gets a cut of that length (0.06 mm in the test). More than 20 000 dashes are skipped
  by the laser with a message. Curves that were only clicked shift by 0.15 to 0.27 mm when they are closed (not fixed). At a
  closed curve with a line effect, short arcs in large shapes lie up to 0.070 mm beside the fill edge. DXF with text: a text
  box up to about 163 × 163 mm works, a text of 227 × 100 mm still stops the export with a message, and for text on a ring
  the advice in the message does not help. The laser dialog and the laser SVG keep their older, smaller limit. Not worked on:
  parts of the same colour with a common edge are not separated for the laser, a shape inside a shape of the same colour
  disappears, and white areas on colour are not cut out.
- Editor. On touch devices a quick short drag at the rotation handle (under 12 px and under 300 ms) directly over a small
  unselected shape (under 44 × 44 px on screen) selects that shape instead of rotating. r63.2 rotated there. Nothing is
  changed or lost, and a slower or longer drag rotates. This is the price for small shapes staying selectable by a tap under
  the larger hit areas. Not fixed: deleting a node and the arrow keys act on one side of a mirror pair only, pasting with
  mirroring has no offset, "Smooth" and simplifying do not move connections along, and a text that already lost its path in
  an older project stays invisible and can only be deleted in the layers panel. A rotated line from an older project gets no
  connection at its visible end, and in a multiple selection the width field shows a wrong value for it (52.9 instead of
  61.4 mm). A rectangle saved with radius value 8 keeps its shape and shows 6.3 mm. Text on a star still tangles at the end of
  the spacing slider. The question before many mirror copies is a dialog of the browser. Text on the path of a mirror copy that is copied and
  pasted with mirroring switched on stays attached to the old path on the same canvas and becomes ordinary text on another
  canvas (r63.2 left a reference to nothing there). Dragging the corner handle of several selected rectangles still aligns the
  stored values and not the visible roundings.
- Keyboard. The settings of a shape are reached with Enter, not with Tab, and the name of the drawing area for assistive
  technology does not mention Enter. With a coarse pointer (touch devices, also with a keyboard attached) the two buttons of
  the stitch order are hidden and dragging stays the only way. All these buttons have the same name, there is no status
  message after a move, and the buttons shorten the stitch type column (the full text is in the tooltip). Above 520 px window
  height the stitch settings are still a slit of 18 px in the stacked layout (at 900 × 521 px, calculated to stay small up
  to about 750 px), and a phone in landscape (812 × 375 px) is not usable. With the focus on the eye or the lock of a layer
  row that is not selected, Delete still deletes the selected shape. Group rows of the layers cannot be opened with the
  keyboard. In right-to-left languages arrow right opens the submenu. Focus handling in the dialogs is unchanged.
- Translations. 102 proposed corrections are disputed and not built in, 7 of them rated high. 9 cells and about 37 old terms
  in running text are left. The pattern names of the pattern generator stay German. The 22 new texts have one translation
  and, in part, one reading. No translation was checked by a native speaker.

How it was tested: every set of changes was reviewed by a session that did not write it, most of them a second time by
reading after the review findings were built in. The merge of the twelve sets was reviewed by reading and by calculation:
every line of every set is in the result exactly once, and no conflict was found. Because the last state of most sets had
never run in a browser, four test sessions that wrote none of the changes then ran them in Chrome at the merged build against
r63.2. Embroidery core: the fixed tests pass (slit test 13 of 13, connection test 21 of 21, the two tests of the embroidery
changes 17 of 17 and 223 of 223, stitch matrix 3 of 3, satin band test 50 of 50). With the six switches of the three embroidery
corrections the files of slit test, connection test and stitch matrix are byte-identical to r63.2 (7 of 7, 10 of 10, 84 of
84), and switched singly, every changed file of these tests comes from the pull compensation. The 19 cases of the satin
corrections behave as expected, 14 of them byte-identical to the build that their review had tested. The fill fuzz test
against r63.2 reports no new severe finding with two random seeds of 600 areas each and with its 20 fixed cases, the stitch
path fuzz test (3000 shapes) none against its reference.
The wheel rework was built on the merged build and reviewed with 127 wheels measured in Chrome and 71 275 calculated ones,
without an abort or an invalid number. With its three switches the files are byte-identical to the merged build in 33 of 33
wheels of the review, and slit test and connection test are unchanged by it (7 of 7 and 10 of 10 files). The review found
that a wheel whose spokes are wider than its hub lost the band on the root edge of its spokes. Such wheels now keep the path
of r63.2: 25 of 25 are byte-identical to the build before the rework.
Editor: the nine procedures for lines from older projects pass, a
regression for small rotations on touch that a second reading had found is fixed, and the touch cases also ran in WebKit.
Keyboard: 50 of 50 and 49 of 50 checks, see above, and one check in Firefox (Space on a line style tile). Laser, tracer and
formats: the five procedures of the laser corrections ran for the first time and pass except for one target value (0.070
instead of 0.05 mm at short arcs), 364 of 364 laser test files are byte-identical to the build of the change, and 28 of 28
embroidery files of the laser cases are byte-identical to r63.2. The test of export and import (28 export cases, 9 round
trips, 48 imports of foreign files) passes 210 of 217 checks, where r63.2 passes 207, and the 7 misses are known
deviations of that test. Of its files 300 are identical to r63.2, 19 differ and 5 are new, each traced to one of the
changes named above. A partial regression in Chrome at the merged build without
the embroidery core (33 tests against r63.2) gave 803 identical files and 32 different ones. 16 of them are tracings of
semi-transparent test images, 7 are the two cases with "Smooth edges" (laser test and paint bucket test), which are
byte-identical to r63.2 with the smoothing switched off, and 9 were caused by a test that set the radius slider in pixels.
With the test corrected these are identical (176 of 176). Four language checks failed on expected wordings that the
corrections had changed on purpose. The expectations were updated.
The first candidate was then checked by a different AI model that had seen none of the reviews. It read the changes, wrote
test scripts, and these ran in Chrome against r63.2. It found two faults, both fixed in this release: the radius slider with
a mixed selection (a rounding shrank while the slider was raised) and the PEC length field in the viewer. It withdrew a third
finding after the browser run, and two further suspicions turned out to be older behaviour that r63.3 does not make worse
(text on a mirror copy when pasting, a narrow satin triangle). A project saved with r63.2 loaded with identical shape data
and gave an identical DST file in its sample. Its quota ended before it gave a release verdict. The two fixes were measured in
Chrome (radius: 24 of 24 cases, viewer: 27 of 27 files) and read by a session that did not write them.
Not checked: real Safari, a screen reader (no change in this release was heard with VoiceOver or NVDA), real touch devices
(touch was emulated), real browser zoom (200 % was emulated by a half-size window), the menu key on Windows, a laser, CAD
and embroidery programs, a stitch-out on a machine. Almost all measurements are from Chrome. Firefox ran one keyboard check
and three tracer cases, WebKit the keyboard test, the touch cases and three tracer cases. The measurements named here were
made at the merged build of the twelve sets. The six small corrections made afterwards were measured in Chrome only at
their own build (54 of 54 checks, 17 of 17 embroidery files byte-identical), and the 14 aligned translation cells and the
Enter key during a drag were not measured on their own. The numbers quoted with "at the build of the change" or "at an
earlier build" were not measured again. Embroidery was compared in DST, in part in PES. The wording of the new hint was seen
on the picture in six languages. The Italian and Portuguese stitch test cards were not exported. No project that uses
several of the changed features together was saved, loaded and stitched.

The full regression in Chrome, Firefox and WebKit against r63.2 (94 test runs, 1 hour 10 minutes, none failed, 13 known
deviations of older tests) ran at the release build: 1995 output files are identical, 6 differ only in a time stamp, and
103 differ as intended, each listed with its reason. 32 are tracings of the three semi-transparent test images with their
projects and embroidery files (Chrome and WebKit; in WebKit the cat image now gives an embroidery file where the export was
blocked before), 21 are the cases with "Smooth edges" in the laser test and the paint bucket test, 48 are embroidery files
with a positive pull compensation (stitch matrix, slit test, connection test), and 2 are wheel files. No
other file changed, and none of the expected changes was missing. No test that runs longer than 10 s took more than 1.5
times as long as with r63.2. The same run at the first candidate had given the same 103 files. The two fixes made after it
change no output file of the regression.

## 30 December 2026 — r63.2

Release build `VT-20261228-local-r63.2`, byte-identical to the tested local file
(SHA-256 `eaac430613bffcdeb25cd25beaf5781b5dc8b779913b9caee86d2cf99fe86caa`).
r63.2 fixes faults found by four reviews of the r63.1 candidates: of the embroidery core, of loading and import, of the
translations and of accessibility. It also brings the two rules for connecting stitches that r63.1 announced. Some shapes are
now stitched the way they are drawn, connecting stitches need fewer thread trims, a damaged or prepared file no longer costs a
saved drawing, wrong and missing translations are corrected, and controls get contrast, names and states for assistive
technology. Embroidery files differ from r63.1 in more cases than in the last releases. Every spoked wheel and every gear with
a bore hole (the default) is stitched differently, also in existing projects, and so are a filled area that lies under one and
the finishing outline of a shape inside a bore or a spoke window. A rectangle with a radius and a star with rounding follow the
rounded drawing. A rectangle with a grid and a visible outline gets its grid lines. An imported path whose subpaths cross each
other keeps its area. An outline that became wide only after it was drawn is stitched as a band, also in a saved project. The
rules for connecting stitches change files with traced images, lettering, motifs of several colours and filled areas with
notches, holes or gaps: usually a few stitches and trims, in single shapes the whole stitch order. In the full regression 1706
output files are identical to r63.1 and 122 embroidery files differ, see the last paragraph. The stitch cache version stays 287
and the project format number stays 1. The shapes named here get a new cache key and are recalculated. So are all other filled
shapes except text and except a rectangle or an ellipse with nothing on top, and imported paths with several subpaths, with the
same result where no connection changes and nothing crosses.

Embroidery, fixed:
- Spoked wheel and gear were stitched as a disc. Embroidery only read the outer outline. A filled wheel became a full disc
  without spokes, a filled gear had no bore hole, and as an outline only the outer circle was stitched. Rim, spokes, hub, axle
  hole and bore are now stitched as drawn. A 50 mm wheel as a fill: 1540 of 3351 needle points lay outside the drawn material,
  now 0 of 3366. The same wheel as a thin outline: 72 needle points in one run before, now 296 in three runs with two trims
  (the outer circle, one connected run for inner rim, spokes and hub, and the axle hole). As a wide outline of 1.06 mm the
  spoke flanks are sewn in one pass and end bluntly at the bands of hub and rim, with three trims. If the material of a wheel
  or gear cannot be calculated, the shape is reported as failed and the export is blocked. No drawing that causes this is
  known. Laser SVG and DXF were already right and are unchanged. The price is more stitches, more trims and a longer
  calculation, see the known limits.
- A filled area under a wheel or gear was punched out as a full disc, so bare fabric showed through the spoke windows and the
  bore. It is now left out only where the wheel has material. On a 70 × 70 mm rectangle the visible but empty area went from
  1125 to 0 mm² under a wheel and from 78 to 0 mm² under a gear.
- The finishing outline "Free edges" was left out without a message for a shape that lies free inside the bore of a gear or a
  spoke window of a wheel, because the wheel counted as a full disc. A 6 × 6 mm rectangle in the bore now gets the same
  finishing outline as one that stands alone.
- A rectangle with a radius was stitched with sharp corners, as a fill, as an outline, as a satin band and in an outline of
  another colour. At 30 × 20 mm with the radius slider at 30 the corner stood 3.2 mm beyond the drawn shape (155 of 1089 needle
  points of the fill more than 0.3 mm outside, now 0 of 1005). A rectangle with a line effect is drawn with square corners and
  is still stitched that way.
- A star with rounding was stitched with sharp points that reached beyond the rounded drawing. The fill of the test star
  measured 37.4 × 35.4 mm and now 32.0 × 30.6 mm (98 of 1160 needle points outside the drawing, now 0 of 1076).
- The grid of a rectangle (columns and rows) was drawn but not stitched. With a visible outline, each inner grid line is now
  its own open run in the stitch of the outline, with a jump in between. A 30 × 20 mm rectangle with a 3 × 3 grid has 129
  needle points instead of 49. A filled rectangle with a grid and without an outline is unchanged. Found when a second AI model
  read the embroidery review against the source code.
- An imported path with two subpaths that partly overlap lost area. The second part was missing in the preview and in the file,
  without a message, and depending on where the shape lay on the sheet. In a calculation test over 400 positions only 140 were
  right with the fill rule nonzero and none with evenodd. Now all 400 are right with both rules. A notch cut by a subpath that
  reaches over the edge is no longer stitched shut. A path of 200 overlapping circles, of which almost all were missing (84
  needle points), now has 14 077. Larger groups of crossing subpaths with mixed direction are stitched as well: the outline of
  a stamp with 60 notches had 2024 of 2040 mm² empty and now none, lettering of 14 overlapping arcs with an inner space 160 of
  330 mm². Shapes from the image tracer skip the new step and are stitched as before.
- An outline was stitched shut as an area. If an outline was thin at first (running stitch) or the shape had a fill, and the
  outline was widened or the fill removed later, the shape became satin without being marked as a band. A closed outline was
  then filled completely (3521 needle points instead of 843, 2215 of them inside the shape), an open line got a width of 2.5 mm
  instead of its stroke width. The state was saved with the project. The band now follows the change, and a project saved in
  this state is corrected when it is calculated after loading (3547 to 843 needle points). A band width that was set for a
  single open line in its own settings is kept.
- The slider for the stitch length of "All filled areas" under "More settings" also changed closed satin outlines, which the
  section does not count. A satin outline went from 843 to 170 needle points. The sliders of this section now write only into
  shapes with a fill stitch. A value that the slider had already written into such an outline is not taken over as the row
  spacing when the outline becomes a band. The band gets the default of 0.4 mm (604 needle points in the test, like a freshly
  drawn outline, where r63.1 filled the area with 489). Values up to 1.2 mm and values set for the single shape are kept.
- The cache key of a closed satin area did not contain the row spacing and the underlay values that this state reads. The
  change alters no stitches, and with the correction above the state no longer arises.

Embroidery, thread trims:
- Since r63.1 a connecting stitch that would cross an open place takes a small detour inside the area or is trimmed. Two rules
  take a part of these trims away again. First, a connection is no longer counted as open when a filled area that is stitched
  later covers every open part of it. Only filled areas with rows at most 0.6 mm apart count. An outline, a single line and
  lettering sewn as a running stitch do not cover a thread. Second, a connection of 0.3 to 10 mm that would cross an open
  place is sewn along the outline, 0.2 mm inside the area, where such a path stays inside the area and is short. Otherwise it
  is trimmed as before.
- The older rule that leaves a connection alone when a shape stitched later covers it now counts filled areas only, like the
  new one. Where only an outline or a line lay over the gap, the trim that was missing is back.
- In numbers, from the full regression against r63.1: the 13 changed files of traced images have 202 trims fewer (4588 to
  4386) and 0.08 percent fewer stitches. Three photos in Chrome have 1220 trims instead of 1326. Of the 257 trims that r63.1
  added on these photos, 106 are gone again. Lettering has one trim fewer and two stitches more in each of the seven test
  files. Two test cases with four colours go from 12 to 9 and from 13 to 10 trims. Gecko and stars change by single stitches.
  A test file with six colours and a 0.3 mm slit now has 10 trims in all three browsers, where r63.1 gave 11 in Chrome and 9
  in Firefox and WebKit. No changed file changes its size.

Loading and import, fixed:
- Automatic saving stored states that loading then refused. The status said "Saved in this browser", the next start showed an
  empty canvas. One trigger needed no foreign file: a window less than about 155 px high with the sheet format "Maximum" made
  the zoom negative. The zoom now has a lower limit, loading repairs view and style values that are not valid numbers, and
  states that were already saved this way open again. The unrepaired state is kept once under "Show saved versions". An older
  fault, reproduced in r63.
- Before a state is saved automatically, sheet size, position, size and points of every shape are checked. If a value is not a
  finite number, the last valid state stays in place, the current one is kept as the state of this tab, and "Save notice"
  appears. After a reload the app offers "Restore previous tab version", also in a new window after the old one was closed.
  Before, the valid state was overwritten and the next start showed nothing. A curve handle that is not a finite number does
  not stop saving and does not cost the shape.
- Loading drops a single damaged shape instead of refusing the whole project. A shape with an invalid number in position, size
  or points is left out and named ("1 shape(s) skipped: Rectangle"), the others stay. The state with the dropped shape gets its
  own entry under "Show saved versions", which later starts do not overwrite.
- A font name in a project file could make the browser request an image from a foreign server as soon as the text tool was
  chosen or a text shape was clicked. Such a request carries the IP address and the time, no drawing data. Attempts to run a
  script this way failed. A font name with a line break could lay the text input field over the whole interface and stop the
  redraw. Font names and colours from files are no longer built into HTML or CSS unescaped, and line breaks in font names are
  removed when loading. The prepared file now causes no request. An older fault, reproduced in r63.
- An SVG with a style rule named like a built-in property (`<style>constructor{…}`) overwrote built-in functions. Every redraw
  failed, and what was drawn afterwards was lost until the page was reloaded. Such names are now ordinary names.
- A control character in a text (U+000B, which comes from Word through the clipboard) made the outputs unusable: the graphic
  SVG was written invalid without a notice, saving a project failed with "Invalid SVG/XML", and PNG gave neither a file nor a
  message. Such characters are now cleaned when typing, pasting and loading. U+000B and U+000C become a line break, half of a
  character pair (a lone surrogate) becomes the replacement character.
- A project file with a very large identifier (2^53) made new shapes share one identifier, so that selecting, deleting and
  grouping hit all of them at once. Identifiers that are too large, double or not a number are now assigned anew when loading,
  also those of canvases. Groups stay together.
- A project file with a shape type named like a built-in property (`valueOf`, `__proto__`) stopped the redraw. A project with
  an unknown shape type is now refused with a message, the file and the saved state stay untouched. If the project carries a
  higher format number, the notice about a newer version appears as well. The consequence: a project from a future version with
  a new kind of shape is refused, where it was loaded with an invisible shape before.
- An ordinary SVG with 33 dash lengths was imported and shown as saved, but the state did not load again, and saving a project
  failed. Import and loading now share one limit of 128 values and shorten longer lists. An SVG with more than 64 dash lengths
  is now imported dashed instead of solid.
- An extreme number in a position field (−1e200), followed by a line drawn near that shape, produced points that are not
  numbers. The state was shown as saved and did not load again. Position and size fields accept at most 1 000 000 mm, and
  snapping no longer returns such a point.
- A custom font with a file name of more than 200 characters did not come back after a reload. States saved with such a name
  now load with the font. A font file keeps its name when it is added (up to 255 characters, tested with 154, 250 and 251), so
  a text whose font is missing finds it again when the same file is uploaded.
- "Save this version" in the save notice gave no file when the drawing contained text in a font that is not loaded. It now
  downloads the raw state as a `.linea` file.

Languages:
- Seven message templates matched sentences they were not meant for. Any German text without its own entry that ended in the
  German word for "saved." was translated in part. In English the hint for the round box was a German sentence ending in
  "saved.". The templates now match only the kind of value they are meant for.
- The button "Page" in the align field shared its entry with the flank of a line style and was translated as a flank in 24 of
  31 languages (English "Side"). It has its own entry now.
- Texts that could not be translated are translated: the hint "Drop DST here" in the embroidery view, the last sentence of the
  tooltip "Two colors", the titles of the formats PES and EXP, and the sheet name of the stitch test card.
- 56 new entries for German texts that had none and stayed German in all 31 languages, among them the hint for the round box,
  the settings of gear and wheel, the context menu of the layers, the tooltips for a multiple selection, the pattern generator
  for fabric and the box generator. The layer menu measures its width on the translated text and stays inside the window.
- 96 of 120 corrections of meaning rated high are built in, each supported by two independent readings by AI models, and 26
  further ones that one model proposed and the review of the change read. Examples: "Reset local data" read as "restore" in
  several languages, "automatic saving" in Hindi read as savings of money in eight messages, and the hoop of the test card
  could be read as a workshop in Persian. In the existing entries 126 translations changed.
- The empty undo window said "No gradient" in all 31 languages. It now says that there is no history.
- The information window has a new line "Switzerland · private, non-commercial project".

Accessibility (first part of a review against WCAG 2.1 AA, only attributes and colour values):
- Contrast. 13 measured places were below the threshold and are above it now. The smallest value for text is 4.83:1. The
  slider tracks of the embroidery view went from 1.38:1 to 3.52:1. The others are the labels of the statistics and the empty
  state of the embroidery view, the green check lines, the key hints in the context menu, the close cross and the hoop hint of
  the test card, the eye in the image tracer, the grid symbol, and "Selection" when a single object is selected.
- Names. Controls without an accessible name have one: four lists in the line style window, three sliders in the mirror
  settings, the hoop list, two checkboxes in the settings of an object, the fields of "Custom canvas", and twelve value fields
  of the embroidery view that all had the same name. In the accessibility tree of Chrome the editor had 27 to 75 nodes without a
  name per tested state and now has 0 to 7, the embroidery view 29 to 37 and now 0 to 1.
- States. Toggles report whether they are pressed: "2D lines" and "3D thread", the font buttons, the colour lock in the stitch
  order, eye and lock of the layers, and the tiles of the line style window. "Snap" without a grid and "Selection" with a
  single object are reported as disabled. Symbol graphics inside buttons are hidden from assistive technology.
- Roles and status messages. The embroidery preview is an image with a name and a description (size, stitches, jumps, colours,
  run time). The warning area of the embroidery view and the size hint of the test card are status regions. The warning is set
  again only when its text changes, not with every recalculation. The drawing area is the main landmark, and the entries of the
  language list carry their language.
- Five close crosses measure 24 × 24 px (before 10 to 12 px wide). The close crosses of the information window and of the
  changes window follow the writing direction, so that in Arabic, Hebrew and Persian they do not cover the title.
- Visible changes: darker slider tracks in the embroidery view, a stronger grid symbol, a dashed border around "Selection"
  with a single object, darker green check lines, and close crosses a few pixels further in.

Known limits:
- Wheels need more stitches and trims than the disc of r63.1. With default values a filled wheel has one trim (between
  underlay and top layer), a wheel as a thin outline two, as a wide outline three, and a filled wheel with an outline of
  another colour three (thin) or four (wide). In the wheels as a thin outline that were measured (3, 6 and 12 spokes, 8
  crossed spokes, 8 to 80 mm) no jump stays uncut. A filled area under a wheel is stitched from window to window: under the
  default wheel it has four trims and two jumps of 1.8 and 2.4 mm without a trim.
- Motifs with many filled wheels take several times longer to calculate than in r63.1, where each wheel was a disc: 60 wheels
  on one area about 16 s instead of 3.4 s, 12 wheels 4.5 s instead of 1.3 s (one computer, Chrome, three runs each).
- Wheels with wide spokes. The connected runs are built for spokes that meet the hub almost on its circle. As a thin outline,
  a short piece of the hub circle next to each spoke corner is replaced by the straight line to the corner. The drawn line
  then lies up to 0.48 mm beside the stitched path on a 50 mm wheel with spoke width 8 and 0.77 mm on an 80 mm wheel, against
  0.06 mm with the default width of 2 (calculated, not measured in an exported file). As a wide outline, the connected pass is
  not used from spoke width 4 on a 50 mm wheel (5 at 35 mm, 3 at 120 mm, and with the default width on wheels of about 200 mm
  and more, all calculated). Every drawn outline is then its own band, the bands lie double at the spoke ends, and the 50 mm
  wheel has 9 trims instead of 3. A wide outline of another colour around such a filled wheel follows the spoke windows, and
  the drawn line across the spoke at hub and rim is missing. The fill of a wheel also covers the wedge between the straight
  root edge of a spoke and the hub circle: 0.06 mm deep with the default width, up to 0.96 mm at spoke width 8 on a 50 mm
  wheel (calculated). Measured, such a wheel has thread up to 0.44 mm beside the drawing.
- Very small wheels stitch coarsely as a fill. At 8 mm diameter the spokes are 0.27 mm wide, a thread runs through the axle
  hole, 2 of 297 needle points lie 0.5 to 1 mm beside the drawn material, and the file has three trims. At 15 mm diameter the
  measurement shows no deviation. As a thin outline the 8 mm wheel has one trim.
- With a pull compensation of exactly 0, fills with curved inward edges get many stitches of 0.14 to 0.28 mm: 170 in a wheel
  with 6 spokes, 48 in a rounded star. With the default of −0.10 mm there are 20 and 1. The fill behaves the same way for
  imported shapes with such edges in r63.1 (86 in a ring). Wheels and rounded stars are new shapes of this kind.
- A wide outline of another colour around a filled gear is the one of r63.1 again, sewn in the other direction, with its small
  loops at single tooth corners. One of its 5306 needle points lies between 0.3 and 0.4 mm outside the drawing. A satin band
  around the teeth of a gear has gaps at several teeth, as before.
- The sewn path along the edge is partly visible. In a review, 17 percent of its length on 220 files of drawn shapes and 50
  percent on three photos were not covered by later stitches. These pieces lie as a running stitch on the area that is already
  stitched, in the same colour, at most 0.6 mm from the edge, the longest 4.8 and 8.8 mm. Whether they show on fabric needs a
  stitch-out. The path can also change more than one connection: the fill chooses its start corner by the cost of the jumps,
  so a single shape can be stitched in another order.
- Thread trims, further: single short jumps without a trim are new (0.7 mm in three gecko cases, 0.6 and 0.4 mm in two test
  shapes of a review, none over an open place). Where only an outline, a line or lettering sewn as a running stitch lies over
  a gap, there is one trim more than before (in 5 of 18 test cases with a thin outline over a ring gap). With a second random
  seed of the fill fuzz test one of the two severe findings at needle-shaped stars remains (29 jumps). Lettering sewn as a
  running stitch still punches its letters out of a filled area below, so the thread runs in an empty lane (70 percent of its
  length in one test, the same in r63.1). For the jumps between the runs of a wheel or gear outline any line stitched later
  still counts as a cover (read in the source, not measured). The other limits that the r63.1 entry names for connecting
  stitches were not worked on.
- A closed outline that was already a band in r63.1 and carries a stitch length written by the slider for all filled areas
  keeps its wide zigzag (136 needle points in the test), and so does one from a project saved with r55 or older, until the row
  spacing of the band is set.
- Still drawn but not stitched: the decorations "Nested", "Sectors" and "Herringbone" inside shapes, arrow heads (only the
  shaft is stitched), and double lines (one run on the centre line). Line effects such as "Wavy" are stitched as a straight
  line.
- Crossing subpaths: overlaps that are nowhere 0.3 mm deep and a single subpath that crosses itself (a figure of eight, a
  pentagram) are stitched as before. Groups of more than 12 crossing subpaths with mixed direction are corrected up to a fixed
  amount of calculation. Above it they stay as before, for example a flower with 64 petals and a reversed centre or a grid of
  400 mixed circles. Single regular arrangements below the limit also stay wrong, because the clipping library fails on them
  (21 of 400 regular grids and flowers in a review). Ten such shapes on top of each other, each above the limit, block the
  page for 1.3 s instead of 0.3 s. Traced shapes are left out. The path of 200 overlapping circles takes about 1 s to calculate
  (0.49 s before, with almost all circles missing). For imported paths with many subpaths and no crossing, the new step adds 5
  to 30 percent to one function of the calculation (measured outside the browser).
- Two further findings of the embroidery review are examples of what is not fixed: the option of the test card to trim the
  thread after each field has no effect, and the satin pull compensation has no effect on bands up to 1.0 mm wide.
- A shape with invalid numbers is missing after loading. Its raw state is kept as an entry under "Show saved versions", and
  when a file is opened the file itself is that state. A drawing with such a shape is not saved automatically until the shape
  is deleted or corrected, and the message does not name the cause. An invalid sheet size becomes A4 landscape without a
  message. If two windows each put an invalid state aside, only the younger one is offered for restoring. The older one stays
  in the list of saved versions. Not fixed from the second review of loading: the message about a skipped shape can repeat at
  every start while an old state with a damaged shape lies in the older browser storage, and the save notice stays after an
  invalid first shape is deleted.
- Saving a project still fails when the drawing contains text in a font that is not loaded.
- Not fixed from the import review: a deeply nested SVG still freezes the page (3000 nested groups: 24 s in Chrome), a project
  file can set a sheet size without an upper limit, and embroidery files are read without a size limit.
- Languages: 24 of the 120 high corrections are not built in because no wording was supported by both readings. The pattern
  names of the pattern generator stay German in all languages. "apply to all" takes two lines in English, Greek, Russian,
  Japanese and Hebrew. The 56 new entries and the new line of the information window have one translation and no second
  reading. No translation was checked by a native speaker.
- Accessibility: none of the seven findings rated high is fixed. The settings of a selected shape still cannot be reached with
  the Tab key, the stitch order can only be dragged with the mouse, the context menu cannot be operated with the keyboard, and
  the stitch settings are not visible at 200 % zoom in a small window. The tiles of the line style window now have the role of
  a button but still cannot be reached with the keyboard. Focus handling in the dialogs is unchanged. A few of the new names
  stay German in other languages, like the visible text next to them.

Checked: every set of changes was reviewed by a session that did not write it, with its own test cases. That holds for the five
original sets, for the corrections made after these reviews, for the rework of wheel and gear, for the two rules for
connecting stitches and for the merge into the release build. The findings were fixed or are listed above. A second AI model
read the reviews of the embroidery core and of loading and import against the source code. It gave no verdict on the release
build. Two earlier candidates were rejected. In the first, a filled gear with an outline of another colour was stitched worse
than in r63.1. In the second, the sewn path along the edge had no effect after the merge, which the full regression showed
because expected changes were missing. The review of the merge measured ten cases at the release build in which a wheel lies
over or under a filled area: no thread of the wheel more than 0.3 mm outside the drawing except at wide spokes, and none of
the 52 jumps without a trim lies free, all run over stitched area. At the release build the fixed tests of the five sets
pass: 17 of 17 and 223 of 223 checks of the embroidery changes in Chrome, and 79 of 79 language checks, 37 of 37 accessibility
checks and 37 of 37 loading checks, with nine projects from older versions, in Chrome, Firefox and WebKit. On r63.1, 225 of
these 393 checks failed in Chrome with the first version of the tests. The tests for slits and connecting stitches from r63.1
pass in all three browsers (13 of 13 and 21 of 21). The embroidery files of the stitch matrix, the slit test and the
connection test (84, 7 and 10 files) are byte-identical to the reviewed build of the two rules for connecting stitches. Of
the 62 embroidery files of the fixed cases for the shape changes, 57 are byte-identical to the reviewed build of the wheel
rework. The other five are wheel files that the two rules change (two have fewer trims, two have one uncut jump fewer, one
differs in single stitches), and with the rules switched off they are byte-identical as well. Laser SVG and DXF of these cases are identical to the last candidate before the released r63.1
file (57 and 57 files). The numbers for wheel, gear, stacked shapes, larger groups of crossing subpaths, the row spacing of
the band and the close crosses were measured again at the release build in Chrome, the close crosses also in WebKit. The
stitch path fuzz test (3000 shapes) reports no new severe finding against its reference. The fill fuzz test against r63.1
reports none with two random seeds of 600 areas each and with its 20 fixed cases, and the two severe findings of its jump
rule from r63.1 are gone with the first seed.
Not checked: real Safari, a screen reader, touch devices, a stitch-out on a machine. At the release build the two embroidery
tests ran in Chrome only, and all wheel measurements are from Chrome and from DST files. The visibility of the sewn path, the
loading corrections of the second review and the 400 positions of crossing subpaths were measured at the builds of their
authors or reviewers, not at the release build. PES, PEC and EXP carried the same stitches as DST in the comparisons of two
reviews at earlier builds (8 cases and 180 comparisons). A project with a wheel and a gear saved with r63.1 was loaded at the
build of the wheel rework, not at the release build. Mirroring a wheel through the interface was not checked. No own case
covers a project with a wheel, a rounded rectangle and crossing subpaths that is saved, loaded and stitched. The Spanish
stitch test card, whose stitched title for the underlay spacing is longer after a corrected translation, was not exported.

The full regression in Chrome, Firefox and WebKit against r63.1 (94 test runs, 1 hour 11 minutes, none failed, 14 known
deviations of older tests): 1706 output files are identical, 6 differ only in a time stamp, and 122 embroidery files differ as
intended, all through the rules for connecting stitches, in tests with traced images, the gecko, the stitch matrix, lettering,
the slit case and the connection cases, each listed with its reason. Wheels, rounded shapes, grids and crossing subpaths are
not part of this file comparison, because their tests are new and have no reference in r63.1. No test that runs longer than
10 s took more than 1.5 times as long as with r63.1.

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
