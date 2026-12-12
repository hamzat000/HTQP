# Analysis modes

HTQP has four analyses, chosen in the first setup window. Each runs with any of the three
[detection engines](detection-engines.md), on RGB or fluorescence images (In Vivo: multi-channel fluorescence
only, not RGB).

| Analysis | Question it answers | Main numbers per image |
|---|---|---|
| [Cell Detection](#cell-detection) | How many nuclei are in each channel? | Count and count per mm² for every analysed channel |
| [Positive Cell Detection](#positive-cell-detection) | How many nuclei are positive for each marker? | Nuclei, positive, negative, % positive, optional intensity levels and H-score |
| [In Vivo Ki67/EdU](#in-vivo-ki67edu) | What share of a gated subset is positive for two proliferation markers? | % subset, % Ki67+, % EdU+, % double positive (of the subset) |
| [Longitudinal Colony Tracking](#longitudinal-colony-tracking) | How do colonies in the same wells grow over days? | Colonies, clone sizes, lineage metrics per well |

Thresholds use image units: 0-255 (8-bit), 0-65535 for 16-bit images (0-4095 for 12-bit cameras). Cells are positive
if **strictly greater** than the threshold, following QuPath rules. Use [preview
mode](running.md#4-preview-mode-recommended-for-new-settings) to find thresholds.

## Cell Detection

Counts nuclei in each selected channel **independently**: each channel gets its own detection settings and its own
count, as if it were a separate image. Use it, for example, to count all nuclei in a nuclear-stain channel and dead
cells in a dead-cell-stain channel.

- **RGB images**: tick Red, Green and/or Blue.
- **Fluorescence images**: enter channel numbers (`1,3`) or `all`.
- Results include *Num Detections* and *Num Detections per mm^2* ([Outputs](outputs.md#analysis-columns)).
- [Plates](plates.md#calculated-measures) options include *total minus channel* and *channel as % of total* grids.
- With imported label masks, each channel needs its own mask; missing masks report *NA* (not 0).

The nuclei of different channels are not matched to each other: a nucleus counted in channel 1 and one counted in
channel 3 are separate detections.

## Positive Cell Detection

Finds the nuclei **once**, on the nucleus channel, then decides for each marker channel whether each nucleus is
positive.

- **RGB images**: select the channel containing the nuclei (Blue by default) and choose which channels to score. You
  can score the detection channel. The detection and positivity thresholds are separate settings.
- **Fluorescence images**: specify if the nuclear stain is the **first** or the **last** channel. Every channel is
  scored using its own threshold. For the watershed engine, the nucleus channel threshold equals the detection
  threshold.
- By default, the program scores the **mean** intensity **inside the nucleus**. In
  [Advanced](advanced-settings.md#positivity), you can score the cell or cytoplasm (requires a cell expansion > 0)
  and use the maximum instead of the mean.

### Intensity levels (optional)

*Marker intensity levels* offers 1, 2 or 3 levels:

- **1 - positive / negative** (default): one threshold per marker.
- **2 or 3 levels**: thresholds for 1+, 2+ (and 3+). A nucleus takes the highest level it exceeds. Each threshold
  must be higher than the previous one; the setup and preview windows will prompt you until this is met. The 2+ and
  3+ fields start at 20 and 30 regardless of your 1+ value, so set all fields. If a saved configuration is out of
  order or too long, the program sorts and cuts the list, issues a warning in the log, and displays the *Threshold
  ladder used* in Run info.

Results include the count and % for each level. The **H-score** equals 1 × %1+ + 2 × %2+ + 3 × %3+, ranging from 0
to 100 × the number of levels. *Num Nuclear Positive* equals the sum of level counts, remaining comparable with a
one-level run.

### Two-marker combinations (optional)

For two scored markers A and B, HTQP counts and calculates the percentage of nuclei for four combinations: A+B+,
A+B−, A−B+ and A−B−. Each marker is positive above its **first** threshold, so the combinations sum to the
single-marker counts.

- RGB: a tick box in the channel window (Red × Green; both must be scored).
- Fluorescence: pick markers A and B in the detection-parameters window.

Each image also gets a combination QC image: yellow = both, the marker's own colour = that marker only,
grey = neither.

## In Vivo Ki67/EdU

For tissue or cell images where proliferation is measured **within a subset** of cells, for example tumour cells
marked by a reporter. It needs fluorescence images with four channel roles:

| Role | Used for |
|---|---|
| Detection channel | Finds all cells (usually a nuclear stain) |
| Subset marker channel | The gate: cells above its threshold form the subset |
| Ki67 channel | First proliferation marker, scored within the subset |
| EdU channel | Second proliferation marker, scored within the subset |

Role names are labels: assign any two markers to the Ki67 and EdU roles. Results include *Total cells detected*,
*Subset marker positive cells*, *% subset positive of all cells*, and *% Ki67+*, *% EdU+* and *% Ki67+EdU+* **of
subset cells**. The subset is always the denominator for the last three.

The gate uses one threshold. Ki67 and EdU may use [intensity levels](#intensity-levels-optional). Percentages and
H-scores apply to subset cells. Co-expression stays a yes/no call; use the per-cell export for level-by-level
co-expression.

Two roles may share a channel (HTQP asks before accepting it).

## Longitudinal Colony Tracking

Follows colonies in the **same wells imaged on several days** (clonal outgrowth or colony-formation assays). Nuclei
are found on one channel, grouped into colonies, and each colony is matched from one time point to the next.

### Preparing the images

Image the same wells at every time point and include the well position in the file name (see [File
naming](file-naming.md)).

A **time course (series)** is one **plate + well + field**. You can analyse several plates and fields per well in
one run. The program tracks each field individually and sums the fields of a well per day
([Outputs](outputs.md#colony-tracking-files)).

- The **plate** is the name in the file without the day, date, or time. For example, `3-4-30 D0 Demo 1` and `3-7-30
  D3 Demo 1` are both plate `Demo 1`. Numbers in the plate name remain unless they represent a date; a barcode like
  `12345678` is treated as its own plate.
- Plate names sharing wells but never imaging the same well on the same day are read as one plate renamed between
  sessions (e.g., `Exp3` and `Exp3_top` and `Exp3_bottom`), and a warning appears in the log.
- Series names are the well (`A01`) if the run has one plate and one field. Otherwise, they use the varying parts
  (e.g., `Demo 1 A01 f2`). If a well is unreadable, the image becomes its own series named by the file.
- The Advanced setting [*One time course (series) per*](advanced-settings.md#colony) modifies this behaviour.

**Days.** The program identifies the day for each time point from the first available source:
1. A **`D<day>` token** in the file name or folders (inner folders first): `D0`, `D3`, `D14`, or `D-2`. A common
   layout is one sub-folder per session, such as `Plate1_D0` and `Plate1_D7`. Under a naming preset, the preset's
   own day token is used first, then a `D<day>` token.
2. A naming preset's **time token**: Incucyte elapsed times (e.g., `02d04h00m`) use their hours (day 2.1667), while
   time point numbers (e.g., `T0004`) are used as is, making rates per time point.
3. A **date-time** in the folder or plate name (e.g., `2030-03-04-10-11-12`): these are whole days since the first
   image of the plate. A well first imaged in a later session starts at that session's day.

  A day joined to a word (e.g., `ExpD3`, `Day3`) is not read as a day: use a separator, as in `Exp_D3`.
- **Acquisition time.** With the v2 outputs, HTQP reads the acquisition time from the image file (OME-TIFF
  `AcquisitionDate`, `CreationDate`, or TIFF `DateTime`) and records it as `AcqTime` and `AcqDay` in the colony
  summary. The program calculates the day based on the time elapsed from the series' day-0 image. This method
  prevents time zone shifts from moving the day. A warning appears if the calculated day differs from the file-name
  day by more than half a day.
  - The Advanced setting [*Days from*](advanced-settings.md#colony) `acquisition` uses these calculated days for
    analysis, including decimals like `D3.25`. If an image lacks a time stamp, the series uses the file-name days
    and shows a warning. If the acquisition order differs from the file names, HTQP uses the acquisition order and
    warns you to check the labels. Missing days are still reported on file-name days.
  - Because `DateTime` tags lack time zones, a series spanning a daylight-saving change will be off by 1 hour (0.04
    day).
- **Refused inputs.** The run stops before opening images if they cannot form time courses, and lists the problems:
  - EVOS raw files (one file per channel) read with the EVOS merged naming (choose *EVOS raw export*);
  - channel files of one well that are not joined into one image;
  - two images for one day of one series;
  - a series of several images whose days cannot be read;
  - plate names that differ only by a number glued to a `d` or `Day` (`ExpD0`, `ExpD3`).

  Images inside another tool's QuPath project nested in the image folder (any folder holding a `project.qpproj`
  file, and everything below it) are never read as images.

  One image alone without a day is analysed as day 0, with a warning. A series that mixes images with and without
  a pixel size is not tracked (the other series are), and Run info says why.

### How it works

1. **Detect** nuclei in every image on your chosen nucleus channel.
2. **Group nuclei into clones**: HTQP uses single-linkage clustering (DBSCAN) to group nuclei closer than the
   *colony gap* (eps). If you set eps = 0, the program calculates this value as 2.5 × the median nearest-neighbour
   distance, with a minimum of 20 µm ([Advanced](advanced-settings.md#colony)). This value is calculated once per
   run from the densest image. You can choose other grouping methods in [Advanced](advanced-settings.md#colony).
3. A **colony** is a clone containing at least *Cells for a clone to count as a colony* nuclei (default 3). The
   program still tracks single cells and small clones.
4. **Correct drift** (on by default): HTQP estimates the shift between time points. If no shift aligns the nuclei,
   the program logs this and uses no correction. You can choose other movement measurements in
   [Advanced](advanced-settings.md#colony).
5. **Match** clones between consecutive time points within the *maximum colony movement* (0 = automatic: 4 × eps,
   minimum 400 µm). The program records **merges**, **splits**, and appearing or disappearing clones. Experimental
   matching methods are available in [Advanced](advanced-settings.md#colony).

Founders are clones present at the first time point (v2: baseline).

*Outgrowth fraction* is the share of founders reaching colony size. *doublings per day* is the least-squares slope
of log2(cells) against day.

Founders merged into another colony (*Merged founders*) count as surviving if their absorbing colony survives. The
absorbing colony uses its growth from pre-merge days for its *doublings per day* and fold expansion (empty if fewer
than two days exist). See [Outputs](outputs.md#colony-tracking-files) for details.

The colony window's *Clone ID labels* (`ids`, the default, or `none`) chooses whether the colony QC pictures carry
each colony's number; with `none` they show the cells, outlines and merge / split outline styles without any text
over the cells, for presentations ([QC images](qc-images.md#colony-labels-and-outlines)).

### Baseline and fold change

With the v2 outputs the **baseline** is the day founders and fold change are counted at. The colony window's
*Founders and fold change counted at* offers:

- **the first day of each series** (default): The program counts founders and fold change at the first analysed day
  of each series. If series start on different days, you will receive a warning because founders are not counted on
  a single day.
- **one day for the whole run**: You can specify a day from the image names or by typing it in. With *Days from*
  `acquisition`, the program uses the acquisition day of the image named with that day as the baseline. Series
  without an image on that day receive blank founder and fold values (never a value from another day), a warning,
  and a Run info row.

Fold change is cells on a day divided by cells at the baseline. It is given per series in the colony summary
(*FoldVsBaseline*) and per series and clone for every day in `colonyFoldChange`
([Outputs](outputs.md#colony-tracking-files)). Days before the baseline are allowed; values below 1 mean fewer
cells. Absorbing clones count the absorbed cells, while founders whose colonies are taken over read 0. If the
baseline is after a series' first day, *PeakCells*, *Outgrew*, and *DoublingsPerDay* use only days from the baseline
onwards. *FoldExpansion* remains peak divided by first count.

### Lineages, origins and fates

With the v2 outputs, each clone includes an **origin** (a founder at the baseline, seen only before the baseline, a
split piece, or appeared later), a **fate** (alive, merged into a named clone, untracked single cell, or
disappeared), and a **lineage** (a founder plus every piece split from it). Merges do not move cells between
lineages. `colonyLineages` provides each lineage's cells per day, fate, and growth, while colony metrics count
outgrown and large founder lineages, large colonies (clones of at least the *large colony* size, default 100 cells)
per founder and per 100 baseline cells, the growth of all well cells, and multi-founder clones. A founder whose
colony merges into another *survives* inside that colony. *Surviving founders (own ID)* counts only those still on
their own.

The program flags founders that grow into one colony once on the first day (`foundersMerged` in the events,
*FoundersInClone* per clone and day in the tracks). These colonies are not counted separately, resulting in fewer
end colonies than founders. The run log provides their count.

*FootprintArea_um2* (colonyTracks) is the area a colony covers. This value slightly underestimates the area,
primarily for colonies with few nuclei.

### Methods

Each step uses a default value unless you choose an experimental alternative in
[Advanced](advanced-settings.md#colony). These alternatives may change.

| Step | Default | Experimental alternatives (Advanced key) |
|---|---|---|
| Colony gap (eps) when set to 0 | One gap for the whole run from its image with the most nuclei | Each series its own gap; the same gap near the plate median; or a multiple of the nucleus size (`epsMode`) |
| Grouping nuclei into clones | Single-linkage within the gap | DBSCAN with minimum neighbours; DBSCAN-CellX (gap and minimum from cell density per series); or splitting touching colonies of different origin (`clusterMode`, with `noisePolicy`, `cellxGridUm`, `cellxNmin`) |
| Drift correction | Shift between consecutive time points found on a grid as wide as the gap | The shift most colonies agree on; aligning maps of the nuclei or small pictures of the nuclear channel, with an optional turn of up to 3° (`regMethod`) |
| Matching between time points | Nearest pairs first, within the movement limit | All pairs of a time point chosen together (Hungarian method), optionally weighting footprint overlap and bridging a missed time point (`matchMethod`) |

**Clustering choices** (Advanced *Clustering*, `clusterMode`; every one keeps each nucleus in exactly one clone, and
the run stops with an error if that ever fails):

- `singleLinkage` (default): Nuclei form one clone if they are within the colony gap of each other. This is DBSCAN
  with one cell to start a clone.
- `dbscan`: A cell links others only when it has at least *minPts* cells within the gap. This prevents thin cell
  chains from joining colonies. With `noisePolicy` set to `singleton`, isolated cells become their own clones and
  can fragment young clones.
- `dbscanCellX`: This uses the gap and *minPts* from local cell density, as in DBSCAN-CellX (Küchenhoff L, et al.
  Extended methods for spatial cell classification with DBSCAN-CellX. *Sci Rep.* 2023;13:18868.
  doi:10.1038/s41598-023-45190-4; see [Citing](citing.md)). The program measures density once per series on the
  image with the most nuclei to group all days identically. It replaces the colony gap with a grid size (default 20
  µm). You must provide a pixel size; otherwise, the program uses `singleLinkage` and issues a warning. The gap only
  groups nuclei, while movement and drift limits follow the colony gap.
- `lineageSplit`: This uses `singleLinkage` and splits a clone that holds two or more colonies tracked apart at the
  previous time point. It estimates these splits, which are marked `Touching`, and can split compact single
  colonies.

The main clustering error remains: colonies from different origins that grow together become one clone for any
method that uses only one day's positions. Only `lineageSplit` uses previous days as an estimate. The optional *Edge
/ centre label per nucleus* (`edgeLabels`) uses the DBSCAN-CellX edge test to label nuclei without changing counts
or clones.

### Tracking outputs: legacy or v2

The colony window's *Tracking outputs* choice determines what data is recorded without changing the tracking itself.
`legacy` writes the tables from earlier versions, while `v2` (the window's starting choice) adds a lineage id, Plate
and Field columns when the run has several plates or fields, and the baseline, fold change, acquisition time,
origins, fates, lineages, footprints, and large colonies. It also records the drift and its confidence, the link
cost, margin, and confidence (`high` / `medium` / `low`) for each clone and time point, plus up to 24 colony colours
in the QC images. A saved configuration without this setting runs as `legacy`. Using experimental methods, a
baseline day for the run, or an acquisition day axis forces `v2` outputs because their results require these
columns.

### Link confidence

A link is what gives a clone at one time point the id of a clone at the time point before. With the v2 outputs each
link gets a confidence:

- `high`: the next-best candidate is at least twice as far (or costly) as the one taken, the one taken is within
  half the movement limit, and the drift was found and trusted.
- `medium`: the next-best candidate is at least 1.25 times as far, and the drift was found.
- `low`: otherwise.

Link confidence was measured using synthetic time courses. When detection errors are excluded, `high` links on
whole-well time courses are correct 96–97% of the time (88–95% on small fields). Including detection, `high` links
are correct 91–98% of the time. `medium` links are correct 83–89% and `low` links 52–62% of the time. `high` links
are more reliable, not certain, as a link can also be wrong because two colonies grew into one, which link
confidence cannot see.

### Limits

Know these before relying on the numbers:

- **Single cells that move.** Clones are followed by position only. If a single cell or small clone moves further
  than the movement limit between time points, or past a neighbour, it loses its id or takes the neighbour's. This
  counts as a lost founder plus a late-appearing clone, or the wrong founder. This happens more often with longer
  intervals, such as D0 to D14. Colonies are followed far more reliably than single cells. Experimental matching
  methods end these ids with an `untracked-single` event and count those founders apart from lost ones.
- **Touching colonies.** Two colonies growing into each other become one clone. One keeps its id (by default the one
  with the nearest centre) and others end with a `merge` event. Late colony counts are then lower than the number of
  founders. The experimental clustering `lineageSplit` estimates the split.
- **Drift precision.** The default drift correction finds the plate's shift on a grid as wide as the colony gap, so
  the shift is right to about half the gap (`coarse` in the v2 colony summary) and finds shifts, not turns. This is
  enough to match colonies, not to compare single-cell positions across days.
- **The automatic gap depends on the whole run.** The default gap is taken from the run's densest image, so a well
  analysed alone can get a different gap and slightly different clones than in a run with the whole plate. Set the
  gap by hand, or use the experimental per-series gap, to make wells independent.
- **Days come from names by default.** A wrong day in a file or folder name gives wrong growth rates. v2 outputs
  include the acquisition time and warn if the difference is more than half a day. The Advanced setting *Days from*
  `acquisition` uses it instead.
- **Founders at the baseline.** The program counts founders, their outgrowth, and fold change from the baseline day.
  Colonies appearing later or missed on the baseline day are counted as late-appearing and receive no fold change.
  If two founders grow into one colony, the program cannot distinguish them (`foundersMerged`).
- **Tested on synthetic data.** The program was tested on synthetic data with known answers including a full 96-well
  plate. Because your images differ, check the QC images and the time-lapse of a few wells before relying on a run.

### Adding time points later

To add a new day to time courses analysed before, or to track them again with other tracking settings, without
detecting every image again:

1. On the first run, turn on the Advanced colony setting *Nucleus cache for adding time points later*
   (`colony.cache` `on` in a configuration file).
2. Place new images in the same folder using the same names as previous images.
3. Run the program again using the same detection settings by loading `analysisConfig_<date_time>.json` with the
   cache enabled.

The program reuses nuclei from `allChResults_colonyCache\` (beside the results folders) if the file size, date, and
detection settings match; new images are detected and added to the cache. Results are identical to a full run, and
tracking runs on all time points.

The run log shows the number of images reused from the cache (`Colony nucleus cache: 40 of 48 image(s) reused, 8
detected`) and the reasons for any mismatches, such as changed image files or different detection settings. The
program reuses the cache if you only change tracking settings (colony gap, colony size, methods, or outputs). You
will trigger a full re-detection if you change detection settings, channels, engine, StarDist model, naming, pixel
size, or analysis regions. The cache does not store Image QC (only newly detected images are checked), label masks,
or the registration picture for picture-based drift correction. If you replace label-mask files, delete the
`allChResults_colonyCache\` folder because the cache will not notice the change. Deleting this folder is always safe
and causes the next run to detect everything.

### Checking a run

The `detectionQC\<series>\` folder contains one QC image per day. In these images each colony keeps its colour and
number across days. You can quickly review colony growth and tracking accuracy using the time-lapse video or the
aligned strip ([QC images](qc-images.md#colony-time-lapse)). If a colony changes colour or number between days, the
program assigns it a new id. The plate views in `detectionQC\` (`colonyPlateOverview_<plate>.jpg`,
`colonyPlateLayout_<plate>.jpg`) show all wells of a plate at one contrast, with colonies coloured by size and a
cells-per-day sparkline for each ([QC images](qc-images.md#colony-plate-views)).

In `colonyRegistration` (v2), you can see the alignment and confidence for each time point relative to the first in
its series. The run log file (not the console) contains a line for each image starting with `clones <series> D<day>:
...`. This line lists the gap used, median neighbour distance, median nucleus diameter, clone-size counts for 1,
2-4, 5-19, and 20 or more cells, the largest clone, and multi-founder clones (v2). Use these to identify gaps that
merge or scatter colonies.
