# QC images

You receive a **QC image** for every image. These show every detected nucleus outlined and coloured by its call,
including the count, a legend, and a scale bar. Check a few to trust or fix a run, as numbers alone cannot show
detection quality.

## The choice in the first window

| Choice | What is written |
|---|---|
| **Simple (recommended)** | One QC image per input image (per scored channel in Positive Cell Detection), in `detectionQC\` |
| **Simple + Advanced** | Also a second view with only the analysed channels, in `detectionQC\Advanced - relevant channels\` |
| **None** | No QC images. No number depends on them |

## Simple view

`detectionQC\<image name>_<suffix>.jpg`: the image as QuPath shows it, all channels, with the outlines drawn on.

| Analysis | Suffix | Outline colours |
|---|---|---|
| Cell Detection | the channel: `Red`, `ch2` | yellow: every nucleus found in that channel |
| Positive Cell Detection | the scored channel: `Green`, or its name | green: positive, grey: negative. With intensity levels: pale green 1+, mid green 2+, dark green 3+ |
| Two-marker combinations | `<A>x<B>` | yellow: both markers, the marker's own colour: that marker only, grey: neither |
| In Vivo Ki67/EdU | `InVivo` | blue: subset, marker-negative; green: subset and Ki67+; magenta: subset and EdU+; yellow: subset, Ki67+ and EdU+; dark grey: outside the subset |
| Colony tracking | `colonies`, one folder per time course (series: plate, well and field) | each colony keeps its colour and number at every time point |

Details:

- QC images are written at full resolution up to 20,000 pixels on the long side. Larger images scale down
  automatically. Use the Advanced setting *Colony QC images: long side at most* (`colony.qcMaxPx`) to reduce the
  size of per-day colony QC images. The default is 0 for full resolution; values below 1000 are treated as 1000. For
  example, you can set it to 8000.
- A round or square [analysis region](plates.md#analysis-region) appears as a dashed outline.
- Single-channel images of more than 8 bits (a 12- or 16-bit camera file) are shown contrast-stretched in grey;
  drawn as stored they would look almost black.
- Colony tracking saves images to `detectionQC\<series>\<day key>_D<day>_<image name>_colonies.jpg`. The `<series>`
  name identifies the well (e.g., `A01`) or, with several plates or fields, the plate, well, and field (e.g., `Demo
  1 A01 f2`). The `<day key>` sorts time points, including negative days and partial days (e.g.,
  `1002~04h_D2.1667_...`).

## Colony labels and outlines

In each per-day colony QC image every cell is a dot in its clone's colour (grey for clones below colony size), and
every colony has an outline around its cells (its convex hull, 8 µm outside the cells) in its colour:

- **solid**: the colony was tracked from the day before, appeared, or is a founder;
- **dashed**: it split off another colony that day;
- **double** (a thin white ring outside the coloured one): colonies merged into it that day.

When the picture has a dashed or double outline, the title box at the top left explains the two styles.

The program places a `#id` beside each colony, sized at 0.3–0.6% of the picture's short side. Labels do not overlap
each other, edge boxes, or the cells of another colony. If there is no room for a label, the colony keeps its
outline but receives no number. The largest of these get a small yellow number instead, listed at the top right as
`Unlabelled here (no room): 1 = #id (n cells)`. The run log shows: `Colony QC labels: X labelled, Y skipped (Z with
a marker) in N image(s)`.

*Clone ID labels* on the colony window (`colony.qcLabels`) set to **none** removes all numbers from images. This
removes the `#id`, line, yellow number, and list from per-day images, time-lapse videos, and strips. Dots, outlines,
outline styles, titles, scale bars, and captions remain, making images suitable for presentations. Advanced *Colony
QC labels: text size* (`colony.qcLabelSize`, in pixels of the full-resolution image; 0 = automatic) sets the number
size. The Advanced setting *smallest colony labelled* (`colony.qcLabelMinCells`; 0 = the colony size) hides numbers
on smaller colonies.

## Advanced view

The `detectionQC\Advanced - relevant channels\<same name>.jpg` image displays only the channels used during
analysis. It shows one channel in grey or multiple channels in different colours, with a caption like `Showing: Blue
(nuclei) + Red (scored)`. Each channel's contrast is stretched from its background to its brightest pixels to reveal
dim nuclei, while empty images remain dark. This view is for dim or crowded nuclei and takes two to three times the
disk space of Simple alone. No Advanced view exists for brightfield or single-channel images (the Simple view
already shows them).

## Colony time-lapse

Colony tracking also writes, for each time course (series) with QC images on, in its folder `detectionQC\<series>\`:

- `<series>_timelapse.avi`: This Motion JPEG AVI video shows one frame per day. You can open it with VLC or the
  Windows player. Each day lasts 0.8 s by default. You will not receive a video if the series has only one time
  point.
- `<series>_strip.jpg`: This image shows every day side by side with 420 pixels on the long side. Each day includes
  the day number, cells, colonies, large colonies, and a scale bar on the final day. A log-scale chart of cells per
  day appears underneath, showing the whole series in white and each traced colony in its colour.

The program draws every frame on a fixed canvas aligned to the series' first day. Where drift correction measured
that the plate moved, it moves the image back, keeping colonies in the same position while the image edge shows the
total movement. The nuclear channel appears in grey (on brightfield, inverted so nuclei are bright). Because the
program uses **one contrast for the whole plate**, changes in brightness reflect changes in the cells rather than
the display, and a dim well is not mistaken for one without growth.

The video and strip track the **six largest colonies on the last day** by tracing back through all merges. These six
colonies appear in their own colours, with their cells and outlines highlighted. Every other colony has a thin grey
outline and every other cell is a grey dot. The chart lines represent these six colonies, showing the cells of every
colony that eventually merged into them.

When using *Clone ID labels* `ids`, the six colonies are numbered 1–6 and the key reads `1 = #id`. With `none`, no
numbers appear and the key reads `largest 1` … `largest 6`. Each frame includes the series, day, colony count, cell
count, and a scale bar. A `drift: low confidence` warning in the top right indicates a day where drift was not found
or untrusted; colonies on these days may be misplaced.

What to look for, playing the video (or looking along the strip):

- **The well edge and debris remain stationary.** If these features move between days, the drift correction failed
  for that day. You must inspect days marked *drift: low confidence* because colonies may be matched incorrectly.
- **Traced colonies maintain their colour.** If a coloured colony turns grey on a previous day, it was a different
  clone that the tracker lost or that appeared later. You can see every colony number on every day in the per-day
  images.
- **Two colonies merging into one** share the same colour before merging if the resulting colony is one of the six.
  These merges are recorded in the colony events table ([Outputs](outputs.md#colony-tracking-files)).
- **Single cells** (grey dots) lack numbers. Tracking single cells between days is the least certain part of the
  process ([Analysis modes](analysis-modes.md#limits)).

A 6-day series takes about 1–3 MB. Use *Time-lapse* settings in [Advanced](advanced-settings.md#colony) to change
the size or the time per day, or to turn it off. The run log shows total size and time.

## Colony plate views

With *Plate views of the colonies* on (the default; `colony.plateMontage`, on the colony window) and QC images on,
colony tracking also writes, in `detectionQC\` itself, one set per plate, to show at one look which wells grew
colonies and how:

- `colonyPlateOverview_<plate>.jpg`: You see one row per series and one column per time point. Rows are aligned by
  time point, with a footer note indicating the alignment. Series with fewer time points show dark tiles at the end.
  Each row ends with sparklines showing total cells (white) and large colony cells (magenta) on a log axis for the
  whole plate. These also show `x<fold>`, which is the last day's cells divided by the baseline day's cells (v2 uses
  the series' baseline; otherwise, it uses the first day). If you have more than 12 series, the images are split
  into pages like `_p1`, `_p2`.
- `colonyPlateLayout_<plate>.jpg`: This shows every well in its position on the plate (the plate format chosen on
  the plate window, else the smallest standard plate that holds the wells). It displays the last time point for each
  well with a sparkline underneath. Empty wells appear dark. If a well has several fields, the lowest field is
  shown. Series without a plate position appear in the footer.
- `colonyPlateLayout_<plate>_timelapse.avi` (when the time-lapse is on too): This shows the layout as a video with
  one frame per time point and growing sparklines.

Colonies are coloured by size rather than id. Grey dots represent sizes below the colony size, blue dots represent
up to 19 cells, and a yellow outline appears from 20 cells (or from the large-colony size, if that is smaller). A
filled magenta outline appears from the *large colony* size, which defaults to 100 cells (set via
`colony.largeCells` on the colony window). These colours remain the same when *Clone ID labels* are set to `none`.

The run log counts them as: `Colony plate views: P plate(s), overview page(s) N, layout(s) M, plate video(s) V`.

If a series' pictures cannot be drawn (for example out of memory), it appears dark red with *QC failed* in these
views and in the footer. A warning also appears in the log to ensure missing wells are not mistaken for those
without growth.

## How to check detections

1. Open a QC image and zoom to 100% in several places: the middle and edge of a well, and crowded and sparse areas.
2. **Are the nuclei found?** A clear nucleus without an outline is a miss; an outline on debris or background is a
   false detection. Many misses suggest the detection threshold is too high; many false detections, too low.
3. **Are they split correctly?** If a nucleus is split or a clump is one outline, adjust the nucleus settings
   (sigma, areas). You can also try StarDist, which is built for touching nuclei.
4. **Are the positive calls right?** Green outlines should be on nuclei clearly bright in the scored channel; grey
   ones on dim nuclei. Bright nuclei in grey mean the threshold is too high; dim nuclei in green, too low.
5. **Compare brightness within one image only.** Each Advanced view stretches independently. Compare wells by their
   numbers, not by their pictures.

Do this on the first images with [preview mode](running.md#4-preview-mode-recommended-for-new-settings) before a
whole plate runs.

## Disk space

QC images use the most disk space. A 6,000 × 6,000 pixel colour image is about 5 MB (Simple), so a 96-well plate
with two scored channels requires roughly 1 GB (Simple) or 2 GB (Advanced). A 10,000-pixel colony-tracking well is
about 12 MB. The run log ends with the number of QC files, their total size and the time spent on them.

## Memory

HTQP reserves a quarter of QuPath memory (minimum 512 MB) for QC images. If an image's QC image does not fit, HTQP
writes a smaller version and logs the action. Use the `HTQP_QC_MEMORY_MB` environment variable to change this amount
([headless use](headless.md)).
